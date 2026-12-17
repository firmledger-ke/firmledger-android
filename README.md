<div align="center">
  <img src="https://firmledger.co.ke/assets/logo-mark.png" width="96" alt="FirmLedger logo">
  <h1>FirmLedger for Android</h1>
  <p><b>Verified business records — search, save and answer enquiries from your pocket.</b></p>
  <p>
    <a href="https://firmledger.co.ke">Website</a> ·
    <a href="https://firmledger.co.ke/android-app">Get the app</a> ·
    <a href="https://firmledger.co.ke/privacy">Privacy</a> ·
    <a href="https://firmledger.co.ke/terms">Terms</a> ·
    <a href="https://firmledger.co.ke/help">Support</a>
  </p>
</div>

---

FirmLedger is the business record layer for modern discovery: verified listings
for companies, startups, agencies, organizations, products and services — with
source transparency, confidence scores, ownership verification and a
relationship graph.

**FirmLedger for Android** is the same ledger in a phone-sized shape. It is not
a second product and not a second database — it reads and writes the same
records, the same account and the same search you use on
[firmledger.co.ke](https://firmledger.co.ke). One account works everywhere: save
a business in the app and it is on your website watchlist too.

The app serves two audiences with equal care:

- **Visitors and customers** — browse and search the directory, save businesses
  and searches, and contact a business. An account is only needed to save and
  to send enquiries.
- **Business owners** — create an account in the app, submit and edit your
  business record, prove ownership, manage incoming leads, and see how your
  record performs.
<img width="1024" height="500" alt="feature-graphic-1024x500" src="https://github.com/user-attachments/assets/95bd6d37-00ce-4942-bbe5-f857e76cb348" />

## The five screens

| Screen | What it does |
|---|---|
| **Home** | The ledger's live numbers, the newest verified records, and categories to browse |
| **Ledger** | Search and filters over the whole directory |
| **Saved** | Your watchlist and saved searches |
| **Inbox** | Your leads, conversations and account notifications |
| **Account** | Your plan, your records, settings and security |

**Home** shows the state of the ledger as it stands: approved records, claimed
records, the median confidence score, and how records spread across categories.
Below that are the newest verified records and a category grid for browsing.
Businesses that pay for placement appear as **sponsored**, always labelled as
such; paid placement never affects search ranking.

**Ledger** is the full directory. Search by name or keyword and refine with
filters — entity type (company, startup, agency, organization, product,
service, publisher), category, country — and sort to suit. Results come from
the same search engine that powers the website, so ranking is identical on
both. Save any query with **☆ Save this search**, or star a business to add it
to your watchlist.

**Saved** holds everything you chose to follow. The watchlist shows the
businesses you track, with a tick the moment a record changes hands. Saved
searches show live match counts, so new matches are visible at a glance. These
are the same entries the website uses — save on one surface, see them on the
other.

**Inbox** collects all business communication in one private place. Leads —
enquiries sent to your listings and conversations you started — sit alongside
account notifications, with an unread badge on the tab. Open any thread to read
the full conversation and reply; on a lead you received you can also update its
status. Archive and trash keep the inbox tidy, and both stay in step with the
website.

**Account** is your profile and controls: plan and trial status, **My records**
with the listing editor, leads, **Permissions & offline**, **Sessions &
devices** — where every signed-in app session is listed and revocable —
account-deletion requests, claim entry, links to team management and support,
and sign out.

## The business record

Every business on FirmLedger has a record, and the record page is where a
*verified* business becomes concrete:

- **Score dial** — overall record quality at a glance.
- **Confidence and completeness meters** — how well-sourced the record is and
  how much of it is filled in.
- **Description and record facts** — what the business is, and the fields the
  ledger verifies: type, category, tags, website, founding year, team size,
  country, city, social links and more.
- **Provenance** — the sources behind the record. Not "trust us": where each
  claim came from.
- **Contact details, relationships, news and open roles** — how to reach the
  business, what it is connected to in the relationship graph, recent coverage,
  and roles it is hiring for.

Provenance, contact details and the extended sections appear where the account
has access to them.

From any record you can also star it into your watchlist, report a listing
issue — inaccurate, duplicate or otherwise problematic records go to the same
moderator review queue as the website's public form — and start a claim if the
business is yours.

## For business owners

The app is a full workspace for your business's presence on the ledger.

**Submit and edit your record.** Add a business from Account, or open an
existing one in the listing editor. A form written on the phone stays labelled
*Draft — only on this phone* until you submit it, and submitted records go
through the same review as on the website, so the directory stays trustworthy
for everyone.

**Claim what is yours.** From any record, start a claim and prove ownership in
one of three ways, all checked live by the same server verifier the website
uses:

| Proof | What you do |
|---|---|
| **DNS TXT** | Add a token record to the domain's DNS |
| **Homepage meta tag** | Add a token `<meta>` tag to the site's front page |
| **FirmLedger badge** | Add the token-carrying FirmLedger badge to the site |

A pending claim never changes ownership — only a passing proof does. Once
verified, the record is yours to manage.

**Manage your leads.** Enquiries arrive in your Inbox. Reply from the thread
and update lead status to track each one from first contact to outcome.

**See how your record performs.** Per-record analytics show views, watchers,
leads by status and recent activity.

## Accounts and signing in

One account covers the website and the app. Creating one happens in the app —
name, email, password — and a 6-digit code sent to your email activates it. No
redirect to the website and no separate app-only account.

Three ways in, all ending in the same place:

1. **Email + password.**
2. **Google or LinkedIn** — the same accounts you use on the website, opened in
   the browser so account linking and security rules stay centralized.
3. **Connect code** — the 8-character code from Dashboard → Browser extension
   on the website, for accounts with two-factor turned on. The app never asks
   for your authenticator code.

The app never stores your password on the phone. What it stores is a revocable
app session, and Account → Sessions & devices is the off switch: every
signed-in app session is listed with its device, and any of them — or all but
the current phone — can be ended. Website sessions are separate and controlled
on the website.

Account → Delete my account sends a deletion request from inside the app.
Requests are reviewed, not instant.

## Working offline

The app stays useful when the signal does not:

- **Read what you have seen** — records you have opened, the directory's
  essentials, and your inbox and notification history remain readable offline.
  The app states "showing saved data" rather than presenting cached pages as
  live.
- **Write into the queue** — an enquiry, a lead reply or a listing edit made
  offline is queued on the phone and sent when the connection returns. Every
  queued write carries an idempotency key, so it is sent once and never twice.
- **Drafts stay drafts** — a record form you have not submitted is a local
  draft, labelled *Draft — only on this phone*.
- **Precise status** — every item shows which state it is in: **Queued** (on
  this phone, not sent), **Not sent** (the server declined it — the reason is
  shown), or **Sent** (the server confirmed). Nothing is called submitted
  before the server answers.
- **A visible sync bar** — above every screen: *You're offline — 2 changes
  waiting*, *Sending 2…*, *2 could not be sent*.
- **Expired sessions fail safely** — the app refreshes the session when it
  can; if the session is no longer valid, the queue is held and the app asks
  you to sign in. Nothing is sent unattributed.

## Notifications

Two layers, kept distinct:

- **The notification centre** (Inbox → Notifications) is the source of truth.
  It works with or without push, reads the same notifications the website
  writes, and is cached for offline reading. Archive, restore and delete
  actions stay in sync with the website.
- **Push notifications** deliver leads and business updates while the app is
  closed. The app requests notification permission once, on first launch;
  push can be turned on or off at any time in Account → Permissions & offline.

If push is off or unavailable, nothing is lost — the notification centre still
receives everything.

## Permissions and data on the phone

The app requests **one** permission: notifications ("Receive leads and business
updates").

- **Device location is never requested or accessed.** The places shown on
  business records are listing data written by the business, not readings from
  your phone.
- **No contacts and no advertising ID.** A random install id, a push token and
  the app version exist only so a lead can reach the right phone.
- **Clear cache** (Account → Permissions & offline) removes cached pages and
  public record cards while keeping local drafts and queued changes until they
  are sent. Signing out clears account-scoped data, drafts and the queue;
  Android's clear-storage or uninstall controls remove anything that remains.

## What stays on the website

Some jobs are deliberately website-only: administration, moderation,
broadcasts, purchases and billing, team-seat administration, website sessions
and browser-extension connections. These remain on the website, behind its
sign-in and second-factor checks.

Your plan and trial status are shown in the app, but the app contains no
purchase link. When a signed-in feature depends on something the server has not
yet enabled, the app says so in plain words instead of failing silently.

## Privacy

No tracking SDKs, no advertising, no third-party analytics. HTTPS only. The app
collects what your features require — account details, your activity (leads,
saved searches, watchlist, submitted records, support requests), an install id
and a push token — and nothing is sold. The full policy is at
[firmledger.co.ke/privacy](https://firmledger.co.ke/privacy).

## Download & install

- **App page:** [firmledger.co.ke/android-app](https://firmledger.co.ke/android-app)
- **Direct download:** [download.firmledger.co.ke/android/firmledger-android.apk](https://download.firmledger.co.ke/android/firmledger-android.apk)
- **Release page:** [github.com/firmledger-ke/firmledger-android/releases](https://github.com/firmledger-ke/firmledger-android/releases)

Requires Android 7.0 (API 24) or newer. Open the downloaded APK on your phone
and allow install from this source when prompted.

## Help and links

- **Website:** [firmledger.co.ke](https://firmledger.co.ke)
- **Directory:** [firmledger.co.ke/directory](https://firmledger.co.ke/directory)
- **Privacy policy:** [firmledger.co.ke/privacy](https://firmledger.co.ke/privacy)
- **Terms:** [firmledger.co.ke/terms](https://firmledger.co.ke/terms)
- **Support:** [firmledger.co.ke/help](https://firmledger.co.ke/help)
