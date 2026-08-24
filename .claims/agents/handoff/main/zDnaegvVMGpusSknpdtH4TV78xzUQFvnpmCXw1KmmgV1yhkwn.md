---
{
  "v": 3,
  "cid": "bafyreic5d46fuhruazcxpdtxz5fqskuyk4qvon4is474s3awp2dmumt7l4",
  "sig": "5823fa7c0a7c3a7c9bb420c143774b053b1f6845140502ff7db2544b9b11a2b66f9bd25eb674c56087cbc46d45612aef6f62834d141b27dc8fe1d3e88612fa38",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msjbz46ah5",
  "seq": 0,
  "of": 16,
  "text_len": 2799,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eCg3ZGQxZWNhMmViZWQ5YzkyYTRmMTFmMWEzYTA2ZmJlNDJlMjAxMjUxaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWHn+IhkQ"
}
---

HANDOFF -- v0.13 pack work, branch `pack-model`, HEAD 7dd1eca, CI green, census
0 unaccounted, full suite 30 targets / 0 failures.

STATE. `.design/vocabulary-packs.md` is written, validated (21 REQ / 31 AC), and
recorded (8 RQs). Two of its requirements are implemented: REQ-4 (the practice
item cap, declarable) and day#146 (`day atom declare` runs the falsifiability
check, via `telos::cautions_for`). Everything pack-related is deliberately
unbuilt: the `pack` verb, the ratatui walkthrough, `day config`, and REQ-11/12/
16/17/20/21's per-key config subjects.

THE DESIGN'S CENTRAL DECISION, if you read one thing: RQ-7 supersedes RQ-4. Config
does not get a per-key MERGE; a configuration key becomes ITS OWN SUBJECT
(`schema/injection/cadence`). Reached by reading all twelve `newest_fenced` call
sites and finding four different shapes behind one function, one of which
(`Vec<String>`) has no keys at all. The argument is capability, not ergonomics:
`kan retract` operates on a claim, one claim carries a whole block, so a single
witness probe cannot be retired today. Per-key subjects make retraction granular.

TWO COLD REVIEWS, both BLOCK, both closed:
  round 1 -- `telos::cautions` reported an UNREADABLE probe as an ABSENT one.
             Fixed: `Caution::unreadable` is its own variant.
  round 2 -- the truncation note counted items the reader never received.
             Fixed: drops travel alongside items so the count cap discards both.
Round 2's finding was introduced by round 1's fix. Fourth consecutive instance;
analysed on `process-model`, four sharpened `practice` items recorded.

NEXT, in order:
  1. A third cold review, SCOPED TO DELIVERABLE FINDINGS ONLY. The prior two
     returned 15 and 9 findings, mostly evidence-kind; the question worth 25
     minutes is whether round 2's fix introduced a round 3 defect.
  2. `day config` (REQ-13) has been promoted: the mediation principle on
     `process-model` makes it the fallback path documents point at, so it now
     outranks the `pack` verb.
  3. Then REQ-11/12/16/17/20/21, then the pack verb and walkthrough.

OPEN ELSEWHERE: kan#181 (`kan show` 141s -- use `kan show --all --json`, see
`workflows/kan-reads`), kan#186 (subject visibility, since per-key config takes
day's log 64 -> ~100 subjects), day#144/145 (behaviour-diff scaffolding),
day#146's remaining four monotone atoms.

STILL UNADDRESSED from round 2, all non-deliverable: F18's stale line citations
in the design (`:375` moved to `:391`), F21 (CONVENTIONS documents neither
injection setting -- and per the mediation principle the fix is to make it point
at `day config`, not to add rows), F23 (REQ-3 says seven schema blocks are
enumerated in `src/blocks.rs`; four are), F24 (AC-26's second clause describes a
runtime property as a source scan).
***8<***
---
{
  "v": 3,
  "cid": "bafyreifjn6cimacduw5b2uace6a6gqznz7w3anba4jtbqgjxcznocyojkq",
  "sig": "53f6509f5e4a914897a16f4fd22686e5565a9294c892f3b98ac418994815934a7ca48cc0f177a7a6cfdd283f536edf3b4f8405e2f54433d4aa515652523e2237",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msjlw4isg2",
  "seq": 1,
  "of": 16,
  "text_len": 3529,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChmODMyMzcxYTUzNDM1YTBjMjIyNDU4Y2Q0NzJkOGZhYTBmNzViNjg0aXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWHx4J1/3"
}
---

HANDOFF -- pack-model MERGED. `main` at f832371, CI green, census 0 unaccounted,
suite 30 targets / 0 failures. day#146 closed. Supersedes the handoff at
bafyrei... recorded before the merge; that one's "NEXT" list is now partly done.

