# FoodBox

Bengali meal-subscription and delivery service. **Customer site, admin panel, and
backend API all live in this one Next.js app.** There is no separate backend or
admin repo — if you are looking for one, it was merged in here.

**The brand shown to customers is "FCS Meal"** — that is what the logo, the
footer, every page title and every outgoing email say, and it is the
only spelling that belongs in user-facing copy — **except the navbar and the
footer wordmark, which read "FCS Meal Manager"** as of 4 Nov 2026, the owner's
own wording. Page titles, emails and body copy still say FCS Meal; the two
wordmarks are the brand lockup, not prose. The *internal* name is still
`foodbox`: the repo, the package, the `foodbox-sync` service account. Those are
identifiers, not copy, and renaming them would break deploys for nothing. The
Atlas database was always called `fcs_meal_manager`.

Support contact, in `Footer.tsx`, `NoticeBar.tsx`, `LegalDocument.tsx`,
`CtaBand.tsx`, `Faq.tsx` and the login / subscription / forgot-password pages:
**01410906862** and **ain19951995@gmail.com**. The number in
`src/lib/payment.ts` is *not* this — that is the account customers send money
to: **01923751463**, used for both bKash and Nagad since 3 Dec 2026, when
Rocket was dropped from the list. One file holds it, read by the top-up form,
the subscription request and the assistant, so it cannot be right on one
screen and stale on another. Change it only when the business changes
accounts, and never guess a Rocket account number — it is the mobile number
plus a check digit the provider issues.

## Layout

```
src/
├── app/
│   ├── (site)/          Customer site. Route group — the (site) segment is NOT in the URL.
│   │                    /  /order  /subscription  /guest-meal  /login  /signup  /dashboard/*
│   │                    layout.tsx is the sticky NoticeBar+Navbar header, Footer, Toaster.
│   ├── admin/           Admin panel — /admin/login, /admin/dashboard/*.
│   │                    Own layout (AuthProvider + Toaster), own API client in admin/lib/api.js.
│   ├── api/             Every backend endpoint, as route handlers.
│   ├── Common/          NoticeBar, Navbar, Footer, AuthModal (site chrome, not routes).
│   ├── Components/Home/ Home page sections (not routes) — see "Home page" below.
│   ├── globals.css      Design tokens (@theme) + custom utilities. Read before styling.
│   └── layout.tsx       Root layout: <html>/<body>/font/globals.css only.
├── server/              Backend internals — never imported by client components.
│   ├── db.ts            Cached Mongoose connection (required for serverless).
│   ├── http.ts          ok() / fail() / handler() / body() — the response envelope.
│   ├── auth.ts          generateToken, requireUser, requireAdmin, authorize.
│   ├── deadlines.ts     Ordering and cancellation cut-off rules.
│   ├── seed-data.ts     Rows used by POST /api/setup.
│   ├── backupData.ts    Every collection as flat tables — the source for both backups.
│   ├── excelBackup.ts   Renders those tables as one .xlsx.
│   ├── sheets.ts        Pushes those tables into the live Google Sheet.
│   └── models/          13 Mongoose models, each registered through define.ts.
├── lib/
│   ├── api.ts           Customer API client. Switches mock ⇄ real on NEXT_PUBLIC_USE_MOCK.
│   ├── api.mock.ts      Mock implementation, backed by src/mock/data.ts.
│   ├── api.http.ts      Real implementation, fetches /api/*.
│   ├── format.ts        bn() / taka() / zoneLabel() / day helpers. All user-facing values go through it.
│   └── useSession.ts    useSession() / useHydrated() — the localStorage session, read safely.
├── mock/data.ts         Mock fixtures shaped exactly like the Mongoose models.
└── components/ui/       Shared UI: Button, Field (Input/Textarea/Select/PasswordInput),
                         Modal, PageHeader, SectionHeading, ZoneSelect.
```

## Design system

All colour, radius, shadow and animation values live in `@theme` in
`src/app/globals.css`. **Do not hard-code hex values in components** — use the
token scales:

- `brand-*` — saffron/orange, every primary action
- `leaf-*` — green, success / available / savings
- `ink-*` — warm neutral scale, all text and borders (`ink-900` is body text)
- `cream` — the page background
- `shadow-card` / `shadow-lift`, `animate-marquee` / `animate-rise`
- utilities: `container-page` (page gutter + max width), `no-scrollbar`, `bg-grain`

Type is Hind Siliguri (Bengali + Latin in one family), wired up in the root
layout as `--font-bangla`.

Every user-facing number goes through `src/lib/format.ts`: `bn(1200)` → `1200`,
`taka(3500)` → `৳ 3,500`. **Digits are Latin, copy is Bengali** — the owner
asked for that on 4 Nov 2026, because a price or a transaction id that gets
copied into bKash has to match what bKash shows. `bn()` used to render Bengali
numerals and is now a pass-through, kept as the one seam where that is decided
rather than deleted from a hundred call sites; hard-coded numerals in copy
(`সকাল ৮:৩০`, `২য় শুক্রবার`) were converted with it. **Do not write Bengali
numerals into new copy** — and if the decision is ever reversed, reverse it in
`bn()`.

## Home page

`(site)/page.tsx` is a landing page, not an app screen. Sections, in order:
Hero → HowItWorks → WeeklyMenu → Packages → Features → DeliveryInfo →
Testimonials → Faq → CtaBand.

Only `WeeklyMenu`, `Packages` and `DeliveryInfo` are client components — they
fetch through `@/lib/api`, so they honour mock mode. The rest are server
components with hard-coded copy.

The ordering form (`Components/Home/Order.tsx`, ~1,200 lines) is **not** on the
home page; it lives on `/order` only. Do not re-add it — a first-time visitor
should not meet a date/zone/meal form before learning what FoodBox is.

`Testimonials` uses placeholder reviews. There is no Review model or
`/api/reviews` route; add one before treating them as real.

## Database — live, and empty

`.env.local` points at the **real Atlas database** (`fcs_meal_manager`). On
21 Oct 2026 it was wiped for the handover: `node scripts/reset-db.mjs --confirm
--with-settings` dropped all 13 collections, 86 documents — 8 users, 17 orders,
2 subscriptions, 2 top-ups, 7 deposit events, 2 expenses, 22 zones, 3 packages,
21 weekly-menu rows, 1 admin and the settings document. The JSON backup taken
first is `backups/2026-10-21T15-01-03/` (gitignored, real customer data).

So there is nothing in it, and three things follow:

- `/admin/login` shows its first-run setup form, because no admin exists.
- `settings` rebuilds itself from the schema defaults the first time it is
  written — FCS Meal, ain19951995@gmail.com, +8801410906862.
- **The customer site cannot take an order yet.** Zones, packages and the
  weekly menu are reference data, and all three are gone. They have to be
  entered from the admin panel, or re-seeded from `src/server/seed-data.ts`
  with `POST /api/setup` — which needs `SETUP_SECRET`, currently unset, and
  which re-seeds everything when handed `{ "force": true }`. Do not run it
  without deciding that is what you want.

`node scripts/backup-db.mjs` before anything destructive; `reset-db.mjs`
refuses to run unless a backup exists, and dry-runs unless given `--confirm`.

`ADMIN_EMAIL` / `ADMIN_PASSWORD` in `.env.local` are notes, not credentials —
no code reads them. Admin login only ever checks the `admins` collection.

## Mock mode

`NEXT_PUBLIC_USE_MOCK=true` in `.env.local` makes the entire customer site run
off `src/mock/data.ts` with zero network calls and no database — useful for UI
work. **It is currently `false`, so the site reads and writes the live database.**
The admin panel does **not** honour this flag — it always calls the real API.

When you change a mock fixture, keep its shape matching the corresponding model
in `src/server/models/`. That is what makes the flag switch cleanly.

## Writing an API route

Every handler follows the same shape. `handler()` opens the DB connection and
turns thrown errors into the right status code.

