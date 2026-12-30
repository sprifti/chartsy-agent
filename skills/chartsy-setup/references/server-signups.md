# Reporting signups from the server

One POST to Chartsy, made while handling the request that creates the account.

## What has to be true

- **It runs inside the signup request.** It needs the visitor's cookies, IP and browser. A
  provider webhook, queue worker or cron job has none of them, so the source is lost. If
  the account is only created later, read the values during the request and pass them along.
- **Every way to create an account is covered.** Once Chartsy receives one server signup
  it stops counting the password forms it detects, so a path you miss is not counted at all.
- **New accounts only.** For OAuth and magic links, use the framework's "just created" flag.
- **No key, no call.** When `CHARTSY_SECRET_KEY` is unset the helper does nothing. That keeps
  local and test signups out of Chartsy, and lets the code ship before the key is set.
- **It can't break a signup**: 3 second timeout, every error caught.
- **`ip` and `user_agent` are the visitor's.** Behind a proxy, use whatever the project
  already trusts for the client IP. If it trusts nothing yet, configure the exact number of
  proxies, never "trust all", which lets visitors fake their IP. On a cookieless site they are the only link between the
  signup and its visit.

If the project documents its variables (`.env.example`, README, config schema), add
`CHARTSY_SECRET_KEY` there with an empty value, and mark it optional in any schema.

## The request

Take the host from `data-api` in the user's script tag.

```
POST https://dashboard.chartsy.app/api/attribution/identify/
Authorization: Bearer <CHARTSY_SECRET_KEY>
Content-Type: application/json
```

| Field | Value |
| --- | --- |
| `email_sha256` | SHA-256 of the new account's email, trimmed and lowercased first, as lowercase hex. Required, unless the site uses plain emails (below). |
| `attribution_first` | `chartsy_attrib` cookie, URL-decoded then JSON-parsed, or null |
| `attribution_last` | `chartsy_attrib_last` cookie, same way |
| `journey` | `chartsy_journey` cookie, same way, or `[]` |
| `visitor_id` | `chartsy_visitor_id` cookie as text |
| `ip`, `user_agent` | The visitor's |
| `url` | The signup page's full URL. The Referer header is right for a form post. Leave it out after an OAuth redirect, where Referer is Google. |

Missing cookies are normal. Send the signup anyway. Chartsy keeps the first signup per
email, so a repeat is harmless.

**Hashed or plain.** Match the tag's `data-email`. If the tag has none, use the `email` field
of the policy response from step 1 of the skill.

- `hash`, or no answer: send `email_sha256`, as in the code below. The address never leaves
  the project's server, and payments still match.
- `plain`: the user chose to see who signed up. Send `email` with the address instead of
  `email_sha256`, and leave the hashing out of the code below.

Never send both, and never send the hash of an empty email.

## Node (Express, Next.js, others)

Node 18+. Drop the types in a JavaScript project.

```ts
// chartsy.ts
import { createHash } from 'node:crypto';

type Visitor = {
  cookie: (name: string) => string | undefined;
  ip?: string;
  userAgent?: string;
  url?: string;
};

function readJson(raw?: string) {
  if (!raw) return null;
  try { return JSON.parse(raw.startsWith('%') ? decodeURIComponent(raw) : raw); } catch { return null; }
}

// The same hash the Chartsy script makes. The address itself is never sent.
const hashEmail = (email: string) => createHash('sha256').update(email.trim().toLowerCase()).digest('hex');

/** Reports a new account to Chartsy. Never throws. */
export async function reportSignup(email: string, v: Visitor): Promise<void> {
  const key = process.env.CHARTSY_SECRET_KEY;
  if (!key || !email) return;
  try {
    await fetch('https://dashboard.chartsy.app/api/attribution/identify/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${key}` },
      body: JSON.stringify({
        email_sha256: hashEmail(email),
        attribution_first: readJson(v.cookie('chartsy_attrib')),
        attribution_last: readJson(v.cookie('chartsy_attrib_last')),
        journey: readJson(v.cookie('chartsy_journey')) ?? [],
        visitor_id: v.cookie('chartsy_visitor_id') ?? '',
        ip: v.ip ?? '',
        user_agent: v.userAgent ?? '',
        url: v.url ?? '',
      }),
      signal: AbortSignal.timeout(3000),
    });
  } catch {
    // tracking never breaks a signup
  }
}
```

On an edge runtime without `node:crypto`, make the same hash with `crypto.subtle.digest`.

**Express.** Needs `cookie-parser`, and `app.set('trust proxy', 1)` behind one proxy. If you
add that setting, tell the user: it also affects `req.protocol`, so an OAuth `callbackURL`
written as a path can change from `http` to `https` and must be allowed at the provider.

```js
const user = await createUser(req.body);
void reportSignup(user.email, {
  cookie: (n) => req.cookies?.[n],
  ip: req.ip,
  userAgent: req.get('user-agent'),
  url: req.get('referer'),
});
```

With Passport, `passReqToCallback: true` makes `req` the **first** argument of the verify
callback. Change both together, and any test that calls it, or login breaks:

```js
new GoogleStrategy({ /* ... */ passReqToCallback: true },
  async (req, accessToken, refreshToken, profile, done) => {
    let user = await findUser(profile);
    if (!user) {
      user = await createUser(profile);
      void reportSignup(user.email, { cookie: (n) => req.cookies?.[n], ip: req.ip, userAgent: req.get('user-agent') });
    }
    done(null, user);
  });