WHAT MERGED (PR #149, 10 commits):
  - `.design/vocabulary-packs.md` -- 21 REQ / 31 AC, 8 RQs recorded, covering
    day#73 and day#109 as one design.
  - REQ-4: the practice item cap is declarable (`max_practice_items`), plus
    `max_practice_item_length` after a review found 16 of 23 items arriving cut.
  - day#146 both halves: `day atom declare` runs the falsifiability check
    through `telos::cautions_for`, and two of day's atoms were redeclared with
    criteria that can fail.
  - Three cold reviews: BLOCK, BLOCK, APPROVE. Verdicts recorded on
    `vocabulary-packs` via `day review record`.

WHERE TO START. `day config` (REQ-13) is next, and it was PROMOTED above the
pack verb by the mediation principle on `process-model`
(bafyreia5jqwya6lax4xukzmofkkl4jz4sgd7ijoydrau676xqjx7w4babi): documents point at
the verb that prints the current answer rather than restating values day reads
from claims, which makes `day config` the fallback path the principle depends
on rather than a convenience.

THEN, in order:
  1. `day config` -- read-only, prints every effective setting with the CID of
     the claim that set it or `(default)`. Build it against TODAY's whole-block
     schemas; it does not need per-key first.
  2. REQ-11/12/16/17/20/21 -- per-key config subjects. Decided: build day-side
     without waiting for kan#186. The 64 -> ~100 subject noise is accepted for
     now and disappears retroactively when kan ships visibility.
  3. The `pack` verb and its ratatui walkthrough -- the original headline, now
     correctly last.

THE DESIGN DECISION TO READ FIRST: RQ-7 supersedes RQ-4. Config is not folded
per key; a configuration KEY BECOMES ITS OWN SUBJECT (`schema/injection/cadence`).
Newest-wins per subject is per-key resolution with no fold change, and the
argument is that `kan retract` becomes granular enough to remove one setting --
impossible today, because one claim carries a whole block.

OPEN, NONE BLOCKING:
  kan#181  `kan show` 141s; one-line fix in the issue. Use `--all --json`.
           See `workflows/kan-reads`.
  kan#186  subject visibility, needed before per-key config gets noisy.
  day#144  behaviour-diff: an all-`[ERROR]` fixture reports IDENTICAL.
  day#145  behaviour-diff: an empty `invocations` list compares nothing.
  Round-2 leftovers: F18 (design line citations stale again -- `:375` moved to
  `:391`), F21 (CONVENTIONS documents neither injection setting; per the
  mediation principle the fix is to point at `day config`, not add rows), F23
  (REQ-3 says seven schema blocks are enumerated in `src/blocks.rs`; four are),
  F24 (AC-26's second clause describes a runtime property as a source scan).
  Round-3 notes: the unreadable-block advice names the wrong remedy; a
  `day-replace: practice` with no other claims renders a dangling sentence; the
  count-cap note names no setting while the length-cap note does.

PROCESS STATE WORTH KNOWING. The fix-round pattern -- each round's fix
introducing the next round's finding -- ran four consecutive times and BROKE at
round 3. Four sharpened `practice` items came out of it, each a case where an
existing item was followed and was insufficient in a way it did not mention.
Whether they hold is the thing to watch; `workflows/adversarial-review` is where
to record the answer.
***8<***
---
{
  "v": 3,
  "cid": "bafyreig3shmtcdfjo6ranljaawmijkqk4ywtimx7jg2m5x62ybyjc6yquy",
  "sig": "3e6cefc64988883a8b51f756bde98acadacdb35b10e7daeff068575ca68ec5615436de18a59ca68b12c52b0ea6bd950bebc17acd5756b21dca018f4ab93f8cbb",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msjslx25mg",
  "seq": 2,
  "of": 16,
  "text_len": 3999,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eCgwOWQ1NmFlZDE1ODVhNDNjZGJhODdiMDZlNGQ5NjMyNTMwNDE0MmYzaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWH4j0A3D"
}
---

HANDOFF -- `/wakeup` and `/handoff` shipped and reachable. Supersedes
bafyreifjn6cimacduw5b2uace6a6gqznz7w3anba4jtbqgjxcznocyojkq (the last one cited
its predecessor as "bafyrei..." -- an unusable citation, and the reason this one
names a CID).

STATE, each claim checkable:
  branch  main, HEAD 09d56ae, tree clean, nothing unpushed
  CI      green on main (run for PR #151)
  suite   30 targets / 0 failures; fmt and clippy clean
  census  0 unaccounted
  day     11 atoms, composition ok
  kan     0.9.2-beta.1 installed

WHAT THIS SESSION ADDED, beyond the pack-model merge the previous handoff
covers:

  PR #150 -- `/wakeup` and `/handoff`, a read/write pair. `atom/orient`
  (in handoff, out intent, next design) and `atom/handoff` (in code-change,
  out handoff, next orient), which closes a loop across a session boundary.
  The property that makes it a round trip: `/handoff` writes the claims
  `/wakeup` checks, so a handoff of unfalsifiable prose fails by being immune
  to verification.

  PR #151 -- five symlinks in `.claude/commands/`, because the two commands
  above were merged UNREACHABLE. The day plugin is installed nowhere
  (`enabledPlugins` null), and `day doctor` / `next` / `status` all passed while
  being structurally blind to it: they confirm the ATOM exists and cannot see
  whether the harness can reach the COMMAND. Guard derived from `commands/`,
  demonstrated firing. Practice item recorded: shipping is not reaching.

  Not in git: the four review-derived `practice` sharpenings, the mediation
  principle on `process-model`, and the friction logs.

NEXT, in order:
  1. `day config` (REQ-13). PROMOTED above the pack verb by the mediation
     principle on `process-model`
     (bafyreia5jqwya6lax4xukzmofkkl4jz4sgd7ijoydrau676xqjx7w4babi): documents
     point at the verb that prints the current answer instead of restating
     values day reads from claims, which makes `day config` the fallback path
     that principle depends on. Build against TODAY's whole-block schemas; it
     does not need per-key first.
  2. REQ-11/12/16/17/20/21 -- per-key config subjects. DECIDED: build day-side
     without waiting for kan#186; the 64 -> ~100 subject noise is accepted and
     disappears retroactively when kan ships visibility.
  3. The `pack` verb and its ratatui walkthrough.

THE DESIGN DECISION TO READ FIRST: RQ-7 supersedes RQ-4 on `vocabulary-packs`.
A config key becomes its own subject; the argument is that `kan retract` becomes
granular enough to remove one setting, which one-claim-per-block makes
impossible.

OPEN ELSEWHERE:
  kan#181  CLOSED upstream 2026-08-07, NOT effective here -- installed kan is
           0.9.2-beta.1 and `kan show practice` measured 181s just now, worse
           than when filed. Keep using `kan show --all --json`. See
           `workflows/kan-reads` for why "closed" and "effective" differ.
  kan#186  OPEN. Subject visibility; wanted before step 2 gets noisy.
  day#144  OPEN. behaviour-diff: an all-`[ERROR]` fixture reports IDENTICAL.
  day#145  OPEN. behaviour-diff: an empty `invocations` list compares nothing.
  day#109  OPEN and only partly addressed -- commands are reachable now, the
           hook, MCP server and status line still are not.

DELIBERATELY NOT DONE, so it is not relitigated:
  - day#146's remaining four atoms keep monotone `done` criteria. "An
    assessment exists" IS monotone, `merged-change` is not locally observable,
    and inventing a probe to clear a caution is the failure day#86 names.
  - Round-2 review leftovers F18/F21/F23/F24 and round-3's three notes: all
    non-deliverable, none blocking. F21's fix is now "point CONVENTIONS at
    `day config`", not "add rows".
  - kan#186 is not being waited on. See step 2.

WHAT I DID NOT VERIFY: that `/wakeup` produces a good report -- it has been
loaded but never run end to end. The next session running it IS that test, and
if this handoff's claims do not survive its Phase 2, this handoff is the thing
that was wrong.
***8<***
---
{
  "v": 3,
  "cid": "bafyreig4tjo4lqkoqiagkla3uavgjyzinxmphictpawirytsokvsnnhaqa",
  "sig": "7f0d10d168392c38532aad9e17b923332298d60c84c87be6749af927932735ce7dc423f9cbddcad6099c7ffb882832d2f7117b8be3737e5a2fa0251761c73665",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223mslevpu3fg",
  "seq": 3,
  "of": 16,
  "text_len": 4889,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eCgwOWQ1NmFlZDE1ODVhNDNjZGJhODdiMDZlNGQ5NjMyNTMwNDE0MmYzaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWIq3XQOZ"
}
---

HANDOFF -- next up is `day config`. Supersedes
bafyreig3shmtcdfjo6ranljaawmijkqk4ywtimx7jg2m5x62ybyjc6yquy, whose NEXT list is
unchanged; what moved since is the kan upgrade and one new finding.

STATE, each claim checkable:
  branch  main, HEAD 09d56ae, tree clean
  CI      green on main
  suite   30 targets / 0 failures; fmt and clippy clean; census 0 unaccounted
  day     11 atoms, composition ok
  kan     0.11.0-beta.1 -- UPGRADED from 0.9.2-beta.1 this session

WHAT THE KAN UPGRADE DID AND DID NOT DO. `day doctor` now reports
`supported: 0.9.1..=0.11.0` with no past-the-tested-edge warning; the install
was two releases behind day's own README pin and that is closed. `kan show`
is STILL 180s -- measured 179754ms after, 180935ms before. kan#181's fix
(1ae2472) is merged and untagged, so no published version carries it. Keep using
`kan show --all --json` (~90ms). Full timeline on `workflows/kan-reads`. A kan
release is in process and is NOT to be forced.

NEW FINDING, logged and not yet filed as a day issue: the first kan write after
an upgrade blocks on the macOS keychain, because an entry is authorised to the
exact binary. kan names where the prompt never arrives, and one of the places is
"a `day` subprocess" -- which is every day write verb, since day writes only by
shelling out. The failure is a HANG, not an error, and it will look like day is
broken. Cleared here once answered (writes now 379ms). `workflows/kan-reads` has
the escape hatches (`KAN_IDENTITY_FILE`, `KAN_NO_KEYCHAIN=1`, kan#96/#69/#30).

=== NEXT: `day config` (REQ-13), and what it needs ===

WHY IT IS FIRST, and it was promoted rather than scheduled: the mediation
principle on `process-model`
(bafyreia5jqwya6lax4xukzmofkkl4jz4sgd7ijoydrau676xqjx7w4babi) says documents
point at the verb that prints the current answer instead of restating values day
reads from claims. That makes `day config` the fallback path the principle
depends on. F21 -- `docs/CONVENTIONS.md` documents neither injection setting --
is BLOCKED on it, because the fix is to point CONVENTIONS at `day config`, not
to add rows.

WHAT IT IS. REQ-13: prints the effective configuration and, per key, the CID of
the claim that set it or `(default)`. Read-only -- it writes nothing and
declares nothing, so the one way to change a setting stays `kan observe` on the
schema subject, directly or via a pack.
  AC-20  on a log with one `schema/injection` claim, prints that claim's CID
         beside the key it set and `(default)` beside a key it did not.
  AC-21  makes zero kan write-verb invocations, asserted against a counting stub.

WHERE THE CONFIG ACTUALLY IS -- this is the part worth not re-deriving. Seven
subjects, each read with `atoms::newest_fenced` + `unwrap_or_default`, which IS
"defaults overlaid by the newest claim, retractions excluded":

    schema/witness      src/telos.rs    WitnessSchema     BTreeMap<String, Probe>
    schema/docs         src/docs.rs     DocsSchema        struct, two Vec fields
    schema/design-doc   src/schema.rs   (design schema)   struct + lists
    schema/blocks       src/blocks.rs   BlockSchemas      BTreeMap
    schema/injection    src/blocks.rs   InjectionSchema   struct (3 fields)
    schema/cycle        src/blocks.rs   CycleSchema       struct
    schema/verdicts     src/blocks.rs   VerdictVocabulary Vec<String>

FOUR SHAPES, not one -- config structs, maps, a list, and (excluded, correctly)
a subject's own declaration on `telos/*` and `bridge/*`. `day config` has to
render all four, and that is the same shape problem RQ-7 solved for writing.

BUILD IT AGAINST TODAY'S WHOLE-BLOCK SCHEMAS. It does not need per-key subjects
first, and doing it first is what makes step 2 verifiable -- per-key config
changes what `day config` prints, so having the verb already lets the change be
demonstrated rather than asserted.

DESIGN IT SO STEP 2 DOES NOT REWRITE IT. RQ-7 makes each key its own subject
(`schema/injection/cadence`) with a three-layer overlay: Default, then a legacy
whole-block claim, then the per-key claim. So `day config`'s per-key line should
already have a slot for WHICH LAYER a value came from, even though today every
non-default answer comes from the middle one.

THEN, in order: (2) REQ-11/12/16/17/20/21 per-key subjects -- decided, build
day-side without waiting on kan#186; (3) the `pack` verb and its ratatui
walkthrough.

OPEN ELSEWHERE: kan#186 (subject visibility, wanted before step 2 gets noisy),
day#144/#145 (behaviour-diff), day#109 (commands reachable now; hook, MCP and
status line still are not -- step 3 is what closes it).

DELIBERATELY NOT DONE: day#146's remaining four atoms keep monotone criteria;
review leftovers F18/F23/F24 and round-3's three notes are non-deliverable; the
kan release is not to be forced.

WHAT I DID NOT VERIFY: `/wakeup` still has not been run end to end. Running it
on this handoff is that test.
***8<***
---
{
  "v": 3,
  "cid": "bafyreifxlkwaqg2osotggcmi3afpvbuvyj6j5cq7bg5nb2xys3ds2ttebe",
  "sig": "611dd293e527ab15f33d1d3fc9923090dab37ad823dd78c6210fe400d7bce1170da592330f28dd63d3673c073202af150a31b635c18a81ade4e878065f82b720",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msoq6kg7i3",
  "seq": 4,
  "of": 16,
  "text_len": 5149,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eCg4MWI1MDE5Y2MwZGRiYTk1ZWIyYjE4ZmNhYmEwZjI3MmQ4YTA2ZWM0aXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWKWJBhVO"
}
---

HANDOFF -- `day config` is still next, and is now the ONLY thing next. Supersedes
bafyreig4tjo4lqkoqiagkla3uavgjyzinxmphictpawirytsokvsnnhaqa, whose NEXT list is
unchanged; what moved is that everything ahead of it is done and shipped.

STATE, each claim checkable:
  branch  main, HEAD 81b5019, tree clean
  CI      green on main
  suite   30 targets / 0 failures (`cargo test` exit 0, measured not assumed)
  day     11 atoms, composition ok
  kan     0.11.0-beta.1
  shipped v0.12.0-beta.2, published to crates.io and VERIFIED AGAINST THE
          ARTIFACT: `cargo install day --version 0.12.0-beta.2 --locked` then
          `day doctor` -> composition ok, exit 0. Release claim
          bafyreiabsth742r4bm4h6cipqxcxt45apr64atkihvnwfyphmzq3mdtaia recorded
          BEFORE the tag; `day assess docs` confirms both.

WHAT HAPPENED, in one line: a bugfix fold went through THREE cold review rounds,
all three BLOCK, and shipped as beta.2 with ten issues closed -- day#136, #123,
#135, #144, #145, #119, #120, #84, #154, #158. Most of them were day's own
advice being wrong. 28 commits since the last handoff; 15 carry a
Demonstrated-by trailer, 4 are exempt with reasons checked against what the tool
prints, 0 unaccounted.

THE DECISION A READER NEEDS, and it is the only one: THE REVIEW LOOP DID NOT
CONVERGE BY FIXING HARDER. Rounds 2 and 3 each found a defect the previous
round's FIX had introduced or missed, and the reviewer's diagnosis was "each fix
closes the instance the reviewer handed over, at the call site where it was
demonstrated, rather than the class". The arithmetic makes that inevitable: the
class is 27 read sites (15 `show`, 12 `newest_fenced`), six were taught by hand,
each round found siblings among the rest.

The mechanism is specific and is NOT discipline. Each distinction was added as
an ERROR VARIANT, and a variant is invisible to every consumer because all 27
already handle `Result`. The compiler said nothing. So the set could only be
enumerated from memory -- done three times, wrong three times.
`.design/read-visibility.md` (recorded, 8 REQ / 11 AC) proposes changing what the
two reads RETURN so the compiler enumerates the sites. Do not attack that class
one site at a time again.

=== NEXT: `day config` (REQ-13), unchanged and now unblocked ===

Nothing is ahead of it. The prior handoff's argument still holds and is not
re-derived here: the mediation principle on `process-model` makes `day config`
the fallback path documents point at, F21 is blocked on it, and building it
against today's whole-block schemas is what makes the per-key step
demonstrable rather than asserted. Seven config subjects, four shapes, all read
through `atoms::newest_fenced` + `unwrap_or_default`. AC-20 prints the CID that
set each key or `(default)`; AC-21 makes zero write-verb invocations. Leave a
slot for WHICH LAYER a value came from.

ONE THING THAT CHANGED FOR IT: `newest_fenced` now returns
`AbsentUnderNarrowedTrust` when nothing parsed and the log-wide withheld count is
non-zero. `day config` reads all seven subjects, so it will meet that guard --
and day#160 says the guard is over-broad for loaders with shipped defaults.
Decide how `day config` renders "declared", "default", and "day cannot tell"
before writing it, not after.

OPEN ELSEWHERE, all filed this session unless noted:
  day#160  the read-visibility class -- three surfaces still report a false
           absence; `.design/read-visibility.md` is its design
  day#159  the `assess docs` comment names a method that does not exist
  day#161  the remedy day prints is unexecutable (`--trust me` NARROWS, and day
           accepts no `--trust` flag anywhere)
  day#162  `max()` on the withheld count; `status --json` shape unpinned
  day#163  day#123 still flags task lists, and drops `- **REQ-1**: …`
  day#167  behaviour_diff invokes cargo from inside cargo, so it cannot run
           alongside another build -- fails safe, but looks like a real failure
  day#155  cross-version corpus; retires the PROVISIONAL exemption on the
           day#84 compat commit
  day#152, #153  from the previous session, still open
  kan#186  subject visibility, wanted before per-key config gets noisy

DELIBERATELY NOT DONE: round 4 as another instance sweep -- that is what
`.design/read-visibility.md` exists to replace. day#120 is closed as PARTIAL and
says so on the issue; an override for releasing past round 3's BLOCK is recorded
at bafyreif6slgsedq4wtqzvwkcyj2x62qqnsfr6eavrf7rkszjzgeczpuhjq, naming its
condition (beta.2 only, because day#158 wrote a false claim into the log and is
now fixed).

WHAT I DID NOT VERIFY. The kan compatibility matrix workflow for this tag was
still in_progress when this was written -- CI and Release both passed. Three
`practice` items were added this session and confirmed injected, but their
EFFECT on a later session is not something this session can check. And two of my
own verification runs this session reported failures that were environmental (a
concurrent session deleting `target/`, and cargo's global package-cache lock);
if the suite looks red on a shared machine, check that before believing it.
***8<***
---
{
  "v": 3,
  "cid": "bafyreifbp5efpgpilveun44rzwrih3aqkffryydrpu6m2vyl7eq7je4tou",
  "sig": "0dbf1b6be31bbd37199c5e19b6af8d7d32f41c52e8a9815d68a0e3c66f50d66c114fce5a9cb61e98a4c9ba06ade8defdd8d9b8a220e8054e9c72a5ac35cc35a9",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msotkhvdow",
  "seq": 5,
  "of": 16,
  "text_len": 5562,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eCg4MWI1MDE5Y2MwZGRiYTk1ZWIyYjE4ZmNhYmEwZjI3MmQ4YTA2ZWM0aXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWKZg3aYk"
}
---

HANDOFF -- start `day config` (REQ-13), and settle one thing before writing it.
Supersedes bafyreifxlkwaqg2osotggcmi3afpvbuvyj6j5cq7bg5nb2xys3ds2ttebe, which is
20 minutes old and still correct on state. What is new is three filed issues and
a design decision on CID display; no code changed since it.

STATE, each claim checkable, unchanged since the superseded handoff:
  branch  main, HEAD 81b5019, tree clean
  CI      green on main
  suite   30 targets / 0 failures (`cargo test` exit 0, measured this session)
  day     11 atoms, composition ok
  kan     0.11.0-beta.1
  shipped v0.12.0-beta.2, published and verified against the ARTIFACT:
          `cargo install day --version 0.12.0-beta.2 --locked` then
          `day doctor` -> composition ok, exit 0.

=== NEXT: `day config` (REQ-13) ===

Unchanged, and the prior handoff's argument for it is not re-derived here: the
mediation principle on `process-model` makes it the fallback path documents
point at, F21 is blocked on it, and building it against today's whole-block
schemas is what makes the per-key step demonstrable rather than asserted. Seven
config subjects, four shapes, all read through `atoms::newest_fenced` +
`unwrap_or_default`. AC-20 prints the CID that set each key or `(default)`;
AC-21 makes zero write-verb invocations. Leave a slot for WHICH LAYER a value
came from.

DECIDE THIS BEFORE WRITING IT, not after. `newest_fenced` now returns
`AbsentUnderNarrowedTrust` when nothing parsed and the log-wide withheld count is
non-zero. `day config` reads all seven subjects, so it WILL meet that guard --
and day#160 records that the guard is over-broad for loaders with shipped
defaults (`BlockSchemas`, `InjectionSchema`, `CycleSchema`, `VerdictVocabulary`
all document "absent means use the default"). So `day config` needs three
renderings, not two: declared (with a CID), default, and DAY CANNOT TELL. The
third is the one that does not exist yet anywhere in day's output, and inventing
it here sets the pattern for `.design/read-visibility.md`'s migration.

NEW SINCE THE SUPERSEDED HANDOFF -- CLI readability, three issues filed:
  kan#198  short CIDs. `bafyrei` is not a chosen prefix, it is the CID HEADER
           encoded: `b` multibase + 0x01 CIDv1 + 0x71 dag-cbor + 0x12 sha2-256 +
           0x20 length. base32 packs 5 bits/char and the header is 32 bits, so
           six chars cover 30 of them and the leftover 2 bits bleed into the 7th
           -- which is why the 8th CHARACTER carries only 3 bits and is only ever
           `a`-`h`. Measured across 592 claims: chars 1-7 are zero entropy, the
           unique prefix is 11 chars, so 13 bits are doing all the work.
           PROPOSED: `@fxlkwaqg` -- a sigil for the fixed header, left-truncated
           from char 8. `@` chosen by testing, not taste: `#`, `$` and `~` are
           shell-hazardous unquoted (`kan show #fxlkwaqg` silently becomes
           `kan show`), `:` is taken by `--file path:start-end`, `%` is a job
           spec, `^` is a zsh glob under EXTENDED_GLOB. `@` has exact precedent
           in OCI's `image@sha256:<digest>`. Three properties it needs: truncate
           from char 8; ROUND-TRIP (accepted anywhere a CID is, ambiguity an
           error naming candidates, per git); and it is deliberately not a valid
           CID, which is safe only because `--json` is versioned and pinned.
  kan#199  the broader rendered-surface pass. Principle: `--json` is the A2A
           surface, everything else is for a person. Names four questions a
           reader actually brings and observes the current output answers none
           of them quickly.
  day#172  day's own pass, CONSUMING both. Sequencing recorded there: kan#198
           first, or day lays out around a 59-char token about to become 11.
           Flags that `day hook session-start` is the exception -- its reader is
           a MODEL, so terseness is not the goal and most of the rules do not
           apply.

OPEN ELSEWHERE (unchanged from the superseded handoff, restated because
`/wakeup` reads only the newest claim):
  day#160  the read-visibility class; `.design/read-visibility.md` is its design
  day#159  the `assess docs` comment names a method that does not exist -- SMALL,
           and the obvious thing to pick up first if you want a warm-up
  day#161  the remedy day prints is unexecutable
  day#162  `max()` on the withheld count; `status --json` shape unpinned
  day#163  day#123 still flags task lists, and drops `- **REQ-1**: ...`
  day#167  behaviour_diff cannot run alongside another cargo on the machine
  day#155  cross-version corpus; retires the PROVISIONAL exemption on day#84's
           compat commit
  day#152, #153  from an earlier session
  kan#186  subject visibility, wanted before per-key config gets noisy

DELIBERATELY NOT DONE: round 4 as another instance sweep --
`.design/read-visibility.md` exists to replace that. day#120 is closed PARTIAL
and says so on the issue; the override for releasing past round 3's BLOCK is at
bafyreif6slgsedq4wtqzvwkcyj2x62qqnsfr6eavrf7rkszjzgeczpuhjq with its condition
named.

WHAT I DID NOT VERIFY. No code changed since the superseded handoff, so its
suite and CI claims are carried forward rather than re-measured -- the tree is
clean at the same SHA, which is the evidence for that. The kan compatibility
matrix workflow for the v0.12.0-beta.2 tag was still in_progress when the
previous handoff was written and I have not re-checked it. And the kan#198
proposal is a DESIGN, not agreement: nobody on kan has responded to it.
***8<***
---
{
  "v": 3,
  "cid": "bafyreidzxwheyliw7kuxpbd5ccnudxcnjwwmrnxztt25o6dkuyqbbybjzm",
  "sig": "1d3038fbfa4a39be796f5680bcbe5cd938ab5b9847f6f86af0db9568a914f6806f7a17273ade3b4fa9e580bc28216f7e26a5b85a369036ff4d720e02ccd0f720",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msr5vwgiu4",
  "seq": 6,
  "of": 16,
  "text_len": 8417,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChhZGMxZDM1ZWZhZDgwZTMxYmNjNDQxY2YzMWFjODYyN2VlMGYxMTExaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWLj3xjrQ"
}
---

HANDOFF -- four PRs merged, `day config` designed and deliberately deferred, and
an identity finding that is the largest open thread. Supersedes
bafyreifbp5efpgpilveun44rzwrih3aqkffryydrpu6m2vyl7eq7je4tou.

STATE, each claim checkable, measured not recalled:
  branch   design-harness-footer, HEAD adc1d35, tree clean, 0 unpushed
  main     origin/main at 9d868da; MAIN MOVED THREE TIMES under this session by
           another agent working in the same tree -- re-derive before trusting
  suite    33 targets / 532 passed / 0 failed (`cargo test --workspace
           --no-fail-fast`, exit 0), re-measured AFTER the kan upgrade below
  day      11 atoms, composition ok
  kan      0.12.0-beta.1 -- UPGRADED MID-SESSION, was 0.11.0-beta.1. day declares
           support through 0.11.0, so `day doctor` now prints the newer-kan
           notice, and `tests/fixtures/kan-compat.tsv` has NO ROW for 0.12. The
           suite passes against it; the cell is unmeasured, which is a different
           fact from "known good".
  releases 18 tags / 18 GitHub Releases, audited both directions

=== THE PREVIOUS HANDOFF'S NEXT ITEM IS DESIGNED, NOT BUILT, AND THAT IS THE
    DECISION ===

It named `day config` (REQ-13). `.design/day-config.md` now exists, is validated
and is recorded on subject `day-config`. What changed is the SEQUENCING, and it
is the one thing worth reading before picking this up:

  RQ-1  `day config` is built AFTER `.design/read-visibility.md`'s three-state
        migration, not before. Building first means teaching a THIRTEENTH call
        site the withheld-read distinction by hand -- six were taught that way
        across three review rounds, which is what day#160 exists to retire.
  RQ-2  Per-key provenance is blocked on `.design/vocabulary-packs.md` REQ-11.
        A per-key CID column over whole-block claims prints one CID on every row
        of a block, which cannot distinguish anything.

So `day config` is downstream of two pieces of work rather than being next, and
F21 stays open across both. That is a larger prerequisite stack than the previous
handoff assumed; it is recorded so the roadmap position is a decision rather than
a surprise.

=== MERGED ===

  #170  OSS infrastructure. Merged after a hostile review. The MSRV is measured,
        not asserted: 1.87 refuses, 1.88 clean, and CI reads the value from
        Cargo.toml rather than repeating it.
  #175  CHANGELOG section for v0.12.0-beta.2, plus a check that derives it.
        BOTH [Unreleased] items were misfiled: day#156 shipped in beta.2, and
        day#131 shipped in beta.1 while CLOSING SIX HOURS AFTER that tag -- the
        closedAt trap the file's own commit message warned about, committed one
        section above the warning.
  #181  A witness key is its own subject (`schema/witness/<type>`):
        vocabulary-packs REQ-11/12/16/17/21 for `schema/witness`. Twelve
        restatements to reach eighteen entries, zero ever dropped -- a record of
        attention, not a mechanism.
  #185  The GitHub Release is created by the tag push. v0.12.0-beta.2 had
        reached crates.io with no release for a day.

=== TWO REVIEWS FOUND REAL DEFECTS IN THIS SESSION'S OWN WORK ===

Recorded because both are evidence for the atom rather than incidents.

  #181's review (in-context, conflict declared) found two defects introduced by
  the commit under review, both invisible to a green 528-test suite, both found
  by RUNNING the code: a `_version: 999` per-key claim reported "unknown variant
  ... expected one of `path`, `tag`" -- burying "upgrade day" inside a serde
  error and pointing the reader at a claim that is fine (day#60 again) -- and an
  EMPTY legacy block turned a declaration into NotDeclared, violating REQ-12's
  "byte-identical".

  The witness interview declared a VACUOUS witness on its first attempt.
  `three-state-read` reported [MATERIAL] for a migration nobody has written,
  because `cargo test --test <target> <filter>` with a filter matching NOTHING
  exits 0. Caught by running `--run` minutes after an interview whose entire
  subject was falsifiability. Both probes now name test TARGETS; the rule is on
  `practice`.

=== RECORDED IN KAN ===

  telos/legible-configuration  declared, witnessed (legible-config,
        three-state-read), assessed UNMET with both witnesses [MISSING] -- the
        honest state, since neither piece of work exists.
  schema/witness/legible-config, schema/witness/three-state-read  the first
        witnesses ever added WITHOUT restating the eighteen-entry map. Adding
        two and then correcting both cost four claims on two subjects.
  practice     a command-probe witness names a test TARGET, never a name filter.
  vocabulary-packs  review verdict APPROVE-WITH-FOLLOW-UPS.
  atom/release  the published artifact is the tag AND crates.io AND the GitHub
        Release; what still needs a human is cutting the tag.
  harness-footer  design (8 RQ) plus a note that it still needs a witness
        interview before a bridge can be declared.
  day-config   RECORDED TWICE by mistake -- `day design record` was re-run after
        adding RQ ids and appended a second full pass. The four unidentified
        decides are superseded by
        bafyreie34kceys67ogwbofmqzn6pufx4sumurzdupg4cfciqota2fk56ua.

=== NEXT, IN ORDER ===

1. day#186 -- SESSION IDENTITY. The largest open thread, and it was found rather
   than planned: every claim this session wrote is signed with the human's key.
   `KAN_IDENTITY_FILE` unset, `kan identity authors` reports one author,
   UNDECLARED. An agent's claims satisfy a witness scoped to `self`, and
   `--trust me` admits them as the human's. THE ORDERING IS FORCED: a freshly
   minted per-session identity has written nothing, so under TrustBase::Solo it
   reads an EMPTY log -- no teloi, no atoms, no practice -- and day goes blind at
   exit 0. kan#121 (Solo -> Local) is a prerequisite, not a companion.
2. #187 -- the harness-footer design PR, checks green, unmerged. Merging it is a
   decision, not a formality: nothing is built.
3. day#182 -- the stub exec ETXTBSY race. It bit TWICE in one hour and cost two
   CI re-runs, in two different test files, one of them pre-existing. My reading,
   contra the issue's own suggestion: the bounded retry belongs at the exec site
   in src/, because ETXTBSY means "transiently open for writing", which is a real
   condition for any exec'd binary rather than a test-fixture workaround. It also
   fixes the half where NotReachable prints "Install it with `cargo install kan`"
   for a file that is demonstrably present.
4. A kan-compat cell for 0.12.0-beta.1, since day now runs against an unmeasured
   kan.

=== OPEN ELSEWHERE ===

  day#160 read-visibility class; #161 unexecutable remedy; #162 max() on the
  withheld count; #163 day#123 task lists; #155 cross-version corpus; #152, #153.
  #159 remains the small warm-up.
  #179 footer design pass (this session's design answers it; the issue is open).
  kan#121 the default fold and trust posture -- now load-bearing for day#186.
  kan#30 per-agent cryptographic identity. kan#186 subject visibility.
  kan#198/#199 short CIDs and the rendered surface; day#172 consumes both.
  Field reports were left on kan#121 and kan#30 from this session's evidence.

=== DELIBERATELY NOT DONE ===

  No telos or bridge for `harness-footer`. It serves telos/v1.0, whose witnesses
  -- third-party-contribution, adoption-record -- are produced by NONE of day's
  eleven atoms, so no plan of atoms reaches it. Retargeting until something
  passes is what the design atom forbids. Recorded on the subject.
  `day config` not built, per the sequencing above.
  Nothing was done about the ~24 stale `day-behaviour-*` worktrees in
  /private/var/folders, or about this repo's identity being undeclared -- the
  latter is day#186's subject and re-minting is the human's call.

=== WHAT I DID NOT VERIFY ===

  Whether main has moved again since 9d868da. Another session merged #176, #180,
  #183 and #184 during this one and moved HEAD under me twice; the second time I
  noticed only because a test count rose by nine I could not account for.
  Whether day#182 recurs.
  Whether kan 0.12.0-beta.1 changes anything day depends on -- the suite passes,
  the compat cell is unmeasured, and those are different claims.
  The footer is DESIGN ONLY. No renderer, no git methods, no glyphs exist.
***8<***
---
{
  "v": 3,
  "cid": "bafyreidkdmtu32tgjx2wyvy3l5wxsn3ke2zxn2to5pcuno5blt3bwhdse4",
  "sig": "f5f1bef78113dbf0489e5366790c47bf0fcff738645cd27a790d6376d2cd947c7ad2633f2e013e5c80e0e0ac767d0c0d578826ebdc15e5f780d5d3c691655001",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msr6cccggn",
  "seq": 7,
  "of": 16,
  "text_len": 6594,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChhZGMxZDM1ZWZhZDgwZTMxYmNjNDQxY2YzMWFjODYyN2VlMGYxMTExaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWLkQhDEg"
}
---

HANDOFF -- mainline. Supersedes bafyreidzxwheyliw7kuxpbd5ccnudxcnjwwmrnxztt25o6dkuyqbbybjzm, which was fifteen minutes earlier and correct on state; what is new is that the harness-footer work has been SPLIT ONTO ITS OWN THREAD and this one no longer carries it.

  Footer thread: agents/handoff/harness-footer
                 (bafyreicg4ldw2sdcpucchuov4ioop2l5mcfmm4u4f5gcd2i63divkm7izy)
                 PR #187, design only, blocked on a witness interview. Not
                 mainline; do not pick it up from here.

STATE, each claim checkable, measured not recalled:
  main     origin/main at 9d868da, re-derived after the previous handoff
  branch   design-harness-footer at adc1d35, tree clean, 0 unpushed -- that
           branch belongs to the footer thread
  suite    33 targets / 532 passed / 0 failed, exit 0, measured AFTER the kan
           upgrade below
  day      11 atoms, composition ok
  kan      0.12.0-beta.1 -- UPGRADED MID-SESSION from 0.11.0-beta.1 by another
           agent in this tree. day declares support through 0.11.0, so
           `day doctor` prints the newer-kan notice, and
           tests/fixtures/kan-compat.tsv has NO ROW for 0.12. The suite passes
           against it; the cell is unmeasured. Those are different facts.
  releases 18 tags / 18 GitHub Releases, audited both directions
  tree     ANOTHER AGENT IS WORKING IN THIS SAME CHECKOUT. main moved three
           times during the last session (#176, #180, #183, #184). Re-derive
           before trusting any of the above.

=== NEXT, IN ORDER ===

1. day#186 -- SESSION IDENTITY. The largest open thread, and it was FOUND rather
   than planned: every claim the last session wrote is signed with the human's
   key. KAN_IDENTITY_FILE unset; `kan identity authors` reports one author,
   UNDECLARED. Consequences that are specific rather than general: a witness
   scoped to `self` resolves against `kan identity did` (src/probe.rs:761), so an
   agent's claims satisfy a criterion meaning "a human wrote this"; and
   `--trust me` admits agent writes as the human's, which is the trust base the
   whole withheld-read line of work rests on.

   THE ORDERING IS FORCED, not preferred. A freshly minted per-session identity
   has written nothing, so under TrustBase::Solo it reads an EMPTY log -- no
   teloi, no atoms, no practice, no position -- and day goes blind at exit 0 with
   a complete-looking view. kan#121 (Solo -> Local) is a PREREQUISITE. kan#30 is
   the cryptographic design it rides on. Field reports were left on both.

   A HUMAN DECISION SITS IN FRONT OF THIS: re-minting the human identity. kan
   never rewrites, so the boundary between "written by the human" and "written by
   an agent as the human" is only clean if it is established deliberately at a
   point in time. Last session's ~15 claims fall on the old side either way.

2. day#182 -- the stub exec ETXTBSY race. Small, self-contained, and it is
   costing CI re-runs NOW: it fired twice in one hour, in two different test
   files, one of them pre-existing and unrelated to the change under test. My
   reading, CONTRA the issue's own suggestion to keep the fix out of src/: the
   bounded retry belongs at the exec site, because ETXTBSY means "transiently
   open for writing", which is a real condition for any exec'd binary rather than
   a test-fixture workaround. It also fixes the half where NotReachable prints
   "Install it with `cargo install kan`" for a file that is demonstrably present.

3. A kan-compat cell for 0.12.0-beta.1. day is now running against an unmeasured
   kan, and CLAUDE.md records what happened last time a compat fact was inferred
   rather than measured: a floor wrong by a release, turning working setups away.

4. `day config` (REQ-13) -- DESIGNED AND DELIBERATELY DEFERRED, which is the
   correction to the previous handoff's "next". .design/day-config.md is recorded
   on subject `day-config`. RQ-1 puts it AFTER .design/read-visibility.md's
   three-state migration, because building first means teaching a THIRTEENTH call
   site the withheld-read distinction by hand and six were taught that way across
   three review rounds. RQ-2 blocks per-key provenance on vocabulary-packs REQ-11,
   because a per-key CID column over whole-block claims prints one CID on every
   row. So it is downstream of two pieces of work, and F21 stays open across both.

   day-config was RECORDED TWICE by mistake; the four unidentified decides are
   superseded by bafyreie34kceys67ogwbofmqzn6pufx4sumurzdupg4cfciqota2fk56ua.

=== WHAT LANDED, SO IT IS NOT REDONE ===

  #170 OSS infrastructure (MSRV measured: 1.87 refuses, 1.88 clean).
  #175 CHANGELOG + `every_released_tag_has_a_changelog_section`. Both
       [Unreleased] items had been misfiled; day#131 closed SIX HOURS after the
       tag it shipped in -- the closedAt trap that file's own commit message
       warned about, committed one section above the warning.
  #181 per-key witness subjects (`schema/witness/<type>`), vocabulary-packs
       REQ-11/12/16/17/21 for schema/witness.
  #185 the GitHub Release is created by the tag push rather than remembered
       after it; atom/release redeclared to say the published artifact is the tag
       AND crates.io AND the release.

  telos/legible-configuration declared, witnessed, assessed UNMET with both
  witnesses [MISSING] -- the honest state. Its two probes are the first witnesses
  ever added WITHOUT restating the eighteen-entry map.

=== OPEN ELSEWHERE ===

  day#160 read-visibility (gates item 4); #161 unexecutable remedy; #162 max() on
  the withheld count; #163; #155; #152; #153. #159 remains the small warm-up.
  day#179 footer -- see the footer thread, not this one.
  kan#121 default fold and trust posture -- now load-bearing for item 1.
  kan#30 per-agent identity. kan#186 subject visibility. kan#198/#199 short CIDs
  and the rendered surface; day#172 consumes both.

=== DELIBERATELY NOT DONE ===

  ~24 stale `day-behaviour-*` worktrees are still registered in
  /private/var/folders. Harmless, and `git worktree prune` will not remove them
  while their directories exist.
  Nothing was done about this repo's undeclared identity -- that is item 1 and
  the re-mint is the human's call.

=== WHAT I DID NOT VERIFY ===

  Whether main has moved again since 9d868da.
  Whether kan 0.12.0-beta.1 changes anything day depends on. The suite passes and
  the compat cell is unmeasured; the first does not establish the second.
  Whether day#182 recurs -- two re-runs went green, which establishes the failure
  was transient and nothing more.
***8<***
---
{
  "v": 3,
  "cid": "bafyreiff25fm2wyo6icdjsmhudv3fqbbb5bnmrywvrtjpeeh5e2ach2e4y",
  "sig": "3d70624304945c5949fca3c111721910d1f2f3047441b9b31bf80e53d721d7b66716b5b93405a5af57b3827d7c822ed87c8be2e478ab0b1e25e8c1d36f5076df",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msrewr3rew",
  "seq": 8,
  "of": 16,
  "text_len": 4883,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChiOWE0OTkwYTFhM2Q4YjYxYWQ4OGNkOWYxNjAzY2VhZGM0Yjk3NjJhaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWLq5cNzk"
}
---

HANDOFF -- mainline. Supersedes bafyreidkdmtu32tgjx2wyvy3l5wxsn3ke2zxn2to5pcuno5blt3bwhdse4, whose state section predates two releases of movement in this checkout. The footer thread split stands: agents/handoff/harness-footer, design-only, blocked on a witness interview -- not mainline, do not pick it up from here.

STATE, measured not recalled:
  main     b9a4990 (merge of #189), tree clean, 0 unpushed, main checkout
  release  v0.12.0-beta.3 cut, pushed, published: cargo install day --version
           0.12.0-beta.3 --locked succeeded from crates.io and the installed
           binary's doctor composes against this log. GitHub Release exists,
           prerelease. Release claim bafyreig2c7knrdisdu7cg3h2sm4mdticnvjodiehfdcua2gk2afdqeg47i.
  suite    558 passed / 0 failed at bd0a226; fmt and clippy clean; CI on the
           merge push was in_progress when this was written -- verify, do not
           assume.
  kan      0.12.0-beta.1 on this machine (the mid-session upgrade the previous
           handoff reported). Still unmeasured in kan-compat.tsv; the full
           suite including kan_conformance has now passed against it many
           times locally, which is evidence and not a row.

WHAT LANDED THIS SESSION, so it is not redone:
  A full external review of the repo (four parallel hostile readers plus a
  dogfood pass) returned APPROVE-WITH-FOLLOW-UPS; the record is the
  process-model observation bafyreihaqd7n3dfcdutbup4jdf22n7tajhvmugggv2ok5rssm6im2rc3v4.
  The fix round shipped same-day as v0.12.0-beta.3 (PR #188): all four HIGH
  findings, the mechanical mediums and lows, census 0 unaccounted. Headlines:
  derived bootstrap pins; the block corpus regenerated after eleven stale
  releases (regeneration surfaced day-bridge/day-witness/day-tension silently
  missing from capture since v0.8 -- the stub predated show --all; a
  monotone-coverage test now guards it, and cut-release.sh captures the
  corpus row before tagging); mutate.py exit codes 0/1/2/3; bridge-check
  errors render as could-not-check (closed day#141); one line-anchored fence
  scanner; retracted teloi excluded-and-counted from assess --all; the
  asserted-in-prose note gated to unsatisfied findings.
  day#182 closed (PR #189): bounded ETXTBSY retry at the exec site in
  KanClient::run -- taken CONTRA the issue's keep-it-in-the-harness
  suggestion, per the previous handoff's reasoning -- plus an ExecutableBusy
  variant whose text never advises an install. Demonstrated by mutation
  (revert reports DID-NOT-COMPILE, the documented signature-fix case).
  The structural design agenda from the review is recorded as the
  process-model plan bafyreih3prsqplsf45milb65secoahy55ecle3gxzwo2ubcqu4pk24dc6e:
  situated injection, a typed render boundary for verdicts, a scan substrate,
  MCP read-parity by construction, onboarding as the v1.0 critical path.
  Each wants a /design pass; none is started.

NEXT, IN ORDER, updated from the previous handoff:
1. day#186 session identity -- UNCHANGED and now heavier: this session added
   another ~8 claims signed with the human's key (review record, structural
   plan, release claim, this handoff). Still gated on the human re-mint
   decision and kan#121; the Solo-reads-empty-log trap the previous handoff
   describes still holds.
2. The kan-compat cell for kan 0.12.0-beta.1 -- promoted to the top
   autonomous item now that day#182 is closed. Run
   scripts/run-kan-compat-cell.sh properly, add the tsv row, and let
   NEWEST_MEASURED and the README pin move with it in the next release.
3. Build one of the two designed-and-unbuilt items: vocabulary packs
   (day#73, the actual v0.12 milestone, 21 REQ / 2 implemented) -- the
   fallbacks-first warning in docs/ROADMAP.md applies -- or wait on the
   footer thread's witness interview. Starting a NEW design (the structural
   agenda above) queues a third unbuilt design; the v0.5 REDIRECT lesson
   argues against it.
4. day config -- unchanged, still deferred behind read-visibility (day#160).

OPEN ELSEWHERE: day#174 and day#168 are the cheapest v1.0-population wins on
the issue list (first-contact breakage: allowed-tools guards; worktrees read
as empty project). day#160/#161/#162/#163/#155/#152/#153/#159 unchanged.
kan#121 load-bearing for item 1; kan#30, kan#186, kan#198/#199 unchanged.

DELIBERATELY NOT DONE: the identity re-mint (human's call); any new /design
pass (two designs already unbuilt); the ~24 stale day-behaviour worktrees
(harmless, directories exist so prune skips them). The three agent worktrees
and two merged branches from this session's fix round WERE cleaned up.

NOT VERIFIED: whether the in-progress CI on the merge of #189 went green;
whether kan 0.12.0-beta.1 changes anything day depends on (suite-passes is
not cell-measured); the review artifact link is a claude.ai page owned by
the human and not checkable from here.
***8<***
---
{
  "v": 3,
  "cid": "bafyreiapfjot7gheq7laj2pytpuvobpuotpq7fpupwt46knsthdi7nnzwa",
  "sig": "a837d29d9a5aedadcb945447c7faa570d538d20068afa12952b46fec1c4a33be515b5984e7f780faa7813c6beba470efe48955317a820872c91bc5257e78be5a",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msu4csmykb",
  "seq": 9,
  "of": 16,
  "text_len": 6807,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChjMTI5M2VjMWIzMDEzOGJmY2FjNWFiNDMyYTE3MzQ0YTAyZTlmM2VhaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWNCRiXmV"
}
---

HANDOFF -- mainline. Supersedes bafyreiff25fm2wynywgqjtiuj6rzahyi4tkogyw5tgvfy2xd3pfeqmqzba, whose state predates the footer merge and whose first line -- 'the footer thread is design-only, blocked on a witness interview, do not pick it up from here' -- is now false in both halves.

STATE, measured not recalled:
  main     c1293ec (merge of #191), tree clean, 0 unpushed, main checkout
  suite    600 passed / 0 failed; clippy -D warnings clean; fmt clean
  censuses demonstration 2 demonstrated / 12 exempt / 0 unaccounted
  atoms    composition ok
  release  v0.12.0-beta.3 remains the newest tag; nothing released since

WHAT LANDED, so it is not redone: the harness footer (day#179) merged after
four adversarial rounds -- two in Claude Code, two in Codex/gpt-5.6-sol, all
BLOCK until the last. Its own thread, agents/handoff/harness-footer, is now
CLOSED and carries the one residual that genuinely belongs to it: the eval
harness must be fixed before any attestation on eval/legible-surface.

THE ITEM THAT CHANGED THE PRIORITY ORDER, and it is not footer work:
day#198 -- trigger-scoped per-turn practice injection. MEASURED, not felt: 34
practice items were projected into the session that broke four of them (#25
two-modes-tested-in-the-mode-this-repo-is-in; #33 measure-the-predicate-not-a-
correlate; #22 the Demonstrated-by trailer; #39 hand-the-reviewer-the-derived-
set). The cap is 40 and nothing was evicted -- they were present and not
applied. So ADHERENCE, not coverage, is the bottleneck; a 35th rule has
diminishing returns; and the leverage is situated injection, which is already
entry 1 of the process-model structural plan bafyreih3prsqplsf45milb65secoahy55ecle3gxzwo2ubcqu4pk24dc6e.
Most of this session's defects trace to it, including the one that made round 3
necessary. It wants a /design pass.

ALSO NEW, none of it started:
  telos/surface-honesty and telos/harness-capability-attained declared by
  witness interview, both honestly UNMET (the floor pairing works: a claim
  probe reports MISSING while the  probe reports VACUOUS). They need
  harness/* and capability/* subjects, per-harness capture rubrics, a schema/*
  capability vocabulary, and a source scan making an adapted-to-but-undeclared
  capability fail the build. Their maintained halves are deliberately
  undeclared -- day#171, same as cross-harness.
  day#199 Codex exposes no command-backed status line (checked, not recalled:
  tui.status_line is a fixed enum, openai/codex#17827 open and unanswered), so
  the footer has no cross-harness counterpart and the v0.9 roadmap line
  'packaging rather than redesign' is false for this surface. A tmux status-bar
  push works and borrows the terminal's surface rather than the harness's.
  day#193 /askme as a driver affordance that is NOT an atom; day#194 its
  declarable prompts, sequenced behind the declared-preference layer; day#195
  human-intervention logging (crosslink had it; day dropped it in the split).
  scripts/finding-census.py -- review findings are now a DERIVED list with
  dispositions, because a severity-1 was reported closed while surviving the
  suite and nothing detected the omission.

NEXT, IN ORDER. Items 1, 3 and 4 are carried unchanged from the superseded
handoff; item 2 is new and displaced 'wait on the footer thread's witness
interview', which is now done.
1. day#186 session identity -- UNCHANGED and heavier again: this session added
   roughly two dozen more claims signed with the human's key. Still gated on
   the re-mint decision and kan#121.
2. day#198 -- see above. The first /design pass this repo should spend, and the
   argument for spending it is a measurement rather than a preference.
3. The kan-compat cell for kan 0.12.0-beta.1 -- still the top autonomous item,
   still not done: run scripts/run-kan-compat-cell.sh, add the tsv row, move
   NEWEST_MEASURED and the README pin in the next release.
4. Vocabulary packs (day#73, 21 REQ / 2 implemented) remains the designed-and-
   unbuilt v0.12 milestone. Note the tension honestly: item 2 wants a NEW
   design while two designs are unbuilt, which is exactly what the v0.5 REDIRECT
   lesson argues against -- the counterargument is that day#198 is about why
   the unbuilt things keep acquiring defects. That is a judgement for the human.

OPEN ELSEWHERE, carried forward: day#179 still open and arguably closeable
against the merge -- left open deliberately, since the eval harness is how you
would KNOW, and it is one of the three accepted findings. day#174 and day#168
remain the cheapest v1.0-population wins. day#160/#161/#162/#163/#155/#152/
#153/#159 unchanged. kan#121 load-bearing for item 1; kan#30, kan#186,
kan#198/#199 unchanged. day#171 blocks both maintained halves of the new teloi.

DELIBERATELY NOT DONE: the identity re-mint (human's call); a release (nobody
decided this milestone warrants a tag, though day — process position

3 atoms are consistent with the evidence — day names them all rather
than guessing which one you are in:

- orient
  inputs satisfied: handoff
  done criteria: none declared — completion cannot be checked
  next: design

- pull-request
  inputs satisfied: code-change, verdict
  done criteria (0/1 met):
    [no probe] merged-change: no probe declared for this type
  next: release

- release
  inputs unknowable (no probe, or a command probe): merged-change
  done criteria (0/1 met):
    [unmet] published-artifact: no tag matching `v*` created since v0.12.0-beta.3
  next: assess-docs

Since your last recorded assessment of `post-mortem`, the work has moved on.
  now: orient, pull-request, release
  Consider assessing where it sits now: day assess atom <slug>

Off-sequence:
  ! assess-docs produced its output but upstream release did not — a step was skipped

Position is inferred from artifacts, not tracked — it is recomputed each
time and nothing is recorded. To gate an atom's completion in CI:
  day assess atom <slug> puts release in
play); a fifth patch round on the alternate-spelling guard class -- four rounds
each closed an instance and left the class, the guards now SAY they catch
accidents rather than adversaries, and that is the accepted position; RQ-2's
identity-segment omission, which stands with a cold reviewer's objection
recorded at the code for its next revision.

NOT VERIFIED: CI on the merge commit itself (checks were green on the head
before merging); whether kan 0.12.0-beta.1 changes anything day depends on
(still not cell-measured, unchanged from the previous handoff); the three
accepted eval findings were not re-measured after the fixture changed; and a
kan write hit the macOS keychain wait mid-session -- it succeeded and the
payload was verified rather than assumed, but KAN_NO_KEYCHAIN=1 or
KAN_IDENTITY_FILE is the documented way out if it recurs.
***8<***
---
{
  "v": 3,
  "cid": "bafyreifgcbi3gy22kiapkthn5r33r33mhhondrcx6bvu6m2ubr6hw3hnau",
  "sig": "7bfc3138fbadbb7dfde2561b322add3c3246b7cddb969bbb2463504d920dbb422c53fe320d637a4311fadfc6b1a4f9049c8fecf5338643620a7b18d0f5751afe",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msu4ej6y7h",
  "seq": 10,
  "of": 16,
  "text_len": 6031,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChjMTI5M2VjMWIzMDEzOGJmY2FjNWFiNDMyYTE3MzQ0YTAyZTlmM2VhaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWNCU8ngy"
}
---

HANDOFF -- mainline. Supersedes bafyreiapfjot7 (which this replaces on the same subject) and, before it, bafyreiff25fm2wynywgqjtiuj6rzahyi4tkogyw5tgvfy2xd3pfeqmqzba.

RECORDED TWICE BECAUSE THE FIRST WRITE WAS CORRUPTED, and that is worth knowing rather than hiding: backticks in the text were evaluated as shell command substitutions, so two spans -- around 'every' and 'day status' -- were executed and silently removed from the claim. Caught by reading the claim back and checking specific passages rather than trusting the byte count, which is the only reason it was not left in the record as a handoff with holes in it.

STATE, measured not recalled:
  main     c1293ec (merge of #191), tree clean, 0 unpushed, main checkout
  suite    600 passed / 0 failed; clippy -D warnings clean; fmt clean
  censuses demonstration 2 demonstrated / 12 exempt / 0 unaccounted
  atoms    composition ok
  release  v0.12.0-beta.3 remains the newest tag; nothing released since

WHAT LANDED, so it is not redone: the harness footer (day#179) merged after four adversarial rounds -- two in Claude Code, two in Codex/gpt-5.6-sol, all BLOCK until the last. Its own thread, agents/handoff/harness-footer, is CLOSED and carries the one residual that genuinely belongs to it: the eval harness must be fixed before any attestation on eval/legible-surface.

THE ITEM THAT CHANGED THE PRIORITY ORDER, and it is not footer work: day#198 -- trigger-scoped per-turn practice injection. MEASURED, not felt: 34 practice items were projected into the session that broke four of them (#25 two-modes-tested-in-the-mode-this-repo-is-in; #33 measure-the-predicate-not-a-correlate; #22 the Demonstrated-by trailer; #39 hand-the-reviewer-the-derived-set). The cap is 40 and nothing was evicted -- they were present and not applied. So ADHERENCE, not coverage, is the bottleneck; a 35th rule has diminishing returns; the leverage is situated injection, already entry 1 of the process-model structural plan bafyreih3prsqplsf45milb65secoahy55ecle3gxzwo2ubcqu4pk24dc6e. Most of this session's defects trace to it, including the one that made round 3 necessary. It wants a /design pass.

ALSO NEW, none of it started:
  telos/surface-honesty and telos/harness-capability-attained declared by witness interview, both honestly UNMET. The floor pairing works as designed: the claim probe reports MISSING while the 'every' probe reports VACUOUS, which is why each telos declares both. They need harness/* and capability/* subjects, per-harness capture rubrics, a schema/* capability vocabulary, and a source scan making an adapted-to-but-undeclared capability fail the build. Their maintained halves are deliberately undeclared -- day#171, same as cross-harness.
  day#199 Codex exposes no command-backed status line (checked, not recalled: tui.status_line is a fixed enum; openai/codex#17827 is open and unanswered), so the footer has no cross-harness counterpart and the v0.9 roadmap line 'packaging rather than redesign' is false for this surface. A tmux status-bar push works and borrows the terminal's surface rather than the harness's.
  day#193 /askme as a driver affordance that is NOT an atom; day#194 its declarable prompts, sequenced behind the declared-preference layer; day#195 human-intervention logging (crosslink had it; day dropped it in the split).
  scripts/finding-census.py -- review findings are now a DERIVED list with dispositions, because a severity-1 was reported closed while surviving the suite and nothing detected the omission.

NEXT, IN ORDER. Items 1, 3 and 4 carry unchanged from the superseded handoff; item 2 is new and displaced 'wait on the footer thread's witness interview', which is done.
1. day#186 session identity -- UNCHANGED and heavier again: this session added roughly two dozen more claims signed with the human's key. Still gated on the re-mint decision and kan#121.
2. day#198 -- see above. The first /design pass this repo should spend, and the argument for spending it is a measurement rather than a preference.
3. The kan-compat cell for kan 0.12.0-beta.1 -- still the top autonomous item, still not done: run scripts/run-kan-compat-cell.sh, add the tsv row, move NEWEST_MEASURED and the README pin in the next release.
4. Vocabulary packs (day#73, 21 REQ / 2 implemented) remains the designed-and-unbuilt v0.12 milestone. The tension, stated honestly: item 2 wants a NEW design while two designs are unbuilt, which is what the v0.5 REDIRECT lesson argues against -- the counterargument is that day#198 is about why the unbuilt things keep acquiring defects. A judgement for the human.

OPEN ELSEWHERE, carried forward: day#179 still open and arguably closeable against the merge -- left open deliberately, since the eval harness is how you would KNOW and it is one of the three accepted findings. day#174 and day#168 remain the cheapest v1.0-population wins. day#160/#161/#162/#163/#155/#152/#153/#159 unchanged. kan#121 load-bearing for item 1; kan#30, kan#186, kan#198/#199 unchanged. day#171 blocks both maintained halves of the new teloi.

DELIBERATELY NOT DONE: the identity re-mint (human's call); a release -- nobody decided this milestone warrants a tag, though position now puts release in play; a fifth patch round on the alternate-spelling guard class, since four rounds each closed an instance and left the class and the guards now SAY they catch accidents rather than adversaries; RQ-2's identity-segment omission, which stands with a cold reviewer's objection recorded at the code for its next revision.

NOT VERIFIED: CI on the merge commit itself (checks were green on the head before merging); whether kan 0.12.0-beta.1 changes anything day depends on (still not cell-measured, unchanged from the previous handoff); the three accepted eval findings were not re-measured after the fixture changed; and a kan write hit the macOS keychain wait mid-session -- it succeeded and the payload was verified rather than assumed, but KAN_NO_KEYCHAIN=1 or KAN_IDENTITY_FILE is the documented way out if it recurs.
***8<***
---
{
  "v": 3,
  "cid": "bafyreihzcfinvgpo4w6suh2iq6a3wyuo2i2bx3ec4oco3b6mis2wlctydy",
  "sig": "c73eb62d872cf95025f9de53a3e4eb65f9b9ccd6d16423716f43d011984f70b114461a1ceefda1b170f4ae59032c87619eb90b0d3fcb2754d217ded2dc91711a",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223msvqpdktje",
  "seq": 11,
  "of": 16,
  "text_len": 7045,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eCg1ODVlZmU3NjU2NzJmZmY0MjY4MmY4NTUzMDk1ZTY1NmUzY2EyNGM4aXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWN2qmGOR"
}
---

HANDOFF -- mainline. Supersedes bafyreifgcbi3gy22kiapkthn5r33r33mhhondrcx6bvu6m2ubr6hw3hnau.
Three of its four NEXT items moved; the one it argued hardest for did not.

STATE, measured not recalled:
  main       585efe7, tree clean, 0 unpushed, main checkout
  CI         green on HEAD (CI + agent-plugins conformance)
  suite      634 passed / 0 failed; clippy -D warnings clean; fmt clean
  release    v0.12.0-beta.4 TAGGED AND PUBLISHED. Verified against the
             artifact, not the workflow exit code: cargo install day
             --version 0.12.0-beta.4 --locked, then day doctor, which reports
             supported: 0.9.1..=0.12.0-beta.4
  scope      17 non-merge commits and 6 merges since c1293ec
  claims     release bafyreic4wf3xg; kan reachable at 0.12.0-beta.4

WHAT LANDED. Four PRs, all regular merges so the demonstration census can walk
them: #197 (the path-probe caveat, plus the test it never had), #206 (an
unterminated day- fence is a block day could not read), #208 (a config key
resolves per key), #205 (kan 0.12 adopted; the cell stops publishing facts
about the wrong program).

THE MILESTONE'S REAL CONTENT, because the changelog lists features and this is
the pattern under them: every defect this cycle was a reader reporting
something it could not read as something that was not there. A fence opened and
never closed read as "nothing declared". A value assembled from three layers
skipped the validation a single claim gets. The compat cell recorded a build
failure in DAY as a fact about KAN. The measured ceiling claimed a stable
0.12.0 nobody released. Four adversarial reviews across two branches found
them, and EACH FIX ROUND INTRODUCED THE NEXT ROUND'S FINDING until the
duplicate reader was deleted rather than repaired.

DECISIONS A READER NEEDS, both of which look arbitrary without the measurement:

1. The compat cell does NOT verify that its binary is kan, deliberately.
   Identity is not readable from --help (clap derives the usage line from
   argv[0], so it reports the caller's filename: the same kan printed
   "Usage: kan-bin-v0.12.0-beta.4" under one name and "Usage: kan" under
   another). It is not readable from behaviour either, because for every kan
   before 0.9.1, "not kan" and "kan too old to do what day needs" are the same
   observation -- which is what nine incompatible rows record. The guarantee
   lives in the workflow's pinned cargo install --git ... --tag, asserted by
   the_matrix_installs_kan_from_a_pinned_source. Recorded on day/kan-compat
   (bafyreibsbfvi6). A future session WILL be tempted to add a preflight; two
   were tried and both are refuted there.

2. The measured ceiling carries its pre-release and the floor does not. A floor
   answers "is this too old" -- a stable release of a version whose beta works
   is not too old. A ceiling answers "did anyone run this", and every kan ever
   measured is a pre-release. Consequence to expect: every future kan release
   trips the past-the-edge banner until measured. That is intended.

NEXT, IN ORDER.
1. day#198, trigger-scoped per-turn practice injection. UNCHANGED from the
   superseded handoff and now argued by a SECOND measurement rather than one:
   47 practice items projected into this session, nothing evicted, four broken
   (recorded on atom/post-mortem, bafyreiapgb7ld). Two of the four describe
   their own failure mode in the sentence, and one predicted the consequence
   that followed -- "a fix that closes an instance and calls the class closed
   guarantees another round" -- which is exactly what produced review round 2.
   Still wants a /design pass. It is the one item the previous handoff pushed
   for that this session did not spend.
2. The ETXTBSY flake in the TEST harness. day#182 is CLOSED and fixed at day's
   own exec site (src/kan_client.rs has a bounded retry); tests/fallbacks.rs:512
   writes a stub and execs it with no retry, and it failed CI on the tag ref
   for v0.12.0-beta.4 while the identical commit passed on main. Needs a new
   issue or a reopen -- do not assume day#182 covers it. Cheap, recurring, and
   it will redden an unrelated commit.
3. scripts/revert-demo.py decides DID-NOT-COMPILE by grepping the COMBINED test
   output for "could not compile", so a test whose failure message quotes a file
   containing that phrase is reported as a tree that would not build. Measured
   twice. Recorded on workflows/revert-demo (bafyreigfvsca3), unfixed --
   deliberately, because that script was being modified on a sibling branch at
   the time and two branches editing one harness is how two copies of a parser
   came to disagree earlier the same day. That constraint is now gone: both
   branches are merged.
4. day#73 continues: schema/blocks (the map shape) and schema/verdicts (the
   list, AC-19 wants one subject per permitted verdict). Literal AC-18 cannot
   pass until they land. day config stays blocked behind day#160.

OPEN ELSEWHERE: day#186 load-bearing and heavier again -- every review verdict
this session is signed with the human's key, including two written by the author
of the code they judge, and round 2's reviewer correctly refused to mint an
identity rather than work around it. day#174 and day#168 remain the cheapest
v1.0-population wins. day#171 still blocks the maintained halves of
telos/surface-honesty and telos/harness-capability-attained. day#199, day#179,
day#160 unchanged. kan published v0.12.0-beta.5 during this session; it is
unmeasured, which the matrix warns about rather than failing, and day reports it
as Newer -- honest, and the row is one cell away.

DELIBERATELY NOT DONE: a fourth review of the compat branch (three rounds, the
last two findings found by me rather than a reviewer, and the last was a design
narrowing rather than a defect); fixing the two follow-ups above inside a
release that was already cut; and the vocabulary-packs map and list shapes,
which are stated as unbuilt in the design, the commit messages and the scan
rather than implied complete.

NOT VERIFIED: whether kan 0.12.0-beta.5 changes anything day depends on (not
cell-measured). The GitHub Release object for v0.12.0-beta.4 was not checked
after the successful re-run -- the crate publish was verified by installing it,
which is the stronger check, but the release page is a separate artifact.
Whether the ETXTBSY flake affects other stub-exec sites beyond
tests/fallbacks.rs:512 -- one occurrence observed, the class not enumerated.

ONE PROCESS NOTE worth more than it looks: the tag for v0.12.0-beta.4 was moved.
The first tag's release workflow failed at cargo publish because a test that
imports the census scripts as Python modules left .pyc files in the tree, and
cargo publish refuses a dirty tree. Nothing had consumed the tag -- crates.io
still had beta.3 and no GitHub Release existed -- so it was deleted and
re-pushed onto the fix rather than burning a beta.5 on bytecode. The check that
catches the class: after the full suite, git status --porcelain should name only
what the work intended to change.
***8<***
---
{
  "v": 3,
  "cid": "bafyreif76aouu7m4vas6kr6khzqszuyeagv3dchkvuxqmyam74yqsqyr64",
  "sig": "46a88056e6b4e3a8b76f207d941b64dc63d5ceabfb4d74462811b360cea68bca6999789ce4335f7e8e7a770156707f49ee6647a3086143904d2bd551cf71befb",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223mtanjkr2di",
  "seq": 12,
  "of": 16,
  "text_len": 4521,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eCgzZmE3NjU3YTNiYWFmNDU1OGY2MDRhNjVhYzIzNzEzZDIzMDFjZTJiaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWTTfC4Ct"
}
---

HANDOFF -- repository-validation tooling migration. Supersedes bafyreihzcfinvgpo4w6suh2iq6a3wyuo2i2bx3ec4oco3b6mis2wlctydy. Its revert-demo parser defect is resolved here by deleting the Python policy implementation in favor of typed Rust; its day#198, ETXTBSY, and vocabulary-pack follow-ups remain outside this branch and were not revalidated this session.

STATE, measured at handoff:
  checkout   main checkout (git-dir == common-dir == .git), branch feat/repository-validation-tooling
  HEAD       3fa7657 refactor: model behaviour comparisons in xtask
  tree       clean
  scope      14 commits ahead of main; 33 files, +3173/-1362
  remote     NO upstream configured; GitHub has no PR and no CI runs for this branch
  day        readable; 12 atoms, composition OK; `day status` is ambiguous among five atoms
  kan        0.13.0-beta.1; newer than day's measured ceiling 0.12.0-beta.4
  plan       repository-validation-tooling, Plan bafyreighnutnbsspwapisxpigfvx6lmuvk7zxf45uulzppnd34yyvpi55u

DECISION TO PRESERVE. Repository validation is a private, nonpublished `xtask` workspace package: Rust owns typed policy and outcomes; `just` is the stable human/CI entrypoint; old script paths become policy-free compatibility shims with explicit sunset issues. Migrate validation before operational/release automation. The command boundary separates capability acquisition from pure evidence models so filesystem/process failures cannot masquerade as semantic differences.

WHAT IS COMPLETE. Foundation, typed outcomes/profiles/process authority, shared demonstration trailer grammar, demonstration and finding census, mutation harness, and the entire revert-demonstration harness have moved to `xtask`. The four migrated Python paths are thin shims. `just` exposes census/revert/mutation tasks and CI uses `just` for RFC/build/test/lint/fmt. The native revert verifier re-derived the real a7950e2 Demonstrated-by trailer. Measured checks: branch census 1 demonstrated / 13 exempt / 0 unaccounted; revert end-to-end 25/25; harness honesty 33/33; mutation 4/4; focused xtask, clippy, fmt, and behaviour wiring checks passed.

NEXT, in order:
  1. Finish behaviour-diff in Rust. The pure comparison model already exists at xtask/src/evidence/behaviour.rs and rejects empty/missing invocations and `--run`, computes union diffs including absent artifacts, distinguishes declared from unexplained differences, and supplies reachability hints.
  2. Add fixture execution in a private temp directory: kan/git stubs, invocation accounting, explicit execution-error classification, and `.day/` artifact capture.
  3. Add fresh HEAD build plus cached detached-base build; wire their typed outcomes into the comparison command.
  4. Redirect the eight ignored integrity tests to the Rust command, invert scripts/behaviour-diff.py into a thin shim, and prove parity/negative cases.
  5. Migrate RFC validation leaf-first: formal obligations, vectors, publication, review, then orchestrator/self-test. Preserve scripts/check-rfcs-adrs.sh until RFC0's path contract is amended; add a checked-path guard.
  6. Remove migrated-only Python, run the full workspace suite, dedicated behaviour and RFC self-tests, clippy -D warnings, fmt, shim parity, census, then a fresh adversarial review.
  7. Push and open the PR only after that verification; there is currently no remote review or CI evidence.

OPEN ELSEWHERE. day#221 (sunset migrated validation shims) and day#222 (amend RFC0 validator contract and retire its path shim) are OPEN. Carried from the superseded handoff without revalidation: day#198 trigger-scoped practice injection; the tests/fallbacks.rs ETXTBSY-class follow-up; day#73 schema/blocks and schema/verdicts plus its day#160 dependency; day#186 identity/reviewer provenance; and kan's newer unmeasured compatibility cell.

DELIBERATELY NOT DONE. Release cutting, compatibility/migration cells, corpus/footer capture, foreign-contribution workflows, and the denotational HTML renderer remain operational or domain-specific scope, not repository-validation migration scope. No PR was opened and nothing was pushed.

NOT VERIFIED. No current full workspace suite has run after all 14 commits: the listed checks are targeted and earlier broad runs included environment-specific reruns. No CI exists for the branch. The upstream/unpushed query failed because the branch has no upstream, so remote divergence is unknown. The prior handoff's carried external issues and kan 0.13.0-beta.1 compatibility were not re-measured.
***8<***
---
{
  "v": 3,
  "cid": "bafyreicrj5wzexunupvktqh3gsg5jucc6amopvkc4bnn2fbms43bhliygi",
  "sig": "55764e59df40eb21d55cb20f9c7aadcf978370d9ab46243f3c9342ee9878825616e11be2ed63489e86f8e41daf74655b94238338d43d1f40db674753b65cd37c",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223mtb33q6pax",
  "seq": 13,
  "of": 16,
  "text_len": 4455,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChjNDViOWFmOWY4ZTA0ZWQ4MDdjMmJjNmNkZGJkMDBhYzI2MDIxNmRiaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWThDYlFx"
}
---

HANDOFF -- RFC 1 accepted and published; v0.13 implementation may restart. Supersedes bafyreif76aouu7m4vas6kr6khzqszuyeagv3dchkvuxqmyam74yqsqyr64. Every NEXT item in that handoff is complete: behaviour-diff and RFC validation migrated to typed xtask, compatibility shims remain only under explicit sunset issues, PR #223 merged, and the migration received green CI and cold review.

STATE, measured at handoff:
  checkout   main checkout: git-dir and common-dir are both .git
  branch     main at c45b9af, clean, 0 unpushed against origin/main
  CI         exact main push green: CI run 32000691036 and agent-plugins conformance run 32000691037
  day        readable; 12 atoms; composition OK; status is ambiguous among five atoms
  kan        0.13.0-beta.1, newer than the measured day ceiling 0.12.0-beta.4
  release    newest repository version tag is v0.12.2
  local test not rerun after the publication merge; exact-main CI is the verification claim

WHAT LANDED. PR #223 merged the repository-validation migration. PR #224 merged RFC 1 after a cold APPROVE on exact reviewed head 683e414. PR #225 recorded Accepted status and the sole maintainer rocket override. PR #226 published the signed rfc/1 claim. The accepted normative source is rfcs/1-frame-indexed-process-model.md at 35c991c3b5949caf8ef1e8f71f9b6d47a1ae1ddf; Result CID bafyreiciww5vnalro4sfzw5l36kj6qcgttgns52tm5oqwsh2v47otrq3ua resolves from main with status Resolved. Upstream kan PR #233, Specify and enforce the read/write surface, is merged with all reported checks green.

DECISION TO PRESERVE. RFC 1 acceptance, not implementation of the full denotational target, is the prerequisite for further v0.13 work. Profile v1 is the implementation contract. Stored assessments remain historical evidence; current certification requires fresh execution of the predeclared procedure. Issue closure or deferral cannot alter accepted semantics without a superseding RFC or ADR.

NEXT, IN ORDER.
1. Close the RFC 1 post-acceptance rollout gate before feature code: open one GitHub issue for each of the seven Deferred questions in RFC 1. Every issue must cite the accepted RFC path and commit and name the semantic obligation it implements. This is day-rfc-foundations AC-12 and is not yet done.
2. Correct and republish the canonical v0.13-workflow-ergonomics Plan so it cites Result bafyreiciww5vnalro4sfzw5l36kj6qcgttgns52tm5oqwsh2v47otrq3ua and exact source 35c991c3:rfcs/1-frame-indexed-process-model.md. Reconcile release, trial, and witness language to profile v1; keep execution project-declared and repository-owned rather than adding a release-specific core verb. No .release directory exists yet, so candidate preparation and trials have not started.
3. Finish repository-validation cleanup in its required order: amend the RFC 0 validator contract in day#222, then retire the migrated path shims in day#221. The shim sunset must not precede the RFC amendment.
4. Resume v0.13 delivery in the already-decided dependency order now that kan#233 is merged: day#196 authorship correctness, day#152 immutable handoff measurement scopes, day#204 stream view, day#193 general askme plus explicit acquired-input recording, then day#195 intervention events.
5. Only after those dispositions are merged: add the fail-closed release manifest and prepare/publish split, preregister and run the askme behavioral trial at the exact candidate, run the later non-author reconstruction trial, verify all removal controls, then publish without mutating the candidate.

OPEN ELSEWHERE. day#221 and #222 are open. The five v0.13 delivery issues #196, #152, #204, #193, and #195 are open. day#198 and the design-integrity/vocabulary cluster remain deferred by v0.13 RQ-5; do not silently pull them into this release. RFC 1 deferred-area issues do not yet exist and are the first missing rollout artifact.

DELIBERATELY NOT DONE. Do not attempt the unresolved denotational mathematics as a v0.13 prerequisite. Do not embed the rfc/1 CID in normative RFC bytes. Do not treat stored same-frame-looking certificates as fresh verdicts. Do not cut v0.13 before the real behavioral and reconstruction trials, and do not manufacture an intervention merely to satisfy the trial.

NOT VERIFIED. The seven deferred-area issues have not been created, and the v0.13 Plan has not yet been checked against accepted RFC 1. No local full workspace suite was rerun after c45b9af; exact-main GitHub CI was green instead.
***8<***
---
{
  "v": 3,
  "cid": "bafyreid4x7uujaiir4hhi7nhoyqel2goeyixrwsbw7uz2lucouxixpmpci",
  "sig": "d42d90738754c4ad293ebca3d15b73626b97b2da6ba1009e56378b4a892bb04c1e8f52af131a43267f1866b01b7b139269f70856ad3da997fa4341949a9bb813",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "observation",
  "cites": [],
  "rev": "223mtf72zd6bs",
  "seq": 14,
  "of": 16,
  "text_len": 6588,
  "content": "p2Rib2R5oWtPYnNlcnZhdGlvbqFkdGV4dGBlY2l0ZXOAZmF1dGhvcqJjZGlkeDlkaWQ6a2V5OnpEbmFlZ3ZWTUdwdXNTa25wZHRINFRWNzh4elVRRnZucG1DWHcxS21tZ1YxeWhrd25lYWdlbnT2Z3N1YmplY3ShZUxvY2Fsc2FnZW50cy9oYW5kb2ZmL21haW5pYXJ0aWZhY3RzgaFmQ29tbWl0eChhMjIwYzAxZDUxOGE4ZWJiYTY2NWY5ZTRmMjA0NTZjMDYxNDlmNzIxaXdvcmtzcGFjZaFpV29ya3NwYWNleEA2NjAyZmZmZTM5NzJjODM4M2NjMTZkZmY3MzdiYWRhMjkxNWNmMmU0ZTk4Yjk4Y2Q5NTQ3MGJiNjBiZGFhMTcza3JlY29yZGVkX2F0GwAGWVlB9JCP"
}
---

HANDOFF — v0.13.0-beta.1 is published; next is lifecycle closure, then retrieval-led v0.14. Supersedes bafyreicrj5wzexunupvktqh3gsg5jucc6amopvkc4bnn2fbms43bhliygi.

STATE, verified 2026-08-18 from the main checkout. Branch main is at a220c01d518a8ebba665f9e4f20456c06149f721, clean, with 0 commits ahead of origin/main; git-dir and common-dir are both .git. Tag v0.13.0-beta.1 points at that SHA. Exact-tag Release run 32185717791 succeeded, as did CI 32185717841, agent plugins 32185717739, kan compatibility 32185717942, migration 32185717740, and nudge catalog 32185717845. GitHub Release https://github.com/kan-tools/day/releases/tag/v0.13.0-beta.1 is published and non-draft; crates.io reports day 0.13.0-beta.1 published, not yanked, checksum 77f266e94e40daf28545d05114a5e39dbe150b22d39cac584c3a5ae7c4b2eee6. Release claim bafyreie2obdvb4d75hllg52tvhwttnirueh3czokxviodjl34bbw6tdoy4 names the same SHA. The repository suite was not rerun locally after a220c01; exact-SHA GitHub CI is the verification claim.

WHAT MOVED SINCE THE PRIOR HANDOFF. Its rollout item is done: #227–#233 now carry the seven RFC 1 deferred obligations. Its Plan correction is done and the v0.13 six-issue boundary #93/#143/#152/#193/#195/#204 is merged and closed through PR #235. #196 was deliberately moved to v0.14 pending kan's actual RFC 1 authorship surface. Publication completed through recovery PR #236 after the first tag attempt stopped before publishing; no artifact was published from 9f029ad. Repository-validation cleanup #221/#222 remains open. Neither observational workflow has run: GitHub returns no askme-behavioral-trial or workflow-reconstruction-trial runs. These are observations, not retroactive candidate gates.

DECISIONS TO PRESERVE. v0.14 is retrieval-led, not a restart of old config prerequisites: the three-state read migration, per-key config, and day config are already on main. Process-aware retrieval may use frame/atom/telos structure to select an admissible set and embeddings to rank or disclose within it; similarity must never become truth, trust, frame equality, witness satisfaction, or evidence transport. RFC 1 remains normative and visible in every design, while the deliberate deeper semantics pass and the non-author/third-project trial remain the v1.0 bar. Access before expansion still applies: fix ordinary correctness defects in a bounded package rather than letting the old adoption milestone become an endless precondition.

NEXT, IN ORDER.
1. Close the v0.13 lifecycle without changing the released artifact: run the post-merge reconstruction observation against a real evidence checkout; run the missed askme observation only if its release-scoped protocol is still informative, labelling it post-release; assess docs/teloi; record the failed-first-tag lesson; close milestone 15. Update docs/ROADMAP.md from “release candidate” to published and reconcile the live v0.14 milestone title/description with the roadmap's “Retrieval and the deferred semantics pass”. Upgrade the PATH day binary from 0.12.0-beta.4 to 0.13.0-beta.1 first: the installed binary lacks stream, while cargo run against main exposes it.
2. Ship one bounded debt package before feature expansion. Amend RFC 0 in #222, then retire the repository-validation shims in #221. Triage the five residual adoption issues #106/#125/#153/#163/#172: fix the concrete correctness items that reproduce (#106, #153, #163), batch documentation/readability (#125, #172), and move anything not actually v0.12.2-shaped rather than leaving that milestone open indefinitely.
3. Design and implement #234 with #219 as its measured pressure case. Start from targeted subject/stream reads and progressive disclosure; use #93's distinction so session-start can prefer stable bounded structure while post-compaction can rank against recent context. Update wakeup/handoff injected instructions to request the narrowest useful view, expose diagnostics when the view is incomplete, and measure token/recall behavior rather than asserting savings. This is the first v0.14 product slice.
4. Build the declared-preference/adherence cluster on the config substrate already shipped: #198 trigger-scoped practice, #194 declarable askme prompts, #88 coexistence with harness-native memory, and #82 measured cadence. Treat these as one design family so they do not create independent absent-means-default loaders.
5. Resume transportable vocabularies only after that adoption path is dependable: #73 pack application and #109 install DX, with #230 defining how execution bindings travel. Reconcile .design/vocabulary-packs.md against RFC 1 and current source before implementation; preserve the settled declarative-manifest, preview/consent, ordinary-kan-claims, no-day-store, and full-walkthrough decisions.
6. Advance the explicit RFC 1/v1.0 lane without making it a hidden v0.14 gate: #227 frame coordinates first; #228 executor descriptors and #231 realization encoding next; then #230/#229 transport and CLI projection; #232 sound bridge search; #233 mechanization. #196 joins when kan exposes principal-authentic mixed authorship. The v1.0 exit remains #38 plus design-integrity #201/#203 and a real non-author on a third project.

OPEN ELSEWHERE. v0.14 also carries process-integrity questions #139/#155/#171/#186/#199/#200/#202; route them into the preference, pack, or RFC lane when their dependency becomes active rather than bundling all eighteen issues into one release. The live stream inventory from the source binary reports seven streams but explicitly says completeness is unknown because kan 0.13.0-beta.1 omitted published_read_error_count and published_read_errors. The installed day/kan compatibility notice is therefore a real environment caveat, not an empty-stream finding.

DELIBERATELY NOT DOING. Do not reopen v0.13 or move its tag to add observational evidence. Do not turn embeddings into a semantic oracle or make full RFC 1 mechanization a retrieval prerequisite. Do not build a second durable store, a blocking hook, automatic transcript capture, or an unattended pack apply. Do not treat milestone assignment as authority over the accepted RFC or the kan record.

NOT VERIFIED. The two observational trials have not run. The local publication reconciler received HTTP 403 from crates.io and returned COULD-NOT-CHECK; publication was instead independently read from crates.io's version API, the successful exact-tag workflow, the GitHub Release, the tag, and the kan release claim. The current source stream inventory is incomplete for the kan-field reason stated above.

***8<***
---
{
  "v": 3,
  "cid": "bafyreidbukfhpfc45bpvskdal5hmnq4hp7ijdwpy5h4qphhci4viukcvnm",
  "sig": "a1433878268f3644c28d9bd80db7dffea3a6b50ccdc5b0e18c58bdb9dd49487347e68451e94e26119b4a0246546d53fb7ce27feb46208558564ff292b311c40b",
  "author": "did:key:zDnaegvVMGpusSknpdtH4TV78xzUQFvnpmCXw1KmmgV1yhkwn",
  "subject": {
    "local": "agents/handoff/main"
  },
  "kind": "publication",
  "cites": [],
  "rev": "223mtu5ueywci",
  "seq": 15,
  "of": 16,
  "content": "p2Rib2R5oWtQdWJsaWNhdGlvbqFlbGF5ZXJnR2l0VHJlZWVjaXRlc4BmYXV0aG9yomNkaWR4OWRpZDprZXk6ekRuYWVndlZNR3B1c1NrbnBkdEg0VFY3OHh6VVFGdm5wbUNYdzFLbW1nVjF5aGt3bmVhZ2VudPZnc3ViamVjdKFlTG9jYWxzYWdlbnRzL2hhbmRvZmYvbWFpbmlhcnRpZmFjdHOBoWZDb21taXR4KGEyMjBjMDFkNTE4YThlYmJhNjY1ZjllNGYyMDQ1NmMwNjE0OWY3MjFpd29ya3NwYWNloWlXb3Jrc3BhY2V4QDY2MDJmZmZlMzk3MmM4MzgzY2MxNmRmZjczN2JhZGEyOTE1Y2YyZTRlOThiOThjZDk1NDcwYmI2MGJkYWExNzNrcmVjb3JkZWRfYXQbAAZZ0PSvcJg="
}
---