```ts
import { requireAdmin } from '@/server/auth';
import { body, fail, handler, ok, type RouteContext } from '@/server/http';
import Package from '@/server/models/Package';

export const PUT = handler(async (req: Request, ctx: RouteContext<{ id: string }>) => {
  await requireAdmin(req);              // or requireUser(req); throws 401
  const { id } = await ctx.params;      // params is a promise in Next 15+
  const updated = await Package.findByIdAndUpdate(id, await body(req), { new: true });
  if (!updated) return fail('Package not found', 404);
  return ok({ data: updated });
});
```

Response envelope is always `{ success: boolean, data?, message?, ... }`. Do not
invent a different shape — both clients depend on this one.

## Changing a schema

**Every model is registered through `defineModel()`** (`src/server/models/define.ts`),
not `models.X || model('X', schema)`. The old guard meant the first schema the
process ever saw was the one it kept: mongoose caches models on its own
singleton in `node_modules`, which survives Next's hot reload, so a schema edit
did nothing until the dev server was restarted. Schemas are strict, so the
write to the new field was not an error either — the field was simply dropped.

That is not theoretical. On 26 Oct 2026 `paidAmount` / `walletCredit` were added
to Subscription and a ৳1,930 joining payment stored as a ৳90 fee with no trace of
the ৳1,840 the customer had sent; approving it would have credited nothing.
`defineModel` drops and rebuilds the cached model in development and is the plain
cache guard in production. `POST /api/subscriptions` additionally checks
`Subscription.schema.path('paidAmount')` before storing a joining payment and
answers 503 if it is missing, because a payment half-recorded is worse than one
refused.

## Auth

JWTs in `localStorage`, sent as `Authorization: Bearer <token>`.
Customer token key is `userToken`; admin token key is `adminToken`. Both are
signed with the same `JWT_SECRET`; `requireUser` looks the id up in `User`,
`requireAdmin` in `Admin`. A token carries only an id, so it does not say which
collection it came from — `requireAccount` is the guard for routes both kinds
of account use, and `PUT /api/auth/change-password` is the one that needs it.
It called `requireUser` until Oct 2026, which meant admin Settings' change-
password form returned "Not authorized, token failed" for every admin.

**The first admin is created from the login page, not from a seed.**
`/admin/login` asks `GET /api/auth/admin/setup`; while the Admin collection is
empty it renders an email / password / confirm form, posts it to
`POST /api/auth/admin/setup`, and signs the new super_admin straight in. Once
one admin exists that endpoint is a 409 for everyone, which is why it needs no
secret — unlike `POST /api/setup/admin`, which can overwrite an *existing*
admin's password and so stays behind `SETUP_SECRET`.

This is the handover: `node scripts/reset-admin.mjs --yes` deletes every admin
(dry run without `--yes`), the owner opens the panel and picks their own
credentials, and nobody who built the site ever knew them. Do the two steps
back to back — between them, whoever reaches the page first becomes the admin.
Setup lowercases the address before storing it, so the login route tries what
was typed and then the folded form; admins created before this keep whatever
case they were given.

**The `/api/admin/*` route guards are the real security boundary.** The
client-side redirect in `admin/dashboard/layout.tsx` is UX only — tokens live in
localStorage, so Next middleware cannot see them and does not gate `/admin`.
If you want a server-side gate on the pages themselves, that means moving the
admin token to an httpOnly cookie first.

Forgot password (`/forgot-password`): customers log in by phone and email is
optional, so an account *with* email gets a 6-digit code mailed through the
Gmail SMTP in `EMAIL_*` (`src/server/mail.ts`, rules in
`src/server/passwordReset.ts`); one *without* is sent to WhatsApp support, and
an admin issues a temporary password from Settings. Both cases answer
`channel: 'admin'` for unknown numbers, so the endpoint does not reveal who is
registered. `EMAIL_*` must be set on the host too.

## Admin alerts

`src/server/adminNotify.ts` mails the owner when a customer **requests a
subscription** (`POST /api/subscriptions`, new or re-request) or **submits a
wallet top-up** (`POST /api/wallet/recharge`). Both sit as `pending` until an
admin approves, so the alert is what tells them to go look.

