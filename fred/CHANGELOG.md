# Changelog

## 0.31.0

- **The people count you set now holds.** A count set in FrED Home or Home
  Assistant is a minimum with no time limit. It used to expire after 4 hours,
  and automatic resyncs or dot edits could wipe it. Evidence of another person
  can still raise the count above it. FrED Home shows "Held at 2 until the
  main door opens" under the count, with a button to stop holding.
- **The main door ends the hold.** Once the door has opened and the home has
  then been quiet for 15 minutes, the count goes back to the people FrED still
  has placed. Phones do not decide it. If nobody is placed, the house turns
  `away` when the main door is closed and no phone is home, and `unknown`
  otherwise.
- **Setting 0 is applied once and not held.** It removes everybody whose room
  reports nothing.
- **An occupied room no longer goes dark after an uncertain walk.** When FrED
  moved a person out of the rooms it was choosing between, it kept the old
  choice, so the room they were in could lose its light.

A count set under 0.30.0 that is still active becomes a hold on update. Going
back to 0.30.0 forgets the hold and keeps everything else. Protocol 5 and
configuration schema 8 are unchanged. Integration 0.17.0 keeps working;
0.17.1 makes Home Assistant's people number show FrED's count instead of the
number that was set.

## 0.30.0

- **Rooms nobody stays in.** A room can now be marked as pass-through, such
  as a hallway or a pantry. After 15 minutes without motion there, FrED takes
  nobody to be in it: the person stops being placed there and stops keeping
  the lights on. The people count drops with them, unless a People-home count
  set by hand is active. FrED Home's activity shows the removal with the room
  and the reason.
- Someone who stands still in a marked room for 15 minutes is no longer
  placed there until they move.
- Adding a missing dot now ends a running tracker-held wait, so an earlier
  departure can no longer turn the house `away` after that person was added.

**The rule does nothing until the integration marks the rooms.** That needs
FrED integration 0.17.0. Update this add-on first, then the integration. In the
other order the old engine drops the new setting and later refuses it as a
revision conflict. Protocol 5 and configuration schema 8 are unchanged.

## 0.29.0

- **Manually dark from FrED Home.** Each room's lighting row now has a
  keyboard-accessible **Manually dark** checkbox. Enable it to turn the
  room's managed lights and switches off and keep automatic lighting
  suppressed until the override is cleared. Clearing returns the room to
  normal occupancy and daylight rules.
- The checkbox and existing manual-dark badge follow the same override as
  Home Assistant's manual-dark switches and recognized remotes. Pending
  commands disable the controls; failed commands keep the prior state and
  show an error.

No integration update is needed. Protocol 5 and configuration schema 8 are
unchanged.

## 0.28.0

- **Extra bodies nobody accounts for now go away.** If the people trackers
  have counted fewer people at home than FrED models for 30 minutes, FrED
  merges the extra body into the one with the newest motion. It never goes
  below the tracker count, and a People-home claim pauses it, so an
  untracked guest is safe while the claim stands.
- **Fewer phantom bodies to begin with.** Two neighbouring rooms reporting
  within 0.3 s of each other are one doorway, not a walk, so both stay lit
  until the next motion settles which. A hall sensor that reports a moment
  late no longer makes FrED invent a second person in the room beyond it.
- **Two people, one ambiguous motion.** When motion in a room could have
  come from either of two people sitting still, FrED now remembers that.
  As soon as one of them is seen in their own room, it places the other in
  the room that moved, instead of inventing a third person there a minute
  later. Correcting the dots clears what it remembers.

No integration update is needed. Protocol 5 and configuration schema 8 are
unchanged.

## 0.27.0

- FrED now keeps a **production replay recording** in
  `/data/production-replay/` (at most 64 MiB, oldest first out): checkpoints
  of its full presence state and every input it consumes, in order. Each LPS
  Next feedback report's triage bundle carries the stretch around the
  incident and says whether it can be replayed, so a report about production
  FrED can be re-run offline exactly as it happened. Recording starts at the
  first Home Assistant synchronization after the update.
- Backups leave the recording out, like the rolling log and state history.
- Recording never holds up lights or presence: if the disk is slow or full it
  drops records, says so in the log, and picks up again.

No integration update is needed. Protocol 5 and configuration schema 8 are
unchanged.

## 0.26.0

