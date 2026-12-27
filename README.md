# Pelli Sandadi — Single-File Website (GitHub Pages ready)

A complete, self-contained **Pelli Sandadi** website in **one file: `index.html`**.
Pelli Sandadi (పెళ్లి సందడి) is the **Hindu-first, Telugu-first** sibling of
Welcome Wedding — the same platform and features, rebranded and re-ordered
so Telugu Hindu weddings lead: the 🕉 Hindu Divine frames (Venkateswara
Kalyanam, Shiva Kalyanam, Ganapati) and Signature Telugu styles come first
everywhere, and the sample invitation is a full Telugu Hindu wedding
(Muhurtham, Jeelakarra Bellam, Talambralu). Its home is the domain
**pellisandadi.in**.
No build step, no npm, no framework files to upload. All CSS, JavaScript and the
hero images/video are inside the single HTML file. It connects to the Firebase
project **wedding-79927** for:

**In this ZIP:** `index.html` (the whole website), `README.md` (this file),
`firestore.rules` (ready-to-paste database security rules),
`storage.rules` (only needed if Storage uploads are enabled later — see the
Security checklist) and `og-cover.jpg` (the photo WhatsApp/social previews
show for the homepage link — upload it next to `index.html`, see
"Sharing on WhatsApp" below).

**Images:** every photo on the site is an original AI-generated HD image made
for the platform (hero, our-story, a 7-photo sample gallery and all 5
template thumbnails) — no stock photos, no external image links, so nothing
can break or disappear. They are embedded inside `index.html`.

- **RSVP form** (on the Sai & Priya sample invitation) → Firestore
- **Contact / enquiry form** → Firestore `supportTickets`
- **Login / Register** → Firebase Authentication (email + password)
- **Customer Dashboard** (`#dashboard`, after login) → create/edit/publish
  wedding websites, reserve a slug in `domains/{slug}`, build the wedding
  programme from a **25-ceremony event library** (plus unlimited custom
  events — see "Wedding events" below), add **photos & videos by pasting
  links** (per wedding, and optionally attached to one event), manage
  RSVPs with overall + per-event counts and CSV export, and view/request
  subscription plans
- **Admin Panel** (`#admin`, admin accounts only) → business stats,
  customers, weddings, subscriptions and support tickets, live from
  Firestore — plus an **All Events** view (every event on every website,
  with remove) and a **Manage** view per wedding to moderate its photo/
  video links and publish/unpublish any website
- **Public wedding pages** (`#w/<slug>`) → a couple's live invitation view
  (countdown, event cards with images, Telugu/English toggle, venue, their
  photo gallery + embedded videos, RSVP with per-event answers) once they
  publish

---

## Step 1 — Put the files on GitHub (new repo)

1. Create a **new repository** named **`pellisandadi`** (public) — separate
   from the Welcome Wedding repo.
2. Upload **`index.html`**, **`og-cover.jpg`**, **`firestore.rules`** and
   **`storage.rules`** to the **root** of the repo (next to this README).
   GitHub web UI: *Add file → Upload files*, or `git add . && git commit && git push`.
3. `index.html` is the only file the website needs to run; `og-cover.jpg`
   must sit next to it so WhatsApp/social previews show the Pelli Sandadi
   cover photo.

## Step 2 — Turn on GitHub Pages

1. In the repo: **Settings → Pages**.
2. *Build and deployment → Source:* **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)** → **Save**.
4. After a minute your site is live at
   `https://<your-username>.github.io/pellisandadi/`
   (for the `ganta-ganta` account that is
   `https://ganta-ganta.github.io/pellisandadi/`).
5. Then connect the custom domain **pellisandadi.in** — see Step 2b.
   Until the DNS is connected, the site works perfectly well at the
   github.io address above.

## Step 2b — Connect the custom domain pellisandadi.in (GoDaddy → GitHub Pages)

1. In the repo: **Settings → Pages → Custom domain** → type
   **`pellisandadi.in`** → **Save**. (GitHub creates a `CNAME` file in the
   repo — leave it there.)
2. In **GoDaddy → pellisandadi.in → DNS → Records**, set:
   - **A** records for the apex (`@`) — four records, one per IP:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - **CNAME** for `www` → `<your-username>.github.io`
     (e.g. `ganta-ganta.github.io`)
   - Delete any old A/CNAME records for `@`/`www` that point elsewhere
     (e.g. a GoDaddy parking record), or the domain will not resolve to
     GitHub.
3. Wait for DNS (usually 10 minutes – a few hours). Back in
   **Settings → Pages**, wait until it shows the domain as verified, then
   tick **Enforce HTTPS** once the certificate is issued (can take up to
   ~24 hours; the site keeps working on the github.io address meanwhile).
4. Done — the site's `og:url` / `og:image` already point at
   `https://pellisandadi.in/` and `https://pellisandadi.in/og-cover.jpg`,
   so WhatsApp previews use the real domain automatically.
   (Couples' own addresses stay `name.pellisandadi.in` inside the app —
   those are handled by the site's slug routing, exactly like Welcome
   Wedding, and need no extra DNS per couple.)

## Step 3 — Firebase setup (one time, ~5 minutes)

The page already contains the Firebase config for project **wedding-79927**.

