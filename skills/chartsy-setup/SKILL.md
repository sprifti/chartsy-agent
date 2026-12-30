---
name: chartsy-setup
description: Install Chartsy website tracking, signup tracking and optional server-side page tracking in the user's codebase. Use when the user asks to set up, install, add or fix Chartsy, the Chartsy script, Chartsy tracking, Chartsy signup/identify tracking or Chartsy server tracking (ad-blocked visitors, AI crawlers), or pastes a Chartsy script tag (data-key="ch_pk_...") and wants it added to their site. Edits the project's own code; doesn't need the Chartsy MCP server.
homepage: https://chartsy.app
---

# Set up Chartsy tracking

Two jobs, in this order:

1. **The script** on every page: records visits and where they came from.
2. **Signups**: tells Chartsy which visitor became a user.

A third, **server tracking**, is optional: do it only when the user asks for it (section 5). If
that's all they ask for and the script is already installed, skip sections 3 and 4.

Do the work in the code yourself. The user should only have to paste their script tag,
possibly set one environment variable, deploy, and open their site.

## Rules

- **Never ask for the secret key in chat, and never write it into a file.** Code reads it
  from `CHARTSY_SECRET_KEY`; the user sets the value. Don't open real `.env` files. A
  committed template such as `.env.example` is fine; if you're blocked from it, put the line
  to add in your hand-over.
  The public key (`ch_pk_...`) is safe to commit.
- **Never send a test signup or visit yourself**, from curl, a script or a browser you
  control. It would land in the user's real numbers, and a single call with the secret
  key also switches off automatic form detection for the site. Test against a stub instead.
- **Tracking must never break a signup.** Short timeout, errors swallowed.
- **Count new accounts, never logins.**
- Keep the diff small and match the project's style. Don't commit, push or deploy
  unless asked.

## 1. Get the script tag

Look for it in the user's message. If it isn't there, ask for it and wait:

