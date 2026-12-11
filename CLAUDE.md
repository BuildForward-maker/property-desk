# CLAUDE.md

PropertyIQ — a single-file research and tracking tool for a Bengaluru property
search. The entire app is `index.html` (~2,600 lines).

**The product is PropertyIQ. The repo, the file and the storage key are
not.** `LSKEY` is still `propertydesk:` and must stay: it is the localStorage
namespace every existing user's tracking, answers and checklist are keyed to,
and renaming it orphans their work on their own machine. Rename what a person
reads; leave what a browser reads alone.

## How to work in this repo

These come before everything below. Each one is here because it was broken
once, and each break cost a round that produced nothing.

### Never change the git remote

`origin` is shared with GitHub Desktop, which is how this repo is actually
pushed. Switching it to SSH to work around a missing credential broke that
setup, and the only thing it bought was a host-key prompt that the terminal
could not answer anyway. If a git operation fails on authentication, **that is
the end of the attempt**: say so and hand it back. Do not reach for SSH, a
token, a credential helper, or a second remote. `git remote set-url` is not a
tool available for fixing your own access.

### Never create a worktree, and do not try to escape the one you are in

**Worktrees are the app's choice, not yours, and this file cannot turn them
off.** A session is placed in `<repo>/.claude/worktrees/<name>` on a branch of
its own before your first turn, and the only thing that governs it is
Settings → Claude Code, which is the user's. An earlier version of this rule
read "never use worktrees", which was unenforceable: the worktree was removed
at the end of a round and the app had made a new one on the same branch by the
next message, so the rule read as broken through no fault of anything written
here. **If a worktree looks like the problem, say so and point at Settings.
Do not remove one to satisfy a rule in this file.**

What is yours:

- **Work in whatever checkout you are handed**, whether that is the worktree
  or `~/Desktop/PSP/property-desk`. Do not reach across into the other one.
- **Never create another.** No `git worktree add`, and no second checkout to
  work around anything.
- **Never remove the one you are in** unless the user asks for it in words.
  It ends the session mid-command, and it is almost never what they wanted.

**The branch is merged at the end of each round, by the user, in GitHub
Desktop.** That is how a session's commits reach `main` and then GitHub. So
the end of your job is a commit on the branch you were given and a sentence
saying what it is. Do not merge it yourself, do not delete it afterwards, and
do not treat a session branch as a problem to be cleaned up: it is merged and
then it costs nothing.

### Never push

**Commit only.** Pushing is done from GitHub Desktop, by hand, deliberately.
This also means: do not open pull requests, do not set an upstream, do not
delete remote branches, and do not run `git fetch` or `git ls-remote` to find
out what is on GitHub. Finish the work, commit it, say what the commit is, and
stop there.

A corollary learned the hard way: **a failed network command is not evidence
about the remote.** `git ls-remote` failing on host-key verification says
nothing about which branches exist, and it was read here as "nothing was
pushed" when in fact the branch had been pushed two minutes earlier. If you
cannot see the remote, say you cannot see it.

### Nothing but the app's own files is ever committed

**Baselines and scratch copies go in the scratchpad directory, never in the
repo root.** Comparing a round against `git show HEAD:index.html` means
writing that copy somewhere and serving it beside the working file, and the
obvious place is the easiest one to leave behind. The repo root is not that
place: this repo is served by GitHub Pages, so a stray `head-baseline.html`
is a second, stale copy of the whole app on the public site, one URL away.

Write it to the session's scratchpad, serve the scratchpad, and there is
nothing to remember to delete. `.gitignore` carries `head-baseline.html` and
`*-baseline.html` as the backstop, which is a net and not a licence: the rule
is that the file never goes there at all.

The same holds for anything else a round produces for itself — measurement
scripts, digest scripts, screenshots, notes. `index.html`, `data/`, `tools/`,
`CLAUDE.md`, `SETUP.md` and `README` are what this repo holds.

## Hard rules

These are not preferences. Breaking any of them breaks how the tool is used and
shared.

### 1. One self-contained file, plus data beside it

`index.html` is the whole app. Never split the *app* into separate `.js`,
`.css`, or ES-module files. Markup, styles, and scripts all stay inline in that
one file. New functionality goes into the existing `<style>` and `<script>`
blocks.

Large **data** may live in `data/` and be fetched on demand. `LOCALITIES` was
~370KB of a 780KB file and none of it was needed to render the first screen, so
it now loads from `data/localities.app.json` the first time somebody searches.

**No further data may be inlined above ~100KB.** Anything larger goes in
`data/` and loads lazily. Three conditions on any such split:

- the app must still boot and be useful with the fetch failing
- the failure must be stated in the UI, not swallowed
- `AREAS`, `SOC` and the metro tables stay inline — they are needed immediately

Note the consequence for rule 2: opened straight from the filesystem, a browser
will not `fetch()` a sibling file, so a `file://` open gets the app minus the
lazy data. That is why the fallback has to be real rather than theoretical.

### 2. No build tools

No npm, no `package.json`, no webpack, vite, rollup, esbuild, TypeScript, JSX, or
any other bundler or transpiler. The file must run by double-clicking it or
opening it from a `file://` URL. Write plain browser-ready HTML, CSS, and
JavaScript only.

### 3. Three external scripts, and no more

The Supabase client from jsdelivr:

```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
```

Leaflet, by the exception in rule 4. And **one analytics tag**, injected by
`startAnalytics()` rather than written into the head, so that empty constants
mean no tag at all. (Google Fonts stylesheets are also loaded and are fine to
keep.) Do not add other libraries, frameworks or CDN scripts without being
asked.

`ANALYTICS_SRC` and `ANALYTICS_SITE` sit beside `SB_URL`. Both empty is a
supported state and is what ships until they are filled; a `file://` open
never loads the tag whatever they say, because a page opened from the
filesystem has no business calling anything.

**`logEvent()` is the only caller of the vendor's function**, so there is
exactly one place to read to know what leaves the page. It is not called
`track`: `track` is the tracked-properties store, and naming the function that
collided and took the whole script down with it, which is rule "grep before
naming" doing its job the hard way. It cannot throw: no
constants, a blocked script or an ad blocker all leave it a no-op. Props are
filtered to strings and numbers, and **every value is written by hand at the
call site**; nothing is ever read off a record, which is the mechanical
reason no event can carry a name, an email or a flat.

Eight events, and the list in the privacy article has to stay equal to the
list in the code:

    section view        {section}   which of the five
    intake started
    question completed  {n}         the number, never the answer
    intake finished
    lock sheet shown    {lock}      the kind of lock, never the flat
    sign-in started
    sign-in completed               only when a link was just followed,
    sign-in failed                  read off the URL before Supabase
                                    cleans it, so a stored session on an
                                    ordinary load does not count as one
    feedback sent       {rating,section}   never the body

**Adding an event means editing the privacy article in the same commit.** The
article names the events and claims the list is complete; an event that is
not in it makes that a lie.

### 4. Maps: Leaflet + a keyless basemap

For maps, use Leaflet with a keyless raster basemap (currently Esri World Light
Gray Canvas + Reference labels). Never Google Maps, CARTO, or Stadia — all now
require an API key or billing account.

Leaflet's CSS and JS may be loaded from a CDN as an exception to rule 3.

### 5. Two public constants, and the hash still works

`SB_URL` and `SB_KEY` sit at the top of the script and name the backend this
copy talks to. **The anon key belongs there.** It is designed to sit in a web
page, it is not an admin key, and since rule 8 the policies behind it check
membership rather than `using (true)` — publishing it was unsafe before that
and is safe now. They are set, to project `xhzdnetooocjqumqjvun`, and that is
what makes the bare domain show a sign-in screen instead of dropping a visitor
into local mode. Emptying them restores the older behaviour exactly.

**Decode any key before committing it.** The middle segment must read
`"role":"anon"` and its `ref` must match the project ref in `SB_URL`. That one
check is the whole difference between publishing a public key and leaking an
admin one.

**The `service_role` key is the opposite and must never appear in this file.**
It ignores every policy.

Config still travels inside a link as `#cfg=<base64 json>` with `{u, k, w, n}`,
and **a link beats the constants**, so every link already sent keeps working,
including one pointing at a different project. `CFGSRC` records which won:

    link   #cfg= in the hash or the query. writeCfgToUrl() keeps it in the
           address bar, because that address is the credential-shaped thing
           somebody was given.
    baked  the constants. The address bar is left alone — somebody who typed
           the bare domain keeps a bare domain, and the share link is built
           on demand in settings instead.
    none   neither, so there is no backend at all.

A baked config carries **no workspace**. Which one a person belongs to is not
knowable until they have signed in, so `CFG.w` is empty until
`enterWorkspace()` adopts their first membership or creates one.

**Opened as a file there is no gate**, whatever the constants say. A magic
link has to come back to an address Supabase will redirect to and `file:///`
is not one, so a sign-in screen there could never complete. That case says so
and runs locally, which is rule 1 intact.

### 6. Local mode must keep working

`MODE` is `'local'` or `'shared'`. When no config is present, the Supabase library
fails to load, the connection check in `initSupabase()` throws, **or nobody is
signed in**, the app falls back to local mode and remains fully usable. Preserve
this. Every Supabase call must be guarded (`if(MODE!=='shared')return;`) and
wrapped so a failure degrades quietly instead of throwing.

Signing out is not a downgrade to a broken app, it is local mode. So is
declining to sign in at all. The sign-in screen's own exit says so in words:
"Browse without an account".

### 12. Admin is a condition, not a portal

One section in the same file, `AUTH.isAdmin`, read from `profiles.role` on
sign-in. A second portal means two codebases drifting apart, or a routing
split in a 780KB file.

**Be honest about what the hiding achieves: nothing.** This code ships to
every user and is readable in view-source. `AUTH.isAdmin` decides whether a
nav item is drawn and whether `goSection('admin')` is allowed through, and
that is all it decides. The protection is RLS: `is_admin()` and
`profiles_admin_read` run in the database, so a non-admin reading `profiles`
from the console gets their own row whatever they do in the UI. **Never build
anything here that depends on the UI being hidden.**

**There is no control that grants or revokes the role.** A button that makes
somebody an admin is a button that can be found and misused. Promotion is a
deliberate SQL statement. The People tab displays the role, it does not edit
it, and `saveProfile()` carries the existing role through its upsert so a
profile save cannot quietly demote anybody.

Three sub-tabs, built from the existing table, card, badge and callout
components. There is no admin design language and there must not be one.
Health says "Nothing looks wrong" in a sentence rather than showing four
zeros, because four zeros make a reader count them.

**Two things the schema does not have yet**, both rendered honestly rather
than faked:

- `feedback` has no read column, so "mark as read" is a list of ids in
  `desk_prefs` under `fb_read`. That is per workspace, not per row, and the
  one line that fixes it is in SETUP.md.
- `profiles` has no last-seen column, so that cell is a dash and the table
  says why underneath it. A derived "last seen" from the activity feed would
  have been a guess wearing a timestamp.

### 13. How a feature ships live but hidden

`AUTH.isAdmin` is the mechanism. One condition around the thing, deleted when
it goes public. **No flag system, no cohorts, no user-facing beta toggle.**

A toggle invites somebody to opt in, and somebody who opts in is braced for
roughness and forgives it. We want the confusion of a user meeting a rough
feature cold, because that confusion is the signal we are after, and a beta
label spends it. Ship it to admins, watch, fix, then delete the condition.

### 9. Browsing reads everything and saves nothing

Somebody should be able to judge the product before handing over an email, so
without an account the whole of Explore, Market, Listings, every detail panel,
the guide, all seven questions and the placard work fully. What an account
buys is the work surviving the tab, so the things that save are the things
that ask: tracking, the status and visit fields, notes, scores, target dates,
the legal checklist and Compare.

`requireAccount(line)` is the only gate, and `KEEP` holds one line per action
saying what would be kept. The control **stays visible and enabled-looking**:
a greyed-out button teaches nothing, and a wall in front of the product
teaches less. The tap is what explains the cost, once, in `#keep`, which is
registered `top:true` so it sits above a detail panel it was opened from and
Escape reaches it first.

**`canSave()` is `signedIn() || AUTH.state === 'off'`.** Where there is no
backend at all there is nothing to sign in to, and saving locally is the whole
product, so nothing is gated there. Gating it would be asking for an account
that cannot exist, against rule 6.

Every handler that writes returns **before mutating**, and the ones bound to a
form control re-render so the control snaps back. A guard placed after the
mutation would gate the save and keep the change on screen, which is the worst
of both.

**What is locked, in full.** Eleven call sites and three surfaces:

    track short status visit notes score target   the board and the panels
    checks                                        the legal checklist
    compare                                       Your activity > Compare
    export                                        the only lock in settings
    five                                          Explore's Your 5 tab
    placard areas|projects|locations              the four behind the first

**What is deliberately not locked, and why.** The whole of Market: three
sub-tabs, all ten metric sheets, the ranked 86 and Coming. That openness is
the evidence the product knows something, and taking it away takes away the
reason to sign up. Listings, Explore's Position and map, every detail panel,
the guide and all seven questions are open for the same reason. Export is the
one locked thing on that side, because it is a file somebody takes away.

**Explore's Your 5 keeps its tab**, with a small lock on the label, because
hiding it would hide what an account is for. `fiveLockCard()` fills the left
column; Position, the map and the rest of Explore sit beside it, so it is a
card in one column and not a wall. The button reads "Answer 7 questions"
before the questions and "Sign in to see your five" after, and the line under
it changes with it: "Takes four minutes" is true of the questions and not of
signing in.

**The top 20 is a tab of its own where Your 5 is locked**, and that is not
decoration. "Browse without answering" exists to hand somebody a working
product without the intake, so it cannot land them on a card asking them to
answer the questions they just declined. Signed out with no answers,
`skipIntake()` and `goSection('explore')` both land on `ranked`: the top 20
of 86 with `genericCard()` above it, and Your 5 one tap away with its lock.

One implementation, two homes. `fillGeneric20(host)` is called by
`renderGeneric20()` into `#gen20Pane` for the Ranked tab, and by
`renderYourFive()` into `#fivePane` for the signed-in-without-answers case,
where the Your 5 tab relabels itself "Ranked for everyone" and there is no
second tab beside it. Two controls for one column would be the duplication
the restructure exists to remove.

The glyph is sized to 13px in the tab. At its native 20px it made every
Explore mode one to two pixels taller, which the height sweep caught.

### The badge has three shapes and the third is empty

    browsing   --warn pill, "Browsing. Nothing is saved." + Sign in
    signed in  --good pill, "Saved to your account.", for eight seconds
    after      nothing at all
    failure    --risk pill, and it stays, because that one needs acting on

A permanent "you are signed in" is noise. `CONNTIMER` is cleared on every
`setConn` so two calls in quick succession cannot leave a stale pill behind.

### 11. The placard gives the first result and locks the rest

Answering all seven questions is free and so is the first answer, because a
locked screen that shows nothing teaches nothing about whether the product is
any good. The top card renders in full, as `fiveCard` rather than the smaller
`loccard`, so it carries the things that make a result worth having: the rank,
what the budget buys with its bar, the commute with its superlative, and the
risk callout if there is one. A `Best fit` badge sits above it.

The rest sit under `lockWrap()`: `blur(3.5px)` at `opacity:.5`, which leaves a
card you can see the shape of and cannot read, with `placardLocked()` centred
over them. Live hides four areas and four projects, investment hides two
locations, and the copy counts in words off the actual array rather than
being written out.

**The map takes the same cut.** Its pins carry the area name in a tooltip and
open the area on a tap, so a locked placard is passed `areas.slice(0,1)`.
Blurring four cards while naming them on the map above would be theatre.

**Answers survive, and so does the place in the flow.** The button writes
`placardback` and saves the intake before opening the gate; the magic link
reloads the page, and `boot()` reads the flag and reopens the intake at
`resultsStep()`. Somebody who signs in from the lock lands on the complete
placard, never on Home and never at question one. The flag is cleared on the
way in, including when they arrive signed in without finished answers.

### 10. The mobile number is asked after the shortlist, not at the gate

Optional at sign-up, and deliberately not promoted later to required. An
unverified field in a sign-up form is where people stop, and there is no SMS
provider yet, so asking at the gate would cost sign-ups to collect something
nothing can use. `renderMobAsk()` puts one line at the top of Your activity
once `shortlistCount() > 0`, there is no mobile on the profile, and it has not
already been asked. Dismissing it sets `mobasked` for good.