Two rules, both load-bearing:

- `ADMIN_NOTIFY_EMAIL` is the destination. Unset = alerts are simply off; the
  routes behave exactly as before. It is separate from `ADMIN_EMAIL`, which is
  the admin's *login*, not a real inbox.
- **A mail failure must never fail or slow the request.** Routes call
  `notifyAdminLater()`, which hands the send to Next's `after()` so it runs once
  the response is already out. Gmail takes ~3.5s to accept a message; awaiting
  it made subscribing a 4.6s request. An unawaited promise is not the
  alternative — a serverless instance freezes the moment it responds, which
  kills the send. Inside, `notifyAdmin()` swallows every error and logs it, with
  an 8s SMTP timeout. Verified: subscribe and top-up both answer in ~320ms, the
  mail still arrives, and with SMTP down the request still returns 201.

The button in those emails is built by `baseUrlFrom(req)`, which follows the
host the customer actually used — localhost locally, the real domain in
production, with no code change. It reads `x-forwarded-host` / `x-forwarded-proto`
first (behind a proxy `req.url` is the *internal* address, and its protocol is
plain http even on an HTTPS site), then the Host header. `APP_URL` overrides it:
set that when the host forwards neither header, or to keep links on the custom
domain when someone arrives through a `*.vercel.app` preview URL.

**`nodemailer` must stay in `serverExternalPackages`** (next.config.ts). Next
bundles server dependencies by default and nodemailer resolves parts of itself
from disk at runtime, so bundled it throws on every send — silently, because the
error is swallowed. The tell is a subscription request returning in ~270ms when
a real send takes ~3.5s, with `[adminNotify] could not send` in the log.

Add new alerts by writing a builder next to `subscriptionAlert` /
`rechargeAlert` and passing it to `notifyAdminLater`. Never call `sendMail`
directly from a route — that loses both the error handling and the deferral.

Admin roles: `super_admin`, `manager`, `support`. Gate with
`authorize(await requireAdmin(req), 'super_admin')`.

## Database seeding

`POST /api/setup` and `POST /api/setup/admin` both require the `x-setup-secret`
header to match `SETUP_SECRET`, and return 503 when it is unset. Keep it unset in
production once seeding is done.

```bash
curl -X POST http://localhost:3000/api/setup -H "x-setup-secret: $SETUP_SECRET"
curl -X POST http://localhost:3000/api/setup/admin \
  -H "x-setup-secret: $SETUP_SECRET" -H "content-type: application/json" \
  -d '{"email":"admin@foodbox.com","password":"<at least 8 chars>"}'
```

## Backups

Three of them, three different jobs.

**1. Google Sheet — the live mirror.** `src/server/sheets.ts`. Every successful
write rewrites the owner's sheet a second or two after the response goes out, so
there is always an online spreadsheet of customers, orders, wallets and
deposits with nothing to press. Set up in `docs/google-sheets-setup.md`
(`GOOGLE_SHEETS_ID`, `GOOGLE_SERVICE_ACCOUNT_EMAIL`,
`GOOGLE_SERVICE_ACCOUNT_KEY`); unset = the feature is simply off.

Four things about it are load-bearing:

- **The trigger lives in `handler()`** (src/server/http.ts), not in each route.
  Any non-GET request that returns 2xx queues a sync, so routes added later are
  mirrored without being touched. `NO_MIRROR` there skips logins and the sync
  route itself — the latter would otherwise sync in a loop.
- **A sync must never fail or slow a request.** `syncSheetsLater()` hands the
  work to Next's `after()`, exactly as `notifyAdminLater` does and for the same
  reason: an unawaited promise dies when a serverless instance freezes on
  responding. Verified: a write answers in 145ms while its sync takes ~350ms
  afterwards, and with Google unreachable the write still returns 200 with
  `[sheets] sync failed` in the log.