> In Chartsy, open **Growth → Set up tracking** and paste the script tag from step 1 here.
> (No Chartsy account yet? Start at https://chartsy.app.)

It looks like this. Use the user's own tag, never this one, and keep every attribute:

```html
<script async src="https://.../track.js"
        data-key="ch_pk_..."
        data-api="https://dashboard.chartsy.app/api/attribution"
        data-cookies="on"></script>
```

If they only give a `ch_pk_` key, fill it into the tag above with
`src="https://chartsy.fra1.digitaloceanspaces.com/production/static/track.js"`.

**Check the key before editing anything.** This only reads the site's settings. The `-A`
is required, since plain curl gets an empty answer:

```bash
curl -s -w '\n%{http_code}\n' -A 'Mozilla/5.0 (compatible; chartsy-setup)' \
  '<data-api>/policy/?key=<data-key>'
```

- **200**: gives `domains` and `storage`.
  - `domains`: the production domain must be listed, or be a subdomain of one that is.
    Otherwise Chartsy drops everything it sends. If it's missing, tell the user to add it
    in **Settings → Website tracking**. If none of the listed domains looks like this
    project, the tag may belong to another of their sites: ask. If you can't ask, carry on
    and make it the first thing in your hand-over, since nothing is recorded until it's fixed.
  - `storage: "forbidden"` means the site is cookieless: the tag should say
    `data-cookies="off"`. `"allowed"` goes with `"on"` or `"consent"`,
    and switching between those two needs no change in Chartsy.
  - `email`: `"hash"` or `"plain"`, how signup emails are sent. Only needed for server
    signups (step 4) when the tag has no `data-email`.
  - Ignore the other fields.
- **204**: the key is wrong. Ask them to copy the tag again.
- **No network**: carry on, and say the key wasn't checked.

## 2. Look at the project

Find out, before editing:

- **Is Chartsy already there?** Search for `ch_pk_`, `track.js` and `chartsy`. Fix or
  update what exists. Two copies of the script double-count.
- **Every HTML shell or root layout**, not only the main one. Signup pages often use
  their own (`guest.blade.php`, allauth or Devise layouts, a separate app). A signup page
  without the script is the usual cause of signups with an unknown source.
- **How accounts are created**: every path (password, Google, magic link, invite), and
  which file creates the user.
- **A cookie banner**: CookieYes, Cookiebot, OneTrust, Complianz, Google Consent Mode, or
  a homemade one.
- **A Content-Security-Policy**: headers, middleware, meta tag, hosting config.

If the marketing site and the app are separate projects, each needs the script, with the
same key. Do the one you're in and tell the user to run this in the other.

No code to edit (Webflow, Wix, Framer, Squarespace, WordPress admin)? Point them to
https://chartsy.app/help/install and stop.

## 3. Add the script

Put the tag in the `<head>` of every shell you found, once per page.

| Project | Where |
| --- | --- |
| Next.js App Router | `<head>` in the root `app/layout.tsx` (each root layout, if several) |
| Next.js Pages Router | `<Head>` in `pages/_document.tsx` |
| Vite, CRA, other single-page apps | `index.html` (`public/index.html` in CRA) |
| SvelteKit | `src/app.html` |
| Nuxt | `app.head.script` in `nuxt.config` |
| Astro, Remix and others | the shared base layout or root document |
| Django | the base template, and allauth's if it has its own |
| Rails | every file in `app/views/layouts` that renders pages (not mailers) |
| Laravel | a partial included in both `app.blade.php` and `guest.blade.php` |
| Plain HTML | the shared head include, or every page |

- Use a plain `<script>` tag, also in React. Don't bundle it, self-host it, move it to
  Partytown, or load it from a component: it reads its settings off its own tag.
- Don't add anything for route changes. Chartsy counts sessions, not pageviews.
- Don't add `data-allow-localhost`. Local visits are ignored on purpose.

**Cookie banner.** If the site has one and the tag says `data-cookies="on"`, change it to
`data-cookies="consent"` and tell the user. Load that tag on every page, not behind the
banner: it counts visitors without cookies until they accept. The banners named above are
read automatically. Any other banner has to pass the answer on:

```js
function tellChartsy(accepted) {
  if (window.chartsy) return window.chartsy.consent(accepted);
  // the script is async and may not have loaded yet
  document.querySelector('script[data-key^="ch_pk_"]')
    ?.addEventListener('load', () => window.chartsy?.consent(accepted), { once: true });
}
```

Call it with `true` when the visitor accepts, with `false` when they decline or withdraw, and
with `true` on page load when the banner already has a saved yes, or people who accepted
before this install are never upgraded. Repeat calls are safe. Pages without the banner, such
as the app, still get the same tag; the yes carries over to them.

With `data-cookies="on"` and no banner, mention once that Chartsy sets cookies for every
visitor and that cookieless is available in Chartsy's settings. Leave the choice to them.

**CSP.** If there is one, allow the host of the tag's `src` in `script-src` and the host of
`data-api` in `connect-src`. Add to the existing lists; never loosen anything else.

## 4. Track signups

Take the first row that fits:

| How accounts are created | Do this |
| --- | --- |
| **Clerk**, on a page with the script | Nothing. New accounts are detected, Google and magic links included. |
| **Supabase or Firebase Auth**, tag on `on` | Nothing, same as above. With `consent` or `off`, detection can't always read their session: call `identify()` in the browser where a new account is confirmed. |
| **Your own backend** creates the user (Express, Next.js + Auth.js, Django, Rails, Laravel, ...) | Report it from the server: read [references/server-signups.md](references/server-signups.md). Only real accounts count. |
| A browser flow with no backend code to edit | Call `identify()` in the browser after success. |

**In the browser**, once the signup request has succeeded, not on submit and not on login:

```js
window.chartsy?.identify({ email });
```

Pass the address as it is: the script hashes it before sending, unless the tag says
`data-email="plain"`.

TypeScript: declare it once if the project type-checks.

```ts
declare global {
  interface Window { chartsy?: { identify(p: { email: string }): void; consent(yes?: boolean): void } }
}
export {};
```

**Password forms are also detected on their own**: a `<form>` with an email, a password and
a button like "Sign up". If the user doesn't want server code or can't set the secret key,
stop there and say so: it works, but a rejected attempt (email already taken) can count,
and Google or magic-link signups are missed. If detection would pick the wrong form, put
`data-chartsy-ignore` on that form.

## 5. Server tracking (only if asked)

Reports page views from the server as well, which catches visitors with ad blockers and AI
crawlers such as ChatGPT, Claude and Perplexity. The script stays. Read
[references/server-tracking.md](references/server-tracking.md) and follow it.

If the user didn't ask, don't add it. Offer it in one line of the hand-over when the project
has a server.

## 6. Check your work

1. Run the project's own type-check, lint or build, and the tests around signup.
2. If it can run locally, fetch the home page and the signup page with curl and confirm
   the tag is in the HTML of each exactly once, with the real key.
3. If you added server code, run it with `fetch` (or the HTTP client) stubbed and a dummy
   key: one call for a new account, none for a login or a rejected signup, and signup still
   works when the call fails. Nothing may reach the real Chartsy. For server tracking, use the
   checks at the end of its reference.

Don't wait for a visit to appear locally. Chartsy ignores localhost and automated browsers.

## 7. Hand over

Keep it short. Say what you changed, file by file, then list only the steps that apply:

1. If the domain isn't registered: add it in **Settings → Website tracking**. Nothing is
   recorded until then, so open the message with it.
2. If you added server code: copy the **Secret key** from **Settings → Website tracking**
   and set it as `CHARTSY_SECRET_KEY` in production only. Set locally, test accounts
   become real signups in Chartsy.
3. Deploy.
4. Open the live site in a normal browser window, and sign up once with a test email.
5. In Chartsy, **Growth → Set up tracking** shows the visit and the signup arriving.
6. If you added server tracking: its page, **Set up server tracking** under step 1 there, shows
   page views arriving. AI crawlers come on their own schedule, often within days. Say that it
   reports every visitor, including before they answer a cookie banner, and that the extra
   visits count toward their Chartsy plan while AI crawler fetches don't.

If you didn't add server tracking and the project has a server, offer it once: "Want visitors
with ad blockers and AI crawlers like ChatGPT counted too? I can add that on your server."

Say plainly what you couldn't check. If they tell you it's deployed, curl the live home and
signup pages and confirm the tag is there.

If they sell through Stripe, Paddle, Polar, Creem, Lemon Squeezy or Freemius, mention that
payments are matched to signups by email already, and that checkout can also carry the
visitor id for people who pay with another email:
https://chartsy.app/help/revenue-attribution. Don't touch checkout code unless they ask.

## If nothing arrives

| Symptom | Check |
| --- | --- |
| No visits | Tag missing from the live HTML; domain not registered; CSP or ad blocker; testing on localhost; this browser opted out (visit `?chartsy_ignore=0`) |
| Tag present, still nothing | An optimiser stripped the `data-` attributes or bundled the script: exclude `track.js` |
| Signups have an unknown source | Script missing on the signup page; cookies not passed with the server call; call made from a webhook or job instead of the signup request; Laravel cookie exemption missing |
| No signups, server route | `CHARTSY_SECRET_KEY` not set in production. Chartsy answers 200 when it accepts a signup and 204 when it doesn't (wrong key or invalid email) |
| No page views from the server | `CHARTSY_SECRET_KEY` not set in production; pages served from a CDN cache; the URL sent has an internal host; the IP sent is the proxy's. The response's `results` says why: `url_not_allowed`, `missing_ip`, `internal_ip`; 401 is a wrong key |
| Existing users counted as new | The call runs on login: add a new-account check |

More: https://chartsy.app/help/signup-tracking