### 8. Membership, not the link

The anon key is still public in the hash, and that is now safe, because the
policies check membership rather than `using (true)`. The link names a
workspace; it does not grant it. A signed-in person who is not a member of the
workspace in the link is told so.

`AUTH.state` is the one place that decides what a person sees:

    off     no #cfg at all, so there is nothing to sign in to: local mode,
            no gate, the whole app. This is the file:// case and rule 1.
    out     there is a backend and nobody is signed in: local mode, and the
            ENTRY SCREEN, not a gate. Signing in is a sheet on top of it.
    new     signed in, profile not written: the profile screen
    in      signed in, profile saved, a member: the app, shared
    denied  signed in, not a member of this workspace: said plainly

Three things ride on this and must not be undone:

- **A code names a workspace. It is not a key, and there is no claim.** The
  one-time claim existed to carry pre-accounts rows across; that migration is
  done and it is gone, from the profile screen, from Settings and from the
  `wm_insert` policy. A workspace with no members is **unreachable rather
  than claimable**, and the only route in is an existing member adding you by
  email. Rows stranded in an empty workspace are recovered by a SQL insert,
  written down in SETUP.md, deliberately not by anything in the browser.

  **Two things make that true, and the UI is neither of them.** The anon key
  is public by design, so deleting a box changes nothing a console cannot
  still do: the guarantee is the `wm_insert` policy reading `is_member(w)`
  and nothing else. And the clause that let a stranger in was **also** the
  clause that let a new account bootstrap its first workspace, so dropping it
  alone would have stopped anybody ever signing up. Creation moved into
  `create_workspace()`, a definer function that generates the code itself, so
  there is nothing for a caller to choose.

  `WSNOSQL` is the interim. Until that SQL is run the function is absent, the
  client falls back to the old insert, and Settings says so rather than
  letting a half-applied change look finished.
- **Nobody is signed up on somebody else's behalf.** "Add by email" is a
  lookup. A miss says so and stops, because creating an account for a person
  who has not asked puts their address in a table they never agreed to.

  Sharing is a section of Settings now rather than two lines wedged under the
  profile: their email, Add, who currently has access with a Remove beside
  everyone but you, and one line saying they need their own account. **Who
  has access needs its own definer function** for the same reason the lookup
  does: `profiles_self` lets somebody read their own row and nobody else's,
  so a member can list the uuids in `workspace_members` and learn nothing
  about whose they are. `workspace_people(w)` answers only for a workspace
  the caller is already in, and the list says which of its three states it is
  in, including the one where the function is not in the database yet.
  The lookup is the `user_id_by_email` RPC, **not** a select on `profiles`:
  a policy letting any signed-in person read profiles by email would hand
  them every name and mobile in the table to find one uuid. The function is
  security definer and returns a uuid or null and nothing else. Its argument
  is named `email`, so the call is a single literal `rpc`; a schema that
  renames it breaks loudly here rather than quietly reporting that nobody has
  an account. Signed out the function answers `PGRST202`, which is correct —
  it is granted to `authenticated` only.
- **The magic link is implicit flow, deliberately.** PKCE keeps its verifier
  in the browser that asked, and people read email on their phone and work on
  a laptop. The cost is that the redirect comes back with `#access_token=` in
  the hash, which would overwrite `#cfg=`; `emailRedirectTo` therefore carries
  `?cfg=` in the query, `readCfg()` reads the hash first and the query second,
  and `writeCfgToUrl()` puts it back in the hash as soon as the session is in
  hand. The canonical link shape is unchanged.

### 7. `tools/` and `data/` are offline tooling, not app code

`tools/` holds one-time data-prep scripts, run by hand. They are never loaded by
`index.html` and never run at build time or page load — there is still no build
step. `data/` holds their inputs and outputs.

`data/geocache.json` **must be preserved.** It is the record of every Nominatim
query already made. The script reads it before requesting anything, so a re-run
costs zero requests for places already resolved. Nominatim forbids systematic
querying; deleting the cache means hitting them all over again. Misses are
cached too, deliberately — an unresolvable name should not be re-asked.

`tools/enrich.py` carries two safeguards worth knowing before editing it:

- `GEO_FIX` holds corrections for places Nominatim resolves to the right name
  in the wrong part of the city — Bengaluru has two Kothanurs and two Bagalurs.
  Each fix is candidate queries **plus the box the answer must land in**; a
  candidate outside the box is rejected and the run says so, so a manual
  override is a checked one rather than merely a hand-typed one. Where no query
  can satisfy the box, `anchor` adopts the coordinate of another real OSM
  locality in the same micro-market from `data/localities.json`. Never type a
  coordinate in from memory.
- A pin that **moves** invalidates everything derived from it. Drive times, the
  nearest station and the metro journey all describe wherever the old
  coordinate was, so a correction drops them rather than inheriting them, and
  `patch_index` removes a field that no longer has a value instead of leaving
  the previous one in place. The "never downgrade on a failed stage" rule still
  holds; this is the separate case.

`--areas=A,B` re-runs a named handful. It merges into `data/enrichment.json`
rather than replacing it, and leaves the Tier 2 set alone entirely: parent
areas are assigned by nearest-of-all-86, so re-deriving them from a subset
re-parents every locality to it.

Rules 1 and 2 are about the app. A `tools/` script is not a violation of either.

## Third-party services — swap plan

Current (all keyless, free, non-commercial):
- Tiles: Esri World Light Gray Canvas + Reference labels
- Geocoding: Nominatim, one-time offline enrichment only
- Routing: OSRM demo server, one-time offline enrichment only
- POIs: Overpass API (kumi.systems mirror), one-time only

RULE: none may be called from the browser at runtime. All results are
precomputed by `tools/enrich.py` and baked into `index.html` as plain data. This
keeps providers swappable and running costs zero.

BEFORE CHARGING MONEY: the OSRM demo server and Nominatim are non-commercial use
only. Self-host OSRM or move to a paid routing provider before taking payment.

Swapping tiles is a one-line change. Swapping geocoders means re-running
`tools/enrich.py`, not a migration.

Geocode results are cached in `data/geocache.json`. Read the cache first; never
re-query a place already resolved. Nominatim forbids systematic and bulk
querying, so the script must hit it once only. Misses are cached too, so
failures are not re-asked.

Offline data-prep tools live in `tools/` and are written in Python 3 (stdlib
only). The no-npm rule applies to the app; tools must not add any runtime
dependency to `index.html`.

## Data

Two arrays hold the domain data. Keep their shapes consistent when editing.

**One factor set, two weightings.** `W_PERSONAL` and `W_INVEST` draw on the
same registry and differ only in how heavily each factor counts. Both tables
are integers summing to exactly 100, so a buyer can add them up: where a
weight changes, redistribute in proportion and round by largest remainder
rather than leaving a table that displays as 99. A factor
present in one score and missing from the other is the bug that produced the
pipeline asymmetry, so do not reintroduce one without a reason that survives
the question "does the other buyer really not care about this?".

A self-use buyer sells one day, so price growth and liquidity are theirs too.
An investor's exit **is** a self-use buyer, so infrastructure and liveability
are their demand engine rather than a side issue. Only two factors are
genuinely one-sided: the investor has no `commute` (they do not live there,
and `tech` carries that weight instead, at 13% against 8%), and the resident
has no `sweet` (budget fit asks their version of the question).

Both tables carry **current infrastructure alongside future pipeline**, and
they must stay paired. Pipeline can only ever reward places that *lack*
infrastructure, so a table with pipeline and no counterweight structurally
penalises mature areas. `infraNow` is the mirror term — what runs here today,
scored on the same curve from the same project rows plus the operational metro
graph.

A factor that cannot be computed for this person — no workplace chosen, no
budget set — is **dropped and the rest renormalised**, never silently scored
zero, which would punish an area for a question the buyer declined to answer.
The renormalisation is **stated in the breakdown**, naming what was dropped
and why, because otherwise the percentages on screen quietly stop matching the
weights the tool claims to use.

Every score and every factor row carries an **i** that opens `FACTOR_DOC` /
`SCORE_DOC`: what the factor measures, where the number came from and when,
its weight here against its weight on the other score and why they differ, and
whether it is area-level or zone-level. Written for someone who has never
bought a flat. **Two entries exist to admit a limit rather than describe a
strength** — `live` says plainly that it is a hand-assigned judgement and not
built from flooding, water, green or air data, and `infra` says it covers
transport only and holds nothing on hospitals, schools, roads or power. If
either dataset ever arrives, those entries must change with it; if the entries
are ever tidied into confident prose without the data arriving, the tool is
lying to a buyer.

- **`AREAS`** (line ~1621) — zone heat map data, one entry per micro-market:
  `n` name, `z` zone, `cor` corridor, `ask`/`lo`/`hi` ₹ per sqft, `reg`, `py`
  price-growth %, `rent`, `ry` rental-yield-ish %, `c` confidence, `drv` the
  written read.
- **`SOC`** (line ~1363) — the listings directory, one entry per society:
  `n` name, `a` micro-market, `z` zone, `b` builder, `t` tier 1–3, `age` years
  (0 = new build), `st` status, `seg` possession segment, `sz` 2BHK sqft,
  `psf` ₹/sqft, `lo`/`hi` indicative price, `rent`, `c` 1 = seen listed,
  `r` the written read.

`SOC` also carries provenance, which is hand-maintained and must never be
invented or averaged:

- `src` — `rera` | `builder` | `broker` | `portal` | `derived`
- `asOf` — `YYYY-MM`, when the figure was captured
- `rera` — the registration number, or `pending`, or `unknown`
- `inventory` — `available` | `limited` | `soldout`
- `conflict` — optional note where sources disagree
- `possReg` / `possTarget` — registered and marketed possession, where they differ
- `lowconf` — set where the whole entry is disputed

Do not average broker figures. Store the authoritative number, and where
sources disagree store the observed range plus a `conflict` note. An averaged
figure nobody quoted cannot be defended to a buyer. A `rera` figure must read
as visibly more trustworthy in the UI than a `broker` one.

`AREAS` additionally carries the Knight Frank layer, written by
`tools/kf_merge.py` from `data/knight-frank.md` — do not hand-edit these
either, re-run the script:

- `kfZone` — Knight Frank's own five-zone classification. **This is not `z`.**
  It is the join key for their zone-level figures and nothing else; `z` still
  drives every filter, map and zone preference. Nine areas differ between the
  two, Sarjapur Road most consequentially (ours East, theirs South).
- `qts` / `qtsPrev` / `zoneUnsold` — quarters-to-sell and unsold stock for that
  KF zone, H1 2026 and H1 2025. **Zone level, never area level.** `qtsThin`
  marks a zone whose sample is too small to read as signal (Central, 187 units).
- `growth26` / `growth25` / `trend` / `kfSeries` — the tracked price readings.
  Only the 17 locations Knight Frank follow have them; everywhere else they are
  `null`, and must stay `null` rather than being filled from portal data.
- `growthPortal` — the portal figure `py` held before the merge. On those 17,
  `py` is now the Knight Frank reading.
- `dataTier` — `verified` | `portal`. `scorePrecision` says the same thing for
  the investment score, and always names the zone-level inputs.
- `pipeScore` 0–10, with `pipeTop`, `pipeList` and `pipeNote` — the committed
  pipeline. All four are generated from the `PROJECTS` table in
  `tools/kf_merge.py`: one row per project, carrying `kind`, `status`, an
  opening date and the areas it serves. The scorer reads those rows and names
  no line, corridor or area in any branch, so new kinds are added as rows
  rather than as code.

  `pipeScore` takes the best project at full weight, decays every further one
  on a log curve, and maps the total through a saturating curve rather than
  clipping it:

      raw   = value(best) + Σ value(rest) / log2(rank + 2)
      score = 10 × (1 − exp(−raw / PIPE_SOFT))

  Status is a multiplier, not a band, because a funded project and an
  announcement are not the same thing: building 1.0, funded 0.85, approved
  0.5, planned 0.25, announced 0.1. The curve approaches 10 without reaching
  it, so nothing piles up at a ceiling — a flat half-credit with a hard clip
  put Hebbal's five projects level with a single Blue Line station.
  `PIPE_SOFT` is set so the strongest a single project can be lands at 8.0,
  leaving the top fifth of the scale for areas with more than one. It is
  emitted into the app as `KFPIPESOFT` so the "funded or building only"
  re-score cannot drift from the stored value.
  Operational track is **not** pipeline — it is scored separately as current
  infrastructure — and a project whose opening year has passed drops out of
  the pipeline for the same reason. `--as-of=YYYY` reproduces an earlier run
  or looks ahead.

  **Three honesty rules ride on the rows, not the renderer.** Approved and
  funded never share a colour, because that gap is where buyers get hurt. A
  row may override its status wording with `says`, which is how the Red Line
  always reads "state approved, awaiting Union Cabinet" and the Business
  Corridor always carries the 2007 date it was first promised. A project
  without a published date never displays an implied one.

- `infraNow` 0–10 and `infraNowNote` — what already serves this area, the
  mirror of `pipeScore` and on the same curve, so a line carrying passengers
  can be compared against one that is only promised. Built from the
  operational metro graph in `data/enrichment.json` (every line with a station
  within 3.5 km, valued by how close its nearest station is) plus any project
  row whose opening date has passed. **Road has no independent signal in this
  data** — the only road figures we hold are drive times, and those already
  drive commute and tech-park access, so using them again here would count the
  same minutes three times. That gap is left visible rather than faked.

- `kfLevel` — whether Knight Frank's *level* may set this area's cost basis.
  A growth rate survives a geography mismatch; a price level does not. Their
  "Lavelle Road" reading is the dearest street in the CBD, not our whole
  MG Road / CBD micro-market, so that row keeps its growth, trend and chart
  but is barred from the basis. `LEVEL_MISMATCH` in the merge script holds the
  exceptions with the reason, and the panel states it.

The cost basis is one rule on a quality ladder, not two footings — the same
shape as `dataTier`. `basisOf()` is the only thing that decides it, and every
price-derived figure reads it: the yield, the cost of a flat, budget fit, the
sweet-spot price cut.

  tier 1  Knight Frank transacted midpoint   (the 17 they track, minus
          `kfLevel` exceptions)
  tier 2  blended registered + asking        (everywhere else)

Where tier 1 applies the panel shows whether our own registered deeds
corroborate it — Hebbal's ₹11,535 against their ₹11,400 is within 1%, and
that agreement is the evidence for the ladder. Where they diverge, or where no
registered deeds exist to check against, the panel says so rather than letting
the better source pass unexamined.

Knight Frank track transactions rather than listings, so where they and a
portal figure disagree, theirs wins. The three-year chart draws from `kfSeries`
only: an area without one gets an empty state, never a portal line, because a
chart implies a measured series.

Both arrays also carry fields written by `tools/enrich.py` — do not hand-edit
these, re-run the script instead: `lat`/`lng`, `dt` (drive times per hub, as
`[free-flow min, peak estimate min, road km]`), `mx`/`mkm` (nearest metro and
straight-line km). `SOC` additionally carries `geoPrecision`: `'building'` where
Nominatim resolved the complex itself, `'area'` where it fell back to the
micro-market's coordinates. Area-level entries are labelled as approximate in
the UI; keep that distinction visible.

## Data we do not have

Written down because a brief has already asserted some of it as held, and the
scoring quietly inherited the assertion. **Nothing in this list exists in this
repo.** If a factor description, a weight table or a commit message implies any
of it, that text is wrong and should be corrected rather than the data assumed.

### Flood risk — now partially held, and deliberately not scored

Area-level flood risk **is** held, from BBMP's flood-vulnerability lists and
KSNDMC mapping as reported May 2026. It lives in `FLOOD` and `SOCFLOOD` and is
a **warning layer, not a scoring factor**. Do not move it into a weight table.

The reason is resolution. Our geography is area level and real flood risk is
street level, so scoring it would mark down every flat in Mahadevapura equally
including the ones on high ground, and a few points buried inside a score of
79 hides the fact a buyer most needs to see. Tolerance is personal too — an
eighth-floor flat is not a ground-floor one with basement parking.

Three levels, and they must stay distinguishable:

- **Area** — automatic, from the published lists. 11 high, 6 medium, 7 low,
  62 not listed.