```

**Next.js** route handler or server action. `await` it: serverless hosts can freeze the
function once the response is sent.

```ts
import { cookies, headers } from 'next/headers';

const jar = await cookies();
const h = await headers();
await reportSignup(user.email, {
  cookie: (n) => jar.get(n)?.value,
  ip: h.get('x-forwarded-for')?.split(',')[0].trim(),
  userAgent: h.get('user-agent') ?? undefined,
  url: h.get('referer') ?? undefined,
});
```

On Next.js 14 and earlier, `cookies()` and `headers()` are not async.

**Auth.js (NextAuth v5).** The same call inside `events.signIn`, without `url`.
`isNewUser` needs a database adapter; without one, call it where the app creates its own
user record. A Credentials signup doesn't set it either, so call it in the register route.

```ts
events: {
  async signIn({ user, isNewUser }) {
    if (!isNewUser || !user.email) return;
    // jar, h and reportSignup as above
  },
},
```

Other libraries (Better Auth, Lucia, Auth0 and so on): find the hook that runs after a user
is created and can see the request. If it can't, call it in the callback route.

## Django

Uses `requests`; add it if the project doesn't have it, or use the HTTP client it has.

```python
# chartsy.py
import hashlib
import json
import os
from urllib.parse import unquote

import requests


def _cookie_json(request, name):
    try:
        return json.loads(unquote(request.COOKIES.get(name, "")))
    except ValueError:
        return None


def _hash_email(email):
    """The same hash the Chartsy script makes. The address itself is never sent."""
    return hashlib.sha256(email.strip().lower().encode()).hexdigest()


def report_signup(request, email, url=""):
    """Reports a new account to Chartsy. Never raises."""
    key = os.environ.get("CHARTSY_SECRET_KEY")
    if not key or not email:
        return
    try:
        requests.post(
            "https://dashboard.chartsy.app/api/attribution/identify/",
            headers={"Authorization": f"Bearer {key}"},
            json={
                "email_sha256": _hash_email(email),
                "attribution_first": _cookie_json(request, "chartsy_attrib"),
                "attribution_last": _cookie_json(request, "chartsy_attrib_last"),
                "journey": _cookie_json(request, "chartsy_journey") or [],
                "visitor_id": request.COOKIES.get("chartsy_visitor_id", ""),
                "ip": request.META.get("REMOTE_ADDR", ""),  # behind a proxy: its client IP
                "user_agent": request.META.get("HTTP_USER_AGENT", ""),
                "url": url,
            },
            timeout=3,
        )
    except requests.RequestException:
        pass  # tracking never breaks a signup
```

With django-allauth, one receiver covers email and social signups. Import the module in
the app config's `ready()`.

```python
@receiver(user_signed_up)
def chartsy_signup(request, user, **kwargs):
    url = "" if kwargs.get("sociallogin") else request.META.get("HTTP_REFERER", "")
    report_signup(request, user.email, url)
```

Without allauth, call it in the signup view after the user is saved, passing
`request.META.get("HTTP_REFERER", "")`. If the view runs in a transaction
(`ATOMIC_REQUESTS`), wrap the call in `transaction.on_commit`. Don't use a `post_save`
signal: it has no request and fires for admin-created users too.

Flask and FastAPI: same function with `request.cookies`, `request.remote_addr` (FastAPI:
`request.client.host`) and their header names. In an async handler use an async client.

## Rails

```ruby
# app/services/chartsy.rb
require "net/http"
require "digest"

