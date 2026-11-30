# Lumi hosting review

Checked 29 November 2026. Sources are cited inline; quotes are from the pages
as fetched that day. Nothing was deployed, no DNS was changed, and no accounts
were created.

## Recommendation

| Piece | Where | Plan | Monthly |
|---|---|---|---|
| alphaintellabs.com (marketing, privacy, terms, support, deletion pages) | GitHub Pages, as today | Free | $0 |
| Lumi's server (Next.js app + API routes the iOS app calls) | **Cloudflare Workers** via OpenNext | **Workers Paid** | **$5** flat at launch scale |
| Lumi's accounts and database | Supabase (separate from the web host) | Free tier at launch | $0 to start |
| AI | OpenAI (typed lessons) and Google Gemini (voice) | Pay per use | The real cost. See below |

**Robb's Cloudflare pick holds up**, on Workers Paid, not Free. Reasons:

- Workers Free allows **10 ms CPU per request**. Paid defaults to 30 s and goes
  to 5 min. Next.js server rendering does not fit in 10 ms.
  ([limits](https://developers.cloudflare.com/workers/platform/limits/))
- Streaming AI replies are fine: "There is no hard limit on duration for
  HTTP-triggered Workers. As long as the client remains connected, the Worker
  can continue processing, making subrequests, and streaming a response body."
  Waiting on OpenAI or Google "does **not** count toward CPU time." (same page)
- Paid is "a minimum charge of $5 USD per month", includes "10 million
  [requests] included per month +$0.30 per additional million" and "30 million
  CPU milliseconds included per month +$0.02 per additional million CPU
  milliseconds", "No charge or limit for duration", and "no additional charges
  for data transfer (egress)". Static asset requests "are free and unlimited."
  ([pricing](https://developers.cloudflare.com/workers/platform/pricing/))
- OpenNext's Cloudflare adapter now says "All minor and patch versions of
  Next.js 16 … are supported." Lumi is on Next 16.2.10. The "wait for Next 16
  support" worry in `NOTES-HOSTING.md` (July) is out of date.
  ([opennext.js.org/cloudflare](https://opennext.js.org/cloudflare))
- The app code is already migrated: `wrangler.jsonc` (`nodejs_compat`),
  `open-next.config.ts`, `npm run deploy`, and the middleware that blocked the
  adapter was removed (`CLOUDFLARE-MIGRATION.md`, 15 Sep).
- Unlike Vercel Hobby, a paid Workers account has no non-commercial clause.

**Why not the alternatives**

- **Vercel Hobby**: Vercel's Terms §4 say "You shall only use the Services under
  a Hobby plan for your personal or non-commercial use."
  ([vercel.com/legal/terms](https://vercel.com/legal/terms)). Lumi is a
  company's App Store product with paid plans on its `/plans` page. Staying on
  Vercel means **Pro at $20/mo per developer seat**
  ([pricing](https://vercel.com/pricing), [hobby docs](https://vercel.com/docs/plans/hobby)).
- **Railway Hobby** ($5/mo including $5 of usage; RAM $10/GB-month, CPU
  $20/vCPU-month, egress $0.05/GB) is described on its own pricing page as "For
  indie hackers and developers to build and deploy personal projects." That page
  does not say commercial use is allowed, so check Railway's terms before
  running a paid product on it.
  ([docs.railway.com/reference/pricing/plans](https://docs.railway.com/reference/pricing/plans))
  It remains the lowest-effort fallback if Workers testing fails, because it
  runs `next start` unchanged.

**Before cutting over to Cloudflare**

1. Run `npm run preview` (real Workers runtime) and test the whole flow: a typed
   lesson streaming, a voice-token mint, a whiteboard, promo redemption,
   Supabase sign-in and `/auth/callback`. None of this has been run on Workers
   yet; the July build only proved it compiles.
2. Build in WSL or CI. OpenNext: "Windows full support is not guaranteed."
3. Watch Worker **startup time (1 s limit)**. The 1,590-topic taxonomy and
   question bank are bundled into the server; parsing them at startup is the
   likeliest thing to hit it. `CLOUDFLARE-MIGRATION.md` already lists "Script
   startup exceeded CPU limit" as a symptom.
4. Bundle size is no longer the blocker the migration doc says. Cloudflare's
   limits page (updated 25 Nov 2026) lists 64 MiB uncompressed on both plans
   and "no compressed size limit"; OpenNext's page still quotes the old
   3 MiB / 10 MiB compressed limits. Either way Lumi's ~5 MB fits on Paid.
5. A custom domain for the Worker (for example a subdomain of alphaintellabs.com)
   needs the zone on Cloudflare, and alphaintellabs.com's DNS is at Namecheap
   today. Either move nameservers to Cloudflare (and recreate the GitHub Pages
   records there, DNS-only) or use the `*.workers.dev` URL. Check Cloudflare's
   current custom-domain docs before moving anything; this was not fetched.
6. The other agent working in `Lumi/marble-tutor` has uncommitted edits to
   `api/chat`, `api/voice-token`, `usage-server.ts` and `supabase/admin.ts`.
   Test on top of those, not the last commit.

### Monthly cost estimate

Hosting is close to free at launch. A rough upper bound: 1,000 active children
× 20 lessons a month × ~15 API calls per lesson = 300,000 requests and, at
~30 ms CPU each, ~9 million CPU-ms. Both sit inside the $5 plan's 10 M requests
and 30 M CPU-ms. CPU runs out first, at about three times that traffic, and the
overage is cheap: 100 M CPU-ms in a month would add $1.40.

AI is the cost that grows. Lumi's own code comments put typed lessons on
`gpt-5.6-luna` at "$0.20/$1.20 per 1M" tokens and a chatty 15-minute voice
lesson at "~$0.25". Those are the developer's notes, not re-checked here. At
1,000 children doing 5 voice lessons a month that is roughly $1,250 of voice
alone, against $5 of hosting. The server-side daily caps
(`VOICE_MINTS_PER_DAY`, 200 chat messages) only enforce once Supabase is
configured; locally the Supabase keys are still placeholders.

Fixed costs outside hosting: Apple Developer Program $99/year (per
`PHASE-4-NATIVE-APP.md`).

## How alphaintellabs.com is deployed today

- **Host: GitHub Pages**, served straight from GitHub's Fastly edge. No
  Cloudflare proxy. `curl -I https://alphaintellabs.com/` returns
  `Server: GitHub.com`, `Via: 1.1 varnish`, `X-Fastly-Request-ID`,
  `x-github-edge-region: westus3`, `Cache-Control: max-age=600`, and no
  `cf-ray`.
- **DNS at Namecheap** (`dns1/dns2.registrar-servers.com`).
  - Apex `A` records: `185.199.108.153`, `.109`, `.110`, `.111` (GitHub Pages).
    No `AAAA` on the apex. Optional: add GitHub's four IPv6 records.
  - `www` is a `CNAME` to `revhappy.github.io`.
- **Redirects work**: `http://` → `https://` and `www` → apex, both 301.
- **Repo**: `CNAME` file in the root, no `.github/workflows`, so Pages builds
  from the branch. Pushing `main` deploys. The repo page
  `github.com/revhappy/alphaintellabs.com` loads without signing in, so the repo
  is public.
- **Size**: 7.1 MB of site files against the 1 GB limit.
- `/lumi/` returns 404 today, as expected until this branch is merged.

### Is the static site OK on GitHub Pages?

Yes. GitHub's rule is that Pages "is not intended for or allowed to be used as a
free web-hosting service to run your online business, e-commerce site, or any
other website that is primarily directed at either facilitating commercial
transactions or providing commercial software as a service (SaaS)." It also says
Pages "shouldn't be used for sensitive transactions like sending passwords or
credit card numbers." Limits: "no larger than 1 GB", a "*soft* bandwidth limit of
100 GB per month", and a "*soft* limit of 10 builds per hour."
([github-pages-limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits))

alphaintellabs.com is product pages, legal pages and support pages. It takes no
payments, no sign-ins and no passwords, and links out to the stores and web apps
for those. That is within the rule. Keep Lumi's checkout, sign-in and API off
Pages, which this plan does.

One small thing: `REVENUECAT-IMPLEMENTATION-GUIDE.md` in the repo root is
publicly served at `alphaintellabs.com/REVENUECAT-IMPLEMENTATION-GUIDE.md`
(HTTP 200, 32 KB). I checked it: the only key-like strings are `XXXXXX`
placeholders. It is internal documentation, so consider moving it out of the
published site.

GitHub also notes that "the visitor's IP address is logged and stored for
security purposes" on every Pages visit
([what-is-github-pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)).

## Does Lumi need backend hosting?

Yes. Lumi is a Next.js 16 app with server routes that hold the AI keys, and the
planned iOS app (`PHASE-4-NATIVE-APP.md`, Strategy A) is a Capacitor shell whose
WebView loads the live site via `server.url`. The host therefore serves the whole
app to the iPhone, not just an API.

### Server routes (`Lumi/marble-tutor/src/app`)

| Route | What it does | Calls out to | Notes |
|---|---|---|---|
| `POST /api/chat` | Streams typed-lesson replies, with tool calls for on-screen widgets, the whiteboard and mastery | **OpenAI** (`gpt-5.6-luna` via `@ai-sdk/openai`), Supabase usage guard | `maxDuration = 60`; streaming; sends child's first name, age, topic, language, last 40 turns |
| `POST /api/board` | Composes a whiteboard drawing + script for voice lessons | **OpenAI** (`generateObject`) | `maxDuration = 60`; counted against the chat daily cap |
| `POST /api/voice-token` | Mints a single-use Gemini Live token with the lesson locked in | **Google Gemini API** (`@google/genai`, `gemini-3.1-flash-live-preview`), HMAC grant check (`node:crypto`), Supabase usage guard | `maxDuration = 30`; token valid 20 min; voice gated by access code while `NEXT_PUBLIC_VOICE_GATE=1` |
| `POST /api/promo` | Redeems a promo code into an HMAC-signed grant | none (env only) | |
| `GET /auth/callback` | Supabase PKCE / magic-link exchange, sets the session cookie | **Supabase Auth** | Native deep link `com.lumi.app://auth/callback` reserved |
| Pages | `/`, `/map`, `/lesson/[topicId]` (dynamic), `/companions`, `/settings`, `/plans`, `/review`, `/quiz`, `/test` | | Server-rendered by Next |

Called directly from the browser, not through our server:

- **Google Gemini Live** WebSocket for voice lessons, using the minted token. The
  child's microphone audio goes straight to Google.
- **Supabase** for sign-in (email + password, magic link, Google OAuth) and the
  `children` table under row-level security.

### Third-party services

| Service | Used for | Status |
|---|---|---|
| OpenAI | Typed lessons, whiteboards | In code. `OPENAI_API_KEY` is empty in `.env.local`, so typed lessons do not run locally ("Lumi isn't switched on yet") |
| Google Gemini API | Voice lessons | In code. `GOOGLE_GENERATIVE_AI_API_KEY` is set locally |
| Supabase | Parent accounts, `usage` and `children` tables | In code. `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` are **placeholders** locally, so accounts and server-side caps are off here |
| Google OAuth | "Continue with Google", through Supabase | Configured in Supabase, per `SUPABASE-SETUP.md` |
| Vercel | **Current host**: `marble-tutor.vercel.app` answers 200 with `Server: Vercel`. `.vercel/project.json` links project `marble-tutor` under a team org | Live. Plan (Hobby or Pro) could not be checked: the Vercel connector is not authorised in this session |
| Cloudflare Workers | Target host: `wrangler.jsonc` (worker `lumi`), `open-next.config.ts`, `.open-next/` build from 19 Jul, `.wrangler/state` (local preview only) | Not deployed, as far as the repo shows |
| RevenueCat / Stripe / Apple IAP | Paid plans | **Not integrated.** `BILLING.md` and `PHASE-4` plan RevenueCat (Web Billing + Stripe on web, IAP in the apps). `NEXT_PUBLIC_BILLING` and every `NEXT_PUBLIC_CHECKOUT_*` are unset |
| Promo grants | Access codes | `PROMO_SECRET`, `PROMO_CODES` |
| Analytics / ads / crash reporting | | **None.** No SDK found in `src` or `package.json` |
| Fonts | Fredoka, Nunito via `next/font/google` | Self-hosted at build time |
| Marble open taxonomy | The 1,590-topic map | ODbL 1.0 / CC BY-SA 4.0, which require attribution. The app hides the credit; the new Lumi pages show it |

Env var names in `.env.local` (values not read out): `VERCEL_OIDC_TOKEN`,
`GOOGLE_GENERATIVE_AI_API_KEY`, `PROMO_SECRET`, `PROMO_CODES`,
`NEXT_PUBLIC_VOICE_GATE`, `NEXT_PUBLIC_SUPABASE_URL`,
`NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `OPENAI_API_KEY`.

## Terms problems, most serious first

These are about the AI providers and the App Store as much as the host, because
they decide whether Lumi can ship at all.

1. **Google's Gemini API terms bar apps for under-18s.** The Gemini API
   Additional Terms (effective 23 March 2026) say developers "will not use the
   Services as part of a website, application, or other service (collectively,
   "API Clients") that is directed towards or is likely to be accessed by
   individuals under the age of 18."
   ([ai.google.dev/gemini-api/terms](https://ai.google.dev/gemini-api/terms),
   which redirects to aistudio.google.com/docs/terms). Lumi's voice lessons are
   built on this API for children aged 4 to 12. **This is a live conflict today**
   for anyone using voice lessons on `marble-tutor.vercel.app`. Options: move
   voice to a provider whose terms allow child-directed use with parental
   consent (OpenAI's Realtime API is the obvious candidate given item 2), or
   get written clearance from Google or check Vertex AI's terms with a lawyer.
   I did not fetch Vertex AI's terms.
2. **OpenAI requires parental consent for minors.** The OpenAI Services
   Agreement §3.3(c): the customer will not "allow minors to use OpenAI Services
   without consent from their parent or guardian."
   ([services-agreement](https://openai.com/policies/services-agreement/)).
   Lumi lets a child start a lesson with only a first name and age. The
   grown-ups question guards the account form, not the lessons. A parental
   consent step before the first lesson is needed.
3. **Gemini unpaid tier.** On unpaid services Google "uses the content you submit
   … to provide, improve, and develop Google products" and "human reviewers may
   read, annotate, and process your API input and output." On paid services
   "Google doesn't use your prompts … or responses to improve our products."
   The terms also say "You may use only Paid Services when making API Clients
   available to users in the European Economic Area, Switzerland, or the United
   Kingdom." Confirm the Gemini key is on a billing-enabled project. The privacy
   policy has an HTML comment at that paragraph to check this.
4. **COPPA.** Lumi is directed to children under 13 and collects their personal
   information: the FTC lists "A photograph, video, or audio file, where such
   file contains a child's image or voice" as personal information, and an
   operator "must obtain verifiable parental consent before collecting any
   personal information from a child" unless an exception applies.
   ([FTC COPPA FAQ](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions)).
   The FAQ notes "The COPPA Rule was amended on April 22, 2025." The FTC's
   January 2025 release says covered operators get "one year from that
   publication date to come into full compliance"
   ([press release](https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-finalizes-changes-childrens-privacy-rule-limiting-companies-ability-monetize-kids-data)),
   which puts the deadline around April 2026, already passed. The online notice
   must give "The name, address, telephone number, and email address" of the
   operator. The new privacy policy lists the name, email and city only. **A
   lawyer should review Lumi before launch.**
5. **Apple: in-app account deletion is missing.** Guideline 5.1.1(v): "If your
   app supports account creation, you must also offer account deletion within
   the app." Lumi can remove a saved child profile but cannot delete the parent
   account in the app. `lumi/delete.html` describes today's email route and
   carries a comment to update it when the in-app action ships.
6. **Apple Kids Category.** Guideline 1.3: "Kids Category apps may not send
   personally identifiable information or device information to third parties"
   and "should not include third-party analytics or third-party advertising";
   links out and purchases need a parental gate. Lumi sends a child's first name
   and voice to OpenAI and Google. Decide whether to list in Kids or in
   Education with an age rating, with that rule in mind.
   ([App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/);
   the 5.1.x quotes came from a summary of that page and should be checked
   against it.)
7. **Vercel Hobby, if that is the current plan.** See above. If the
   `marble-tutor` project is on Hobby, it is outside "personal or
   non-commercial use" now that Lumi is a company product with advertised paid
   plans, and clearly outside it once billing turns on. If it is still on Pro,
   it is compliant and costs $20/mo per developer seat.
8. **OpenAI retention.** OpenAI keeps abuse-monitoring logs "for up to 30 days",
   and the Responses API keeps application state for 30 days when `store` is
   true ([your-data](https://developers.openai.com/api/docs/guides/your-data)).
   Lumi's calls do not set `store: false`. Setting it in both
   `providerOptions.openai` blocks (`api/chat`, `lib/board-compose.ts`) is a
   one-line change each in the app; not made here.

Nothing currently violates GitHub Pages' terms.
