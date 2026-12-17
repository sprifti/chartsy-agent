# Reporting page views from the server

Optional. The script misses visitors whose ad blocker stops it, and AI crawlers (ChatGPT,
Claude, Perplexity), which never run JavaScript. A few lines of middleware report both.

Keep the script on the pages. A visit that both report is counted once.

## When it fits

- The project has a server, or middleware on its host, that sees page requests. A purely
  static site has neither: say so and stop.
- Pages a CDN serves from its cache never reach the server, so they aren't reported. Say so
  in the hand-over if the project caches whole pages.

## What has to be true

- **It never delays or breaks a page.** Send in the background, 3 second timeout, every error
  caught.
- **Page views only.** GET requests that answer with a page. Skip API routes, assets, prefetches
  and redirects (the page after the redirect reports itself).
- **Don't filter bots.** Chartsy recognises AI crawlers and drops other bots itself.
- **No key, no call.** When `CHARTSY_SECRET_KEY` is unset the code does nothing. It's the same
  variable server signups use; document it the same way (`.env.example`, README, config schema).
- **Server only.** The key never reaches the browser or Git.
- **`ip` and `user_agent` are the visitor's.** Without a public visitor IP the page view is
  dropped. Behind a proxy, use whatever the project already trusts for the client IP. If it
  trusts nothing yet, configure the exact number of proxies, never "trust all".
- **`url` has the public domain**, not `localhost` or an internal host name. Chartsy rejects
  domains the site doesn't list.
- **One place.** Add it to the middleware the project already has; don't create a second one.

## The request

Take the host from `data-api` in the user's script tag.

```
POST https://dashboard.chartsy.app/api/attribution/server/
Authorization: Bearer <CHARTSY_SECRET_KEY>
Content-Type: application/json
```

| Field | Value |
| --- | --- |
| `url` | Full URL requested, with its query string. Required. |
| `ip`, `user_agent` | The visitor's. Required. |
| `referrer` | The Referer header |
| `accept_language` | The Accept-Language header |
| `visitor_id` | `chartsy_visitor_id` cookie as text |

## Next.js

`middleware.ts`, or `proxy.ts` on Next.js 16+, where the function is named `proxy`. It goes in the
project root, or in `src/` if the project uses it.

```ts
import { NextResponse } from 'next/server';
import type { NextFetchEvent, NextRequest } from 'next/server';

/** Reports a page view to Chartsy in the background. */
function reportPageView(req: NextRequest, event: NextFetchEvent) {
  const key = process.env.CHARTSY_SECRET_KEY;
  if (!key || req.method !== 'GET') return;
  const h = req.headers;
  const host = h.get('x-forwarded-host') ?? h.get('host');
  event.waitUntil(
    fetch('https://dashboard.chartsy.app/api/attribution/server/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${key}` },
      body: JSON.stringify({
        url: `https://${host}${req.nextUrl.pathname}${req.nextUrl.search}`,
        referrer: h.get('referer') ?? '',
        ip: h.get('x-forwarded-for')?.split(',')[0].trim() ?? '',
        user_agent: h.get('user-agent') ?? '',
        accept_language: h.get('accept-language') ?? '',
        visitor_id: req.cookies.get('chartsy_visitor_id')?.value ?? '',
      }),
      signal: AbortSignal.timeout(3000),
    }).catch(() => {}), // tracking never breaks a page
  );
}

export function middleware(req: NextRequest, event: NextFetchEvent) {
  reportPageView(req, event);
  return NextResponse.next();
}

export const config = {
  matcher: [{
    // Pages only: no API routes, build assets, files, prefetches or in-app data requests.
    source: '/((?!api|_next/static|_next/image|.*\\..*).*)',
    missing: [
      { type: 'header', key: 'rsc' },
      { type: 'header', key: 'next-router-prefetch' },
      { type: 'header', key: 'purpose', value: 'prefetch' },
    ],
  }],
};
```

**The project already has middleware** (Clerk, Auth.js, next-intl, redirects): keep its function,
its return value and its `matcher`, and only call `reportPageView(req, event)` in the branch
that lets a page through. `event` is the second argument; wrappers such as `clerkMiddleware`
pass it as the third, after `auth` and `req`. Narrowing an existing matcher can switch off
authentication, so leave it alone and skip what isn't a page inside the function:

```ts
const isPage = !/^\/(api|_next)\/|\.[a-z0-9]+$/i.test(req.nextUrl.pathname);
```

## Express

Before the routes. Node 18+. Needs `app.set('trust proxy', 1)` behind one proxy; see the Express
note in [server-signups.md](server-signups.md) before adding it.

```js
/** Reports page views to Chartsy once the response is sent. */
function chartsyPageViews(req, res, next) {
  const key = process.env.CHARTSY_SECRET_KEY;
  const prefetch = /prefetch/.test(req.get('sec-purpose') || req.get('purpose') || '');
  if (!key || req.method !== 'GET' || prefetch || /^\/api\/|\.[a-z0-9]+$/i.test(req.path)) return next();

  const view = {
    url: `${req.protocol}://${req.get('host')}${req.originalUrl}`,
    referrer: req.get('referer') || '',
    ip: req.ip,
    user_agent: req.get('user-agent') || '',
    accept_language: req.get('accept-language') || '',
    visitor_id: /(?:^|; )chartsy_visitor_id=([^;]*)/.exec(req.get('cookie') || '')?.[1] || '',
  };
  res.on('finish', () => {
    const type = String(res.get('content-type') || '');
    const page = res.statusCode === 304 || (res.statusCode < 300 && type.includes('text/html'));
    if (!page) return;
    fetch('https://dashboard.chartsy.app/api/attribution/server/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${key}` },
      body: JSON.stringify(view),
      signal: AbortSignal.timeout(3000),
    }).catch(() => {}); // tracking never breaks a page
  });
  next();
}