- **Project** — hand-researched, and only where a society sits in a pocket the
  lists actually name. Everything else is left **unmarked rather than
  inheriting its area**, because a tower on high ground inside a flood-prone
  micro-market is not flood-prone.
- **Address** — a checklist and **never a number**. We hold no elevation, no
  drain coordinates and no lake-bed boundaries, and a computed address-level
  score would look authoritative while being a guess.

`unknown` must always read as *absence of evidence, not evidence of safety*.
Most of the city has never been surveyed, and a quiet "low" there would be the
most damaging thing this tool could say.

**What is still missing for address level:** elevation data, the vulnerable
storm water drain list as coordinates, and lake-bed and rajakaluve boundaries.
Those three would make per-building assessment possible. Until then the
checklist is the honest answer.

### The remaining highest-leverage acquisition

**Bus route density and frequency.** This tool models metro and car and
nothing else, and buses are how most of Bengaluru actually moves. That gap
silently penalises every area that is well served by bus and has no station,
and it is most of the city — `infra` recognises one operational line for 42
areas, two for 17, and none at all for 27.

### Everything else

Two factors carry weight on thinner evidence than their names suggest, and
their `FACTOR_DOC` entries say so in the UI, with a visible **editorial, thin
coverage** tag on `live` wherever it appears:

- **`live` (liveability)** is a hand-written regex table, `LOCQ`. It matches
  41 of 86 areas; the other 45 take the default and are therefore identical to
  each other. It is editorial judgement, not measurement, and carries 4% on
  both scores for that reason.
- **`infra` (transport running today)** covers operational metro only. It was
  two factors, metro access and a broader infrastructure score, which was one
  thing counted twice under two names; they are merged.

What would make them real, none of which we hold:

| Missing | Would feed | Why it matters |
|---|---|---|
| Hospital and school density, with travel time | `live`, `infra` | The two amenities families actually choose on |
| Elevation, drain coordinates, lake-bed boundaries | flood layer | The three inputs that would make address-level flood assessment possible; area level is held already |
| Water supply — Cauvery connection vs tanker dependence | `live` | A recurring monthly cost and a hard constraint in the outer east and north |
| Air quality by locality | `live` | Separates arterial-adjacent stock from interior stock |
| Green cover and tree canopy | `live` | Much of the difference between an old and a new micro-market |
| Footpath and street-lighting quality | `live` | Whether the area is walkable, which is most of day-to-day liveability |
| Bus route density and frequency | `infra` | How most of the city actually moves; we model only metro and car |
| Operational road quality — carriageway width, service roads | `infra` | The project rows hold exactly one road, and it is unbuilt |
| Operational employment nodes with headcount | `infra`, `tech` | `tech` uses drive time to three fixed hubs, not where jobs actually are |
| Power and water outage frequency | `live` | Routinely decides a purchase and appears in no listing |

Two notes on filling these in:

- **Do not substitute a proxy that restates a factor we already weight.**
  Distance to the CBD looks like a maturity proxy for `live`, but commute
  already carries 24% for a CBD worker, so it would count the same kilometres
  twice and inflate whatever the buyer already said mattered.
- **Do not derive coverage from `SOC`.** Society count per area looks like a
  density signal and is a record of where research effort went: 52 of 86 areas
  hold no society at all, and the top of the list is Sarjapur Road and
  Whitefield because that is where the search was focused. Using it would
  encode our own sampling as a property of the city.

## Design tokens and the component library

Every colour, radius and spacing value resolves to a custom property on
`:root`. The previous ledger palette is **gone** — all 462 references were
rewritten and the alias block deleted. These are the only names:

    --bg --card --tile --primary --primary-2 --pop --tint
    --ink --muted --slate --line --line-soft --accent
    --warn-bg --warn-fg --risk-bg --risk-fg --good-bg --good-fg --band-mid
    --grad-bg --grad-primary --shadow-primary

The ground is **never flat**: `--grad-bg` is a three-stop gradient and `--bg`
is only its fallback. Primary buttons, score badges and bar fills all carry
`--grad-primary`, the same 140deg ramp, so they read as one family; a flat
`--primary` fill on any of those breaks that.
    --r-card 22 --r-tile 15 --r-seg 12 --r-chip 999
    --s-screen 18 --s-cards 14 --s-in 14 --tap 44

Three fonts. **Manrope** carries every readable word, **Space Grotesk**
(`--label`) is for caps labels and badges only and never for body text, and
**Instrument Serif** (`--serif`) is the display face and carries three roles
and no more: the **screen's one large statement** (the intake question at
42px on desktop, the entry screen's headline at 54px and 36 on a phone), the
**entry screen's three card headings** at 23px and 21px, and the **wordmark**
beside the brand mark at 18px. The fact card's claim line at 23px is the
first of those roles on a card of its own.

It is not a UI face and must not spread. Nothing that is a label, a value, a
figure or a line of prose takes it: on the entry screen the headings are
serif and the ticks, the figures, the captions and the sources are all
Manrope, which is the line. If a fourth role wants it, the question is why
that place is trying to sound like the question.
Nothing interactive goes under `--tap`. **Two documented exceptions, and no
more:** `.act.small` and `.act.tiny` sit at 38px. Form controls used to be a
third, at 39px, and are not any more.

**The field radius is `--r-seg`, not `--r-tile`.** Every field redesigned by
hand had already settled on 12px (`.pickpop input`, `.gcard input`,
`.mobask input`, `#fbSheet textarea`); `--r-tile` belongs to the 44px search
field, which is a bigger control. A generic field rounder than every designed
one would have been backwards, so the generic rule takes 12px and the search
field keeps 15px. The command palette's input is the one field with no radius
at all, deliberately: it is full-bleed against the top of its modal, and a
corner there would be a gap.

Every foreground/background pair in use clears 4.5:1. The tightest is the
info dot's ink on the ground at 4.75. Re-check with the ratio helper before
introducing a new pair, and darken the foreground rather than shipping
something short.

### The page is in standards mode

`<!doctype html>` is the first line of the file. Without it the page spent its
whole life in quirks mode, which is where the percentage-height bugs came
from, and it also quietly withheld three things the stylesheet declares — all
of them inside tables, because quirks mode resets font properties and
line-height there.

Four rules now **state** what quirks mode used to do by accident, so the
layout does not depend on a parse mode:

- `table{line-height:normal}` — the tables were laid out against `normal`.
  Letting body's 1.55 in added about 2px to every cell line: 211px on
  Listings and 44px on Market > Compare.
- `.dd label small{display:block}` and `.artlist button small{display:block}` —
  the title-then-note pattern. As a block the note keeps the 1.5 that
  `small` asks for, instead of each of its lines being stretched to the row's
  own line-height. 111px on Legal, 15px on the guide list.
- `.field label:has(.hint){line-height:normal}` — a label carrying a hint is
  one dense two-part block.

**One difference was kept, deliberately.** `body` declares
`font-variant-numeric: tabular-nums lining-nums`, and quirks mode was denying
it to every table in the app — the one place a column of figures most needs
digits of equal width. With the doctype the numeric columns take about 3-4px
more and the auto table layout takes it from the prose column beside them, so
6 of 86 rows in the micro-market table wrap one extra line: Listings 12,210 →
12,286px at 1280, 14,476 → 14,480 at 375, and the brief's table +18.5px.
`table{font-variant-numeric:normal}` would undo it in one line; do not, and do
not remove the doctype to recover the pixels either.

Everything else measures the same to the hundredth of a pixel. Where
`documentElement.scrollHeight` reads 1px lower than it used to, the fractional
body height is identical and only the rounding changed.

### Class names collide the same way function names do

Four now, and the fourth cost a visible bug: `.pbar` is the 5px track inside
`.pbars`, with `overflow:hidden`, **and** it was the id-`pbar` row of six
progress segments in Your activity. The phone rendered 36px of segments
inside a 5px box and clipped 31 of them; the desktop rail's own
`.arail .pbar{display:flex}` made it a row and hid the bug at the one width
anybody had looked at. The segment row is `.psteps`.

`.pl` was already the pipeline chip, with a dashed border and 5px of padding.
A new panel label reusing the name inherited both and came out 42px tall
instead of 13, on four panels at once. **Grep for a class before you style
it**, exactly as for a function. That one is now `.mpl`.

**`.toggle` and `.segmented` are the inverse, and it is the more expensive
shape.** Nothing collided: they are one component under two names, both
starting from the same pre-redesign rule, and the redesign simply never found
the second one. So Listings' segment filter went on painting as a square
near-black box while Market's period and zone filters, the same control, were
a white pill on a tile track, and no rule anywhere was in conflict to give it
away. A collision shows up as something visibly wrong; a missed twin just goes
on looking like the old design, which is why this one survived longest.
`.toggle` is joined to `.segmented`'s rules rather than given a copy of their
values, so there is still exactly one place the control is described. **Grep
for the other name before redesigning a component**, which is the same habit
one step earlier than grepping before you style.

### One file, no module scope

Every function in this file is a global, and **a declaration later in the file
silently overwrites an earlier one of the same name**. There is no warning and
no error — the earlier one simply stops existing, and the symptom is a feature
that renders nothing.

**Grep before naming any new top-level function.** This has already cost
three names:

- `sourceFooter` — a component was shadowed by the society provenance footer
  declared further down. Renamed to `srcFooter`.
- `badge` and `chip` — the components are shadowed by `const` locals inside
  `tunedChips()` and a results renderer. Harmless because those two functions
  do not need the globals, but do not call `badge()` or `chip()` from inside
  them without renaming the local first.

### Icons

One function, `uiIcon(name, tone, box)`, inline SVG, no font and no library.
Every glyph is 20x20, 1.7 stroke, round caps and joins, no fill. 26 of them.
`tag` and `check` were drawn for the entry screen's benefit cards: `verified`
is the circled check and is too heavy to sit four times in one list.
`box` false draws the glyph bare for use inside a button.

**The tone carries meaning and must not be mixed for looks**: `nav` for
navigation and actions, `data` for data and attributes, `warn` for caution,
`risk` for risk, `good` for verified.

### The info system

Long explanation does not live on the page. A small `i` sits immediately after
the term and opens a sheet — a bottom sheet on a phone, a popover that points
at its button on desktop.

`infoDot(key)` places one; `TERMS` holds the 19 entries; `openTermSheet` fills
it. Every sheet has **five parts in the same order**, and the shape is the
point — a reader learns it once:

1. the term  2. **one sentence**  3. value here / weight / level tiles
4. what it does not cover  5. source, date and a link to the long method

**Part 2 is capped at one sentence.** Anything needing two belongs behind the
method link. `FACTOR_DOC` still holds the long form and the sheet links to it.

The dot is an 18px ring with a 44px reach from a pseudo-element — **do not
grow the visible ring to meet the tap target**. The sheet joins the existing
`registerOverlay` registry with `top:true`, because registration order is not
stacking order and Escape must reach the topmost thing.

### Component library

Nine builders. **Render through these rather than hand-rolling markup**, so a
radius or a weight changes in one place. They take plain values, return HTML
strings, hold no state.

| Builder | Notes |
|---|---|
| `metricTile(label, value, note, unit)` | four slots, below. label takes markup |
| `badge(text, tone)` | `ok` \| `neutral` \| `warn` \| `risk` |
| `segmented(options, active, attr)` | active is a white pill on a tile track |
| `chip(text, active, icon, attr)` | active is `--primary` |
| `scoreBadge(n)` | rounded square, coloured by band |
| `factorBar(label, value, max, right)` | label, track, value |
| `calloutCard(tone, title, body)` | `warn` \| `risk` \| `ok`. title takes markup |
| `srcFooter(src, asOf)` | **not** `sourceFooter` — see below |
| `explainButton(topic, mode, label)` | the "i", 44px reach around a 22px circle |

### Two attribute names, one action, and every host must bind both

`data-openanl` and `data-openarea` both mean "open this area's panel". Seventeen
places write one or the other; fifteen bind them. **A host that binds only one
name silently kills every card written with the other** — no error, no console
line, the card simply does nothing.

It has happened once, on the screen where it cost most. `placardLive()` renders
its top card through `fiveCard()`, borrowed from Explore, while the four under
it go through its own `areaCard()`. `fiveCard` carries Explore's attribute, the
placard's wiring knew only its own, and so the **one card the lock gives away
for free** was the single dead card in the app. Every other card on that screen
worked, which is what made it look like a problem with one area rather than
with one binding.

Two rules follow:

- **Bind both names together**, `[data-openanl],[data-openarea]`, in every host
  where a card can land, and read the value as `dataset.openanl||dataset.openarea`.
- **Never narrow a card binding to a class list.** `.fcard[data-openanl],
  .loccard[data-openanl]` was written in the ceiling round to avoid
  double-binding the near-miss rows; it is the same trap one step away.
  `[data-openanl]:not(.cmrow)` says what is meant and survives the next card.

Verifying this is a click, not a read: a listener cannot be inspected, so the
only proof is to click every card on every surface and assert the panel that
opened. 337 clicks across fourteen surfaces, all 86 areas twice over, is about
four minutes of harness time and is worth running whenever a render path moves.

### One escaping rule, and it is the call site's job

**A builder escapes nothing a call site composes. The call site escapes its own
data.** `factorBar`'s label, `metricTile`'s value and sub-line and
`calloutCard`'s body already worked this way, which is why every factor row
carries a working "i".

`metricTile`'s **label** and `calloutCard`'s **title** were the two exceptions,
and they were exactly the two slots a call site wants to put an `infoDot` into.
Four of them shipped the markup as visible text on live panels — the Registered
deeds tile on all 86 areas, the high flood-risk callout, and both `srcTag`
provenance labels on every project, which quietly undid the rule that a RERA
figure must read as more trustworthy than a broker one. A button that is text
is never an element, so those sheets could not be opened at all.

The same asymmetry bit in the other direction: the two call sites that pass
real data into those slots escape it themselves, so they were escaped twice.
`Post & Telegraph Layout` read as `Post &amp; Telegraph Layout` on its locality
panel. Seven of the 1,791 localities carry an `&` or an apostrophe; no area
name does, which is why the project panel's `esc(ar.n)` never showed it.

Before adding an argument to a builder, decide which side escapes it and keep
the whole library on one answer. A scanner over every call site is four lines
of Python and would have caught all four.

### The metric tile has four slots and they do not run together

    LABEL  10px Space Grotesk 600 .07em caps --muted. The info dot lives here
           and nowhere else.
    VALUE  23px/800 at -.025em. The figure alone, --muted when there is none,
           and never absent: the tile keeps its shape.
    UNIT   12px/600 --muted, inline after the value. "per sq ft", "a year",
           "quarters". Never a sentence.
    NOTE   11.5px --muted on its own line, `margin-top:auto` so a row of
           tiles lines its notes up without anybody typing a min-height.

`note` kept the third argument it always had and `unit` was added fourth, so
no call site shifted. **Nothing is ever concatenated into the value**: a unit
welded onto the figure sets at 23px and reads as one string, which is how
"Not available" ran straight into the note beneath it and shipped as one
sentence. (That note is `NODEEDS` now, so the string in the file no longer
reads as it did when the bug was found; the lesson is the slot, not the
words.) Equal heights come from the grid (`align-items:stretch` plus
`height:100%` on the tile), never a min-height.

### Market's dashboard tile was called .mtile too

The component library's metric tile and Market's dashboard tile shared the
class, and Market's rules are declared later, so **every `metricTile()` in the
app was rendering with Market's white card, 1px border, 14px padding, 64px
floor, 9.5px label and `cursor:pointer`** — on area panels, project panels and
sheets alike. The dashboard one is `.mktile` / `.mkl` now. Third time this
exact hazard has cost a round, after `.pl` / `.mpl` and `sourceFooter`.

Two naming hazards, both live:

- `srcFooter` is deliberately not called `sourceFooter`. A provenance footer
  for a society already owns that name further down the file, and the later
  function declaration silently wins — the component returned nothing until it
  was renamed.
- `badge` and `chip` are also declared as **locals** inside `tunedChips()` and
  one results renderer. Those shadow the components within their own scope,
  which is harmless today. Do not call the global `badge` or `chip` from
  inside those two functions without renaming the local first.

### Score bands

Thresholds are unchanged; only the language is. `SCORE_BANDS` reads
80+ **Best available**, 60–79 **Worth a look**, under 60 **Needs a reason** —
"strong / steady / watch" read as verdicts on the place, and with nothing
reaching 80 a city of "watch" sounded like a broken scale rather than a slow
market. `investBand()` keeps its `[label, colour]` shape because several call
sites destructure it.