- **Correct dots** now moves the house as well as saving the report. After
  **Done** saves your corrections, FrED follows the blue dots left on the
  map: a person you moved is in the new room, and one you removed is gone.
  The LPS Next sidecar follows the yellow dots in the same way. A sensor
  that is still on in a room you cleared does not put the person back; the
  next real motion can. People you did not edit keep their history, and
  the room you emptied can turn its lights off, subject to holds and
  daylight.
- If someone walked while the map was frozen, FrED restarted, or LPS Next
  had already moved or was not live, that part is skipped and the save line
  says why. A correction can move the house only within 15 minutes of
  saving, and only once. **Withdraw** saves the retraction only: it does
  not move anyone back.
- The LPS Next half needs the updated LPS Next sidecar *and* its capture.
  With an older pair, a correction reaches LPS Next as a plain **Reset**.

No integration update is needed. Protocol 5 and configuration schema 8 are
unchanged.

## 0.25.0

- FrED no longer asks a check-in every six hours while LPS Next dogfooding
  is on, and the panel no longer shows the check-in prompt. Record a wrong
  map with **Correct dots** or **Report a room**; **Looks right**, **Someone
  home, location unknown** and **Bookmark moment** are unchanged. Dogfooding
  still captures both engines every 3 s. Check-ins already saved stay in the
  summary and the results, and one still open when you update expires
  unanswered.
- The dashboard **Reset** button now reaches LPS Next. FrED counts each
  reset, with the number of people you typed, and the LPS Next sidecar
  reseeds its own picture when the count changes. A dot correction's path no
  longer reaches back across a reset. The sidecar half needs the updated LPS
  Next sidecar.

No integration update is needed. Protocol 5 and configuration schema 8 are
unchanged.

## 0.24.0

- The floor plan is now the feedback report. Moving, removing or adding a
  dot only stages the change, and **Done** saves them all as one report.
  Hold an empty part of a room to add a dot that one engine missed. Each
  corrected dot can be withdrawn on its own later.
- Every dot you move or remove now records when that placement began: the
  walk into the room (the path) and how long the dot stayed there (the
  dwell). It is read from the comparison history, and if that history cannot
  be read the report is still saved, with the reason.
- While LPS Next dogfooding is on, the comparison history also keeps the LPS
  Next placement shown on the floor plan every 3 s, for the same 48 hours, so
  a correction can trace where a dot came from.
- A dot correction's triage bundle now covers that path and stay, padded
  15 minutes before and 5 after, instead of only the minutes around the tap.
  Other reports keep the incident window, and the 64 MiB bundle cap is
  unchanged.

No integration update is needed. Protocol 5 and configuration schema 8 are
unchanged.

## 0.23.0

- Every saved state now reaches Home Assistant and the console, whichever
  part of FrED saved it: an engine event, a timer, a console or integration
  command, a configuration change, or the disconnected clock. Before, a
  command could save a state that Home Assistant only saw at the next engine
  event. If Home Assistant can't be reached, FrED keeps retrying with the
  newest state, from 1 s up to 30 s apart. Intermediate states may be
  combined into one update.
- Comparison feedback and snapshots no longer stop at 256 records. The
  128 MiB comparison quota is the only limit, and FrED still refuses
  visibly when it is reached.
- Recovering triage bundles at startup now runs in the background, so FrED
  serves the console and connects to Home Assistant without waiting for it.

**Update the FrED integration to 0.16.2 first, or together with this
release.** Combined updates skip sequence numbers, and older integrations
resynchronize on every skip, which blanks FrED's entities each time.
Protocol 5 and configuration schema 8 are unchanged.

## 0.22.0

- Triage over SSH: two new bearer-only routes let `run.py feedback pull`
  copy reports, check-ins and bundles off the box and prove the copy is
  complete. `GET /api/v1/comparison/check-ins/export` returns every check-in,
  dismissal and slot that was due but never recorded, in pages fixed at one
  moment (`as_of`). `GET /api/v1/comparison/results?as_of=` returns the
  results for that same moment.
- A report that covers an interval (start before end) is still stored and
  exported, but no longer counts as a match or a miss against a single
  snapshot. A supported point-in-time contradiction in the same check-in
  still counts.
- An occupancy sensor that goes stale with only the clock moving, or a lux
  reading that ages out, is now published and persisted. Before, the
  console and Home Assistant did not see the change.
- The daylight-only state change is published after the engine runs, even
  when a console command saved it first.

No protocol or configuration schema change: this release stays on protocol 5
and schema 8, so the FrED integration does not need to be updated alongside
it.

## 0.21.0