- **Each tab is rewritten whole, not appended to.** Statuses change, wallets
  move, rows get cancelled. Matching rows by id on every write would drift the
  first time a match failed; a rewrite is right by construction. It also means
  **anything typed into those tabs by hand is lost on the next sync** — own
  calculations belong in a new tab that references them.
- **`valueInputOption` is RAW.** With USER_ENTERED, Sheets parses every string:
  `01868703130` becomes 1868703130 and loses its leading zero, and an address
  starting with `=` becomes a formula. RAW also means dates go as
  `yyyy-mm-dd` text, which sorts chronologically and cannot be misread
  month-first by a US-locale sheet.

A full sync is four HTTPS calls however many tabs there are: read the tab list,
create/grow/format tabs, clear values, write values — plus one more on a sync
that creates tabs, since column widths need the sheetIds that create call
returns. `POST
/api/admin/sheets/sync` forces one by hand (any admin role — no data goes back
to the caller; `GET` on it reports whether the mirror is on), and `vercel.json` runs
a daily safety-net sync at 20:00 UTC (2 AM Dhaka) for anything changed straight
in the database. That cron needs `CRON_SECRET` set; Vercel sends it back as a
bearer token, which is why `isCron()` is checked before `requireAdmin`. It is
set in `.env.local` as of 21 Oct 2026 and still needs adding on Vercel. The
same secret is the only way to force a sync when no admin exists —
`GET /api/admin/sheets/sync` with `Authorization: Bearer $CRON_SECRET` — which
is how the sheet was emptied after the handover wipe.

**2. Excel download — the point-in-time copy.** `GET
/api/admin/backup/excel` (`src/server/excelBackup.ts`), button in the admin
Settings page, `super_admin` only — it is the one route that hands out every
customer's phone number, address and balance in a single file.

**3. JSON — the one a machine restores.** `node scripts/backup-db.mjs` writes
EJSON, every field, every index, to `backups/<timestamp>/` (gitignored: real
customer data). This is what to restore from, and it needs no running server.

Both spreadsheet backups render the tables defined once in
`src/server/backupData.ts`, so they can never disagree about the data.

The first tab, **সারসংক্ষেপ**, is the owner's page rather than a dump: revenue,
expenses and profit, then orders, then customers and wallets, each figure with
a sentence saying what it means. Its arithmetic is deliberately the same as
`GET /api/admin/profit-stats` over all time — revenue is every *delivered*
order (food + delivery charge, customer and manual) plus every *paid*
subscription fee, profit is that minus expenses — so the sheet and the admin
panel cannot tell the owner two different numbers. Change one and change the
other.

**কাস্টমার** is one row per customer holding their whole account: contact,
subscription, the three wallet figures, the box deposit, and the order history
rolled up (placed, delivered, cancelled, spent, last order). That is what makes
the sheet a usable answer to "the database is gone, who are my customers and
what do they have with me". Database ids sit in the **last** columns of every
table, not the first — a 24-character hex id in column A is the quickest way to
make a readable sheet unreadable.

Three decisions apply to both renderers:

- **Numbers are written raw**, never through `src/lib/format.ts` — a number must
  reach the sheet as a number. `taka()` would make it the string `৳ 1,200`, and
  text cannot be summed, sorted or charted. (The site's digits are Latin now
  too, so this is about the `৳` and the grouping comma, not the numerals; it was
  about the numerals as well until 4 Nov 2026.)
- **Dates are shifted +6h** before being written. A spreadsheet date is
  wall-clock with no time zone, so a UTC instant reads six hours early in Dhaka.
- **Password hashes are excluded** by name in the queries. These tables end up
  in files that get mailed around and in a sheet that gets shared; a bcrypt hash
  is a credential. Rebuilding from them means re-issuing passwords, which
  Settings can already do.

Neither spreadsheet is a restore format — nested documents are flattened and
zone ids are replaced by Bengali names.

The old no-op `POST /api/admin/backup` is gone. It answered "Database backup
completed successfully" while persisting nothing, which is worse than no route;
`settingsAPI.backupDatabase` went with it. `exceljs` is the only dependency
either path adds — the Sheets client is plain `fetch` plus the `jsonwebtoken`
already here, since a service-account token is just a signed JWT.