Every score is shown with a **rank** — `rankLabel(a, scorer)` gives "4th of
86". A number against an invisible scale tells a buyer nothing. The live
spread sentence stays as it is.

## The analytics screens

Three surfaces, all built from the nine components and all charted with
positioned divs — **no chart library, and nothing drawn that the data cannot
support**. Where a figure would have to be guessed, there is an empty state
saying so instead.

- The detail panel's **Score** and **Prices** tabs. Every factor carries the
  **actual value** under its bar, not only a 0–10 number, because "8.1/10"
  tells a buyer nothing on its own. The three-year column chart draws **only**
  where `kfSeries` exists: 17 of 86, and the other 69 get an empty state. Never
  fall back to portal data there — a chart implies a measured series.
  `locAnalytics(name)` survives as `showArea(name,'score')` for the call sites
  that want the breakdown directly.
- **Where the value is** — `renderPosition()`, four quadrant lists. It was a
  scatter: 86 dots and 86 labels in a 700px column beside a map, two spatial
  pictures competing for one glance. The tab is named for what you get rather
  than for the chart, and the plot, its labels and the whole `.pdot` /
  `.posplot` / `.poswrap` family are **deleted, not hidden**.

  `valueQuadrants()` splits on the two live medians, `cityMid(basisVal)` and
  `cityMid(growthOf)`, which the header prints, so the lists cannot drift
  from the line that defines them. Cheap and climbing is widest and carries
  a `--good` outline; dear and flat takes `--warn`, because an expensive area
  that has stopped moving is the thing somebody should notice. Each sorts by
  what its own quadrant is about: climbing by growth, cheap and flat by price
  ascending, dear and flat by price descending.

  **The map does not render in this mode.**
  `#sec-explore.on[data-mode="position"]` drops to one column and hides
  `#p-heat`. One spatial thing at a time; the map is its own mode.

  The 190px quadrant key is all that survives of the chart, and only on
  desktop: on a phone it stacks under the header and costs 96px to repeat
  what the two medians already say in words. `VQNARROW` is the one width
  test, and it decides how many rows fit (4/2/2 and a link), never what the
  component is.

  The tab's own name cost every Explore mode 44px until it was caught: four
  words plus three other tabs do not fit 339px, so the control wrapped to two
  rows. `.tlong` / `.tshort` hide one form at each width and `aria-label`
  carries the full name either way.
- `renderTerminal()` — a fourth Explore mode, desktop only. Its filters live in
  `TERMF` and touch no global state, so nothing in Explore or Listings moves
  when they change. On a phone it says it is built for a wide screen rather
  than reflowing a scatter and a nine-column table into something unreadable.
- `kfZoneTable()` derives the Knight Frank zone figures from the fields already
  on `AREAS` rather than restating them as a second copy that could drift.
  It is **lazy on purpose**: an eager IIFE there reads `AREAS` inside its
  temporal dead zone and throws.

Every `FACTOR_DOC` entry carries a `not:` field — **what the factor does not
cover**. That section is as load-bearing as the others: it is where the tool
admits that commute is modelled rather than measured, that liveability knows
almost nothing, and that a high yield says nothing about vacancy.

## The intake

Seven questions for a live-in buyer, **five for an investor**. The flow is
derived from `iqList()` rather than a switch, so the progress dots, the back
button and the step count cannot drift from the questions actually asked.
`iqDef(key)` holds one definition per question; adding or reordering a
question means editing those two and nothing else.

Household, workplace and travel are live-in questions. The desk used to ask an
investor where their *tenants* would work and how those tenants would travel;
nobody buying a ₹1 Cr flat to let knows either, and the questions implied a
precision that does not exist. In their place is the one thing an investor can
answer — **income now, growth later, or both** — and it moves the weights in
`personalWeights()`, which is the only reason to ask it:

    income  yield +6, rent growth +4, asking-vs-deeds +2, price growth −8
    growth  price growth +8, yield −6, rent growth −4, asking-vs-deeds +2
    both    the standard investor weighting, unchanged

`personalWeights()`'s invest branch reads no workplace and no travel mode at
all. A hub stored from an earlier live-in session must not leak into an
investor's weighting now that the question is gone.

**What the goal moves.** `personalWeights()` drives `socFit`, so it changes the
project ranking. `areaFitFull()` reads the purpose too: an investor is scored
on `investTable()` — `W_INVEST`, tilted by their goal — with the `'invest'`
factor values and **no commute penalty**, because they do not live there.

    income  rent 19→24, liq 9→13, taken off growth 21→16 and pipe 15→11
    growth  growth 21→26, pipe 15→19, taken off rent 19→14 and liq 9→5
    both    W_INVEST untouched

Both tilts are integers summing to exactly 100, like the tables they come
from. `investScore()` is deliberately **not** tilted: it is the desk's
comparable number for every buyer, and the goal belongs to the personal fit.

Anything that states the weights has to read the table that was used, not the
one it was tilted from. `openScoreDoc(mode, goal)` takes the goal and shows
the tilted table with a callout naming the change; the personal-fit line on a
location's Score tab passes it. A sheet showing 21% beside a score computed on
26% is the stale copy the "reads the live table" rule exists to prevent.

### The entry screen is the landing page, and signing in is a sheet on it

**The gate used to open itself.** `initSupabase()` called `openGate('signin')`
the moment it found no session, which made a form the first thing anybody saw:
the app asked for an email before it had said what it was. It does not any
more. `boot()` decides the first screen, and the rule is one line:

    a session            Home. They have been through this, and the proof is
                         an argument for an account they already have.
    no session           the entry screen, whether or not they have answered
                         before, because that is the screen that says what
                         the thing is.
    INTAKE.skipped       nothing. "Look around first" is the named exit and
                         it has to survive a reload or it is a pause.

`openIntake(0,{entry:true})` is what forces the entry phase: `IPHASE` was
gated on `!INTAKE.done && !VSEEN`, which is right for "offered once per
session" and wrong for a landing page, because somebody who answered on this
device and is merely signed out still lands here.

**Signing in is `#signinSheet`**, not a screen: a 420px centred modal on
desktop, a bottom sheet with a grip on a phone, a `rgba(20,18,43,.32)` scrim,
and the same shape as `#keep` because it is the same kind of thing. It joins
`registerOverlay` with **`top:true`**, as the lock sheets do, so Escape
reaches it before the intake it is sitting on. The reason it is a sheet is
that the three findings stay visible behind it: they are the argument for
having an account, so they should still be on screen while the thing asks
for one.

It renders the two **pre-auth** views, `signin` and `sent`, from the same
`GATE` object the full gate uses, so there is one piece of state and not two
that can disagree. `profile` and `denied` stay on `#gate`: they arrive after a
reload with no entry screen behind them to preserve, and the profile form
needs the room.

**The second button is the point.** "Answer 7 questions first" is a way out of
the sheet that is not the X, for somebody who tapped Sign in by mistake. The
divider above it reads NEW HERE?, so the half it belongs to is named.

**`input[type=email]` is not in the generic form rule** and never has been:
that rule names `number`, `text` and `date` only. The gate styles its own
field by scope and this sheet has to as well, at 16px, because anything
smaller makes iOS zoom the page on focus.

**The link that opens it names who it is for.** "Already have an account?
<b>Sign in</b>" in a soft pill, so a first-timer does not read it as a step
they have to take. With a stored profile it is just "Sign in": they know. The
question half does not fit beside the brand at 390, so the brand row wraps and
the pill takes its own line rather than dropping the words, which is the half
that does the work.

### The entry screen is three named benefits, not three figures

A number alone is a fact, and a fact is not a reason to carry on. The screen
showed +43%, 16% -> 3% and 11, each under a caps label, and a stranger had to
work out for themselves what any of it bought them. It is three **named
benefits** now, and the figure is the evidence underneath each one rather
than the offer itself.

Each card is: a 48px `--tint` square holding the icon **beside** a two-line
heading in Instrument Serif, two ticked lines saying what you can do, and
then the figure at 52px/800 in `--primary` with its caption. **The figure
sits last** because it is the proof and not the pitch, and a reader who has
just been told what the card is for reads it as evidence rather than as a
statistic.

There was a hairline between the ticks and the figure and it is gone: the
gap was already separating them and the rule drew a division that was not
there. It was also 1.07:1 against the phone's tinted card, so it had become
a line nobody could see doing a job nobody needed.

**The square and the heading are one row, centred on each other.** Stacked,
the square floated alone above a heading that started 44px down the card, and
the eye read a glyph before it read a word. Side by side with a 16px gap, the
heading is the first thing read and the square aligns to the whole two-line
block rather than to its first line: measured at 1280, the square's centre
and the heading's centre are the same y on all three cards. It cost nothing
to find 52px a card, because the space came from a gap rather than from
shrinking anything.

    1  Property market investment trends   growth icon
       Compare locations, price per sq ft and growth trends
       See where price growth is rising or slowing
       16% -> 3%   Price growth slowed on Sarjapur Road

    2  See what buyers paid                tag icon
       Compare asking prices with registered sale prices
       Spot where sellers are asking far above the record
       +43%        Median asking-price gap in the sample

    3  Know the neighbourhood              location icon, four ticks, two columns
       Upcoming property projects / Government updates
       Metro progress / Commute times and flood risk
       11 areas    Classified as high flood risk

**Card 2's second tick is what you do with the first, not padding.** It had
one line against card 1's two and card 3's four, which left a hole; the line
that fills it names the action the comparison is for rather than restating
the comparison. A tick that could be deleted without losing a capability is
the filler the option rule already forbids one screen along.

**Every figure is still read off the data.** `ezFacts()` returns all three
from `AREAS`; nothing on this screen is typed in, and a card whose figure
cannot be computed is dropped rather than faked. Card 1 reads `growth25` and
`growth26`, card 2 `frothMedian()` over `frothList()`, card 3 the count of
areas whose `floodOf()` tier is high.

**The source lines are not rendered on this screen, and that is a layout
decision rather than a change of mind about dates.** `who` and `when` are
still carried on every fact and are still read for nothing else; the figures
are still computed rather than typed; and the same sources still appear on
every detail panel through `srcFooter`, on the Prices and Risk tabs, and at
the foot of every method sheet, which is where somebody who wants to check a
claim goes. Four lines of 10px provenance under three cards is a footnote a
stranger has not asked for yet. **If a figure is ever typed in here, the
source has to come back with it**, because then the screen would be making a
claim rather than printing one.

**The two widths diverge on colour, and that is the point.** On desktop the
three cards are a row, so all three are `--card` with a `--tint` square:
three identical cards read as one set, where two plus a highlighted one read
as a hierarchy that is not there. On a phone there is one slide at a time
and nothing to highlight against, and a white card on a near-white ground
has no edge, so the slide is `--tint` with a **1px `--line` border**, no
shadow, and its square inverted to white. One component, two treatments.

No new colour entered the palette for either: every surface, rule and glyph
on this screen resolves to `--card`, `--tile`, `--tint`, `--line`, `--ink`,
`--muted` or `--primary`, and the only gradients are `--grad-primary` on the
pill and the two orbs at alpha. **Nothing cream or off-white**: the three
light surfaces are #FFFFFF, #F7F6FE and #EDEBFE, which are all cool.

**Measured on `--tint`, because a tinted card is where contrast goes
first**: `--muted` 5.85:1 for the caption and the ticks, `--primary` 6.74:1
for the figure, `--ink` 15.56:1 for the heading. All clear 4.5, so nothing
had to be darkened. On `--card` the same three are 6.85, 7.90 and 18.24.

**The hairline is the one thing the tint costs.** `--line` on `--tint` is
**1.07:1** against 1.25 on white, so the rule between the ticks and the
figure is nearly invisible on a phone. It is decorative and `aria-hidden`,
and nothing depends on seeing it, but it is a real loss and there is no
"line on tint" token to fix it with. Darkening it means an alpha of `--ink`
rather than a token, which is a decision to take deliberately rather than
quietly.

There is no `.ezlead` any more. It carried three rules, all of which this
change removed, and a class with no rules is a question the next reader has
to answer by grepping.

**The unit is its own slot.** Card 3's figure is `11` with `areas` in
`.ezbnu`, never the string "11 areas", which is the same rule `metricTile`
keeps: concatenated, the unit sets at 44px and the pair reads as one word.
It is also what lets the phone stack them in a 74px column.

**"Classified as high flood risk", not "areas that flood".** 11 is the high
tier of a published list; 24 areas are on the lists in all. The caption names
the classification rather than asserting the event, which is the unknown-tier
rule one level up.

**`.ezbt2` sets 12px rather than 13.** That is a property of the two-column
modifier and not a context override: half the width is half the characters,
and at 13px "Upcoming property projects" took three lines in a column meant
to hold two.

**All three figures sit on one y, and `.ezbn{margin-top:auto}` is the whole
mechanism.** It was on the hairline until the hairline went. The auto margin
pushes the figure to the foot of its own flex column and the grid equalises
the heights, so the three land together whatever sits above them. Measured at
1280: all three at 464.88, the same to the hundredth of a pixel.

**The minimum gap above the figure is `padding-top`, not `margin-top`.** On
the tallest card the auto margin resolves to zero, and a margin would have
taken the gap with it. Padding does not collapse, so the figure keeps its 16
on desktop and 22 on the phone whether or not there is free space above it.

### The phone shows one card at a time

Three cards stacked on a phone left each about 130px, and two of them had
collapsed to a figure and a heading with their ticks dropped. One slide at a
time gives all three the whole card: the 48px square beside a 23px heading,
ticks at 13.5px, the rule pushed down and the figure at 46px. Nothing is
abbreviated any more; it is paged instead.

**The track's height is the tallest slide and never changes**, and it is not
a number anybody typed. `align-items:stretch` on a flex row makes every
slide the height of the tallest, and the row is the height of its tallest
item, so the measurement is the browser's and it survives a copy change. A
height that moved per slide would move the button under the thumb every five
seconds, which is worse than any amount of empty card.

Which card is tallest depends on the width, which is the argument for
measuring rather than picking one: at 390 cards 1 and 3 tie at 272.42, and
at 375 card 3's two lines wrap and it alone sets 291.99.

**Card 3 carries two tick lists.** Four stubs in two columns is a desktop
shape; one slide has the width for sentences, so the phone gets the same
four facts as two lines. `ezFacts()` holds both, `ezCard` renders both and a
media query hides one, so there is no width test in script.

**`.ezbt.ezbtnarrow`, not `.ezbtnarrow`.** A bare class is (0,1,0), exactly
the same as the `.ezbt{display:grid}` declared below it, and the later rule
wins: desktop shipped card 3 with all six ticks and 30px of overflow for as
long as it took to measure it. This is the same hazard as `.iqh` against
`.iwrap h2`, one step smaller.

Scoped in `@media(max-width:1023px)` rather than written mobile-first and
undone. Above 1024 `.ezcarousel` is `display:contents`, so `.ezcards` is a
direct grid child of `.ezwrap` and the desktop row is **byte-for-byte what
it was**: cards at 172, 489.33 and 806.66, all 294.41 tall, hairlines at
464.38, no dots and no timer.

### The carousel's rules matter more than its mechanism

Auto-rotating panels are among the least-read things on any page, so what
makes this one tolerable is not the transform:

- **Five seconds a slide, not three.** Long enough to read a heading, two
  ticks and a figure without hurrying.
- **It stops for good on any interaction** — a swipe, a tap anywhere on the
  track, or an arrow key. `ezTouched()` sets `EZSTOP` and clears the
  interval, and nothing restarts it.
- **The swipe is the control and the dots are the indicator.** See below.
- **Two passes, then it rests on slide one.** Six advances from slide one
  land back on slide one. A page that never stops moving is a page nobody
  settles on.
- **`prefers-reduced-motion` stops it dead.** No rotation and no transition:
  the three cards stack and the page scrolls, exactly as they did before the
  carousel existed. Measured with the authored block active: `display:grid`,
  no transform, dots hidden, and 1135px of scroll in an 844px window.
- **400ms, `transform` only.**

### The swipe is the control; the dots and the peek are the indicator

Two things say "three cards, swipe", and **neither does it alone**. The peek
is the **next card's own edge**: the slide is 92% of the track and the 8%
left over is a 16px gap plus about 12px of the card behind it, which says
there is more to the right and nothing else. The **dots** say how many there
are and which one you are on, which is the half the peek cannot carry.