- The Home Console accepts Supervisor's ingress header only from
  Supervisor's own ingress proxy. A request that sets `X-Ingress-Path` from
  anywhere else, such as through the LPS Next sidecar's SSH tunnel, needs the
  backend bearer. The sidebar panel works as before.
- New `GET /api/v1/configuration` (bearer only) returns the active
  configuration, so the LPS Next sidecar can resync itself after a
  configuration change.
- LPS Next predictions that FrED refuses now say why, so the sidecar can
  resync on a configuration change and stop on anything else.

No protocol or configuration schema change: this release stays on protocol 5
and schema 8, so the FrED integration does not need to be updated alongside
it.

## 0.20.0

- The Home Console recovers by itself after the Home Assistant app returns
  from the background, as on iOS, instead of showing stale state until a
  refresh. A stream that misses two heartbeats (31 seconds of silence) is
  dropped and reopened. On returning to the console, a stream that has been
  silent for longer than a heartbeat reconnects at once, and a pending retry
  runs immediately instead of waiting out its back-off. A healthy stream is
  left alone.
- The initial snapshot request times out after 10 seconds instead of
  hanging on "Connecting", and a late, superseded load no longer replaces
  newer state.
- The comparison map and dogfooding status refresh as soon as the console
  is shown again.

No protocol or configuration schema change: this release stays on protocol 5
and schema 8, so the FrED integration does not need to be updated alongside
it.

## 0.19.0

- LPS Next dogfooding is now a switch in the Home Console. Once you turn
  it on, the engine records production and LPS Next side by side every 3
  seconds in `/data/comparison-history/` (at most 48 hours and 128 MiB),
  whether or not the panel is open. It also issues a check-in every six
  hours, open for an hour. Check-ins appear in the panel only, with no
  notifications; unanswered ones count as unanswered. It starts off: tap
  **Start dogfooding** once after updating.
- Reports can describe a moment up to 15 minutes back (When?: now, 1, 5 or
  15 minutes ago). The engine looks up its own recorded pair nearest that
  moment, within 15 seconds, and preserves it with the report. If nothing
  was recorded then, the report still saves, without a snapshot.
- The panel prompts open check-ins (Answer, Dismiss) and shows each saved
  report's evidence status (collecting, archived, LPS Next pending or
  missing, rejected).
- HA backups also leave out `/data/comparison-history/`. Moments that
  reports cite are kept with the reports in `/data/comparison/`, which is
  still backed up.
- The engine image is published for aarch64 only, the add-on's one listed
  architecture.

No protocol or configuration schema change: this release stays on protocol 5
and schema 8, so the FrED integration does not need to be updated alongside
it.

## 0.18.0

- Every LPS Next feedback report now archives a triage bundle under
  `/data/feedback-bundles/`, so analysis no longer depends on the HA
  recorder (10-day purge) or Supervisor's log buffer. A bundle holds the
  report and its context, the engine's environment and configuration,
  its state history and rolling log, HA history and logbook for every
  entity the engine reads, and the Supervisor logs for the engine and
  Core, over the incident window padded 15 minutes before and 5 after.
  Anything that could not be collected is named as a gap. Bundles are
  capped at 64 MiB each and 1 GiB in all; a full store rejects new
  bundles visibly and never deletes old ones. Bundles are exported over
  the engine's bearer API and left out of HA backups.
- **New permissions.** To read Home Assistant Core's log, the add-on now
  has Supervisor API access (`hassio_api`) with the `homeassistant` role.
  That role also allows restarting, stopping, updating and reconfiguring
  Core; the engine does none of that. See DOCS.md before installing.
- Feedback v2 in the Home Console: report what you saw as room counts
  (at least or exactly), empty rooms, someone home, lighting outcomes and
  notes, with "Looks right" scoped to rooms or the whole house. The engine
  also stores check-ins and their answers; the panel does not schedule them
  yet. Reports remain feedback only; neither inference nor lighting uses
  them.
- A light that keeps timing out no longer costs its room 10 seconds per
  decision. After two timeouts the engine backs off and probes it again
  after 30 seconds, doubling up to 10 minutes, and only the newest pending
  state is sent when it answers.
- HA backups leave out the rolling log, state history and triage bundles.

No protocol or configuration schema change: this release stays on protocol 5
and schema 8, so the FrED integration does not need to be updated alongside
it.

## 0.17.0

- One unresponsive device no longer deafens the engine. A light that never
  answered a service call used to stall the whole Home Assistant connection,
  so motion stopped being processed everywhere. Commands now time out after
  10 seconds, events keep flowing while a call is outstanding, and each area
  dispatches its lighting independently, so a dead light delays only its own
  room.