## Business rules

Delivery cut-offs live in `src/server/deadlines.ts` — do not re-implement them
inline:

- lunch — order by 8:30 AM same day
- dinner — order by 1:00 PM same day
- morning — order by 10:00 PM the day before
- kitchen closed on the 2nd and last Friday of every month
- admins can block individual dates (`BlockedDate`)

Wallet orders require an active subscription and enough *available* balance.
They are **charged on delivery, not when placed**: placing one reserves its price
(`available = balance − reserved`), delivering it deducts the money, cancelling it
just releases the reservation. `Order.walletCharged` is `false` while reserved,
`true` once charged, and missing on orders from before this rule (those were
charged up front, so they are never charged again and are refunded on cancel).
All of it lives in `src/server/wallet.ts` — never touch `walletBalance` for an
order anywhere else.

Food-box security deposit (`src/server/deposit.ts`, admin page
`/admin/dashboard/deposits`): a subscriber with a box has `BOX_DEPOSIT` of their
wallet *held* — ৳200 since 4 Nov 2026, ৳100 before that — as
`User.depositStatus: 'active'`, and `available` is reduced by it.
Approving a subscription starts the hold; subscribers from before this rule get it
from the admin page. Box returned → `refund` releases the hold (no money moves);
lost or broken → `deduct` takes up to that much out of `walletBalance`. A wallet
short of it still gets the hold, so `available` goes negative ("deposit due") and
the next top-up fills it first. **Raising `BOX_DEPOSIT` never moves an existing
hold:** refund and deduct read `User.depositAmount`, the figure that account was
held at, so old subscribers stay where they were and only new holds take the new
figure. Nobody held a box when it went to ৳200, so no account is on ৳100. Every hold/deduct/refund writes a `DepositEvent` — the
history. Wallet top-ups are manual: the user submits a bKash/Nagad
transaction id, an admin approves it, and only then is the balance credited.
Only a customer with an active subscription can top up (the recharge route
refuses everyone else).
Every top-up is at least `MIN_RECHARGE` (৳50) and otherwise any amount — the old
flat ৳1,200 first-top-up minimum is gone, because **joining is now one payment**
(see below).

Subscription fees are the `price` on the package row and run 30 days — ৳290 on
বেসিক and ৳390 on স্ট্যান্ডার্ড as of 7 Dec 2026. They are non-refundable; the
customer confirms a popup before paying.

**Joining is one payment.** A first-time subscriber sends the fee,
`JOINING_FLOAT_DAYS` (3) of meals from their package's menu, and the box
deposit together — ৳920 on বেসিক and ৳1,140 on স্ট্যান্ডার্ড at the fees and menu
prices of 7 Dec 2026. `joiningMinimum()` / `joiningFoodTotal()` in
`src/lib/rules.ts` compute it, `POST /api/subscriptions` enforces it, and
`Packages.tsx` shows the breakdown. "First time" means no approved
`Transaction` yet; a returning customer owes the fee alone and may send more.

The food float is the menu's **daily average times the float**, not the days
that happen to come next: Friday lunch is ৳130 against ৳55 the rest of the week,
so pricing the next three days would quote two people who joined a day apart
different amounts for the same thing. It was 7 days until 4 Nov 2026 (৳1,295 /
৳1,680), which was a lot to ask before anyone had tasted the food.

**The float is rounded down to a whole ৳10**, because a week of meals over seven
days is not a whole number: ৳1,290 of স্ট্যান্ডার্ড food is ৳184.2857 a day, so three
days of it was rounded up to ৳553 and joining came to ৳1,143 — ৳921 on বেসিক the
same way. The owner asked for the stray taka to go on 7 Dec 2026: this figure
is typed into bKash and read back off a statement. Round the **float**, never
the total — the fee and the deposit are exact, and the breakdown on screen has
to add up to the figure above it. Rounding down rather than to the nearest ten
is deliberate: the complaint was about being asked for more than expected, and
those few taka stay the customer's money in their wallet either way.