They were removed for a round on the argument that the peek was enough. It
is not: 12px of a neighbour tells somebody to swipe, not that there are
three. The removal is recorded here because the reasoning was plausible and
still wrong, and the test for "is this indicator doing anything" is whether
you can state what it says that nothing else does.

**The dots are an indicator and not a control.** Spans, not buttons: not
tappable, not focusable, not in the tab order, and the row is `aria-hidden`
because the track already announces "2 of 3" and a second voice saying the
same thing is noise. They are quieter than the control they replaced, 6px
against 8 and 18px active against 20, with no 44px reach because nothing
there is a tap target. Verified by pressing Tab fourteen times and listing
every stop: the carousel itself is one, no dot is.

**Pointer events, not touch.** Responsive mode in a desktop browser fires no
touch events at all, and that is where this gets tested, so a mouse drag and
a finger are the same gesture. `touch-action:pan-y` hands the browser the
vertical scroll and keeps the horizontal.

The card follows the hand and then settles. Past a quarter of the slide
(`EZTHROW`) or on a flick (under 300ms and over `EZFLICKPX`) it advances;
anything less springs back. It **does not wrap**: at either end the drag is
damped to a third, which says "that is the end" in the only language a
gesture has.

**`EZFLICKPX` is 56 and not 40, and that is not arbitrary.** A synthetic
drag is always fast, so at 40 a deliberate 40px nudge counted as a flick and
advanced, which is precisely what "anything less springs back" rules out.
56 leaves a 40px drag unambiguously short at any speed and still catches a
real flick, which on a phone is nearer 100px. The two rules overlap at the
boundary and the boundary has to be chosen rather than inherited.

**The offsets are pixels, measured off the slides' own boxes**, because with
a peek the step is slide width plus gap and that is not a round fraction of
anything. `ezSlideX()` also **clamps the last slide to the end of the
track**, so it finishes flush with a 12px sliver of slide 2 behind it rather
than dragging a band of nothing in on the right. Measured at 390: the step
is 342, slide 3 would be at 684 and sits at 655.

**Arrows are the way through for anybody who cannot swipe.** Left and right
move between slides when the track has focus; the tab stop is set in script
and only exists below 1024, because on desktop there is nothing to move.

**The live region speaks only after somebody has taken hold of it.**
`ezGoSlide(i, byUser)` writes to `#ezLive` on a swipe or an arrow and never
on a tick, because an automatic change must not interrupt a screen reader
mid-sentence. The track is a group with `aria-roledescription="carousel"`,
each slide carries `"2 of 3, See what buyers paid"`, and off-screen slides
take `aria-hidden` (they hold nothing focusable).

**The timer has two guards, and `ezLive()` is both of them.** `renderIntake`
replaces `#iwrap` on every render and `closeIntake` hides `#intake` without
replacing it, so a running interval could be left pointing at a track that
is gone **or** at one that is merely invisible. `ezLive()` tests that the
track exists *and* that the overlay is open, and `ezRotStart`, `ezRotTick`
and `ezRotSync` all ask it. Without the second half, a window resize behind
a closed overlay would start a carousel nobody can see.

`matchMedia` is used here for `prefers-reduced-motion` through the existing
`mktReduced()`, and the breakpoint is `innerWidth` as everywhere else. A
media query cannot clear a `setInterval`, which is the only reason any of
this is in script.

**The space the collapse leaves is shared, not dumped.** `.ezask` keeps
`margin-top:auto` because a primary button on a phone belongs under the
thumb, but one auto margin put all the slack above the button as a single
empty band. `#intake .ezwrap h2.ezh` takes a matching `margin:auto 0 0` so
the free space splits. It has to go on that selector and not on a bare
`.ezh`: (1,2,1) against (0,1,0), which is the same trap this file already
records for `.iqh` against `.iwrap h2`.

**A space before a `<br>` is load-bearing.** The headings are written
`'See what <br>buyers paid'`. The phone sets that break `display:none` for
the collapsed rows, and `display:none` on a `<br>` takes the line break *and*
the word gap with it, which is how "See whatbuyers paid" shipped for one
round of measuring. At the end of a line the space collapses, so desktop is
unchanged.

### What screen zero was for

Before question 1 sits the screen that has to earn the four minutes the
questions are about to cost. `IPHASE` is `'voice' | 'caught' | 'q'` and sits
in front of `iStep` in `renderIntake()`; it is offered once per session and
never to somebody editing an answer.

**It is not gated on SpeechRecognition**, and the old rule saying it must be
is gone with the reason it existed. Screen zero WAS the microphone; it is now
the only argument for answering seven questions, and withholding that from
every browser that is not Chrome would be withholding the argument. The
**"Answer by voice" line** is what hides where the API is missing, exactly as
the header mic's own button does. The "speaking needs Chrome" line on
question 1 is unchanged.

**No count of researched areas or projects appears anywhere on it.** Not 86,
not 106. Those are a record of where research effort went rather than a
property of the city, they move every round, and a promise built on one ages
badly. Card 3's "11 areas" is a published finding and not a coverage count,
which is the distinction that rule is about.

**Measured, and these are the numbers to measure against.**

    375x812    812, no scroll   brand 80, headline 104, slide 331,
                                dots 6 + 10, ask 139, margins 51 + 51
    390x844    844, no scroll   brand 80, headline 69, slide 331,
                                dots 6 + 10, ask 139, margins 84 + 84
    1280x800   800, no scroll   cards 293 at 172 / 489.33 / 806.66

The slide is 331.38: 329 of content, plus the 1px border the phone's card
carries top and bottom.

**All three cards are the same height at both phone widths**, so nothing is
stretched at all. The 92% slide narrowed the column enough that card 1's
ticks wrap to match the other two.

**The margins are the screen's ledger and every round pays into it.** The
dots cost 16 (a 6px row and a 10px margin) and the card took 10 more
(padding 30/26 to 32/28, the figure 50 to 52, the gap above it 22 to 26), so
97 and 64 became 84 and 51. The slide's height is set by its tallest card
and is **not** a number to tune: anything that wants this space has to come
out of the card's own metrics, and 375 is the width that runs out first.
    1280x800   800, no scroll   brand 38, headline 110, lede 22,
                                cards 294, ask 137

The brand row is 80 rather than 38 on the phone because the sign-in pill
wraps to its own line there. The headline is 34px on the phone, which is two
lines at 390 and three at 375.

**The slack goes into the card first and the two auto margins take what is
left.** The phone's card is deliberately more generous than the desktop one:
30px/26px padding against 22, a 52px square against 48, a 25px heading
against 23, 14px ticks against 13 with a 12px gap, 22px between the rule and
the figure, and a 50px figure against 52 at three times the width. That took
the slide from 272 to 320 and the margins from 104 to 81 at 390.

**The two widths cannot both land on the same margin, and that is
arithmetic rather than a bug.** 844 is 32px taller than 812, and at 390 the
headline wraps to two lines where at 375 it takes three, which is another
34.68. Those 67px of extra free space at 390 split two ways are the 33.35
that separates 47.24 from 80.59. Closing 390 to 40 would need a 401px
slide, which is 47% of that screen for one card, so **the card is as large
as it should get and 390 keeps its air**. Do not chase the two numbers
together by typing a height: the slide's height is set by its tallest card
and is the browser's measurement, not a constant.

1280 once had 36px of overflow, fixed by moving the wrap padding from 28 to
22, the sub-line's cap from 580 to 680 so it is one line rather than two with
"them." alone on the second, and `.ezbt2` to 12px. 375 had 5px until the wrap
padding, the card gap, the rule and the figure each gave up two. **Anything
added here still has to come out of something else**, and the slack above is
what a round is allowed to spend before it starts taking.

Two soft radial orbs sit at `z-index:-2` against the grain's `-1`, both
inside `#intake`'s own stacking context, so they paint above its background
and below every word. The ground on this screen is not flat.

The microphone asks for permission **on the tap and never on load**. Handlers
are attached before `start()` so a `start()` that throws is still reported:
a blocked mic says so in `VERR` rather than sitting there.

`voiceExtract()` is **patterns only, and the screen says so**: a number
followed by cr/crore/lakh/lac/L, a few purpose phrases, the four hubs the desk
already measures, and timing words. Anything else is not understood and is not
claimed to be. The full transcript is stored in `INTAKE.voice` so a model can
read it properly later without asking anybody to speak again, and the caught
screen shows it verbatim.

After the caught screen, `nextUnanswered()` routes to the first question that
still has no answer, and `iNext` keeps skipping answered ones while `VCAUGHT`
is set. Somebody who said four things is not walked through all seven.

A 38px microphone sits in every section header. It opens a sheet that says
asking arrives with the next release and offers search instead — the
affordance now, the asking later. It hides its "set up by voice" button where
SpeechRecognition is missing.

An option tap writes the answer and re-renders in place. **Advancing is the
Continue button's job** — a mis-tap must never jump someone forward a screen.

### Every option says what it is, does, or costs

A sub-line under an option is one of three things: **what it IS** (the hubs
inside a workplace, the phases of Electronic City, the areas inside a zone),
**what it DOES** to the scoring (a named factor and a named direction), or
**what it COSTS** (what drops out, what a number becomes). The test is whether
the line could sit under a different option and still read. If it could, it is
filler and the option is better bare: a vague line under thirty options is
worse than no line at all, and nothing may say "helps us rank better".

**34 written, 2 blank.** The blanks are "Just me" and "A couple", which are
one branch in `personalWeights()`: any line true of one is true of the other,
which is the test failing out loud. They used to share "Proximity and easy
resale", which is exactly the filler this rule exists to remove.

The zone lines are **counted off `AREAS`** by `zoneContents()` rather than
written down, so they cannot drift from the data. Two names and the true
remainder: three wraps to a second line at 375 and costs that screen 95px for
one more example, and the count is what keeps two honest rather than a
selective sample.

`iqDef` has to pass `note` through for the line to appear. The workplace
question dropped it for six options and nobody noticed, because the options
had never had one.

### The profile builds; the funnel is gone

The stepped funnel counted the areas still in play, and for any realistic
budget that was 86 of 86 on six of the seven questions. A progress indicator
that never moves reads as broken, and the one question that did move it had
already said so in words underneath. It is deleted, not hidden.

What replaces it answers the question somebody actually has on question four,
which is what the desk thinks it knows about them so far. One data source,
`iqProfileRows()`, two renderers:

- `iqProfileCard(i)` — desktop, the right column above the fact card. One row
  per question: a filled dot and the answer where there is one, a hollow dot
  and the question's short name at 38% where there is not, "now" on the
  current row. The count is **answers given**, not the step number, because a
  question reached and left blank is not an answer.
- `iqProfileLine(i)` — the phone, one 42px line above the button. The same
  dots, the answers joined by middots and truncated by the line box rather
  than by a character count, so a long answer shortens instead of vanishing.

`.iqside` wraps the card and the fact so the right column can hold two things;
it is `display:contents` below the breakpoint, so the phone sees the fact
footnote exactly where it always was. **Two items placed in one grid area
overlap** — that is why the wrapper exists.

### The keyboard layer is desktop only

Number keycaps 1–9 on the options, Enter in the Continue button, `1 2 3 4 to
pick` at the foot. All of it `display:none` below 1024: a phone has no keys,
and a 22px square on every option would cost 30px of the one width that
cannot spare it.

`wireIntakeKeys()` attaches **one listener to the document, once**, and reads
the screen rather than remembering it: a number key hits whatever
`[data-ikey]` is rendered now, Enter clicks the real Continue button. Nothing
in it can drift from what the screen is showing. It returns early inside an
input, under a modifier, and when the intake is closed.

No fourth font. A keycap is two characters at 11px, and Space Grotesk, already
loaded for every caps label, sets them as well as a mono would.

### Market > Coming is a list, split on whether a date exists

Five status blocks of near-identical rows answered "how certain is this" five
times and "when" never. The split that matters is **dated against undated**,
because a project with no published date is the one that can slip for ever:
the Business Corridor was first notified in 2007. `marketComing()` groups on
`p.o` being present and never guesses, which is the PROJECTS rule about never
displaying an implied date, enforced in the renderer.

Left panel, year headings with a hairline running right; four suburban
corridors that all land 2028–2030 are **one row**, and that row takes the
**weakest** status of the four with the split stated in its sub-line, because
a group is only as delivered as its least delivered part. Right panel, the six
with no date, under "Approved does not mean funded. Funded does not mean
dated." The caveats sit in the sub-line in `--warn-fg`: the Red Line is
"Awaiting the Centre", the Business Corridor "First notified 2007, never
built".

The status chip is one column so the eye can scan "is this real" without
reading: building is a filled gradient, funded is white with a `--primary`
border, approved is `--warn`, announced is `--tile`. **Approved and funded
never share a colour** — the same rule the pipeline scorer keeps.

The last two undated rows fold behind "Show 2 more" on a phone. It is a button
toggling a class, not a `<details>`, because a `<details>` cannot be forced
open by CSS and the desktop panel shows all six — that would have needed a
second `matchMedia`.

### Grain, not corner marks

The survey registration marks are gone. They did not earn their corner: on
Home the top-left one was 89% behind the header band and the hero, and two
marks on an otherwise clean page read as decoration looking for a reason. One
`feTurbulence` layer at .3 over the gradient does what they were for, which is
to stop the ground reading as flat, and it is the same everywhere rather than
right in one corner and wrong in another.

`mountGrain()` puts one `.grain` into every `[data-grain]` host at boot: the
sign-in gate, the intake overlay (which carries the review and the placard
with it) and Home. `z-index:-1`, `pointer-events:none`, `aria-hidden`. It is
a `background-image` data URI, so it costs no request and no library.

**Anything inside a grained host that fills itself with `--bg` paints a flat
patch over the grain and reads as a strip of the wrong colour.** `.iqtop` did
exactly that: a 530x18 band above the question number on every desktop
question screen. Its background is a phone thing, there to hide options
scrolling under a sticky header, and desktop is not sticky, so the background
had nothing to do but cover the texture. The grain is the reason a rule that
had been harmless for months became visible; before adding a flat `--bg` fill
anywhere inside `#intake`, `#gate` or `#sec-home`, check it against the
ground it is sitting on.

### The ask, and the one way out

**Find areas that fit me** is the gradient pill and carries an arrow glyph.
Under it, **7 questions · About 4 minutes**: the cost is stated once, in
one line, under the thing it is the cost of. Then two quiet plain-text
options divided by a 1px rule: **Answer by voice**, which `VOPEN` unfolds in
place, and **Look around first**, which is the intake's one named exit and is
still `#iSkip`. The mic still asks for permission on its own tap and never on
render. The header mic on the five sections is untouched.

**The button names the outcome, not the work.** "Answer 7 questions" is what
the person has to do; "Find areas that fit me" is what they get for doing it,
and the seven questions are still stated, one line down, where they read as a
price rather than as the offer.

The pill carried the Enter keycap and now carries the arrow. Enter still
reaches it: `wireIntakeKeys` falls through to `#vTap` after `#iNext` and
`#iConfirm`, which is the fix for the round where the keycap was drawn on a
button the key could not reach. Nothing advertises it now, which is honest in
the other direction, and the fall-through stays because removing it would
make Enter dead on the one screen that has a single obvious action.

**Sign in is not a second exit.** The one-way-out rule is about Skip against
X, and this screen has the named exit and no X, which is what `hasProfile()`
decides. Sign in is the account door, and the gate it opens carries its own
"Browse without an account".

### `button.act` beat everything for the whole life of the redesign

Near the top of the file, in the pre-redesign layer, sat
`button.act{...background:var(--ink);border-radius:2px;font-size:14px}` at
**(0,1,1)**. `.act` and every modifier written to replace it are (0,1,0), so
the replacement never once won, and every `<button class="act">` in the app
painted as a flat `--ink` rectangle with 2px corners instead of the
`--grad-primary` pill at `--r-tile` that the tokens describe. **It is fixed.**
The block is deleted, not demoted and not out-specified at the call sites.

**One exception is why it survived this long.** `.act,.iqfoot .act{background:
var(--grad-primary)}` is (0,2,0) in its second half, so the intake's Continue
button, the most-looked-at primary button in the app, did take the gradient.
It took nothing else: it was a gradient *rectangle* with 2px corners and a
1.5px `--ink` border. A gradient showing up where you look first is a good way
to stop looking.