- Reconnect when the event stream goes quiet. After two minutes without an
  event the engine fires a probe event through Home Assistant; if it does not
  come back, or no event has arrived for 30 minutes, the engine reconnects
  and re-subscribes.
- Close the Home Assistant connection cleanly on shutdown instead of letting
  it time out.
- Keep a rolling JSON-lines log (`/data/logs/`) and a history of every
  published state (`/data/state-history/`). Each is capped at 64 MiB, with
  the oldest segments evicted first. Both are written off the event path, so
  a slow disk drops lines (recorded as gaps) rather than delaying lighting.
- Home Console: compare production presence (blue) with the LPS Next shadow
  explanation (yellow), and record occupant corrections by dragging or
  removing a dot. Corrections are feedback only; neither inference nor
  lighting uses them. The shadow side appears only when the opt-in sidecar is
  running.

No protocol or configuration schema change: this release stays on protocol 5
and schema 8, so no `configuration.json` quarantine is expected and the FrED
integration does not need to be updated alongside it.

## 0.16.2

- Light a room from its motion sensor immediately, before presence
  inference and before `runtime.json` is written to disk. A hallway PIR no
  longer waits on track assignment or on a slow disk to turn its light on.
- Restore the post-inference trusted-motion sweep. A second PIR that lifted
  a sensor's quarantine while the area was already Active left the room dark
  until an unrelated timer fired.
- Never treat the entrance door as motion, even when it is also listed among
  an area's motion entities.
- Reconcile dead-end excursions whose room clears before the connector, so
  walking out of a room whose door was shut behind you no longer strands the
  body on the connector or spawns a ghost track.
- Survive a failing disk: runtime persistence honours its retry backoff
  instead of attempting one fsync per motion event, flushes on shutdown and
  on WebSocket disconnect, and withholds the sequence from the UI and from
  Home Assistant until the write actually lands.
- Capture the daylight snapshot after the engine runs, so the UI can no
  longer receive a newer sequence carrying stale solar fields.
- Engine image moves to `ghcr.io/richitacos/freds-crib` following the
  repository transfer to the `richitacos` organisation. Supervisor pulls the
  new name on this update; the existing `ghcr.io` registry credential covers
  it.

No protocol or configuration schema change: this release stays on protocol 5
and schema 8, so no `configuration.json` quarantine is expected and the FrED
integration does not need to be updated alongside it.

## 0.16.0

- Add daylight awareness: a solar clock, lux ingest, and occupancy
  eligibility so automatic lighting can stay off during the day and ramp
  toward Bright or the selected profile at dawn and dusk.
- Protocol 5 / configuration schema 8. The engine still loads persisted
  schemas 6 and 7; new integration payloads write schema 8. Upgrade the
  engine/add-on first, then restart Core so the integration can re-adopt
  protocol 5 discovery and reapply configuration.
- Off and disconnected clock paths advance solar deadlines without
  dispatching lights. Remotes record Glow manual-on / manual-dark and
  project lighting only when the engine is allowed to dispatch.

## 0.15.0

- Preserve a person's observed walk across motion events, so a continuing
  walker or a valid return wins over a sitter in the destination room. Clear
  inference now rejects unsupported quiet-rival moves, stale or unavailable
  destinations, and routes that cross a shut interior door.
- Classify circulation halls from the per-area configuration rather than
  hard-coded room IDs. The integration migrates the existing `pasillo` and
  `pasillo__2` halls, so the degree-three second hallway uses the intended
  destination rule instead of falling back to neighbour-edge inference.

## 0.14.0

- Replace the clear-wave repair model with an uncertain-state engine. A track
  whose evidence cannot be narrowed now carries a set of candidate areas and
  keeps every one of them lit, instead of the engine dropping to simple
  lighting when it could not decide.
- Reconcile the detect and clear chains by **interval compatibility** rather
  than by order. A latched PIR emits one Detect and then extends silently, so a
  room an occupant walks back into clears last while its rising edge stays put;
  comparing orders reported those ordinary walks as contradictions.
- Add the D6 source-motion gate: nobody is moved out of a room whose trusted
  PIR reported nothing during the walk. Candidate authors are chosen by
  evidence that a body actually walked the route, not by topological
  reachability, and the route now respects shut doors.
- Place an occupant on a clear when motion supports exactly one destination,
  and widen instead of guessing when several are equally supported or a room is
  already occupied.