app.use(chartsyPageViews);
```

## Django

Uses `requests`; add it if the project doesn't have it, or use the HTTP client it has. Put it
in the same `chartsy.py` as `report_signup` if that exists, and add it at the end of `MIDDLEWARE`.

```python
import os
import threading

import requests


def _send_page_view(key, view):
    try:
        requests.post(
            "https://dashboard.chartsy.app/api/attribution/server/",
            headers={"Authorization": f"Bearer {key}"},
            json=view,
            timeout=3,
        )
    except requests.RequestException:
        pass  # tracking never breaks a page


class ChartsyPageViews:
    """Reports page views to Chartsy in the background."""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)
        key = os.environ.get("CHARTSY_SECRET_KEY")
        meta = request.META
        prefetch = "prefetch" in (meta.get("HTTP_SEC_PURPOSE") or meta.get("HTTP_PURPOSE") or "")
        if (key and request.method == "GET" and not prefetch and response.status_code < 300
                and "text/html" in response.get("Content-Type", "")
                and not request.path.startswith(("/api/", "/admin/"))):
            view = {
                "url": request.build_absolute_uri(),
                "referrer": meta.get("HTTP_REFERER", ""),
                "ip": meta.get("REMOTE_ADDR", ""),  # behind a proxy: its client IP
                "user_agent": meta.get("HTTP_USER_AGENT", ""),
                "accept_language": meta.get("HTTP_ACCEPT_LANGUAGE", ""),
                "visitor_id": request.COOKIES.get("chartsy_visitor_id", ""),
            }
            threading.Thread(target=_send_page_view, args=(key, view), daemon=True).start()
        return response
```

Use the project's real admin path if it moved it.

Flask and FastAPI: the same in `after_request` or an HTTP middleware. In async code use an async
client and a background task.

## Rails

In the controller the public pages inherit from, usually `ApplicationController`:

```ruby
after_action :report_page_view

private

# Reports a page view to Chartsy in the background.
def report_page_view
  key = ENV["CHARTSY_SECRET_KEY"]
  prefetch = [request.headers["Sec-Purpose"], request.headers["X-Sec-Purpose"]].join.include?("prefetch")
  page = response.status == 304 || (response.successful? && response.media_type == "text/html")
  return if key.blank? || !request.get? || prefetch || !page

  # Read everything now: the request is gone once the thread runs.
  body = {
    url: request.original_url,
    referrer: request.referer.to_s,
    ip: request.remote_ip,
    user_agent: request.user_agent.to_s,
    accept_language: request.headers["Accept-Language"].to_s,
    visitor_id: request.cookies["chartsy_visitor_id"].to_s
  }.to_json
  Thread.new do
    uri = URI("https://dashboard.chartsy.app/api/attribution/server/")
    Net::HTTP.start(uri.host, uri.port, use_ssl: true, open_timeout: 3, read_timeout: 3) do |http|
      http.post(uri.path, body, "Content-Type" => "application/json", "Authorization" => "Bearer #{key}")
    end
  rescue StandardError
    nil # tracking never breaks a page
  end
end
```

## Laravel

1. Exempt Chartsy's cookies from encryption and add the `services.chartsy.secret` config, as in
   steps 1 and 2 of the Laravel part of [server-signups.md](server-signups.md).

2. A middleware that reports in `terminate()`, which PHP-FPM runs after the response is sent:

   ```php
   <?php

   namespace App\Http\Middleware;

   use Closure;
   use Illuminate\Http\Request;
   use Illuminate\Support\Facades\Http;

   class ReportPageViewToChartsy
   {
       public function handle(Request $request, Closure $next)
       {
           return $next($request);
       }

       public function terminate(Request $request, $response): void
       {
           $key = config('services.chartsy.secret');
           $prefetch = str_contains($request->header('Sec-Purpose', $request->header('Purpose', '')), 'prefetch');
           $page = $response->getStatusCode() < 300
               && str_contains((string) $response->headers->get('Content-Type'), 'text/html');
           if (! $key || ! $request->isMethod('GET') || $prefetch || ! $page) {
               return;
           }

           try {
               Http::withToken($key)->timeout(3)->post('https://dashboard.chartsy.app/api/attribution/server/', [
                   'url' => $request->fullUrl(),
                   'referrer' => (string) $request->headers->get('referer'),
                   'ip' => $request->ip(),
                   'user_agent' => (string) $request->userAgent(),
                   'accept_language' => (string) $request->header('Accept-Language'),
                   'visitor_id' => (string) $request->cookie('chartsy_visitor_id', ''),
               ]);
           } catch (\Throwable) {
               // tracking never breaks a page
           }
       }
   }
   ```

3. Add it to the `web` group: `$middleware->web(append: [ReportPageViewToChartsy::class]);` in
   `bootstrap/app.php` (11+), or `$middlewareGroups['web']` in `app/Http/Kernel.php` (10 and earlier).

## Anything else

Same request, same rules, in the one hook that sees every page request: `handle` in SvelteKit's
`hooks.server`, server middleware in Nuxt, `onRequest` in Astro's `middleware` (pages rendered on
demand only), the fetch handler of a Cloudflare Worker. On serverless and edge hosts, hand the
request to `waitUntil` or the host's equivalent, or it may be cut off.

## Check it

Stub `fetch` or the HTTP client, use a dummy key, and confirm:

- one call for a page, with the public URL, the visitor's IP and their browser;
- none for an asset, an API route, a redirect, a POST, or when the key is unset;
- the page still loads when the call fails or hangs.

Nothing may reach the real Chartsy. The user can test their key from **Growth → Set up
tracking → Set up server tracking**, which has a command that saves nothing.