**Deleting a rule means reading what it alone supplied.** `.act` sets no
font-size, no line-height and no cursor, and a `<button>` inherits none of the
three from the page, so all three now sit on `.act`: `font-size:14px` as
before, `line-height:inherit` (which is exactly what `font:inherit` was
giving it, so a button in a table still sits on the table's `normal` and one
in prose on the page's 1.55), and `cursor:pointer`.

**`.small` and `.tiny` are two rules now, and that is the deliberate part.**
The later layer had written `.act.small,.act.tiny{min-height:38px;padding:8px
13px;font-size:13px}` while the old block was still winning, so nobody ever
saw that it collapses tiny into small. `.small` takes those values, which cost
it 4px of width and nothing else, because `min-height:38px` was already
governing its height and the old 5px vertical padding was never visible.
`.tiny` keeps the 12px, the 500 and the 8px side padding it has always painted
with, because four call sites choose it over `.small` on purpose and three of
them are density-critical: two stacked buttons in each of the 106 Listings
rows, and one button inline inside a sentence in search. Collapsing it would
have widened the Listings action column and set 212 table buttons at weight
700. **Neither goes under 38px**, which is already below `--tap` and is not to
be taken further.

`#intake button.ezgo` was a workaround for this bug and says so no longer. It
is `.act.ezgo` now, an ordinary (0,2,0) modifier stating the one thing the
entry screen's button genuinely is, which is a wider, taller, fully round
pill. Its `opacity:1` went with the `button.act:hover{opacity:.87}` it existed
to undo.

**What it cost, measured rather than eyeballed.** 338 `.act` instances across
43 screens and overlays at 375x812 and 1280x800, against `git show
HEAD:index.html` served on a second port: same 338 buttons, same eleven
computed-style groups with the same counts, every one of them now at 15px with
a gradient or its designed ghost fill. Every screen height is within 1px.
`.iqfoot .act` goes 45.02 to 46.02, which carries intake q2, q3, q5 and q6 up
by one pixel at both widths and the review screen by one at 375. Listings does
not move at all, at either width, which is the `.tiny` decision paying for
itself. The scoring digest is identical: `fnv 88857624 / djb 512a245a`, 3,492
lines.

**Two pre-redesign selectors beside it looked like the same bug and were
not.** `.toggle`, `.toggle button` and the `input/select/textarea` rule at
`border-radius:2px` had **no later rule competing with them at all**, so
nothing was being shadowed and deleting them would have revealed the UA
default rather than a better rule. They were simply un-redesigned: 18 of the
26 form controls that reach the screen still painted at 2px against the 4
redesigned one at a time by scope, and the one `.toggle` on screen was a
square box with a 1px `--ink` border. **Both are done**, in the round after
this one, by stating the tokens rather than by deleting anything. See
"`.toggle` and `.segmented` are the inverse" above, and "the form control"
in the file itself.

### What the funnel left behind

The stepped funnel is deleted (see above), but two of its rules outlived it
and the replacement keeps them:

- **A question nobody has reached is not answered**, whatever `iqDef` says.
  `zones` and `work` report `done:true` before anybody has seen them and the
  rest carry a default, so an ungated indicator is full before the first tap.
  `reached = INTAKE.done || i<=cur` is the gate; editing a stored profile is
  the other case, and there everything is answered.
- **It reads the current screen's answer**, not the previous screen's, so
  picking a budget fills its own row rather than the next one.

**Two things reduce the area count: budget, and the commute ceiling.** Zones
are a preference by `ZONE_PENALTY`, the timeline narrows projects rather than
areas, and the rest move weights. Every count still comes off `areaStages()`,
which is the predicate the five are filtered by, so nothing on screen can
claim a filter the shortlist does not run.

`.iqbody:has(.ipline){padding-bottom:0}`: the 29px under the options existed
to clear the sticky footer, and the building line stands in that gap rather
than the screen paying for the space twice. On a phone "Question 2 of 7" is
visually hidden, because the dots and the count say it in the same glance one
line below.

On desktop Back is absolutely positioned in the overlay's own margin. In the
row it cost the screen 54px and moved everything beside it between question
one and question two.

### The waterfall on the review screen

`areaWaterfall()` folds over `areaStages()` rather than listing the filters a
second time, so a filter added to the five appears here without anything being
kept in step by hand. A stage that removed nothing is shown at full width with
a dash; a stage that is not switched on is not drawn at all, because a labelled
bar tells a buyer that filter ran.

`.wrow` sets `line-height:1.3`. At body's 1.55 the three stages cost the
review screen 15px it does not have.

### One way out, and somewhere to land

There is never both a Skip and an X on the same screen. `hasProfile()` decides
which one exists:

- **With a stored profile**, the X in the corner, and nothing else. They have
  somewhere to return to, so closing returns them there — the section
  underneath is untouched, so Market > Compare is still Market > Compare.
- **Without one**, no X at all. One named exit, **"Browse without answering"**,
  at the foot of screen zero and of question 1 only. `scrVoice()` makes the
  same `hasProfile()` test `iqExit()` does, and it has to: the entry screen is
  the landing page for a returning-but-signed-out person now, and that person
  has the X, so drawing the named exit as well would put a Skip and an X on
  one screen. It did, for exactly as long as it took to measure the four
  states, which is the argument for measuring them. Not "Skip": that implies
  losing nothing, and what is lost is every personalised thing downstream.
  After question 1 there is no exit, because they have started and Back is the
  way back. The review screen and the placard have none either.

Taking that exit lands on Explore in the **generic state**: the **top 20** on
the investment score, the mode control relabelled **"Ranked for everyone"**
rather than "Your 5", a card at the top saying so with a way back into the
questions, and "See all 86 ranked" into the one ranked sheet. Twenty, not
eighty-six: somebody who skipped the questions has the least frame for what
they are reading, and a screen of 86 rows is the thing the restructure exists
to prevent. `genericCard()` **does not close**. Without it the screen is just
a list and nothing explains why it is not the five they were promised.
Answering the questions is what removes it.

Between the last question and the placard sits the **profile confirmation**.
Nothing is recommended until the person agrees we understood them, each row
jumps back to its own question, and the "what this rules out" card counts the
exclusions off the same filters the shortlist uses rather than estimating.

Two placards from one data set: `placardLive()` and `placardInvest()`. Both
carry rank out of 86 and a flood tier where one exists, and both link to the
weights through a card that **reads the live table** rather than restating it,
so a weight change cannot leave stale copy behind.

## Navigation

Five sections in `SECTIONS`, wired by `data-sec` on `.sb-item` to `<section
class="sec" id="sec-<name>">`:

**Home · Explore · Market · Listings · Your activity**

The fifth section is still `shortlist` in every id, hash and `SUB` key — only
its label changed. Do not rename the key; persistence and deep links ride on it.

`goSection()` is the single entry point. It sets `SEC`, toggles the `.sec`
containers, calls `paintPanels()`, then calls that section's renderer. Add a
case there if a new section needs one.

Sub-state is split across three variables, which is deliberate and is the thing
most likely to trip you up:

- `SUB` is keyed by section — `SUB.explore`, `SUB.shortlist`, and `SUB.guide`.
  `SUB.guide` is the open article, not a section of its own.
- `EXMODE` is Explore's mode: `five` | `ranked` | `position` | `discover`.
  `search`, `momentum` and `terminal` are still accepted by
  `setExploreMode()` and reachable, but are not on the control.
  **`ranked` is a tab only where `five` is locked**, which `paintExploreTabs()`
  decides and `setExploreMode` enforces by rewriting `ranked` to `five` when
  `canSave()`. `defaultExploreMode()` is what somebody lands on rather than
  what they left behind.
- `MSUB` is Market's sub-tab: `moving` | `compare` | `coming`. It is outside
  `SUB` because `SUB` is keyed by section and the guide already owns a key
  inside Shortlist.

### Panels

A `<section class="panel" data-sec data-sub>` is shown by `paintPanels()`
toggling `.on`. Three rules, not one:

- `data-sec="guide"` shows when Shortlist is on its `guide` sub-tab *and*
  `data-sub` matches `SUB.guide`. Guide panels are mounted into `#artBody`.
- `data-sec="market"` shows when Market is open *and* `data-sub` matches `MSUB`.
- everything else matches `SEC` and `SUB[sec]`.

Panels are relocated into their section at boot by the `put()` block. **Any new
market panel is picked up automatically** by
`put('section.panel[data-sec="market"]','sec-market')` — do not append one by
id. A panel left where it was authored will sit outside every `.sec` and never
appear, which is silent: `paintPanels()` will still give it `.on`.

Anything that changes `MSUB` must call `paintPanels()` as well as
`renderMarket()`. `renderMarket()` only fills `#marketPane`; it does not touch
the static panels beside it.

### Nothing is persistent except the nav

There is no masthead. A bar carrying the local-mode status, "Change my answers",
Settings and five counts used to sit above every section, which cost about a
third of a screen on all sixteen of them. Its pieces live where each one is
about:

- the profile and its Edit link — Home, as one pill
- the five counts and the progress bar — Your activity
- sharing status — the foot of Home, plus a green dot in the Home heading
  when a workspace is live. Amber and red stay at the foot, where the text
  that explains them is.
- Settings — the nav, Your activity, and the command palette

Resist putting anything back up there. If something seems to need to be on
every screen, it probably belongs on Home.

### Home is three sections, and all three are always there

The old Home described the state it was in: a hero, your three areas, what
moved. Somebody who had answered nothing saw a page saying so. **The problem
was never that Home came first, it was that Home was empty**, and an empty
first screen teaches nothing about whether the product knows anything.

    A  Best suited to your answers   the five, or a prompt in the SAME slot
    B  Areas you added               what they pinned, or the invitation
    C  Bengaluru this week           three findings, three areas each

**A keeps its slot when there are no answers.** The heading stays and a
compact prompt fills it, so answering fills a labelled space rather than
reorganising the page under somebody. Desktop puts five across, the phone
shows three of the five and says "See all five"; all five are in the markup
and CSS hides two, so there is one renderer and not two lists.

**When nothing is pinned, the invitation IS section B**, not an empty box
beside one. The button carries the count off `AREAS.length` rather than a
typed number, and relabels itself once something is in there.

**C is computed, never written.** `briefGroups()` returns all nine from the
same functions every other screen reads: rising and cooling off `mktMoves()`,
which is `growth26 - growth25` for the 17 Knight Frank track, and the froth
group off `frothList()`, which is `(ask/reg)-1` for the 13 with published
deeds. A group with fewer than three qualifying shows what qualifies and
**says so** rather than padding to a round number, and an area already pinned
drops out of C entirely, because otherwise it is on one screen twice: once as
something they chose and once as something being suggested to them.

The hero stays above all three. `nextAction()` picks it from state and
returns `{state, line, cta, go}` — four states, each naming an action rather
than describing the situation:

    empty      nothing tracked          → Explore
    tracked    tracked, none visited    → the route plan
    visited    visited, none shortlisted→ Your activity
    short      something shortlisted    → that property, with checks outstanding

**Home stopped being a two-column grid.** It was `1.65fr / 1fr` with the hero
left and "what moved" right; a section laid out in the 1fr of that split is
what clipped "Sarjapur Road" to "S". Each section brings its own grid now and
the wrap is a plain stack.

### The pin is one control on seven surfaces

`pinBtn(name)` draws it, a single **capture-phase** listener on the document
handles every one of them, and `paintPins()` repaints the circles in place
rather than re-rendering three long lists to fill one of them. Capture, not
bubble: a pin sits inside a card that opens on click, and a bubbling handler
would run after the card's own and open the panel anyway.

It is on Explore's ranked rows, the market table, the map popovers, the
detail panel's own heading, Home's five, Home's briefing and the investment
placard's three cards. Areas only: a project and a locality are not what
"Areas you added" holds.

**The seventh is a worded button rather than a circle**, because it sits in a
card's action row beside "See N projects" and a bare circle there would be
the only unlabelled control on the screen. It is still the same `data-pin`,
the same capture listener and the same `paintPins()`: the only addition is
that `paintPins()` writes `.pint`'s words as well as the aria-label, because
a toggle whose words never change is a control that lies the second time you
press it. There is no second builder and no second handler.

**It is deliberately NOT behind `requireAccount()`**, which every other
saving control is. The lock list is work that would be lost: a note, a score,
a visit date. A pin is which areas somebody wants on their own first screen,
and the person most likely to make one is the signed-out visitor who has just
taken "Look around first" and landed on a Home whose middle section is the
invitation to make one. Gating it would put the account in front of the thing
that demonstrates why you would want one. Pins persist exactly as the intake
does: local for everybody, `desk_prefs` under their own key when there is a
workspace.

### "Look around first" lands on Home

It used to land on Explore's ranked 86, because with no answers there is no
"your five" to show and a card asking them to answer the questions they had
just declined would have been the wrong landing. That reasoning was sound
while Home was empty. Home holds A's slot open under its own heading now,
says what the five would be and how to get them, and carries the briefing and
the pin invitation besides, so they arrive somewhere already theirs rather
than at a list of 86.

### Where things live

Explore is the three modes and nothing else. It is not a page to scroll.

- Market owns every full-city table and all market commentary.
- The guide owns prose that teaches rather than ranks — including the returns
  arithmetic and why the portals disagree.
- Shortlist owns the costs, legal checks, negotiation and the guide articles.

Two screens showing the same 86 rows is the failure mode this structure exists
to prevent. Before adding a list or a chart, check whether Market > Compare or
Explore > Position already carries it.

## Market Trends leads with a table

The section is **Property Market Investment Trend**. The nav rail says
"Market Trends" because the full phrase takes two lines in 211px, measured at
62.94px against 44.7 for every other item; the section's own `<h1>` carries
it in full and is no longer visually hidden.

**Moving is a table now, and price growth and rental growth are the first two
columns after the name**, in `--primary` heads, because they are what an
investor opens this section for and they were four taps deep: behind a tile,
behind a sheet, behind a ranked list. The sort runs on either of them, and
there are filters for zone and for hiding high flood risk.

**A dash is not a zero.** 17 of 86 locations are tracked for growth and 13
have published deeds; everywhere else has no figure, which is a fact about
the record rather than about the place. Nothing fills a gap with 0, an
unpublished figure sorts **last** and never first, and the line under the
table says which is which.

The table scrolls inside itself at `max-height:58vh` with a sticky head: 86
rows left at their own height buried the tiles and the ten sheets under a
page and a half.

**The phone keeps the name and the two growth columns and drops the other
five**, which go into the row tap, where the area panel already holds all of
them. The name carries one risk word where there is one, "floods" or
"slowing", so the thing you would want to know before tapping is on the row.

The KPI tiles and the ten metric sheets are unchanged and sit below the
table. This replaced the Moving layout; it did not add a sixth destination.

**The one-screen budget is gone with it.** Moving measured 1.00 screens and
that rule is retired: a table of 86 scrolls by design. Measured now: 1.70 at
375, 1.66 at 390, 1.63 at 1280. What follows describes the tiles, which are
unchanged and still have their own floors.

One markup, two grids, breaking at **1024px**. The same DOM lays out as a
phone dashboard and as a twelve-column desktop one; there is no second design
and no second template:

    .mgrid    hero + four tiles   2 columns on a phone, 5 equal across the
                                  full width on desktop
    .mwide2   momentum quadrant   stacked on a phone; 7 columns and 5 on
              + ranked gap bars   desktop, quadrant at least 270px tall
    .mhalf    flood, supply,      3 across on a phone showing their headline
              zone health         only; 3, 5 and 4 columns on desktop with
                                  the charts

A dashboard is not prose, so `#sec-market` drops the 820px reading width on
desktop. The header carries the title, the sub-tabs, the zone filter, the
period selector and Export on one row: `marketCtl()` renders into `#mktCtl`
inside the header, not on top of the pane, and clears on the other sub-tabs.

**Mobile minimums, which are floors and not targets:** 14px tile padding,
19px value, 9.5px label at .07em, 9px gaps, every tappable tile at least
64px, the quadrant at least 104px with no circle under 21px. When all of that
would not fit, **a panel moves into its sheet rather than shrinking below
them** — which is why flood, supply and zone health show one figure each on a
phone and keep their charts for the sheet behind them. The sheets are the
same on both widths.

Both widths measure **1.00 screens**: 812px at 375×812, 800px at 1280×800.
Anything added to either has to come out of something else.

`.mdesk` is the one panel that is desktop-only — the ranked asking-over-deeds
bars, which on a phone are the hero's sheet rather than a second copy on the
dashboard.

`openMetricSheet(key)` builds every sheet, and each one has the same four
parts: the chart, the ranked list, a **Read it this way** line, and the source.
`METRICS` holds the titles. The sheets reuse `openSlide`, so they inherit the
dismissal registry; they are not a new overlay.

**The ranked 86 lives in exactly one place** — the `rank` sheet, reached from
Compare's "See all N ranked" and from the analytics panels. Compare itself is
pick-up-to-three with the same ten rows every time. Do not put a table of 86
on a tab again.

A period selector and a zone filter sit in the header on desktop. The period
genuinely re-reads `KFCITY`; the zone filter touches only the location-level
panels, and the header says so in a line, because a filter that silently fails
to filter the big numbers is worse than no filter.

Central is greyed in zone health and labelled with its unit count rather than
its quarters-to-sell, because 187 units cannot carry that figure. The same
rule governs the hero: below `FROTH_FLOOR` (5) locations with registered
deeds, **no median is shown at all**. The big slot carries words rather than a
percentage — at 23px a number is read before its caption, so "+43%" over two
locations would land as a finding whatever the sub-line said. The count is
stated, and the per-location gaps still appear in the sheet, because each of
those is a real observed figure; only the summary needs the sample. Absence
and thinness read differently: zero locations says no deeds are published. Flood sits
here as market exposure — a donut of the published tiers across the city. It
is the same data as the per-area warning doing a different job, and it is
still not scored.

## Desktop layouts

Every section drops the 820px reading width at **1024px and up** except the
guide articles, which keep it: prose at 1068px is unreadable and line length
beats filling space. Before this, four sections floated in an 820px column
with 106px of dead space either side.

One set of markup throughout. Only the grid changes at the breakpoint, and
`matchMedia` appears exactly once (the Board, below) where a grid could not
express the difference.

    Home        1.65fr / 1fr — hero left, "what moved" right, three area
                cards across beneath. Source order is unchanged, so the phone
                is unchanged; the grid places them by row and column.
    Explore     400px left / map right, a persistent split. The left column
                scrolls on its own and the map is sticky, so changing mode
                never moves the map. **Map is not a mode here** — the toggle
                switches the left column between Your 5 and Position, and
                `setExploreMode` rewrites 'discover' to 'five' above 1024.
                A phone keeps all three.
    Listings    232px sticky filter rail / table. Clear at the rail's top, a
                live match count at its foot.
    Your        232px rail — counts as a 2x2, then the views vertically with
    activity    a divider after Route — and the panels fill the rest. The
                Board becomes three status columns.

**A bare `display:grid` on a section overrides `.sec{display:none}` and leaves
every section on the page at once.** Three rules did this and every page got
two to three screens taller before it was caught. Scope the display to the
open state: `#sec-explore.on`, `#sec-shortlist.on`, `#p-areas.on`.

The map panel is shown or hidden by `#sec-explore[data-mode]`, not by an
inline style, because a media query cannot beat an inline style. That flag is
also what lets the split keep the map up in all three modes. The mobile rule
uses `:not([data-mode="discover"])`, which is more specific than a bare
descendant selector, so the desktop override needs `[data-mode]` on it to win.

Rails use `position:sticky` and set **no `overscroll-behavior`**, so reaching
the end of a rail hands the scroll back to the page rather than trapping it.

**A grid cell is not a stack.** Two items placed in the same named area overlap;
two items given only a `grid-column` are auto-placed into successive *rows*,
which is how Listings ended up with a screen of white between its tabs and its
table and how Explore drew its tuned bar underneath its cards. A column that
holds more than one thing needs a wrapper — `.exleft`, `.lbody` — and the
wrapper is `display:contents` below the breakpoint so the phone never sees it.
Where a rail must span the body's rows, place every child explicitly by row
rather than relying on auto-placement.

### Copy rules

**No em dashes in anything a reader sees.** Each one becomes the punctuation
the sentence actually wants: a comma for an appositive, a full stop where both
halves are independent clauses, a colon where it introduces what was just
announced. Code comments keep theirs, and a lone — in a table cell is a
"no value" placeholder, not prose. Never leave a double space behind one.

**The product is not 2BHK-only.** Copy says "a flat", "typical rent", "a
listing". Where a figure genuinely is a 2BHK figure it keeps the label and
says why: `AREAS.rent` and `SOC.sz` are 2BHK-only, so they read "2BHK rent,
the only size we hold rent data for". Never relabel a 2BHK number as if it
covered every size. Listings has no size filter and never did; the dataset is
2BHK-based, which is a data limit to state, not a filter to remove.

**An empty state says what is missing and why, and never implies fault.** A
missing registered figure is a fact about the record, not about the area, the
seller or the buyer. "not published / none published here" said the same thing
twice and read as an accusation, and naming the sub-registrar as the party
that "does not publish" only moved the accusation one office along. **Do not
tell a reader that somebody has failed to publish something. Say it is not
available publicly**, which is the part they can act on. The tile is "Not
available" over `NODEEDS`, one string at the top of the script and the only
copy the two call sites — the area panel's Registered deeds tile and the
investment placard's money block — are allowed to read. The same goes for
"not quoted" on a project.

**Seven other places still make the older claim** and are listed here rather
than changed in passing, because four of them sit on Market's one-screen
budget: the market table's foot ("a figure nobody publishes"), the froth
hero's value ("No deeds published") and its two thin-sample states, the
corroboration note on the Prices tab, and "No rate published for this
project" / "No letting figure published" on a society. A round that moves any
of them has to re-measure Market. Where the gap is the tool's, the copy says so:
the voice screen's no-match state names the three patterns the matcher catches
rather than telling somebody that nothing they said counted.

**The foot of the page is one line.** Eleven px, muted, with an asterisk that
opens the full note as a sheet. The long version lives in `FULLNOTE`.

**A caveat names what is uncertain. A disclaimer covers the writer.** The foot
used to end "Nothing here is advice", which spends trust rather than building
it, and `FULLNOTE` opened by listing what its author is not qualified to be.
Both now say what the figures are, when they were captured, which ones are
estimates and which two sources disagreed, and then that a lawyer does the
title and a CA does the tax. If a line ever has to hedge, it names the thing
that is uncertain: "drive times are modelled, not measured" earns its place,
"this is not advice" does not.

### The map's box keeps changing under it

Leaflet measures its container once, and a container with height 0 renders
nothing and throws nothing. In the split the map has a box in every Explore
mode, so it can be created after boot, resized by a mode switch, by the nav
collapsing, or by the window. `mapKick()` builds it if it does not exist and
has real height, otherwise calls `invalidateSize()`; `mapKickSoon()` debounces
that behind a frame. It is called on entering Explore, on every mode change,
on nav collapse and on window resize. **Do not assume the map was built at
boot** — at boot the section is hidden and the container is 0 high.

### The nav rail collapses

`NAVMINI` toggles `body.navmini`, which takes the grid from 212px to 64px,
hides `.sb-lab` (visually, not from screen readers) and puts each item's name
on its `title`. The state is one key through the existing store. It exists
only at 901px and up; a phone uses the bottom bar and never sees the control.
Collapsing changes the map's width, so it calls `mapKickSoon()`.

The Explore filter card is borrowed DOM, like the calculators: `openFilterSheet()`
moves it into the slide-over and `returnFilters()` hands it back, so there is
one filter card and its handlers keep working.

`renderWorkPins()` marks the chosen workplace on the map using the enriched
coordinate of the micro-market each hub sits in — our own data, never a
coordinate typed in from memory — and the tooltip says exactly that.

### Equal heights come from the grid

`min-height` on a card is a number somebody typed, and `height:100%` on a
stretched item clips anything taller than the row. Where cards in a row should
match, `align-items:stretch` on the row is the whole fix: say nothing about
the card's height and it sizes to its content while the grid equalises it.

### The scatter names only what can be read

Eighty-six labels on one plot is not a chart. Position gives a standing label
to the five the desk recommends and to everything in the cheap-and-climbing
quadrant; every other dot names itself on hover, on focus and on tap. If that
corner ever holds enough to overlap again, cut by score inside the quadrant
rather than turning the labels back on everywhere.

A label is centred on its dot, so a dot near either edge had its name sliced
by the plot's own `overflow:hidden` — 17 of 86, up to 57px, twelve of them
standing labels. A dot in the outer fifth now carries `edgeL` or `edgeR` and
anchors its label at the dot's centre instead, reading inwards. The threshold
is a percentage of the plot, so it holds at any width; check it with the
label's box against `.posplot`'s padding box, not by eye.

### Explore's left column scrolls on its own

`.exleft` is `max-height:calc(100vh - 170px)` with `overflow-y:auto`, so a
list of 20 areas in a 630px column is cut at the fold. Two things make the
cut read as "more below" rather than as a fault:

- **The scrollbar is drawn, not borrowed.** The engines this runs on use
  overlay scrollbars: `scrollbar-width`, `scrollbar-color` and
  `::-webkit-scrollbar` all measured `offsetWidth - clientWidth === 0`. The
  native one is hidden outright and `.exbar` draws a thumb instead, sized
  `clientHeight² / scrollHeight` and moved by `scrollTop / room`. It is a
  sticky, zero-height box pinned to the top of the scrollport whose `::after`
  is the thumb, so it costs no layout.
- **A 34px fade at the foot**, `.exfade`, which clears once there is nothing
  left to scroll (`.atend`). The chip row carries the same idea as a mask on
  its right edge, cleared the same way.

`exleftFade()` drives both and is called on scroll, on resize and from
`setExploreMode`. No `overscroll-behavior` is set, so reaching the end hands
the scroll back to the page.

### One prompt, not two

The non-personalised Explore used to stack the quiet `.tuneask` prompt, the
loud `genericCard()` and the "Top 20 of 86" line before a single area. The
loud one carries it on desktop and the quiet one is hidden there; a phone
keeps both, which is why the rule is scoped to the breakpoint rather than
deleted from `renderTuned()`.

### `[hidden]` is not display:none unless you say so

`[hidden]{display:none}` lives in the UA stylesheet, and **any author rule
that sets display beats it**. `.pclose{display:inline-flex}` did exactly
that: the intake's X carried `hidden=true`, reported `hidden === true` to a
script, and rendered at 1220,16 all the same. There is a global
`[hidden]{display:none!important}` now, because the next component to set
display on a hideable element would do the same thing.

**And the audit that passed it is the more important lesson.** The exit-rule
check asked `!x.hidden && x.offsetParent !== null`, short-circuited on the
attribute, and reported "no X" for an X that was on screen — it asked the DOM
what it intended rather than what it painted. **Measure the rendered box.**
A visibility check is `width > 0 && height > 0 && visibility !== 'hidden' &&
display !== 'none' && opacity > 0.05`, never the `hidden` property.

Reproducing a no-storage state also has to be done from **outside the app**:
clear localStorage, sessionStorage and IndexedDB from a different page on the
origin, then navigate in. Clearing from inside a tab that has already booted
leaves the app's own in-memory state behind.

### The lens row has no scroller

Seven chips and a Filters button do not fit the map column, and three rounds
of styling the overflow — height, radius, gap, fade — never changed that.
There is no scroller in the row now and no mask: `renderLensRow()` shows as
many chips as it has **measured** room for, puts the rest behind "N more",
and keeps Filters in its own slot behind a `flex:1` spacer. Nothing scrolls,
so nothing can be cut.

`lensFit()` measures in a hidden probe that renders a real chip per lens, a
real overflow control and a real Filters button, and subtracts all three
plus the 12px gap before placing a single chip. Guessing that reserve is how
the row kept ending one chip short. Three chips is the floor; below that the
narrow shape is the honest one.

**The row is rendered by a `ResizeObserver` on itself**, not once at boot:
the grid settles after boot, and a row measured too early showed three chips
where four fit.

`LENSMRU` is most-recently-used order, so choosing from the overflow swaps
the new lens in for the chip used longest ago and what somebody just picked
is always visible.

**The lens orders the list beside the map, and it did not used to.** The
tiles sorted on `LENS`; the column next to them was always ranked on the
investment score, so choosing "Rental" recoloured the map and left the list
in the order it was already in. One comparator, `lensCmp()`, now decides
both, and `pickLens()` re-renders the list as well as the map. Writing the
order twice is how the two came to disagree, and the tiles' own copy was
missing `froth` and `stage` as well: both fell through to price growth. The
list prints what it ordered on, because a list ranked by rental yield that
shows only the investment score explains nothing.

`lensCmp` sorts an unpublished figure **last**, never first. A dash is not a
zero anywhere in this app and least of all at the top of a ranking.

Below 1024 the arithmetic stops working at all — 354px of usable width
against a 110px Filters button and an 86px chip — so the phone gets a
different shape for the same state: a "Colour by" dropdown taking the
remaining width, Filters as a 42px square with its count on the corner, and
all seven lenses with **full names** in a bottom sheet. It is the only place
"Asking vs registered" has ever been readable. One handler, two
presentations.

Chips keep the 999px pill; Filters takes 13px, because it is a control and
not a lens.

**"N more" is an inactive chip, not a lesser control.** It was a dashed
outline on a transparent ground at 13px/700, and on a row of solid pills it
read as a placeholder rather than as something tappable. Every property is
the chip's now, colour included; only the chevron is drawn separately, and it
stays `--muted`. Grepping for what a thing should match is cheaper than
inventing a second appearance for it.

**The row is measured across its content box.** `renderLensRow()` passed
`getBoundingClientRect().width` to `lensFit()`, which is the border box and
28px wider than the space the chips actually have, so the row fitted one chip
too many and pushed Filters 8px past its own right padding. It reads
`clientWidth` minus the two paddings instead. The inset is 14px on each side,
the same as every other panel, and that is the number to check: left inset
14, right inset 14, chips, "N more" and Filters all 44px tall. One chip fewer
at 1280 is the correct consequence, not a regression.

### The chip row: the cut, not the layout

**This describes the scroller, which no longer exists** — the section above
replaced it. It is kept because the finding is what sent the round there.

The scroller and Filters were two flex siblings that divided the row. Neither
was positioned, neither was `width:100%` with the other layered on it, and the
gap between their border boxes was 12px at every width: 672–1156 then 1168 at
1280, 672–1316 then 1328 at 1440, and the whole row with no Filters button at
375. **They never overlapped by a pixel.**

What read as a chip running under the button was the **cut**. The scrollport
was narrower than its content at every width (744px of chips in 484, 644 and
311), so some chip always landed on the right edge, and 34px of fade was not
enough to kill a 13.5px glyph: half a letter sat legibly twelve pixels from
the button and the eye joined them up. Widening the fade to 56px treated the
symptom; removing the overflow was the fix.

`.atend` clears the mask when there is nothing left to scroll, so the last
chip is fully readable at the end of the scroll: measured 993–1155 inside a
scrollport ending at 1156, 13px clear of Filters. Measure this by the boxes
and by a screenshot at the end of the scroll, not by the boxes alone — the
boxes were right the whole time.

### The header band has a gutter wider than its own corner

`.sechead` is a full-bleed white card with `margin:0 -18px` and
`border-radius:0 0 24px 24px`. Explore's right-hand controls — the search row
and the mode toggle — are justified to the content edge, so with the default
18px padding they ended exactly on the padding line, inside the 24px curve,
and read as sitting half outside the card. The desktop rule gives that band
26px on the right and bottom. Measure it as the gap between the control's box
and the band's border box, not against the content box, which is zero by
definition.

### The intake has two columns and a fact that is not about us

Above 1024 `.iwrap` becomes a grid: the question at a 540px cap on the left
with Continue at the foot of its column, and `.iqfact` on the right,
vertically centred. Below it the same markup is the phone screen it always
was, and `.iqfact` collapses to `.iffoot`, two muted lines and a 13px glyph
under Continue.

**The phone must not grow, and it did not.** Every question screen measures
exactly what it measured before the fact existed. The footnote is paid for
out of `.iqbody`'s bottom padding, which was 110px to keep the last option
clear of the sticky footer and is now 29px: a `position:sticky` footer
un-sticks into flow at the end of the scroll, so most of that padding was
never doing anything.

**`FACTS` holds seven, one per question, rotating, and none of them is about
this product.** A fact that sells the thing somebody is already using is an
advertisement wearing a figure, and it makes the other six less believable.
Each carries its source, and where the number is market convention rather
than a statute the source says so rather than dressing it up.

Two specificity traps, both hit while building this:

- `.iwrap h2` is (0,1,1) and beats `.iqh` at (0,1,0), so the desktop rule has
  to be `.iwrap h2.iqh`.
- The desktop `.iqbody{max-width:540px}` caps the placard too, because the
  placard is also an `.iqbody`. It is undone by
  `#intake .iwrap:has(.plgrid) .iqbody{max-width:none}`.

### The review is one card, not seven boxes

Seven floating `.pcard` boxes read as a form somebody has to check. One
`.rvcard` with hairline rows reads as a document about them, which is what it
is. Above 1024 the screen splits 0.78 / 1.42: the heading, the rules-out card
and the confirm button on the left, the card on the right, because the card
is the subject of the screen and gets the wider half.

**All seven rows must render whole.** A half-row at the bottom is worse than
no row, so measure `.rvrows` content against container rather than looking:
`flex:1 1 0` across seven rows rounded down and cost three pixels, which
clipped the last one invisibly. It is `flex:1 0 auto` now, and the screen is
bought back from the chrome around the rows rather than from the rows.

One component, one relaxed rule: `.rvwhy` is `nowrap` with an ellipsis on
desktop and wraps on a phone, where there is vertical room and the page
scrolls. Do not fork it.

Two more specificity traps, both from sharing `.iqbody` and `.iqh` with the
question screens, which is the same mistake the placard made:

- `#intake .iwrap:has(.rvgrid) .iqbody{max-width:none}` undoes the question's
  540px cap.
- `#intake .rvleft h2.iqh` is needed to beat `.iwrap h2.iqh`, which is
  (0,2,1) and sets the question's 42px.

**The rules-out card carries figures, not a sentence.** `rulesStats()`
returns a figure, a unit and a reason per filter, counted off the same
filters the shortlist uses. Nothing in it is written down.

**A zero is turned round rather than printed.** "0 of 86 areas excluded" is
the arithmetic; "All 86 areas reached" is the fact it produced, and it is the
same information read the way somebody wants to hear it. The claim stays
inside what the filter actually tested, which is a 1,000 sqft flat at each
area's own basis price across the 86 researched areas, not every address in
the city. Only the budget's area count does this; the project count prints
its number either way.

**There is no "next fact" teaser.** Teasing a fact is worse than showing one.
The rotation dots stay.

### The placard is a grid, and the map always names all five

Four children of `.plgrid`, **placed** rather than reordered: map and the
how-this-was-worked-out card and the projects in column 1, the ranked areas
spanning column 2. Below 1024 `.plgrid` is `display:contents`, so the phone
sees DOM order, which is the order it has always had.

**The locked placard shows all five pins, named.** It used to show one.
Hiding which five they are was the only thing the lock did that persuaded
nobody: seeing the shape of the answer is what makes the ranked detail behind
it worth signing in for, and the caption says exactly where the line is.
`renderPlacardMap()` is always passed the full five.

### The investment placard had no desktop layout at all

The live-in placard got its grid rounds ago; this one was missed, and at 1280
it drew the 560px phone column in the middle of the window with the lock card
floating over the whole page. `.iwrap:not(:has(.iqfact))` at (0,2,0) is what
holds it there, so the fix is the same shape the live-in placard already
uses: `#intake .iwrap:has(.pigrid)` at (1,2,0).

One set of markup, as everywhere else. Below 1024 `.pihead`, `.pihl`,
`.pigrid` and `.pibest` are `display:contents` and `.piacts`, `.pidesk`,
`.pimoney` and `.bfdesk` are `display:none`, so **the phone renders exactly
what it rendered before**: measured 1,220px locked and 1,187px browsing at
both 375 and 390, which is what it measured before the round.

    header      spans the width: the kicker, "Where money grows" in
                Instrument Serif at 40px, the profile sentence, and
                Edit answers / Open the map pushed right. The foot that
                carries those two on a phone is `display:none` here
                rather than drawn twice, which is what the `pifoot`
                class on `placardFoot(cls)` is for.
    cards       1.15fr / 1fr / 1fr. The first is wider, keeps `.top`'s
                --primary outline and carries BEST FIT.
    locked      `.plockwrap` takes `grid-column:2 / span 2`, so
                `.plockcard`'s own 50%/50% centres it over those two
                columns and not over the page. blur(4px) at .45 there;
                the phone keeps 3.5px at .5, because the phone did not
                change.

**Four things render only above 1024**, and that is the deliberate cost of
"mobile is unchanged": the liquidity bar, the asking figure with its growth
chip, the deeds line and the two buttons. They are in the markup at every
width and hidden by one media query, so there is one renderer and no width
test in script.

**A missing deed is stated, not left out.** Two of the current top three have
no registered deeds, and one deeds line across three cards would read as "no
gap here" on the other two, which is the opposite of what absence means. The
same goes for the project button: where `nearbyCount()` is 0 the card says
"No researched projects here" rather than offering "See 0 projects".

**The index is the rank, and passing `.map`'s own index was a real bug.**
`ranked.slice(1).map(rankCard)` gave the two locked cards the numbers 1 and 2
and handed the second one the `.top` outline as well. Blurred at half opacity
nobody ever read either, which is the argument for reading the markup of a
locked surface rather than looking at it.

**Equal heights come from the grid.** `.pigrid` is `align-items:stretch`,
`.pibest` is a flex column so the card inside it takes the height the chip
above it would otherwise cost, and `.pimoney` takes `margin-top:auto` so the
three money blocks land on one line whatever sits above them. No card states
its own height.

Measured at 1280x800: content bottom 751.56, no scroll, in both states. At
1024 it is 844 against 800, which scrolls by 44px; the live-in placard at the
same width is 1,280. **The back arrow is clipped at exactly 1024 on both
placards** — `.iqtop .iqnav{left:-58px}` against the wrap's 32px padding puts
it at -26 once the wrap fills the window. That is pre-existing and shared, and
`left:-24px` on both would fix it; it is written down rather than changed,
because changing it moves a screen this round did not measure.

### The greeting, and the one rule the sub-line has to keep

`homeGreeting()` returns `{h, sub}` and is the only thing that writes either.

    signed out, or no name on the profile   "Your search", no sub-line
    a name, first session                   "Welcome, Arun"
    a name, since then                      "Welcome back, Arun"

    sub-line, before the questions          "Let's find where you should buy."
    sub-line, after them                    "Your search, day 12"

`GREETED` is read once at boot and written immediately, so the word is the
same for a whole session rather than changing the second time Home is opened.
The day count comes from the profile's own `created_at` and is **dropped
entirely when that is missing** — an invented day one is worse than no day.

`#homeSub` exists again after being deleted, and the rule that deleted it
still stands: it must not repeat the heading. "...and this becomes your
search" under a heading reading "Your search" is what that rule was about.

### Not done, and why

Listings was asked for a three-up card grid. It has no cards: it is a
sortable eleven-column table, and its sort control is the table head.
Building cards would either fork mobile and desktop or change the phone,
both of which the brief ruled out. The rail landed; the table kept its
width. Converting Listings to cards at both widths is its own round.

## The detail panel

An area, a project and a locality all open in the same shell: a head that does
not scroll, a strip of five tabs, a scrolling middle, and an action bar pinned
to the bottom. Only `.so-body` scrolls — the head, the strip and `.so-actions`
sit outside it in the flex column, which is what keeps them put.

**Overview · Score · Prices · Coming · Risk**, always those five and always in
that order, so the shape is learned once.

`openPanel({kind, key, name, meta, tabs, actions, wire, wireActions, hash, tab})`
is the only way in. `tabs` is an object of five keys; a value may be an HTML
string or a function taking the body element, which is how the project's Prices
tab borrows the three calculator panels. A missing key renders an empty state
rather than a blank tab. `setPanelTab()` hands the calculators back before it
wipes the body — they are borrowed DOM, not copies.

Three builders fill it: `areaPanelTabs`, `socPanelTabs`, `locPanelTabs`.

- **Overview** — what the thing is. Three tiles, the commute block, and one
  dark "the one thing" card holding a single derived sentence (`oneThing`,
  `socOneThing`), picked in priority order: flood, then froth, then pipeline,
  then rent-against-price, then stage.
- **Score** — the factor bars with their real values. This is what the old
  "full read" panel was; `locAnalytics(name)` is now just `showArea(name,'score')`.
- **Prices** — the basis, the Knight Frank series or its empty state, and the
  comparison against the city median.
- **Coming** — the pipeline, and nothing else anywhere.
- **Risk** — flood, the address checklist, and zone supply and liquidity.

**Nothing may appear in two tabs.** This is the rule the panel exists to
enforce, and it has already caught three breaches: `commuteHTML` printed the
whole pipeline list inside Overview (it takes a `noPipe` flag now, and Coming
owns it), the asking-above-deeds gap was stated three times on one panel, and
`showArea` and `locAnalytics` were two panels restating each other.

Deep links carry the tab: `#/area/Hebbal/prices`, `#/soc/<id>/risk`,
`#/loc/<name>/overview`. `readHash` reads a third segment and `setPanelTab`
writes it.

A tap on a card opens **Overview**. `data-openanl` used to go to the full read;
it goes to the panel now, and a reader starts at the beginning.

## Screen length

No section should need more than about two screens of scroll at 375×812.
Measure it; do not estimate. Where a screen runs long, the cause is almost
always a second copy of something rather than genuinely dense content — find
the duplicate rather than shrinking type.

A detail-panel tab has its own budget: **about 1.2 screens**, measured as
`#soBody.scrollHeight / 812`. Over that and something belongs in another tab or
behind a fold. Market > Moving used to have the hardest budget of all at 1.0;
that went when it became a table.

Known and accepted exceptions: **Explore > Your 5** (~2.65 — five cards at
about 230px each) and its generic twin at ~2.81, **Listings** (the full
directory of 106), the long-form **guide articles**, **Explore > Map** at
~2.79, **Market Trends** at ~1.70, and **Home**, now measured at

    not answered   1,539px   1.90 at 375, 1.82 at 390
    answered       1,861px   2.29 at 375, 2.20 at 390
    desktop          991px   1.24 at 1280

Home is on that list deliberately rather than by drift. It is a briefing: a
page somebody reads down rather than a dashboard that has to fit one glance,
and the fold falls inside "Areas you added" with the briefing below it, which
is the right order to meet them in. The entry screen fits one screen with no
scroll at 375x812, 390x844 and 1280x800, and must stay that way at all three.

Map is on that list for a reason worth stating: at 375 it is 2,268px, of
which the map itself is 420. The other 1,006 is the filter card, the band
key, the heat key, the lede, the banner and the modelled-times caveat.
Desktop hides every one of those (`#p-heat>.lede,.banner,.filtercard,
.tilesfold,#heatDetail,.hk{display:none}`) because beside a list they are
noise — which is exactly why the phone keeps them, as it is the only place
those controls exist. Bringing it under would mean removing the filters or
the caveat, not shrinking type, so it is documented rather than trimmed.

**Your activity came off that list rather than onto it.** It was 2,750px at
375 with nothing tracked, and 1,442 of that was one static block, "Timing,
and what to ask" — when to visit and what to ask when you do. CLAUDE.md
allows folding method and checklists and this is both, so it is a
`<details class="block foldnote vfold">` whose summary keeps the
load-bearing line ("A Sunday afternoon visit tells you nothing"). 2,750 →
1,420, and the content is one tap away.

The intake's own measurements at 375x812: screen zero 812, Q1 812, Q2 1001,
Q3 **934**, Q4 812, Q5 **1003**, Q6 968, Q7 812, review 1286. Q3 and Q5 are
the two questions whose options had no sub-line at all before they got one, so
six lines each is what they cost; everything else is within a pixel of what it
was, and the review came down 18px. At 1280 the same screens are 800, 800,
860, 909, 800, 929, 870, 800, 800: four of them got **shorter**, because the
funnel's bar row and two lines of text were costing about 64px. Measure
against these, not against a remembered number.

Market's head is the sub-tabs and the microphone on one row, with the heading
visually hidden and the section's top padding cut to 18px. Adding anything to
it costs the dashboard its one-screen budget: the header mic alone put Moving
over until the row was shared.
A calculator opened from a project's Prices tab is its own screen and is far
over — which is why none of the three opens until it is asked for.

### Folding is the tool of last resort, and only for method

Where a panel runs long the first question is what is duplicated. Only once
that is answered does anything fold, and then only method and checklists, never
a finding: the peak-time estimate note, the basis explanation, the five flood
checks, the footer disclaimer. Each `<details class="foldnote">` keeps the load-
bearing words on the summary line — "Peak times are modelled, not measured" is
the warning, so it stays visible and the arithmetic folds.

Fixed chrome is charged to every screen, so it is worth guarding. The only
thing that persists is the nav — a 65px fixed bar at the bottom on a phone, a
rail on desktop. Everything else fixed is an overlay that is off-screen or
`pointer-events:none` until opened. `.main`'s bottom padding is that bar's
clearance and nothing else; it was 92px for a 65px bar, which charged 27px of
nothing to all sixteen screens.

The footer disclaimer is folded behind a `<details class="foldnote">` whose
summary still carries the warning — keep the warning on the summary line if
you touch it. Market's own `<h1>` is visually hidden rather than deleted: the
nav item already says Market in the same glance, and the dashboard has to fit
one screen.

## How to verify

Verify features through the user path — real click and input events, asserting
the rendered DOM — not by calling the underlying function directly. Several
bugs have shipped because a function tested correct while its wiring was
broken.

A ranking is only meaningful if the top result is actually good. Where every
candidate scores badly, say so explicitly rather than presenting a sorted list
of bad options.

### The digest only means something on a freshly loaded page

`areaFitFull`, `personalWeights` and `factorValues(a,'live')` all read
`INTAKE`, and `factorValues` reaches `selectedHubs()` for the commute term.
A tab that has been driven through a click sweep has a workplace and a budget
left on it, so the first block of the digest hashes a different commute for
every area and the whole thing comes back different on code that did not
change. It is the same lesson as the console buffer below, one layer in: the
page remembers, and a reading taken after a sweep is a reading of the sweep.
Open a tab for the digest, run it first, and hash nothing else in it.

### The console buffer is sticky

A browser console read reports everything that tab has logged since it opened,
including errors from pages that have since been navigated away from. It is
therefore **not evidence about the page currently loaded**, and comparing two
versions by loading them one after the other in the same tab proves nothing:
the older version's errors are still listed under the newer one.

Three `Uncaught SyntaxError` entries were reported as pre-existing on HEAD for
exactly this reason. They were three broken intermediate states of a string
surgery, left in the buffer by three reloads mid-edit; the file was reverted
and they stayed on screen for the rest of the session.

**Read the console in a tab opened for that one version**, and treat an entry
with no `file:line:col` as suspect: a genuine page error carries a source
location, an evaluated snippet does not.

Where a round touches layout but not logic, digest the scores before and after
and prove them identical rather than asserting it. Hash every area's
`sweetScore`, `investScore`, `areaOverall`, `areaFitFull`, `investFull`,
`pipeFor`, `sweetSpotScore`, `liquidityScore`, `corridorScore`, `metroScore`,
`growthOf`, `yieldOf`, `pipeScore`, `infraScore`, and every society's
`priScore`, `locScore` and `priParts`. Run it against `git show HEAD:index.html`
served beside the working copy, not against a remembered number — the digest
only means something if both sides ran the same script.

## After any change

Confirm all of the following before reporting the work done:

1. `index.html` still opens standalone from the filesystem, with no server.
   Lazily-fetched data will not load over `file://` — check the app degrades to
   its stated fallback rather than breaking.
2. The browser console is clean — no errors.
3. Every section still renders when opened — all five, both of Explore's other
   modes, all three Market sub-tabs, every Market tile opening its sheet, and
   every guide article. All five panel
   tabs on an area, on a project and on a locality, reached by clicking, with
   the head and the action bar staying put while the middle scrolls.
4. Local mode still works with no `#cfg` in the URL.
5. No section has grown past about two screens at 375×812, and no panel tab
   past about 1.2, bar the accepted exceptions above.
6. All four of Home's hero states, by creating each state rather than by
   reading `nextAction()`.