- Replace auto-degrade with a resync/quarantine ladder: a contradiction rebuilds
  presence from live Home Assistant state, repeated contradictions in one room
  distrust that room's sensor, and `dumb_home` is reached only when the house
  can no longer be modelled. A completed departure now resets the ladder.
- Correct the PIR clear-delay default from 15s to a measured 22s, and bound the
  occupant-count floor so a missed departure cannot hold a room lit
  indefinitely.

## 0.13.1

- Defer an ambiguous interior-door close when the observed open interval already
  explains the two sustained motion readings as one out-and-back passage. The
  watch consumes when either side clears, still routes fresh motion on both
  sides to normal split handling, and retains its 90-second fail-safe.
- Preserve an active deferred watch through short door-contact open/close
  chatter, require the full hold deadline on both timer and event paths, and
  keep clear-wave relocation from traversing a shut interior door.
- Add recorder-derived regression fixtures for the 2026-08-02 and 2026-08-03
  Sala/Pasillo incidents. No protocol, configuration-schema, or integration
  change: this is an engine/add-on-only deployment.

## 0.13.0

- Add optional authoritative presence assertions from configured point-in-time
  sources, including the macOS Mobile App Frontmost App sensor.
- Configuration schema 7 is written by the integration. The engine accepts
  persisted and applied schema 6 or 7 during this rolling release, while health
  advertises both versions.
- Upgrade the FrED engine/add-on before the integration. An integration that
  sends schema 7 to an older schema-6-only engine keeps its last good runtime
  configuration and reports an upgrade-required configuration push failure.

## 0.12.4

- A motion clear no longer relocates an occupant simply because another active
  room is topologically reachable. Clear-driven relocation now needs a
  corroborated, strictly time-ordered trail away from the cleared area, and it
  retains the occupant when the cleared area still has active evidence. This
  prevents a person sitting still in Cuarto from being pulled into an older,
  unrelated Cocina detection just because Cuarto's PIR cleared.
- The door-aware route restriction from 0.12.3 now composes with this evidence
  gate, so a clear inference must both respect closed doors and be supported by
  an observed walk.

Over a 250.9 h replay of recorded history, clear-driven relocations fall from
3,102 to 482 and non-door degrades fall from 534 to 354; door-related degrades
remain 15. Protocol 4 and configuration schema 6 are unchanged, so there is no
configuration re-apply, quarantine, or engine-mode reset on upgrade.

## 0.12.3

- A clear can no longer be read as a departure across a shut interior door (`lps-core`). Deciding where a cleared area's occupant went searched the house as if every door were open, so a Sala clear could move a track through a door that had just been shut. On 2026-07-30 that happened twice: the first left Sala empty, so the next motion there read as an extra body and degraded the engine at 21:10:57; the second put a body in Despensa while its occupant was in the shower. Both the motion-path and clear-wave routes now refuse to cross a shut door.
- The engine is now told which interior doors are shut (`fred-server`), on every door transition and at boot. `unknown` and `unavailable` count as not-shut, matching how the rest of the runtime reads a door, so a flaky sensor fails open rather than stranding an occupant.
- Both 2026-07-30 incidents are now replayed from real recorder data in CI, through the real runtime, rather than reconstructed by hand.

Over a 250 h replay of recorded history, relocations that crossed a shut door fall from 128 to zero and total degrades fall from 558 to 549.

Known residual: three door-split degrades that 0.12.2 did not produce. They are a sustained-both-sides shape the transit classifier never defers, which the bogus relocation this release removes had been masking. Net degrades still fall.

No configuration change: protocol 4 and schema 6 are unchanged, so there is no re-apply, quarantine, or engine-mode reset on upgrade.

## 0.12.2

- A door split that finds the evidence already consistent now says so instead of stopping (`lps-core`). `soft_reset_placements` returned one "no" for three different answers — the evidence is impossible, repair failed, and there was nothing to repair — and both callers turned all three into a degrade. On 2026-07-30 every lit area lay on one ordered walk ending where a body was already seated, so nothing needed placing, and FrED stopped anyway.
- Lit rooms are now counted as walks rather than as rooms. One occupant in transit lights every room they pass through and holds them all for a clear delay, which previously read as a crowd and tripped the "more rooms than people" guard. The count is an exact minimum path cover, which matters: a greedy approximation over-counts on this house's topology and that over-count is a false stop, not a safe one.
- Clear-wave repair can now route through a lit room when somebody else's body explains why it is lit — a second occupant standing in it, or in an open-plan neighbour whose motion its sensor can see. A room occupied by someone else never clears, so any route through it could never corroborate, which is what left Sala permanently blocking the route out of Cuarto. One such room per route, and never a route corroborated only by them.