`Subscription.amount` stays the **fee alone** — it is what `profit-stats` counts
as revenue, so putting the total there would book the customer's own food money as
earnings. The rest lives in `paidAmount` and `walletCredit`. Approving the
subscription credits `walletCredit` to the wallet as an approved `Transaction`
(id `JOIN-<reference>`, so it reads as a top-up and counts as `customerRecharge`),
**then** holds the deposit — that order matters, or the hold lands on an empty
wallet and the customer starts at "deposit due". `walletCreditedAt` is claimed
with a conditional update, so approving twice cannot credit twice.

**One payment, one screen.** A joining payment is approved only on
`/admin/dashboard/pending-subscribers`, which shows the total the customer sent
and splits it into fee / wallet credit / box deposit — that total is the figure
to match against the bKash statement, not `amount`.
`/admin/dashboard/pending-transactions` lists **wallet top-ups alone**. It
briefly listed pending subscriptions as well, which made every new subscriber
appear on both screens, at the fee rather than what they paid; do not merge them
again. The joining credit never shows up there either — it is created
`approved`, and that page queries `status: 'pending'`.

Finance (`/api/admin/profit-stats`): revenue is
every delivered order (food + delivery charge, `orderRevenue`) **plus** the paid
subscription fees — the fee buys no food and is never refunded, so it is earned
on approval. Profit is that revenue minus expenses.

Two figures sit in the "আলাদা হিসাব" box and are deliberately **not** revenue:

- `customerRecharge` — approved wallet top-ups. That money is still the
  customer's until a meal is delivered, and the delivered order already counts
  its own price, so adding the top-up would count the same taka twice.
- `totalOrderAmount` — every order placed except cancelled ones, customer and
  admin manual alike, `returned` included (the food was cooked and sent). It is
  order volume, not earnings; `totalOrderAmount − orderRevenue` is what is still
  in the pipeline.

The cash-on-delivery figure is a slice *inside* `orderRevenue` (just the delivery
charges on cash orders), not an addition to it. The owner asked on 5 Nov 2026 to
add it to revenue, reading the card as money that had been left out; it had not
been. `sumOrders` is `totalAmount + deliveryCharge` over every delivered order,
cash included, and `totalAmount` is the food alone (see how `Order.tsx` builds
the payload), so the charge is already counted once. Adding it would count it
twice.

`GET /api/admin/stats` — the main dashboard's মোট রেভিনিউ — uses the same
definition over all time, so the two cards always agree. Change one and change
the other.

Menu days are Bengali strings in a fixed order — see `MENU_DAYS` in
`src/server/models/WeeklyMenu.ts`. UI copy throughout is Bengali.

**The server prices the meal, not the browser.** `POST /api/orders` ignores
`items`, `totalAmount` and `deliveryCharge` in the request and looks all three
up: the dish and its price from the `WeeklyMenu` row for that package and
weekday, the rate from the `Zone`. It read them straight off the request until
5 Nov 2026, so anyone able to edit it could have ordered a ৳70 dinner for ৳1 —
and on a wallet order that ৳1 is what would have been reserved and charged. The
day comes from `getUTCDay()`, because a delivery date is a calendar date stored
as midnight UTC. A dish with no name, or no price, is refused rather than sold,
and an unresolvable zone is refused rather than delivered free; both UIs hide
those meals so the form and the server agree. The COD surcharge is applied in
one place, `mealPrice()` — `ManualOrderForm` missed it until the same date and
undercut the site by ৳5 a meal.

**Which menu `/order` prices against.** A subscriber is locked to their own
package. Everyone else picks one, from the tabs above the meal toggles, and
`/api/packages` order decides the default (cheapest first). It was hard-coded to
`'basic'` until 5 Nov 2026: a cash customer who had read স্ট্যান্ডার্ডের ৳70
dinner on the weekly menu was quoted ৳55 on the form — বেসিকের ৳50 plus the cash
surcharge — against বেসিকের food name. If you add a second place that orders
food, give it the same choice; the price and the dish must come from the menu
the customer was actually reading.