module Chartsy
  URL = URI("https://dashboard.chartsy.app/api/attribution/identify/")

  # Reports a new account to Chartsy. Never raises.
  def self.report_signup(email, request, url: request.referer)
    key = ENV["CHARTSY_SECRET_KEY"]
    return if key.blank? || email.blank?

    cookies = request.cookies
    Net::HTTP.start(URL.host, URL.port, use_ssl: true, open_timeout: 3, read_timeout: 3) do |http|
      http.post(URL.path, {
        # The same hash the Chartsy script makes. The address itself is never sent.
        email_sha256: Digest::SHA256.hexdigest(email.strip.downcase),
        attribution_first: json(cookies["chartsy_attrib"]),
        attribution_last: json(cookies["chartsy_attrib_last"]),
        journey: json(cookies["chartsy_journey"]) || [],
        visitor_id: cookies["chartsy_visitor_id"].to_s,
        ip: request.remote_ip,
        user_agent: request.user_agent.to_s,
        url: url.to_s
      }.to_json, "Content-Type" => "application/json", "Authorization" => "Bearer #{key}")
    end
  rescue StandardError
    nil # tracking never breaks a signup
  end

  def self.json(raw)
    raw = raw.to_s
    JSON.parse(raw.start_with?("%") ? CGI.unescape(raw) : raw)
  rescue JSON::ParserError
    nil
  end
  private_class_method :json
end
```

- **Devise**: in a `RegistrationsController` subclass,
  `super { |user| Chartsy.report_signup(user.email, request) if user.persisted? }`, and point
  `devise_for` at it. Extend the existing subclass if there is one.
- **OmniAuth**: in the callback, when `user.previously_new_record?`, with `url: nil`.
- **Rails authentication or your own controller**: after `@user.save` succeeds.

## Laravel

1. Laravel discards cookies it didn't encrypt, so exempt Chartsy's. Without this every
   signup has an unknown source. In `bootstrap/app.php` (11+), or `$except` in
   `app/Http/Middleware/EncryptCookies.php` (10 and earlier):

   ```php
   $middleware->encryptCookies(except: [
       'chartsy_attrib', 'chartsy_attrib_last', 'chartsy_journey', 'chartsy_visitor_id',
   ]);
   ```

2. In `config/services.php`: `'chartsy' => ['secret' => env('CHARTSY_SECRET_KEY')],`

3. A listener for `Registered`, which Breeze, Jetstream and Fortify fire. It must not
   implement `ShouldQueue`, since a queued job has no request. Laravel 11+ finds it by itself;
   earlier versions register it in `EventServiceProvider`.

   ```php
   <?php

   namespace App\Listeners;

   use Illuminate\Auth\Events\Registered;
   use Illuminate\Support\Facades\Http;

   class ReportSignupToChartsy
   {
       public function handle(Registered $event): void
       {
           $key = config('services.chartsy.secret');
           if (! $key || ! $event->user->email) {
               return;
           }

           $request = request();
           $json = function (string $name) use ($request) {
               $raw = (string) $request->cookie($name, '');

               return json_decode(str_starts_with($raw, '%') ? rawurldecode($raw) : $raw, true);
           };

           try {
               Http::withToken($key)->timeout(3)->post('https://dashboard.chartsy.app/api/attribution/identify/', [
                   // The same hash the Chartsy script makes. The address itself is never sent.
                   'email_sha256' => hash('sha256', mb_strtolower(trim($event->user->email))),
                   'attribution_first' => $json('chartsy_attrib'),
                   'attribution_last' => $json('chartsy_attrib_last'),
                   'journey' => $json('chartsy_journey') ?? [],
                   'visitor_id' => (string) $request->cookie('chartsy_visitor_id', ''),
                   'ip' => $request->ip(),
                   'user_agent' => (string) $request->userAgent(),
                   'url' => $request->isMethod('post') ? (string) $request->headers->get('referer') : '',
               ]);
           } catch (\Throwable) {
               // tracking never breaks a signup
           }
       }
   }
   ```

4. Socialite doesn't fire `Registered`. Dispatch it where the callback creates the user
   (`$user->wasRecentlyCreated`), unless other listeners would misbehave, such as sending a
   verification email; then call the same code directly.

## Anything else

Same request, same rules, in the project's own HTTP client and style.