No configuration change: protocol 4 and schema 6 are unchanged, so there is no re-apply, quarantine, or engine-mode reset on upgrade.

## 0.12.1

- A closing interior door is no longer read as *only* a split (`fred-server`). When a door shuts and the far side lights up a fraction of a second later, that is somebody pulling it closed behind them, not two people straddling it — but the near side is still lit for its clear delay, so at `max_occupants` every repair path declined in turn and the engine degraded. The verdict is now deferred instead of guessed: it resolves when either side goes quiet (transit, no split), when both sides carry a post-close detect (a real split), or at a 90s fail-safe. Live 2026-07-29 13:04 regression, Sala↔Pasillo-Cuartos.
- An area whose motion sensor goes `unavailable` now counts as going quiet for that decision. Such an area reads `Unknown` rather than `Clear`, which previously reached nothing at all — so the very walk this fix targets, where a Pasillo-Cuartos sensor was unavailable throughout, would have been delayed 90s rather than spared.
- Door closes reported twice within two seconds (one physical close, with a bounce open between) are now a single watch anchored to the first close, so a bounce cannot restart the deferral clock or discard the motion evidence recorded before it.

No configuration change: protocol 4 and schema 6 are unchanged, so there is no re-apply, quarantine, or engine-mode reset on upgrade.

## 0.12.0

- **Configuration schema 6.** Expect a one-time `configuration.json` quarantine and a `waiting_for_config` window while the integration reapplies config; the engine mode resets to its default across that quarantine, so re-set it if it was anything but `smart_home`.
- `device_tracker` entities may now be area keep-alive evidence (`long_lived_entities`). Classification is domain-aware -- `home` is active and every other state, including `not_home` and named zones, is softened by a new `device_tracker_grace_seconds` (default 300s) rather than the appliance hold. Grace no longer re-arms on repeated readings in any domain, which also fixes a television stuck `unavailable` holding its area lit forever.
- New `person_home_entities` (restricted to `person.*`) and `person_home_grace_seconds` decide how many people are home. That count keeps a departure that retires the last placement in `unknown` rather than `away`, so the next interior motion locates whoever stayed instead of degrading the engine; it lets tracker absence conclude an empty house behind a completed-departure guard and a no-recent-motion guard; and it biases spawn-vs-relocate alongside, never replacing, the manual People-home claim. It is never written into the occupant floor.
- Concluding the house is empty now withdraws every area's keep-alive support, whatever the domain and whether the reading is live or held by grace.
- New diagnostics: a tracker-derived people count with its located/unlocated split, and a tracker-conflict sensor covering a sustained body excess, a tracker holding the house open for the full unlocated window, and an absence a guard refused.

## 0.11.11

- Clear-wave repair now requires a corroborated trail before relocating a floor-retained occupant (`lps-core`). Bare topological reachability could teleport a retained body across the house onto any uniquely-plausible area, emptying the area it left so its next real motion read as an extra occupant and degraded the engine at `max_occupants`. The route is now searched for one whose intermediate areas actually went quiet, in travel order.
- Interior door watches whose sustained PIR trail has been superseded are consumed instead of resolved (`fred-server`). Both sides staying lit through their clear delay after the occupant had already moved on produced split evidence with no active track on either side, which disabled the engine. The guard sits on the shared resolution path, covering both the timer and state-change routes.
- Accept summaries in decision logs now carry their reason, so a timer-sourced relocation is distinguishable from an ordinary walk.

## 0.11.10

- Fix reset seeding occupants defaulting to `away` and degrading on first interior motion (`lps-core`). Reset/enable empty tracks now default to `unknown` and preserve `away` only when already set; `handle_departure_timeout` is the single path entering `away`.
- Glow section & map UI now derive light "on" state directly from `lit_areas` (`fred-protocol` / `fred-server`), eliminating stale yellow light indicators caused by HA light entity echo lag.

## 0.11.9


- Harden protocol-bump migration: the integration re-reads and adopts live
  Supervisor discovery when the stored config-entry record predates a bump, now
  covered by setup-path regression tests. No protocol or schema change.
- First release deployed via the image-pull path (private GHCR image + host
  registry auth) instead of a local source build.

## 0.11.8