**The delivery charge is the zone's, everywhere.** `Zone.deliveryCharge` is the
only source — every zone in the live database is on ৳5 as of 17 Nov 2026. Three
places carried a hard-coded ৳15 long after that stopped being true, and all
three are gone: the `/order` summary quoted 15 per meal until a zone was picked
(it now shows the rate the live zones agree on), the assistant did the same for
a customer whose profile had no zone, and `POST /api/admin/manual-orders` stored
`deliveryCharge || 15` on every staff-entered order — the form never sends one,
so every phone order would have been booked at 15 while the site charged 5. It
now reads the zone like `POST /api/orders` does. If a default is ever needed
again, derive it from the zones; do not type a number.

**Zones have two names.** `Zone.name` is a lowercase English slug used as the
unique key (`mymensingh_sadar`); `Zone.nameBn` is the Bengali label
(`ময়মনসিংহ সদর`). Never render `name` — always `zoneLabel(zone)` from
`src/lib/format.ts`. Both mock and real data share this shape, so rendering
`name` puts a slug in the middle of Bengali copy in either mode.

`Order.zone` and `Subscription.zone` store the zone **id as a string**, not a
name — resolve it against `/api/zones` before display (see
`dashboard/orders/page.tsx`). `User.zone` is a real ObjectId, but older accounts
stored a plain name there, so profile code tests for a 24-char hex id first.

## Known gaps

- Google OAuth is disabled. `AuthModal.handleGoogleLogin` shows a toast; the old
  Passport routes were not ported.
- `admin/lib/api.js` still declares `transactionAPI.getAllTransactions`,
  `getTransactionById`, `getTransactionStats` and `authAPI.getAdminProfile`.
  No route backs them (none did in the Express backend either) and no page calls
  them. Add the routes or delete the methods before using them.
- The `Order.isWithinDeadline()` model method uses a 2:30 PM dinner cut-off,
  disagreeing with the 1:00 PM used everywhere else. Nothing calls it.

## Deploying

The API is part of this app, so it needs a Node server — **do not** add
`output: 'export'` to `next.config.ts`, it would delete every route in
`src/app/api` from the build.

Three things must be true on the host, and none of them come from `.env.local`:

1. `MONGODB_URI` and `JWT_SECRET` are set in the host's environment variables.
2. The host is allowed through the Atlas firewall — **Network Access → 0.0.0.0/0**.
   Serverless hosts have no fixed outbound IP, so an allow-list containing only
   a home IP works locally and times out in production. This is the usual cause
   of "the API works locally but not on the live site".
3. `NEXT_PUBLIC_USE_MOCK` is `false` or unset. It is inlined at **build** time,
   so changing it requires a redeploy, not just a restart.

`GET /api/health` reports all of the above — which env vars are missing, whether
the database answers, and a likely cause when it does not. It returns 503 when
unhealthy and never echoes a secret, so it is safe to hit on a live deployment.

## Commands

```bash
npm run dev      # http://localhost:3000  (site) and /admin
npm run build
npx tsc --noEmit # typecheck — run this before claiming a change works
npm run lint
```

**`dev` runs the webpack bundler on purpose.** Next 16 defaults to Turbopack,
which on Windows panics while compiling `globals.css`: it spawns a node worker
for the PostCSS transform and that worker dies with `0xc0000142`
(STATUS_DLL_INIT_FAILED), leaving `FATAL: An unexpected Turbopack error
occurred` and a 500 on every page. It is a Next bug, not a machine problem —
RAM, desktop heap, the oxide binary, AppInit_DLLs, PATH and the nvm symlink
were all ruled out, and no orphaned postcss workers were involved. `npm run
dev:turbo` is Turbopack, kept for retrying after a Next upgrade (16.1.3 here;
16.4.3 is out and fixed a related Windows postcss-worker bug). `build` still
uses Turbopack: the bug is Windows-only and the host builds on Linux.

