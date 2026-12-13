# Toolkit: building an app, website, SaaS or digital product

For Claude (Claude Code with MCP connectors, APIs, CLIs) when it recommends tools to solo founders, often
non-developers who let Claude write the code. Researched 14 Dec 2026. "Checked Dec 2026" means a price seen
in Dec 2026 sources (vendor page or a recent third-party page quoting it); prices move often, so re-check
before the user pays. "(unverified)" = not confirmed in a current source. "Connector" = seen as a hosted
Claude connector (claude.ai / Claude Code connectors list) in Dec 2026.

**Big news to pass on:** Lemon Squeezy closed new sign-ups on 16 Nov 2026 and stops processing payments on
31 Mar 2027; Stripe Managed Payments is its replacement
([LS blog](https://www.lemonsqueezy.com/blog/2026-update), [techstartups](https://techstartups.com/2026/11/16/stripe-shuts-down-lemon-squeezy-just-two-years-after-acquisition-giving-businesses-until-march-2027-to-migrate)).
Never recommend Lemon Squeezy for a new product.

---

## 1. Design inspiration

| Tool | Purpose | Price (checked Dec 2026) | How Claude drives it | Source |
|---|---|---|---|---|
| [Mobbin](https://mobbin.com) | Real app screens and full flows (iOS, Android, web), searchable | Free tier (limited); Pro ~$10/mo billed yearly (sources range $10–15); Team ~$16/seat/mo | **Connector** (Mobbin MCP: search screens, flows, sections); MCP included in Pro since Sept 2026 | [pricingsaas diff](https://pricingsaas.com/companies/mobbin/diffs/2026W37), [roundup](https://wbcomdesigns.com/best-websites-design-inspiration/) |
| [Refero](https://refero.design) | Web + iOS UI references, searchable by element and pattern | Free (limited search); Pro paid (price not found), Lifetime option; Pro includes 8,000 MCP calls/mo | Official hosted MCP (paid plans only) | [Refero MCP docs](https://doc.refero.design/mcp/getting-started), [Mobbin vs Refero](https://mobbin.com/blog/mobbin-vs-refero) |
| [Page Flows](https://pageflows.com) | Recorded user flows (onboarding, checkout, upgrade) | Paid, ~$13/mo (unverified) | Manual only | [jsdevspace roundup](https://jsdevspace.substack.com/p/20-design-reference-platforms-beyond) |
| [Land-book](https://land-book.com) | Landing page gallery, updated daily | Free; full archive on PRO (price unverified) | Manual only (Claude can fetch pages) | [toools.design](https://www.toools.design/blog-posts/best-inspiration-sites-for-designers) |
| [Godly](https://godly.website) | Curated, animation-heavy web design | Free | Manual only | [Product Hunt](https://www.producthunt.com/products/godly-website); one page says it was renamed "Recent" (unverified) |
| [Awwwards](https://www.awwwards.com) | Award-winning sites, very high craft (often too heavy for a SaaS) | Free to browse | Manual only | [wbcomdesigns](https://wbcomdesigns.com/best-websites-design-inspiration/) |
| [Dribbble](https://dribbble.com) / [Behance](https://www.behance.net) | Shots and case studies; mood, palettes, icon styles | Free to browse | Manual only (Behance is Adobe; no public API now, unverified) | [PH discussion](https://www.producthunt.com/discussions/best-websites-for-design-inspiration) |
| [Pinterest](https://pinterest.com) | Mood boards, colour and illustration direction | Free | Manual only | general practice |

Note: Dribbble shots are often concepts that do not work as real products; Mobbin/Refero/Page Flows show
shipped apps, which is what a first product should copy (patterns, not pixels).

## 2. Design, prototyping, UI kits

| Tool | Purpose | Price (checked Dec 2026) | Runs | How Claude drives it | Source |
|---|---|---|---|---|---|
| [Figma](https://figma.com) | Industry standard UI design, prototypes, FigJam | Starter free; Professional Full seat $16/mo yearly (was $15 until Oct 2026); Org $55, Ent $90 | Browser or desktop app, any PC | **Connector** (Figma MCP: read designs, design context, write to canvas via `use_figma`, Code Connect) | [activepieces](https://www.activepieces.com/blog/figma-pricing-2026-plans-seats-and-billing-costs), [figma.com/pricing](https://www.figma.com/pricing/) |
| [Penpot](https://penpot.app) | Open-source Figma alternative, self-hostable | Free (cloud and self-host) | Browser; self-host via Docker | Official MCP server (free) + community ones | [Penpot MCP](https://help.penpot.app/mcp/), [Smashing](https://smashingmagazine.com/2026/01/penpot-experimenting-mcp-servers-ai-powered-design-workflows/) |
| [Framer](https://framer.com) | Design-first website builder, good for marketing sites | Free (framer subdomain); Basic ~$10, Pro ~$30 /site/mo yearly (sources disagree) | Cloud | No official MCP found; manual or Framer's own AI (unverified API) | [dupple](https://dupple.com/learn/framer-pricing), [siter.io](https://siter.io/framer-pricing) |
| [shadcn/ui](https://ui.shadcn.com) | Copy-in React components (Radix + Tailwind); the default look of AI-built apps | Free (MIT) | Local code | CLI (`npx shadcn add`) + official shadcn MCP (unverified name) | widely used by v0/Lovable |
| [Canva](https://canva.com) | Social images, OG images, simple brand assets | Free; Pro paid (price not re-checked) | Cloud | **Connector** (Canva MCP: create/edit/export designs) | connector list |

Warn the user: shadcn defaults make apps look "AI-generic". Push a real type and colour choice (below).

## 3. Icons, illustrations, fonts, colour (all free unless noted)

| Tool | Purpose | Price | How Claude drives it |
|---|---|---|---|
| [Lucide](https://lucide.dev) | Clean line icons (shadcn default) | Free (ISC) | npm package, Claude writes it in code |
| [Phosphor](https://phosphoricons.com) | Icons in 6 weights, more personality | Free (MIT) | npm |
| [Heroicons](https://heroicons.com) | Tailwind team's icons | Free (MIT) | npm |
| [Iconify](https://iconify.design) | 200k+ icons from all sets, one API | Free | REST API + npm |
| [unDraw](https://undraw.co) | Flat SVG illustrations, recolourable | Free, no attribution | Manual download (Claude can fetch SVG) |
| [Storyset](https://storyset.com) | Animated illustrations | Free with attribution (unverified) | Manual |
| [Google Fonts](https://fonts.google.com) | 1,700+ open fonts | Free | Developer API; `next/font/google` in code |
| [Fontshare](https://www.fontshare.com) | Free quality fonts by Indian Type Foundry (Satoshi, General Sans…) | Free incl. commercial | CDN link in code |
| [Coolors](https://coolors.co) | Palette generator | Free; Pro paid (unverified) | Manual |
| [Realtime Colors](https://realtimecolors.com) | Preview palette + fonts on a real page, exports CSS/Tailwind | Free | Manual (export pasted to Claude) |
| [Adobe Fonts / Express](https://fonts.adobe.com) | Fonts, type palettes | With Creative Cloud | **Connector** (Adobe for creativity: font search/recommend) |

## 4. Building: frameworks and hosting

| Tool | Purpose | Price (checked Dec 2026) | Runs / PC needs | How Claude drives it | Source |
|---|---|---|---|---|---|
| [Next.js](https://nextjs.org) | React full-stack framework; what AI tools know best | Free | Node.js, any PC | Claude writes code; CLI `create-next-app` | most AI builders output it |
| [Vercel](https://vercel.com) | Hosting for Next.js, previews per commit | Hobby free but **non-commercial only**; Pro $20/user/mo incl. $20 usage credit | Cloud | **Connector** (Vercel MCP: deploys, logs, env, domains) + `vercel` CLI | [Vercel Hobby docs](https://vercel.com/docs/plans/hobby) |
| [Netlify](https://netlify.com) | Hosting, forms, functions; free tier allows commercial use | Free 300 credits/mo (pauses at limit); Personal $9/mo 1,000 credits; Pro $20 | Cloud | Official Netlify MCP + `netlify` CLI | [Netlify credit plans](https://docs.netlify.com/manage/billing/billing-for-credit-based-plans/credit-based-pricing-plans/) |
| [Cloudflare](https://cloudflare.com) (Pages, Workers, R2, D1) | Cheapest scaling hosting + DNS + storage | Generous free tier; Workers Paid $5/mo (unverified now) | Cloud | Official Cloudflare MCP servers + `wrangler` CLI | [devtoolpicks](https://dev.to/devtoolpicks/best-netlify-alternatives-for-indie-hackers-in-2026-ceo) |
| [Astro](https://astro.build) | Fast content/marketing sites, blogs | Free | Any PC | Claude writes code | (common choice) |

### Mobile

| Tool | Purpose | Price | PC needs | How Claude drives it | Source |
|---|---|---|---|---|---|
| [Expo / React Native](https://expo.dev) + EAS | One codebase for iOS + Android; cloud builds and store submit | EAS free: 30 builds/mo (max 15 iOS), low priority; Starter $19/mo | **Windows works**: EAS builds iOS on Apple's Macs in the cloud; device install needs Apple's $99/yr program | `eas` CLI (Claude runs `eas build`, `eas submit`); Expo MCP (unverified) | [expo.dev/pricing](https://expo.dev/pricing), [Expo blog](https://expo.dev/blog/apple-developer-program-explained-free-vs-paid) |
| [Flutter](https://flutter.dev) | Google's cross-platform UI kit (Dart) | Free | iOS build needs a Mac or a cloud CI like [Codemagic](https://codemagic.io) (free minutes, amount unverified) | `flutter` CLI; Dart/Flutter MCP server (unverified) | — |
| SwiftUI / Xcode | Native iOS, best feel and Apple APIs | Free (Xcode) | **Mac required** | Claude writes Swift; builds via `xcodebuild` on the Mac | — |
| [Capacitor](https://capacitorjs.com) | Wrap an existing web app as a store app | Free | iOS needs Mac or cloud build | CLI | (unverified popularity claim) |

### Backend, database, auth

| Tool | Purpose | Price (checked Dec 2026) | How Claude drives it | Source |
|---|---|---|---|---|
| [Supabase](https://supabase.com) | Postgres + auth + storage + edge functions | Free: 2 active projects, 500 MB DB, 50k MAU, pauses after 7 days idle; Pro $25/mo (one project incl., extra from $10) | **Connector** (Supabase MCP: SQL, migrations, branches, edge functions, advisors) + CLI | [Supabase pricing](https://supabase.com/pricing), [activepieces](https://www.activepieces.com/blog/supabase-pricing-free-tier-limits-pro-costs-egress) |
| [Firebase](https://firebase.google.com) | Google's NoSQL DB, auth, push, hosting; strong for mobile | Spark free; Blaze pay-as-you-go (not re-checked) | `firebase` CLI incl. an MCP mode (unverified) | — |
| [Convex](https://convex.dev) | Reactive TypeScript backend, very AI-friendly (code-only schema) | Free/Starter pay-as-you-go; Professional $25/dev/mo | Official Convex MCP + CLI | [Convex changelog](https://ship.convex.dev/changelog/starter-plan-pay-as-you-go), [comparetiers](https://comparetiers.com/compare/clerk-vs-convex) |
| [Clerk](https://clerk.com) | Drop-in auth UI (login, orgs, billing) | Free up to 50,000 monthly retained users (since 5 Feb 2026); Pro ~$25/mo | API + SDKs; Clerk MCP (unverified) | [Clerk pricing explained](https://clerk.com/articles/clerk-pricing-explained) |
| [Better Auth](https://better-auth.com) | Open-source auth library in your own DB | Free | Claude writes code | (unverified popularity) |

### Payments

| Tool | Purpose | Price (checked Dec 2026) | How Claude drives it | Source |
|---|---|---|---|---|
| [Stripe](https://stripe.com) | Payments, subscriptions, invoices; you handle VAT/sales tax | 2.9% + 30¢ (US cards; EU cards lower, varies) | Official remote MCP `mcp.stripe.com` (OAuth, sandbox/live split) + `stripe` CLI + API | [Stripe MCP docs](https://docs.stripe.com/mcp) |
| [Stripe Managed Payments](https://stripe.com) | Stripe as Merchant of Record (handles global tax) | +3.5% on top of Stripe fees (≈6%+ all-in); only in Stripe-supported countries | Same Stripe MCP/API | [dev.to fee comparison](https://dev.to/jettfu/stripe-vs-paddle-vs-lemon-squeezy-fee-comparison-2026-2c77), [ecorpit](https://ecorpit.com/lemon-squeezy-shutting-down-stripe-managed-payments-migration-2027/) |
| [Paddle](https://paddle.com) | Independent Merchant of Record, tax in 200+ jurisdictions | 5% + 50¢ | REST API + SDKs; Paddle MCP (unverified) | [dodopayments](https://dodopayments.com/blogs/paddle-vs-lemon-squeezy/), [rework](https://resources.rework.com/tools/billing-revenue/paddle-vs-lemon-squeezy) |
| [Polar](https://polar.sh) / [Dodo Payments](https://dodopayments.com) | Newer MoR options popular with indie devs | ~4–5% + fee (unverified) | APIs | [devtoolpicks](https://dev.to/devtoolpicks/best-lemon-squeezy-alternatives-for-indie-hackers-in-2026-honest-picks-180i) |
| [RevenueCat](https://revenuecat.com) | In-app subscriptions for iOS/Android | Free up to a revenue threshold, then % (unverified) | API | [RevenueCat EU fees](https://www.revenuecat.com/blog/growth/apple-eu-app-store-fees) |

Claude must never enter card or bank details itself; the user sets up payout accounts. Use test mode/test keys.

### Email

| Tool | Purpose | Price (checked Dec 2026) | How Claude drives it | Source |
|---|---|---|---|---|
| [Resend](https://resend.com) | Transactional email API (React Email templates) | Free 3,000/mo, 100/day, 1 domain; Pro $20; Scale $90 | Official Resend MCP (remote + local `resend-mcp`) + API | [Resend MCP](https://resend.com/docs/knowledge-base/mcp-server), [activepieces](https://www.activepieces.com/blog/resend-pricing-2026-free-tier-plans-and-limits) |
| [Postmark](https://postmarkapp.com) | Very reliable transactional email | Paid from ~$15/mo (unverified) | API | — |
| [Loops](https://loops.so) / [Kit](https://kit.com) | Marketing emails, newsletters, onboarding sequences | Free tiers (limits unverified) | APIs | — |

## 5. No-code / AI app builders (vs Claude Code)

| Tool | Purpose | Price (checked Dec 2026) | How Claude can work with it | Source |
|---|---|---|---|---|
| [Lovable](https://lovable.dev) | Prompt-to-full-app (React + Supabase), very beginner-friendly | Free 5 credits/day (≤30/mo); Pro $25/mo (100 credits); Business $50 | GitHub sync: Claude Code can edit the same repo | [allaboutcookies](https://allaboutcookies.org/lovable-pricing), [superblocks](https://www.superblocks.com/blog/lovable-dev-pricing) |
| [Bolt.new](https://bolt.new) | In-browser full-stack prototyping (StackBlitz) | Free tier; Pro ~$25/mo, token-metered | Export / GitHub | [hostadvice](https://hostadvice.com/ai-app-builders/lovable-vs-bolt-vs-replit/) |
| [v0](https://v0.app) | Vercel's UI/Next.js generator | Free tier; Premium ~$20/mo | Output is Next.js + shadcn; deploys to Vercel (Vercel connector) | [dev.to comparison](https://dev.to/devtoolpicks/lovable-vs-bolt-vs-replit-vs-v0-in-2026-best-vibe-coding-tool-for-solo-developers-d88) |
| [Replit](https://replit.com) | Cloud IDE + Agent + hosting + DB in one | Core $20/mo ($18 yearly); Pro ~$100/mo; effort-based agent billing | Git; Replit runs its own agent | [allaboutcookies Replit](https://allaboutcookies.org/replit-pricing) |

**Honest note.** Builders win for: a clickable demo in an afternoon, a user who never wants to see a terminal,
validating an idea before investing. Their limits (repeated across comparisons): credit/token costs grow fast
once the app gets big, and debugging loops burn credits. Claude Code wins for: anything with real logic,
existing codebases, custom backends, mobile with Expo, and when the user already pays for Claude (no extra
subscription). Good combo: prototype the UI in v0/Lovable, push to GitHub, continue in Claude Code.
([eseospace](https://eseospace.com/blog/claude-code-vs-lovable-bolt-v0/), [inithouse](https://dev.to/jakub_inithouse/lovable-vs-bolt-vs-v0-vs-cursor-for-shipping-mvps-what-we-learned-running-a-product-studio-625))

## 6. Analytics, errors, feedback

| Tool | Purpose | Price (checked Dec 2026) | How Claude drives it | Source |
|---|---|---|---|---|
| [PostHog](https://posthog.com) | Product analytics, session replay, feature flags, A/B, error tracking, surveys | Free 1M events + 5k recordings/mo, then usage-based | **Connector** (PostHog MCP: queries, flags, insights) | [PostHog pricing](https://posthog.com/pricing), [budgetforge](https://www.budgetforge.dev/tools/posthog-pricing-2026) |
| [Plausible](https://plausible.io) | Simple, cookie-free web analytics (EU-hosted) | Starter $9/mo (10k pageviews, 1 site); 30-day trial; open-source self-host free | Stats API (no official MCP found) | [Plausible plans](https://plausible.io/docs/subscription-plans), [comparedge](https://comparedge.com/tools/plausible-analytics/pricing) |
| [Umami](https://umami.is) | Open-source Plausible alternative | Free self-host; cloud free tier (unverified) | API | — |
| [Sentry](https://sentry.io) | Error and performance monitoring, replays | Developer free (1 user, 5k errors/mo); Team ~$26/mo yearly; Business ~$80 | **Connector** (Sentry MCP: issues, stack traces, Seer analysis) | [sentry.io/pricing](https://sentry.io/pricing), [markaicode](https://markaicode.com/pricing/sentry-pricing/) |
| [Tally](https://tally.so) | Free forms for feedback, waitlists, surveys | Free core; Pro paid (unverified) | API/webhooks | (unverified) |
| [Featurebase](https://featurebase.app) / [Canny](https://canny.io) | Public feedback board, roadmap, changelog | Free tiers (limits unverified) | APIs | (unverified) |
| [Google Search Console](https://search.google.com/search-console) | Indexing, search queries, errors | Free | Search Console API (community MCPs exist, unverified) | — |

## 7. Launch and marketing

| Tool | Purpose | Price | How Claude drives it | Source |
|---|---|---|---|---|
| [Product Hunt](https://producthunt.com) | Launch-day traffic and feedback; nofollow link | Free | Manual (posting is the user's act) | [PH thread](https://www.producthunt.com/p/general/is-launching-on-product-hunt-still-worth-it-in-2026), [Medium counterview](https://medium.com/@hii_mohit/the-6-best-places-to-launch-in-2026-and-why-producthunt-isnt-one-cd80f4f46f34) |
| Show HN, [Uneed](https://uneed.best), [Peerlist Launchpad](https://peerlist.io), [BetaList](https://betalist.com), [Fazier](https://fazier.com) | Other launch boards; some give dofollow links | Free; paid boosts (Fazier permanent link $49) | Manual | [superframeworks](https://superframeworks.com/articles/best-product-hunt-alternatives), [pinggy](https://pinggy.io/blog/best_producthunt_alternatives/) |
| Reddit / Indie Hackers | Where indie founders share builds; strict self-promo rules | Free | Manual | — |
| [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools) | Free site audit + backlinks for your own site | Free (paid Ahrefs is expensive) | Manual; paid API | (unverified free scope) |
| [Carrd](https://carrd.co) / Framer | One-page landing or waitlist | Carrd Pro ~$19/yr (unverified) | Manual; or Claude builds the landing in Next.js/Astro | — |
| [Apple App Store](https://developer.apple.com/programs/) | iOS distribution | $99/yr (long-standing, not re-checked); 15% commission in Small Business Program (<$1M/yr), 30% standard; EU since 1 Oct 2026: 26% / 15% SBP, web link-out 15% / 10% | App Store Connect API (`eas submit`, fastlane) | [9to5mac EU fees](https://9to5mac.com/2026/08/18/apple-overhauls-app-store-fees-in-the-eu/), [Adapty SBP](https://adapty.io/blog/app-store-small-business-program/) |
| [Google Play](https://play.google.com/console) | Android distribution | $25 one-time (not re-checked); new **personal** accounts must run a closed test with 12+ testers opted in for 14 days before production | Play Developer API (`eas submit`) | [Google support](https://support.google.com/googleplay/android-developer/answer/14151465) |

App stores also require: a privacy policy URL, account deletion inside the app if accounts exist, Apple's
privacy "nutrition label", Google's Data Safety form, screenshots per device size. Plan 1–3 weeks for first approval.

## 8. Legal basics (not legal advice)

| Tool | Purpose | Price | How Claude drives it | Source |
|---|---|---|---|---|
| [Termly](https://termly.io) | Privacy policy, cookie policy, consent banner | Free plan (1 policy + banner); paid tiers | Manual (embed code) | [Termly comparison](https://termly.io/resources/compare/best-privacy-policy-generators/) (vendor-written) |
| [iubenda](https://www.iubenda.com) | Privacy/cookie policies, multilingual, strong EU focus | Free basic generator; terms + full features paid | Manual / embed | [iubenda roundup](https://www.iubenda.com/en/blog/best-privacy-policy-generators/) (vendor-written) |
| [GetTerms](https://getterms.io) | Cheap policies for solo devs | ~$49/site/yr or $149 lifetime (unverified) | Manual | [ExpertInsights](https://expertinsights.com/insights/the-top-privacy-policy-generator-software-solutions/) |

**GDPR notes for EU users** (well established, not re-checked in Dec 2026):
- A privacy policy is required as soon as you collect any personal data (emails, accounts, analytics IDs).
- Non-essential cookies/trackers need opt-in consent; cookie-free analytics (Plausible, Umami, PostHog cookieless mode) avoid most banners.
- Keep a list of processors (Supabase, Stripe, Resend…) and their DPAs; prefer EU regions when offered.
- Users can request export and deletion of their data: build both early.
- A Merchant of Record (Paddle, Stripe Managed Payments) removes the EU VAT burden; plain Stripe leaves it to you (Stripe Tax helps, paid).
- A generator is a start, not a lawyer; for health, finance, kids or AI processing of personal data, advise a real lawyer.

---

## Choice rules

**By budget**
- **Zero:** Next.js or Astro on Netlify free (commercial OK) or Cloudflare free; Supabase free (warn: pauses
  after 7 idle days, wake it before demos); Clerk free or Supabase Auth; Resend free; PostHog free + Sentry
  Developer; Figma Starter or Penpot; Mobbin free + Godly/Land-book; Termly/iubenda free; launch on Product Hunt
  + Show HN + Uneed. Payments: Stripe (no monthly fee, only per sale). Do not put a paid product on Vercel Hobby
  (non-commercial terms).
- **Small (~$20–60/mo):** add Supabase Pro ($25) once real users exist (no pausing, backups); Vercel Pro ($20)
  if the team wants Vercel; Mobbin Pro (~$10) when designing many screens (its MCP lets Claude pull references);
  a Merchant of Record (Paddle or Stripe Managed Payments) if selling worldwide and the user does not want to
  handle VAT. Plausible $9 if the user wants privacy-simple stats.
- **More:** Figma Professional seat, Refero Pro (MCP), Sentry Team, Expo Starter for priority builds, a paid
  SEO tool for keyword research, a lawyer review of terms.

**By platform**
- **Web/SaaS:** Next.js + Supabase (or Convex) + Stripe/Paddle + Resend + PostHog + Sentry, deployed on Vercel
  or Netlify. This is the stack Claude has the most connectors for (Vercel, Supabase, PostHog, Sentry, Stripe).
- **iOS + Android from one codebase:** Expo (React Native) + EAS. Use Supabase/Firebase/Convex for data,
  RevenueCat for subscriptions (store rules force in-app purchase for digital goods, except EU/US link-out cases).
- **iOS only, polish matters, user owns a Mac:** SwiftUI.
- **Android only:** Expo or Kotlin; budget 2+ weeks for the 12-tester closed test on a personal account.
- **Desktop:** Tauri or Electron wrapping the web app (not researched in depth here; unverified).

**By PC**
- **Windows, no Mac, wants iOS:** Expo + EAS cloud builds (15 free iOS builds/mo) + Apple Developer Program
  ($99/yr) for device install and store submission; test on a real iPhone via TestFlight. Avoid SwiftUI.
  Flutter also works with a cloud CI (Codemagic). Native Swift without a Mac is not practical.
- **Weak laptop:** keep heavy work in the cloud: EAS builds, Vercel/Netlify preview deploys instead of local
  production builds, Supabase hosted DB (no local Docker), Figma in the browser. Avoid Android emulators
  (use a real phone with Expo Go) and local Docker stacks.

**By Claude plan** (Dec 2026: Pro $20/mo, Max $100 ≈5× Pro, Ultra $200 ≈10× Pro weekly with no 5-hour window
on verified accounts; limits shared between chat and Claude Code —
[costgoat](https://costgoat.com/pricing/claude), [atomicagent](https://atomicagent.io/blog/claude-usage-limits/))
- **Pro:** enough for a landing page, a small CRUD SaaS or a simple Expo app if work is split into small
  sessions. Lean on templates (shadcn, Supabase starters, Expo templates) and builders (v0/Lovable) for UI to
  save Claude usage; Claude does the logic, wiring and fixes. Expect to hit the 5-hour limit on big refactors.
- **Max:** Claude can build most of a real SaaS end to end (auth, billing, emails, dashboard, tests) and run
  the connectors (Supabase migrations, Vercel deploys, Sentry triage) daily. A paid AI builder is rarely needed.
- **Ultra:** long autonomous sessions, parallel subagents (web + mobile + marketing site at once), large
  migrations. The bottleneck becomes the user's review time, store reviews and design decisions, not Claude.
- On any plan: the user, not Claude, creates accounts, accepts terms, enters payment/bank details, publishes
  store listings and launch posts; Claude prepares everything and uses test keys.

## Sources consulted beyond those inline
- [Vercel pricing](https://vercel.com/pricing), [Netlify changelog](https://www.netlify.com/changelog/netlify-pricing-update-introducing-credit-based-plans/)
- [Lovable vs Bolt vs v0 (rework)](https://resources.rework.com/id/tools/ai-coding/lovable-vs-bolt-new-vs-v0), [betterstack](https://betterstack.com/community/comparisons/bolt-vs-v0-vs-lovable/)
- [PostHog MCP docs](https://posthog.com/docs/model-context-protocol), [Resend MCP changelog](https://resend.com/changelog/mcp)
- [Google Play 12-tester rule (Android Authority)](https://www.androidauthority.com/google-play-app-testing-requirement-3510580)
- [Lemon Squeezy shutdown (pricingsaas)](https://pricingsaas.com/companies/lemonsqueezy/diffs/2026W48)

Gap: searches surfaced few Reddit threads directly; practitioner sentiment above comes mostly from dev.to,
Product Hunt discussions and comparison blogs that quote Reddit. Treat "popular on Reddit" claims as unverified.