- Fix FrED integration setup failing after the v4 protocol bump. A config entry
  keeps the discovery record's protocol version from when it was created, and
  Supervisor never re-notifies on a changed record, so setup rejected the stale
  v3 discovery and never started. The integration now re-reads the live
  Supervisor discovery and adopts it when the stored one predates a protocol
  bump. Engine and add-on are version-only bumps.

## 0.11.7

- Replace the enabled/disabled model with explicit engine modes: `off`
  (observe-only), `dumb_home` (simple motion lighting), and `smart_home` (full
  tracking). An impossible presence model now degrades to `dumb_home` instead of
  switching the house off, so lighting keeps working while a notification and
  `binary_sensor.fred_degraded` explain why.
- Reset now takes the number of people home, seeding tracking from ground truth
  instead of a guess.
- Add engine mode controls, reset, and an activity feed to the Home Console; the
  Lovelace dashboard becomes a thin pointer to it.
- Bump the FrED protocol to v4 (engine and integration release together).

## 0.11.6

- Stop a clear that a seated track already accounts for from being read as
  evidence that some other body moved into that area, which could relocate a
  still occupant's placement and disable the engine on their next motion.

## 0.11.5

- Preserve automation through contradicted closed-door placements by relocating
  bodies onto credible live motion instead of disabling.
- Infer clears per track, and back-date clear-derived evidence to when the PIR
  last saw motion so clears no longer outrank fresher detects.

## 0.11.4

- Fix the Home Console highlighting the wrong guest room: the `cuarto_visitas`
  and `cuarto_visitas__2` region ids were on each other's rectangles.
- Record occupant-count-floor retentions and weaken a placement once a
  clear-wave shows the body moved on (Phases 1-2). No body is ever deleted.
- Adopt a re-minted backend token on `401` instead of deadlocking when the
  add-on rotates its credential (C7).

## 0.11.3

- **Interior-door split observability**: log the full watch lifecycle -- armed,
  matured, held-untrusted, expired, cancelled -- plus the split outcome. A door
  close that never becomes a split was previously indistinguishable in the logs
  from a door FrED never saw.
- A credible closed-door split may now reclaim a quiet occupant-count-floor
  retained track at `max_occupants`, correcting placement while preserving the
  body count. Ambiguous pending-spawn motion still cannot.
- Mark an area stale when it loses sensor observability (`Active -> Unknown`)
  instead of leaving it active indefinitely.

## 0.11.2

- Coordinated release: engine fix for areas that lose sensor observability
  (an area whose motion entities go unavailable is now marked stale rather
  than staying active indefinitely), and an integration guard rejecting
  non-binary long-lived evidence entities.
- No add-on behaviour change; the version moves so the cross-repo contract
  stays consistent.

## 0.11.1

- Add a Supervisor **watchdog** so a hung engine is detected and restarted.
- New unauthenticated `GET /live` liveness endpoint (returns only
  `{"status":"ok"}`; exposes no state). Reached over the internal container
  network — no host port is published and the ingress trust boundary is
  unchanged.

## 0.11.0

- Configuration schema **5**: remove unused `door_evidence_seconds` option (never
  consumed by the engine).
- **Upgrade order (load-bearing):** update the FrED Home Assistant integration
  first, then this add-on. Integration-first keeps lighting decisions running
  while the engine still holds a schema-4 config; add-on-first would quarantine
  configuration and leave the home without FrED lighting until Core catches up.

## 0.10.9

- Remediation: document load-bearing ingress/network boundary for UI auth.
- Coordinate with freds-crib / integration 0.10.9 (timer, recovery, durability fixes).

## 0.10.8

- Fix Home Console map rendering by moving the SVG stylesheet out of
  `<defs>`.
- Reflow the Home Console desktop dashboard into a map plus three side
  columns: Presence, Lighting, and Controls/Activity.

## 0.10.7

- Fix the Home Console under Home Assistant ingress by keeping the layout asset
  URL relative and aligning `/ui/v1/state` snapshot cursors with the SSE event
  stream.

## 0.10.6

- Expose the FrED Home Console through Home Assistant ingress and a
  **FrED Home** sidebar panel (`/ui/`, streaming enabled for SSE).
- Requires an engine image that trusts Supervisor `X-Ingress-Path` for
  browser-facing `/ui/v1/*` routes (no bearer token in the browser).

## 0.10.5

- Rebuild the engine image for the People-home estimate override control.

## 0.10.4

- Rebuild the engine image for the coordinated FrED configuration UI polish release.