> **Shared Firebase project:** Pelli Sandadi and Welcome Wedding currently
> run on the **same** Firebase project (`wedding-79927`) — same database,
> same login accounts, same admin (`ADMIN_EMAILS` is unchanged). That is
> fine to launch with: customers, weddings and subscriptions from both
> brands live side by side in one Firestore. **If you later create a
> separate Firebase project for Pelli Sandadi**, the change is one step:
> in `index.html`, find the `firebaseConfig = { ... }` block near the top
> of the Firebase module script and replace its values with the new
> project's web config, then paste these same rules into the new project
> and repeat Step 3c/3d there.
Three things must be switched on in the
[Firebase console](https://console.firebase.google.com/project/wedding-79927):

### 3a. Create the Firestore database (if not created yet)

Firestore Database → **Create database** → Start in **production mode**.

### 3b. Paste these security rules

Firestore Database → **Rules** tab → replace everything with the rules below → **Publish**.

> ⚠️ **If your database is still on the starter "test mode" rules, publish
> these now.** Test-mode rules expire (30 days after the database was
> created) and then *everything* is denied — the site looks fine but
> photos, RSVPs and logins silently stop working. These published rules
> are also the exact match for what the current `index.html` sends
> (RSVP, enquiry, plan-request and wedding field shapes were re-aligned
> with the page — older printed copies of the rules will reject real
> submissions, so always re-publish from this file after updating).
(Easiest: the same rules are ready in the **`firestore.rules`** file in this
ZIP — open it, copy all, paste. The file version adds a few extra field-size
caps and a Maps-link scheme check on top of the version printed below.)

These rules match exactly what `index.html` sends, including the new
Dashboard and Admin panel:

- Anyone may **create** an RSVP for a wedding (with strict field validation),
  but a guest document can never be overwritten — the page uses a document id
  of `weddingId + "_" + phone`, so the same phone number can never RSVP twice
  for the same wedding. RSVPs can only be **read** by the wedding's owner
  or an admin.
- A wedding is publicly readable only when it is **published AND its
  subdomain is activated** (see "Subdomain activation" below); drafts and
  not-yet-activated sites are visible only to their owner (and admins).
  Weddings created before the activation workflow have no `status` field
  and count as activated, so existing sites keep working. Customers can
  only create/edit weddings where `ownerId` is their own uid, and slug
  reservations in `domains/{slug}` work the same way. A customer can
  **never** change a wedding's activation `status` — the update rule
  freezes that field for owners; only an admin can activate or reject.
- **Photo/video links** live in `weddings/{id}/media`. Only the wedding's
  owner (or an admin) can add or remove them; every item is validated in
  the rules (type photo/video, http/https URL only, caption ≤ 140 chars,
  optional `eventId` tying the item to one of the wedding's events),
  and guests can read them only while the wedding is published **and
  activated**. Admins can
  remove any item (moderation) and publish/unpublish any wedding from the
  Admin panel's Manage view.
- Anyone may **create** a support ticket (enquiry). Tickets can be read by
  their sender or an admin, and only an **admin** can close them.
- **Subscriptions are read-only for customers** — they are created by the
  admin (after a plan request in `planRequests` is confirmed and paid), never
  by the website itself. There is no fake "paid" state.
- **Admin** means: the signed-in user has the `admin: true` **custom claim**,
  OR a document exists at `admins/{their-uid}`. See Step 3d for how to set
  that up — the `ADMIN_EMAILS` list inside `index.html` only shows/hides the
  Admin menu; these rules are the real protection.

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn() {
      return request.auth != null;
    }

    function isAdmin() {
      return isSignedIn() && (
        request.auth.token.admin == true ||
        exists(/databases/$(database)/documents/admins/$(request.auth.uid))
      );
    }

    // Guarded with exists(): get() on a missing wedding doc (e.g. the
    // built-in sai-priya sample, which has no weddings/{id} document)
    // would otherwise make the whole expression error out.
    function isWeddingOwner(weddingId) {
      return isSignedIn()
        && exists(/databases/$(database)/documents/weddings/$(weddingId))
        && get(/databases/$(database)/documents/weddings/$(weddingId)).data.ownerId == request.auth.uid;
    }

    // A wedding is open to guests when it is published AND activated.
    // Legacy weddings have no `status` field → .get() default 'active'.
    function weddingPubliclyOpen(w) {
      return w.published == true && w.get('status', 'active') == 'active';
    }

    function parentPubliclyOpen(weddingId) {
      return !exists(/databases/$(database)/documents/weddings/$(weddingId))
        || weddingPubliclyOpen(get(/databases/$(database)/documents/weddings/$(weddingId)).data);
    }

    function validWeddingWrite() {
      let d = request.resource.data;
      return d.keys().hasAll(['ownerId', 'ownerEmail', 'slug', 'brideName',
                              'groomName', 'weddingDate', 'venue', 'mapsLink',
                              'template', 'published'])
        && d.slug is string && d.slug.size() >= 3 && d.slug.size() <= 40
        && d.slug.matches('^[a-z0-9]+(-[a-z0-9]+)*$')
        && d.brideName is string && d.brideName.size() >= 1 && d.brideName.size() <= 120
        && d.groomName is string && d.groomName.size() >= 1 && d.groomName.size() <= 120
        && d.weddingDate is string && d.weddingDate.size() <= 19
        && d.venue is string && d.venue.size() <= 200
        && d.mapsLink is string && d.mapsLink.size() <= 500
        && (d.mapsLink == '' || d.mapsLink.matches('^https?://.*'))
        && d.template is string && d.template.size() <= 40
        && d.published is bool
        && (!('events' in d) || (d.events is list && d.events.size() <= 60))
        && (!('theme' in d) || (d.theme is map
            && d.theme.keys().hasOnly(['frameId', 'paletteId',
                                        'customPrimary', 'customAccent'])
            && (!('frameId' in d.theme)
                || (d.theme.frameId is string && d.theme.frameId.size() <= 40))
            && (!('paletteId' in d.theme)
                || (d.theme.paletteId is string && d.theme.paletteId.size() <= 40))
            && (!('customPrimary' in d.theme)
                || (d.theme.customPrimary is string
                    && (d.theme.customPrimary == ''
                        || d.theme.customPrimary.matches('^#[0-9a-fA-F]{6}$'))))
            && (!('customAccent' in d.theme)
                || (d.theme.customAccent is string
                    && (d.theme.customAccent == ''
                        || d.theme.customAccent.matches('^#[0-9a-fA-F]{6}$'))))));
    }

    // ---------------------------------------------------------------- users
    // One profile doc per signed-in user, id == uid.
    match /users/{userId} {
      allow read: if isAdmin() || (isSignedIn() && request.auth.uid == userId);
      allow create: if isSignedIn() && request.auth.uid == userId
        && request.resource.data.keys().hasOnly(['displayName', 'email', 'plan', 'createdAt'])
        && request.resource.data.plan == 'free';
      allow update: if isAdmin();
      allow delete: if false;
    }

    // -------------------------------------------------------------- domains
    // Public slug → weddingId map. Also carries the public activation stub:
    // `status` + couple names (nothing private), so the invitation link can
    // show a friendly "being activated" page while the wedding document
    // itself is still locked. Only an admin can change `status` — the
    // owner update rule below freezes it.
    match /domains/{slug} {
      allow get: if true;
      allow list: if isAdmin();
      allow create: if isAdmin()
        || (isSignedIn() && request.resource.data.ownerId == request.auth.uid
            && request.resource.data.get('status', 'pending') in ['pending', 'active', 'rejected']);
      allow update: if isAdmin()
        || (isSignedIn() && resource.data.ownerId == request.auth.uid
            && request.resource.data.get('status', 'pending') == resource.data.get('status', 'pending'));
      allow delete: if isAdmin()
        || (isSignedIn() && resource.data.ownerId == request.auth.uid);
    }

    // ------------------------------------------------------------- weddings
    match /weddings/{weddingId} {
      // Public single read: published AND activated (legacy = active).
      // Owners and admins can always read.
      allow get: if weddingPubliclyOpen(resource.data)
        || isAdmin()
        || (isSignedIn() && resource.data.ownerId == request.auth.uid);
      allow list: if isAdmin()
        || (isSignedIn() && resource.data.ownerId == request.auth.uid);

      // New weddings ALWAYS start pending activation — a customer can
      // never create one already active.
      allow create: if isAdmin()
        || (isSignedIn()
            && request.resource.data.ownerId == request.auth.uid
            && request.resource.data.get('status', 'pending') == 'pending'
            && validWeddingWrite());

      // Owners may edit their wedding but can NEVER change its activation
      // status: for an owner update the merged document's `status` must
      // equal the stored one. Only the admin branch can change it.
      allow update: if (isAdmin()
          || (isSignedIn()
              && resource.data.ownerId == request.auth.uid
              && request.resource.data.ownerId == request.auth.uid
              && request.resource.data.get('status', 'active') == resource.data.get('status', 'active')))
        && validWeddingWrite();

      allow delete: if isAdmin();

      // ------------------------------------------------------------ guests
      // RSVP responses. Public create-only, never editable, never publicly
      // readable. Guests can respond only while the wedding is publicly
      // open (published + active) — the parent-missing case is the
      // built-in sample invitation.
      match /guests/{guestId} {
        allow read: if isAdmin() || isWeddingOwner(weddingId);
        allow create: if (isWeddingOwner(weddingId) || parentPubliclyOpen(weddingId))
          && request.resource.data.keys().hasOnly(
               ['weddingId', 'guestName', 'phone', 'attendanceStatus',
                'guestCount', 'message', 'eventResponses', 'createdAt'])
          && request.resource.data.weddingId == weddingId
          && request.resource.data.guestName is string
          && request.resource.data.guestName.size() >= 1
          && request.resource.data.guestName.size() <= 120
          && request.resource.data.phone is string
          && request.resource.data.phone.size() >= 7
          && request.resource.data.phone.size() <= 20
          && request.resource.data.attendanceStatus in ['attending', 'maybe', 'not_attending']
          && request.resource.data.guestCount is int
          && request.resource.data.guestCount >= 0
          && request.resource.data.guestCount <= 50
          && request.resource.data.message is string
          && request.resource.data.message.size() <= 500
          && (!('eventResponses' in request.resource.data)
              || (request.resource.data.eventResponses is map
                  && request.resource.data.eventResponses.size() <= 60));
        allow update, delete: if isAdmin();
      }

      // ------------------------------------------------------------- media
      // Photo/video LINKS added by the customer (or admin). Publicly
      // readable only while the wedding is published AND activated —
      // owners/admins always. eventId is optional: items attached to one
      // event show inside that event's card; items without one show in
      // the general gallery / videos sections.
      match /media/{mediaId} {
        allow read: if isAdmin() || isWeddingOwner(weddingId)
          || weddingPubliclyOpen(get(/databases/$(database)/documents/weddings/$(weddingId)).data);
        allow create: if (isAdmin() || isWeddingOwner(weddingId))
          && request.resource.data.keys().hasOnly(['type', 'url', 'caption', 'createdAt', 'eventId'])
          && request.resource.data.type in ['photo', 'video']
          && request.resource.data.url is string
          && request.resource.data.url.size() >= 8
          && request.resource.data.url.size() <= 1000
          && request.resource.data.url.matches('^https?://.*')
          && request.resource.data.caption is string
          && request.resource.data.caption.size() <= 140
          && (!('eventId' in request.resource.data)
              || (request.resource.data.eventId is string
                  && request.resource.data.eventId.size() <= 60));
        allow update: if false;
        allow delete: if isAdmin() || isWeddingOwner(weddingId);
      }
    }

    // -------------------------------------------------------- subscriptions
    // Read: the subscriber (their dashboard) or an admin.
    // Write: ADMIN ONLY — created in the console / by a trusted process
    // after a plan payment is confirmed. The website can never write one.
    match /subscriptions/{subId} {
      allow read: if isAdmin()
        || (isSignedIn() && resource.data.userId == request.auth.uid);
      allow write: if isAdmin();
    }

    // -------------------------------------------------------- plan requests
    // A customer asking to buy/renew a plan. They can create and read
    // their own; only an admin can change status or delete.
    match /planRequests/{reqId} {
      allow read: if isAdmin()
        || (isSignedIn() && resource.data.userId == request.auth.uid);
      allow create: if isSignedIn()
        && request.resource.data.keys().hasOnly(
             ['userId', 'email', 'plan', 'price', 'planId', 'durationDays',
              'mediaLimit', 'status', 'createdAt'])
        && request.resource.data.userId == request.auth.uid
        && request.resource.data.plan is string
        && request.resource.data.plan.size() <= 60
        && request.resource.data.status == 'requested'
        && (!('price' in request.resource.data)
            || (request.resource.data.price is int && request.resource.data.price >= 0))
        && (!('planId' in request.resource.data)
            || (request.resource.data.planId is string && request.resource.data.planId.size() <= 40))
        && (!('durationDays' in request.resource.data)
            || request.resource.data.durationDays == null
            || (request.resource.data.durationDays is int && request.resource.data.durationDays >= 0))
        && (!('mediaLimit' in request.resource.data)
            || request.resource.data.mediaLimit == null
            || (request.resource.data.mediaLimit is int && request.resource.data.mediaLimit >= 0));
      allow update, delete: if isAdmin();
    }

    // ------------------------------------------------------ support tickets
    // Contact-form enquiries. Anyone may open one; readable by the sender
    // (when signed in) or an admin; only an admin can close/delete.
    match /supportTickets/{ticketId} {
      allow read: if isAdmin()
        || (isSignedIn() && resource.data.email == request.auth.token.email);
      allow create: if request.resource.data.keys().hasOnly(
            ['name', 'email', 'phone', 'subject', 'message', 'status', 'userId', 'createdAt'])
        && request.resource.data.name is string
        && request.resource.data.name.size() >= 1
        && request.resource.data.name.size() <= 80
        && request.resource.data.email is string
        && request.resource.data.email.size() >= 3
        && request.resource.data.email.size() <= 120
        && request.resource.data.phone is string
        && request.resource.data.phone.size() <= 20
        && request.resource.data.subject is string
        && request.resource.data.subject.size() <= 80
        && request.resource.data.message is string
        && request.resource.data.message.size() >= 1
        && request.resource.data.message.size() <= 1000
        && request.resource.data.status == 'open'
        && (!('userId' in request.resource.data)
            || request.resource.data.userId == null
            || (request.auth != null && request.resource.data.userId == request.auth.uid));
      allow update, delete: if isAdmin();
    }

    // --------------------------------------------------------------- admins
    // Managed only from the Firebase console. Never client-readable.
    match /admins/{uid} {
      allow read, write: if false;
    }

    // Deny everything else.
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

> **Note on the sample invitation:** the Sai & Priya sample's RSVPs live under
> `weddings/sai-priya/guests`. That wedding document has no `ownerId`, so with
> these rules only an **admin** can read its responses (from the Admin panel's
> Weddings list / Firestore console). Customer weddings always carry an
> `ownerId`, so couples see their own RSVPs in their Dashboard.

### 3c. Enable Email/Password login

Authentication → **Sign-in method** → enable **Email/Password**.
(Without this, the Register/Login buttons return
"operation-not-allowed" — the page shows that message honestly.)

### 3d. Make yourself the admin

The Admin panel is a two-part setup — do **both** parts:

1. **See the panel (this file):** `index.html` has a constant near the top of
   the Firebase script — `ADMIN_EMAILS = ["gantaramakrishnasai@gmail.com"]`.
   Change it if you want a different admin email. This only shows/hides the
   Admin menu in the page; it is **not** security.
2. **Real access (Firestore rules):** the rules in Step 3b treat a user as
   admin only if they have the `admin: true` custom claim **or** a document
   at `admins/{uid}`. Easiest way without code:
   - Register/login once on the website with the admin email.
   - Firebase console → **Authentication → Users** → copy that user's **UID**.
   - **Firestore Database → admins** collection → **Add document** with
     **Document ID = the UID** (fields can be just `role: "admin"`).
   - Log out and back in on the website — the Admin panel now loads real data.
   (Alternative: set the custom claim with the Firebase Admin SDK from a
   trusted server/Cloud Function — `setCustomUserClaims(uid, {admin:true})`.)

Until part 2 is done, the panel opens but Firestore will refuse the admin
reads with "permission denied" — the panel says so honestly.

**The plans (final pricing):**

Plans have **no names** — they are sold and shown only by price +
duration:

| Price (one-time) | Website stays live | Photos + videos (by link) |
|---|---|---|
| ₹599 | 29 days | 5 |
| ₹999 | 59 days | 12 |
| ₹1,999 | **Lifetime** — never expires | 22 |

The 29- and 59-day plans are counted from the activation date and can be
**renewed** any time before they expire (renewing = creating a fresh
subscription, below). Only the ₹1,999 plan is a lifetime plan. (Old
subscriptions created with the former names — Basic/Premium/Royal — keep
working: the page resolves them to the same plans automatically.)

**How plans/subscriptions work:** a customer sends a plan request from their
Dashboard (stored in `planRequests`, with `plan`, `planId`, `price`,
`durationDays` and `mediaLimit` already filled in). You confirm payment with
them personally (UPI/bank/payment link), then create the subscription
yourself in Firestore: `subscriptions` → Add document with fields:

- `userId` (their uid) and `email`
- `plan` — the price/duration label: `₹599 · 29 days`, `₹999 · 59 days`
  or `₹1,999 · Lifetime` — and `amount` (599 / 999 / 1999)
- `status: "active"` and `createdAt` (timestamp — the activation moment)
- `durationDays`: `29` (₹599 plan), `59` (₹999 plan), or `null` (₹1,999 plan)
- `mediaLimit`: `5` (₹599 plan), `12` (₹999 plan), or `22` (₹1,999 plan)
- `expiresAt`: a timestamp = `createdAt` **+ durationDays** for the ₹599
  and ₹999 plans; for the ₹1,999 plan set `expiresAt` to `null` **and**
  add `lifetime: true`. (The Admin panel's Subscriptions tab shows this as
  the "Expires" column — "♾ Lifetime" for the ₹1,999 plan — and the customer's Dashboard
  shows the same date. If you forget `expiresAt`, the page computes it from
  `createdAt` + the plan's duration, so set `createdAt` correctly.)

It then appears in their Dashboard ("My Plan") and in the Admin revenue
total. The customer's **media limit** follows their active subscription; a
customer with **no** subscription gets the entry limit of **5** — the media
panel says so openly, it is never silently unlimited.

## Wedding events — the 25-ceremony library + custom events

Every wedding website can carry a full programme of ceremonies — there is
**no limit** on the number of events. Couples build the programme in the
Dashboard (**My Weddings → Edit → Wedding events & ceremonies**):

- **Preset picker:** each event starts with a dropdown of the built-in
  library, grouped as *Pre-wedding ceremonies* (Engagement / Ring Ceremony,
  Roka / Nischitartham, Mehndi, Haldi, Sangeet, Cocktail Party, Welcome
  Dinner, Bridal Shower), *Telugu wedding ceremonies* (Pellikuthuru,
  Pellikoduku, Mangala Snanam, Ganesh Puja, Kashi Yatra, Jeelakarra
  Bellam, Talambralu, Wedding Muhurtham) and *Wedding & post-wedding
  events* (Baraat, Wedding Reception, Vidaai, Grihapravesham,
  Satyanarayana Swamy Vratham, Post-Wedding Lunch, Family Meet & Greet,
  Honeymoon Send-off). Picking a preset fills in the English name, the
  Telugu name and both descriptions — all still editable.
- **Custom Event:** the last option in the same dropdown — for anything
  else (Tamil, Kannada, North Indian, Muslim, Christian or family
  traditions). Type the names and descriptions yourself.
- **Per event:** name (English + Telugu), description (English + Telugu),
  date, start time, end time, venue, Google Maps link, a separate
  invitation **image by link**, a **dress code**, an **event-specific
  RSVP** on/off switch, and its own **photo gallery** (attach photo/video
  links to the event in the Media panel — they render inside that event's
  card on the public page).

**On the public page** (`#w/<slug>`) each event is a card with its image,
name and description in the chosen language (the **English / తెలుగు**
toggle at the top switches event names and descriptions), date and
start–end time, venue with a Maps button, and the dress code. Events with
their own RSVP switched on appear as extra rows in the RSVP form ("Which
events will you attend?") — the guest's per-event answers are stored with
their RSVP (`eventResponses`), and the Dashboard **RSVP Manager** shows
per-event attending / maybe / can't-make-it counts and adds one CSV column
per event. Events saved before this feature existed keep working (their
single date/time is split into date + start time automatically) and
default to per-event RSVP **on** — switch any of them off in the editor.

**Admin — All Events:** the Admin panel has an **All Events** tab listing
every event on every website (wedding, owner, event name, date/time, RSVP
on/off) with a **Remove** button per event for moderation. The per-wedding
**Manage** view (media moderation, publish/unpublish) is unchanged.

**How events are stored:** as an `events` **array on the wedding
document** (`weddings/{id}.events[]`), each item with a stable `id`.
Removing an event (owner in the editor, or admin in All Events) rewrites
the array without that item — the Step 3b rules already cover this as a
normal wedding update by the owner or an admin, so no extra rule is
needed for events themselves. (The rules did gain two optional fields:
`eventResponses` on RSVP documents and `eventId` on media documents —
re-publish the rules from `firestore.rules` so both are accepted.)

## Frame & Colours customiser — premium frames, palettes & custom colours

Every couple can restyle their invitation in **Dashboard → Edit wedding →
🎨 Frame & Colours**:

- **22 pre-designed premium frames** (plus *Classic — No Frame*), in
  four picker groups:
  - **📸 Realistic Frames** — six **photorealistic frame artworks**,
    generated to look like real premium printed invitation cards
    (gold foil, velvet, silk zari and fresh-flower textures). Each
    artwork is a full frame with a **clean, plain centre**: choosing one
    places the artwork behind the invitation hero, so the couple's
    names, date and countdown sit on the clean centre — exactly like
    text printed on the real card. The chosen palette still drives the
    headings, countdown, buttons and accents around it, and a thin
    accent page border in the palette colour frames the page.
    **Real Gold Temple Arch** (embossed gold gopuram arch, temple bells
    & mango-leaf toranam on ivory), **Real Maroon Velvet** (deep maroon
    velvet border, antique-gold baroque filigree), **Real Marigold &
    Jasmine** (fresh marigold & jasmine garlands with mango leaves),
    **Real Peacock Royal** (peacock feathers on deep teal & gold),
    **Real Ivory Roses** (ivory & blush roses with gold-leaf sprigs) and
    **Real Royal Red Zari** (crimson silk-zari border, gold paisleys).
    The artworks are embedded in the page (WebP, ~60–80 KB each), so
    they work offline from the single file just like the Divine art.
  - **Premium Frames** — **Royal Gold Arch** (double gold page frame,
    scroll corners, palace-arch crest), **Floral Arch** (marigold &
    jasmine corners, flower-garland crest), **Temple Gopuram** (gopuram
    tower crest, kolam-dot corners), **Peacock Feather**, **Palace
    Jharokha** (pointed Mughal arch, jaali lattice strip), **Modern
    Minimal Line** (one fine line, corner ticks) and **Bride & Groom
    3D** — a generated premium 3D-style bride & groom portrait (embedded
    in the page, burgundy/gold Telugu couple under a temple arch) shown
    in a floating gold arch frame with layered shadows and a
    light-sweep shine in the hero, above the countdown.
  - **Signature Styles** — original CSS/SVG recreations of classic
    invitation looks (built from style references the owner supplied;
    the reference photos themselves are *not* used in the site):
    **Ivory Temple Arch** (gold temple arch + toranam garland on soft
    ivory, sage-leaf corners; try the *Ivory & Sage* palette),
    **Royal Maroon Scroll** (hanging velvet scroll with tassels and a
    sunburst monogram crest), **Temple Pillars Mandapam** (twin carved
    temple pillars, hanging lamps, garland crest; *Temple Bronze &
    Gold* palette), **Midnight Peacock Velvet** (deep velvet maroon,
    antique-gold peacocks, round medallion crest), **Temple Mandapam
    Sunset** (temple-bells crest over a garland canopy, warm sunset
    gold; *Sunset Temple Gold* palette) and **Jasmine Garland Shrine**
    (jasmine strand frame with roses and a tiny shrine crest).
  - **🕉 Hindu Divine** — deity frames with **original generated
    devotional artwork** embedded in the page (temple-painting style,
    burgundy & gold, no text in the art): **Venkateswara Kalyanam**
    (Lord Balaji with Sridevi & Bhudevi, shanku–chakra corners, namam
    crest), **Shiva Kalyanam** (Shiva–Parvati divine wedding, trishul &
    crescent crest; *Kailasa Slate & Gold* palette) and **Ganapati
    Vinayaka** (Lord Ganesha with modak & lotus, lotus corners — the
    first blessing of the wedding). On the public page the artwork
    appears in a floating gold temple-arch card in the hero, under the
    frame's crest. Couples pick the frame that suits their family's
    tradition; every other frame stays exactly as before.
- **12 colour palettes**: Burgundy & Gold, Royal Red, Emerald & Gold,
  Royal Blue, Blush Pink & Rose Gold, Royal Purple, Peacock Teal,
  Ivory & Gold, Ivory & Sage, Temple Bronze & Gold, Sunset Temple Gold,
  Kailasa Slate & Gold — **plus a custom colour picker** (primary +
  accent). Picking a custom colour switches the palette to *Custom
  colours*.
- The section shows **visual mini-previews** of every frame and a **live
  phone-shaped preview** of the couple's own invitation (their names,
  date, venue, first event) that updates as they tap frames, palettes
  and colours.
- On the **public invitation** (`#w/<slug>`) the saved frame + colours
  apply to the whole page: the fixed page frame with corner ornaments,
  the hero crest, and the palette driving headings, countdown, buttons,
  event cards and the venue box (via CSS variables — the CSS/SVG frames
  stay light on a phone). For a **Realistic** frame the hero itself is
  framed by the artwork image (names & details over its clean centre)
  and the palette colours everything around it.
- **Storage:** one optional field on the wedding document —
  `theme: { frameId, paletteId, customPrimary, customAccent }`
  (`customPrimary`/`customAccent` are only set when `paletteId` is
  `'custom'`). The Step 3b rules validate its shape (ids ≤ 40 chars,
  custom colours empty or `#rrggbb`) — **re-publish the rules from
  `firestore.rules`** after this update so themed saves are accepted.
- Weddings with **no theme saved keep the classic burgundy & gold look,
  unchanged** — the sample invitation is untouched too.
- **Admin** sees the chosen frame + colours in **Admin → Weddings →
  Manage** (view-only; the couple changes it in their editor — an admin
  *could* write the same `theme` field, the rules allow admin updates,
  but there is deliberately no admin editing UI for it).

## Photos & videos by link (customers) + moderation (admin)

**Customers** add media per wedding — no file uploads, just links:

1. Login → **Dashboard** → find the wedding under *My Weddings* → **Media**.
2. Paste a link, pick *Photo* / *Video* (or leave *Auto-detect*), add an
   optional caption, and press **Add to gallery**. Items appear on the
   public invitation page (`#w/<slug>`) in the order they were added —
   photos in the *Gallery* grid, videos in the *Videos* section.
3. Optionally **attach the item to one event** (the *Attach to an event*
   dropdown lists the wedding's events): attached photos/videos appear
   inside that event's card on the public page instead of the general
   gallery. Items with no event chosen go to the general Gallery / Videos
   sections.
4. Remove any item with its **Remove** button. Changes are instant.

**Plan media limits:** photos + videos **combined** are limited by the
customer's active plan — **₹599 plan: 5 · ₹999 plan: 12 · ₹1,999 plan: 22** (no active
plan = the entry limit of 5). The media panel always shows "used X of Y";
when the limit is reached, adding is blocked with a clear message ("Your
plan allows N photos/videos — upgrade for more"). The check runs in the
dashboard before writing (Firestore rules validate each item's fields but
cannot count documents, so the count lives in the page). **Admins are not
limited:** in the Manage view the count is shown against the owner's plan
limit for visibility, and the admin add form is an explicit override.

**Supported links**

- **Photos:** any direct image URL (`https://…/photo.jpg`), or a
  **Google Drive** share link (`drive.google.com/file/d/…/view`) — Drive
  photo links are converted automatically to Google's thumbnail form so
  the picture displays. (The older `uc?export=view` form often returns an
  HTML page instead of the image, which made Drive photos silently not
  appear; links saved in that form earlier are converted on display too,
  so old galleries heal themselves.) The Drive file itself must be
  shared as "anyone with the link can view", or no website can show it.
- **Videos:** **YouTube** (watch, `youtu.be`, Shorts), **Vimeo**,
  **Google Drive** video links (played through the Drive preview player),
  or a direct **.mp4/.webm/.mov** file link.
- ⚠️ **Google Photos share links cannot be embedded** by any website
  (Google blocks hotlinking) — put the photo in Google Drive and share it
  from there, or use a direct image link instead. A broken photo link
  simply hides itself on the page; nothing else breaks.
- Only `http://` / `https://` links are accepted — in the page **and** in
  the Firestore rules — so `javascript:` and other unsafe links are
  rejected twice over. Captions are always shown as plain text (escaped),
  never as HTML.

**If photos/videos don't appear on the invitation page,** check in this
order: (1) the wedding is **Published** *and* its subdomain is
**Activated** (see below) — media is only public then; (2) the
**Firestore rules from Step 3b are the ones actually published** in the
Firebase console — if the database is still on the starter test-mode
rules (or an older copy), media reads are denied; the page now says so
(it retries once, then shows a "could not be loaded — tap to retry" note
in the gallery instead of failing silently, and the exact error is in
the browser console); (3) for Drive items, the file's sharing is
"anyone with the link".

**Admins** control every website from **Admin → Weddings → Manage** (next
to each wedding): see the owner, their plan, the publish state, and every
photo/video link on that site — **Remove** moderates an item instantly,
and **Publish / Unpublish** flips the whole website live or offline
(the same buttons also sit in the Weddings table). The real permission
comes from the Step 3b rules (admin claim or `admins/{uid}` doc), not
from the buttons being visible.

## Sharing on WhatsApp (link previews with photo)

Every public wedding page (`#w/<slug>`) and the dashboard have **Share on
WhatsApp** buttons (prefilled Telugu + English message with the couple's
names, date and link, sent via `wa.me`), plus a **Copy link** button on the
public page and on each Dashboard wedding card. The sample Sai & Priya
invitation has its own WhatsApp share button too.

**How the photo preview works — read this once:** WhatsApp builds the
preview card (photo + title) from the **Open Graph tags of the hosted
page**, and its crawler does **not** run JavaScript. Two consequences:

- The photo embedded inside `index.html` (a `data:` URI) works **in the
  page**, but it can **never** appear in a WhatsApp preview — previews need
  `og:image` to be a real, absolute `https://` URL. That is why this ZIP
  includes **`og-cover.jpg`**: upload it to the repo root, next to
  `index.html`. The page's `og:image` already points at
  `https://pellisandadi.in/og-cover.jpg`.
- **The tags already point at the real domain:** `og:image` /
  `twitter:image` are `https://pellisandadi.in/og-cover.jpg` and `og:url`
  is `https://pellisandadi.in/`. They start working as previews as soon as
  the Step 2b custom domain is live. If you ever move the site to a
  different domain, update those three lines in the `<head>` of
  `index.html` to match.

For each couple's own page, the site also updates the Open Graph tags and
the browser title from the loaded wedding data (couple names, date, venue —
and their first gallery photo as `og:image` when it is a direct image
link). That helps browser tabs and JS-aware crawlers; WhatsApp itself will
still show the homepage's static tags above, because of the no-JavaScript
rule. (True per-couple WhatsApp previews would need a separate hosted HTML
page per wedding — e.g. a tiny Cloud Function — which is outside this
single-file site.)

## Subdomain activation — manual, live within 2–3 hours

A couple's chosen subdomain (e.g. `priya-sai.pellisandadi.in`) does
**not** go live the moment they create it. It starts as **Pending
activation**, and a member of the Pelli Sandadi team activates it
manually after a few checks. The promise shown to customers and guests
is: **"live within 2–3 hours."**

**What the customer sees**

- Creating a wedding shows: the address is *pending activation* and will
  be activated within 2–3 hours; they can keep editing, adding photos,
  videos and events, and should also **Publish** the site.
- Their Dashboard card shows the status at all times — ⏳ *Activation
  pending* (with the 2–3 hour promise), ✅ *Activated*, or ❌ *Activation
  rejected* with the reason and a note to contact support. The WhatsApp
  share button on the card unlocks only after activation.
- Anyone opening the invitation link while it is pending sees a friendly
  page: *"⏳ Invitation being activated — <Couple Names>'s wedding
  website is being activated by our team — it will be live within 2–3
  hours. Please check back soon!"* Only the couple's names are shown —
  no dates, venue or other details — because the wedding document itself
  stays locked until activation. The couple themselves can preview the
  full site anytime (it carries a "Pending activation — only you can see
  this preview" note).

**What the admin does (you)**

1. Open **Admin → Activations**. Every pending subdomain is listed with
   the couple, owner, plan and any plan request.
2. Click **Review & activate** and work through the on-screen checklist:
   couple details complete · plan confirmed · content (events/photos/
   videos) checked · subdomain spelling confirmed.
3. **Activate subdomain** (enabled only when all four boxes are ticked)
   — the link works for guests from that moment (the couple must also
   have Published the site). Or type a **reason** and **Reject** — the
   couple sees that reason in their Dashboard.
4. Activation is recorded on the wedding (`status`, `activatedAt`,
   `activatedBy`) and mirrored to `domains/{slug}`. Only an admin can do
   this: the Firestore rules freeze the `status` field for owners, so a
   customer cannot activate their own site by editing data.

**Notes**

- Weddings created before this workflow have no `status` field and are
  treated as **active** — existing published sites keep working.
- For activation to work, the **Step 3b rules must be re-published**
  after updating `index.html` (they carry the status checks).
- If a couple changes their subdomain in Edit, the new address follows
  the wedding's current status (an already-active site stays active; a
  pending one stays pending).

## Security checklist — do these once (important)

The database was used in open/test mode during development. Work through
this list before sharing the site publicly:

- [ ] **Publish the Firestore rules** (Step 3b / the `firestore.rules` file
      in this ZIP). Until you do, anyone can read/write the database. After
      publishing, access is owner-only + published-only, exactly as the
      rules describe.
- [ ] **Enable Email/Password** in Authentication → Sign-in method (Step 3c),
      so Register/Login work and dashboards are tied to real accounts.
- [ ] **Set up the admin properly (Step 3d):** keep or change `ADMIN_EMAILS`
      at the top of the Firebase script in `index.html`, AND create the
      `admins/{your-uid}` document (or `admin: true` custom claim). The
      email list alone is only a menu switch — the rules are the real lock.
- [ ] **Delete the 3 labelled verification-test documents** created while
      the site was being tested (Firestore console):
      - `supportTickets/KEDBIJiYMEySSX5oEpkj`
      - `weddings/sai-priya/guests/sai-priya_9876543210`
      - `weddings/1Cn7pInBtjjvHa44NHpA`
- [ ] **Storage:** the site does not upload files today, so leave Storage
      off. If you enable it later, paste the included `storage.rules`
      (owner-only uploads, public reads only for published weddings).
- [ ] Remember: subscriptions are created **only by the admin** after a
      real payment is confirmed (Step 3d). The website itself can never
      mark anything paid — that is deliberate.
- The Firebase `apiKey` inside `index.html` is a public project identifier
  (normal for web apps). Your protection is the rules above, not hiding
  the key — never paste any *service-account* key or password into the site.

## Step 4 — Test it

1. Open your GitHub Pages URL.
2. Scroll to the sample invitation and send a test RSVP.
3. In the Firebase console → Firestore Database you should see:
   `weddings → sai-priya → guests → sai-priya_<your phone digits>`.
4. Send the contact form once → a document appears in `supportTickets`.
5. Register a new account from the **Login** button → a user appears in
   Authentication → Users, and a profile in `users`.
6. After login, open **Dashboard**: create a wedding (try the slug check —
   `sai-priya` style names get taken fast), edit it, add ceremonies,
   **Publish** it, then open its preview link (`#w/<your-slug>`), send an
   RSVP there, and see it in the Dashboard's RSVP Manager (with CSV export).
6b. Events: in the editor, pick **Haldi** from the preset dropdown — the
   Telugu name and descriptions fill themselves. Add a **Custom Event**
   too, give one event a dress code and an image link, and save. On the
   public page both events show as cards; switch the **తెలుగు** toggle and
   the Haldi card shows its Telugu name/description. In the RSVP form,
   answer the per-event rows and submit — the RSVP Manager now shows
   per-event counts. Finally, in **Admin → All Events**, remove the custom
   event and confirm it disappears from the list (and from the public page
   after a refresh).
7. Login with the admin account (after Step 3d) → **Admin**: check the stats,
   close a test ticket, and confirm the ticket status changes.
7b. Activation: the wedding you created in step 6 starts **pending** —
   open its link in a private/incognito window: you should see the
   "⏳ Invitation being activated … live within 2–3 hours" page with the
   couple's names (and nothing else). In **Admin → Activations**, open
   the request, tick all four checklist items, and **Activate**. Reload
   the incognito link — the full invitation now loads (it must also be
   Published). Back in Activations, test **Reject** on another request
   with a reason, and confirm the reason shows on the customer's
   Dashboard card.
8. Media: in the Dashboard open your test wedding → **Media** → add a
   YouTube link and a photo link → open the public page (`#w/<your-slug>`,
   published + activated) and confirm the video plays and the photo shows in the
   gallery. Also add a **Google Drive photo link** (file shared as
   "anyone with the link") — it must show in the gallery too, and a photo
   attached to an event must appear inside that event's card. Then in **Admin → Weddings → Manage**, remove the photo and
   confirm it disappears from the public page after a refresh.
9. Media limit: with no active subscription the panel shows the entry
   limit (5). Add items up to 5 — the 6th must be blocked with the
   "Your plan allows 5 photos/videos" message. In **Admin → Manage** the
   same wedding shows "N of 5", and the admin add form still works
   (override).
10. Sharing: on the public page, tap **Share on WhatsApp** — WhatsApp
    should open with the couple's names, date and link prefilled — and
    **Copy link**, then paste somewhere to confirm the URL. On the
    Dashboard card, use its **WhatsApp** and **Copy link** buttons the
    same way. After deploying, paste your Pages URL into a WhatsApp chat
    to yourself and confirm the preview shows the `og-cover.jpg` photo.
10b. Frame & Colours: in the editor, pick the **Peacock Feather** frame
    and the **Emerald & Gold** palette — the phone preview must update
    instantly. Save, open the public page: a peacock frame with emerald
    headings should surround the invitation. Re-open the editor, choose
    **Bride & Groom 3D**, drag a custom primary colour, save again — the
    public hero must show the 3D couple portrait in its gold arch and
    your colour on the headings. A wedding where you never open the
    customiser must look exactly as before.
10c. Signature & Divine frames: in the editor, the frame picker is
    grouped — *Premium Frames*, *Signature Styles*, *🕉 Hindu Divine*.
    Pick **Temple Mandapam Sunset**: the phone preview must show the
    temple-bells crest and the garland-dot frame. Then pick
    **Venkateswara Kalyanam** (under Hindu Divine): the preview must
    show the Lord Balaji artwork in a gold arch card under the namam
    crest. Save and open the public page — the same artwork and frame
    must surround the invitation. Repeat with **Shiva Kalyanam** and
    **Ganapati Vinayaka** if you like; each has its own artwork.
10d. Realistic frames: in the editor, the frame picker's first group is
    *📸 Realistic Frames* and each card shows the actual frame photo.
    Pick **Real Gold Temple Arch**: the phone preview must show the
    gold temple-arch artwork with your names printed on its clean
    centre. Save and open the public page — the hero must sit inside
    the same realistic frame, with your palette colouring the headings
    and countdown. Try **Real Marigold & Jasmine** and **Real Peacock
    Royal** the same way.

## Notes

- The Sai & Priya invitation content (names, events, gallery) is baked into
  `index.html` as the live sample — edit the text directly in the file to
  change it. The wedding date used by the countdown is
  **12 Feb 2027, 10:30 AM IST** (search the file for `2027-02-12`).
- If a form ever shows "Firebase blocked this request (permission denied)",
  it means the Step 3b rules have not been published yet — the page never
  shows a fake success.
- The Firebase `apiKey` in the file is a public project identifier (normal
  for web apps); your data is protected by the security rules above, not by
  hiding the key.

© Pelli Sandadi · by Ganta Solutions