## 0.10.3

- Rebuild the engine image for interior door-close split detection.

## 0.10.2

- Rebuild the engine image for configuration schema 4 and open-connection
  lighting retention support.

## 0.10.1

- Keep the add-on release aligned with the FrED integration's read-only
  aggregate occupancy dashboard polish.

## 0.10.0

- Rebuild the engine image for protocol v3, which reports anonymous occupant
  aggregates for Phase B UI support.

## 0.9.0

- The FrED cutover. The add-on is now **FrED Engine**: slug `fred`
  (a fresh install from Supervisor's perspective -- the old `icu_engine`
  add-on is uninstalled at cutover), image
  `ghcr.io/ricardosancheza/freds-crib`, Supervisor discovery service
  `fred` (pairs with the `fred` Home Assistant integration).
- Engine contract v2/schema 3: `fred_state_update` bus event, `FRED_*`
  environment variables, no `profile_entity` helper references -- no Home
  Assistant helper entity participates in any decision.
- Add `max_occupants`, passed through to the engine as `FRED_MAX_OCCUPANTS`
  for the multi-Glower track scaffold.

## 0.8.0

- The engine now owns per-area lighting profile values. New
  `set_profile_value` and `clear_zone_profile` commands persist per-area
  brightness/color temperature and pin/release per-area profile overrides;
  values are published in `state.profile_values` and applied directly via
  `light.turn_on` (no more `script.apply_light_profile` dependency).
- Zone profile overrides are now explicit pins: setting a zone to the
  current home profile keeps it custom until cleared.
- New dynamic-remote gestures: double press cycles the home profile (or the
  zone's own profile when pinned); press-and-hold toggles following
  home/custom, acknowledged by a best-effort double flash.
- Activity records for profile changes carry a structured `outcome` field:
  `home_profile_changed`, `area_profile_changed`, `area_set_custom`, or
  `area_following_home`.
- Version aligned with the Python integration (0.8.0).

## 0.5.6

- Report the add-on package version on the ICU Engine health endpoint
  (resolved from Supervisor's `/addons/self/info`) so the Home Assistant
  integration can surface it as a diagnostic.

## 0.5.5

- Expose repeated entity-conflict and Home Assistant transport-failure
  diagnostic counters through the ICU Engine health endpoint.

## 0.5.4

- Rebuild the engine image from the current refactored runtime code after the Stage 3b and Stage 4 module-split backlog landed.

## 0.5.3

- Publish presence and activity records so the ICU dashboard can show the latest
  presence transition separately from other runtime activity.

## 0.5.2

- Watch every light's and switch's own state continuously instead of only
  ICU's own dispatched actions, so a light or switch changed by a physical
  control, the frontend, or a foreign automation is no longer invisible to
  reconciliation, profile re-application, or manual-dark enforcement.
- Fix switch-only areas (a smart plug with no separately controlled light):
  they now correctly activate from motion, a button press, or clearing
  manual-dark, rather than only ever being gated on having light entities.
- Add diagnostic logging for successful lighting dispatches, detected entity
  conflicts, and rejected commands (previously only failures and the HA
  WebSocket connection lifecycle were logged).
- Supervisor discovery now refreshes periodically instead of registering
  once at startup, retrying independently on failure.

## 0.5.1

- Areas can now have multiple light entities, dispatched as one batched
  service call instead of always targeting a single (formerly
  group-wrapped) light. Switch brightness gating uses the brightest of an
  area's lights.
- Add conflict detection: a `state_changed` event on a managed light or
  switch caused by something other than ICU itself (a foreign automation,
  the frontend, a physical switch) is now tracked and surfaced to the
  Python integration.
- Fix `/health`'s `supported_commands` list, which never advertised
  `set_switch_threshold` even though it has been dispatchable since 0.5.0.

## 0.5.0

- Add smart-plug/switch entity support: switches follow an area's lighting
  on/off state, with an optional per-area brightness threshold (reading the
  area's real light brightness from Home Assistant) that turns them off
  below a configurable percentage and back on once brightness recovers.

## 0.4.1

- Fix Supervisor discovery: the announced service now matches the Python
  integration's actual domain (`icu`, not `icu.engine`), so Home Assistant
  can route the discovery to it instead of logging an invalid-domain error.

## 0.4.0

- Add the `observer_mode` option: ICU computes and logs every lighting
  decision but never dispatches a real Home Assistant service call.

## 0.1.0

- Initial experimental package with Supervisor discovery.
