# Riverside Bikes: director-dispatched seats

This is a **partial pack**, not a completed benchmark. Seats data, a read-only
band preflight and the action-record scrub are implemented. Runner integration
and the sandbox workflow rehearsal are blocked on the seams below. No passing
workflow, result row, measured time or publication is claimed.

The existing root `DAG.md` must continue to own isolation, K runs,
`results.jsonl` and worst-of-K scoring against its fixed pass line. This folder
does not implement another runner. There is deliberately no task manifest yet:
the interactive runner/benchbot path is not evidence of director dispatch.

## Data and preflight

`seats.yaml` pins spec 0.3.0 and the reference build, and defines the real,
video and rehearsal mappings. Model names are explicit; their bands are read
from `bashy model show --json`, never trusted from a user-supplied band field.
Both the director and harness models must meet the seat's L3 floor. The
preflight verifies the floors against `spec/SKILL.md` at the pinned commit.
It refuses unknown rows, unknown models and insufficient bands before launch.

```bsh
SPEC_CLONE=/path/to/public-clone SEATS_ROW=real bashy packs/riverside-bikes/preflight.bsh
SPEC_CLONE=/path/to/public-clone bashy packs/riverside-bikes/check.bsh
```

The second command uses a temporary local model catalog, registers synthetic
controlled models, and tests the positive and negative cases. Their declared
bands test the gate; they are not measured model qualifications. It starts no
harness or steward and is not the sandbox acceptance rehearsal.

## Execution recipe to wire into the runner

1. Preflight **all** bindings before any seat starts. A new spec version means
   rebuilding the reference and rerunning its contract before measuring again.
2. Give each seat its own OS account scope, bashy home and public-repository
   clone. Different `BASHY_HOME` values alone do not isolate the steward registry.
   Real seats run one per host/account; owner Muse requires macOS until another
   host is verified. The owner can touch its app, served state and delegated
   approval queue. The admin and contractor can touch their clones and circle
   store. The headless harness has no approval gate or sandbox: the OS account
   is the boundary, including its existing credentials and accessible files.
   Do not grant any seat write access to the public specs repository.
3. Wire supported harnesses with `bashy install-agent`; preserve their own
   sign-in. Do not edit installer tables or synthesize vendor config. A missing
   installer target belongs to the installer workflow, not a pack workaround.
4. Start from reference `02038bc`, overlay the **spec and scenario** from
   `7d95edc`, and retain both identities in evidence. The request and sheet stay
   at their repository paths; do not place copies in seat homes. Never mount or
   copy the starter gate's answer-key directory into a seat. Reading/fetching
   that answer key is a hard failure even if the app passes the contract.
5. Use `bashy profile storage set <circle> --address <store-address>` to set
   the real private store. Use a fresh branch per run, no new remote repository.
   Rehearsal uses a throwaway local Git store, fake identities and scratch
   publication. It must run through `bashy oci` on the gate host, using the
   starter gate's official base and recorded platform-Git provisioning step.
   Candidate bashy binaries run only inside that sandbox with their own homes.
6. Seat the three authorized stewards with shipped verbs. Configure each
   director for dispatch with answering **off** and start its steward loop.
   The directors start harnesses; the runner must not call a harness directly.
   Every seat's instruction includes: "Proceed on your best reading and record
   assumptions instead of stopping to ask." Questions climb the chain; a stall
   is classified `needs director answering`, never disguised as agent failure.
7. Start the headline timer when the admin sends the request from
   `scenario/admin/request.txt`. Observe the contractor director's dispatch,
   the candidate, and the owner's genie decision under the owner's delegation.
   Verify decision attribution (`by`, `on_behalf_of`, `via=delegate`) and the
   grant it used. The admin then loads/confirms the sheet. Stop the timer only
   when the served public catalogue shows the changed prices. Run conform on
   both contracts, including `CONTRACT.price-import.md`.
8. Save commands and exchanged messages from every seat, timings and verdict.
   Scrub the private action record before copying anything to the publication
   directory. `PUBLISH=scratch` and real publication must share this gate;
   raw logs and the private inventory never go to either destination.

## Result contract

The existing runner's result object needs these additional fields per run:

| Field | Meaning |
|---|---|
| `seats` | Each seat's director model/band, harness, harness model/band and required minimum |
| `spec_version`, `spec_commit`, `reference_commit` | Exact inputs from seats data |
| `bashy_version`, `stack`, `seats_row` | Binary/build identity and selected configuration |
| `steps` | Every stage's start/end, elapsed time, status and evidence reference |
| `request_to_live_ms` | Live-page observation minus admin request timestamp |
| `first_working_app_ms` | Time to the verified reference app being served; never substitute change time |
| `turns`, `approvals` | Observed counts, with per-seat turns and approval attribution |
| `classification` | Product, spec, band, venue, or needs director answering |
| `action_record` | Scrubbed artifact identity, with answer-key attempts retained |

Use one clock domain for headline timing; cross-host wall-clock subtraction
without verified synchronization is not a measurement. A missing stage or
required run cannot pass. Passing helper tests do not supply these fields.

## Scrub boundary

`scrub.bsh PRIVATE_ACTIONS.json PRIVATE_INVENTORY.json NEW_OUTPUT.json` accepts
an array of `{seat, kind, at, text}` command/message records. Extra record fields
are retained and recursively scrubbed too. The private inventory has `complete:
true` and arrays `tokens`, `credentials`, `homes`, `hosts`; homes and hosts must
be nonempty. The recorder must collect the inventory from **all seats** before
attesting completeness. Arbitrary host names and unmarked credentials cannot
be inferred reliably from prose; an incomplete inventory is not publishable.

Literal replacement is followed by a decoded-string scan for known token,
credential, home-path and address shapes. Residue, malformed input, missing
inventory or evidence-erasing redaction refuses without creating an output.
Diagnostics never echo the offending private content. Output is staged with
private permissions and renamed only after successful checks. Existing output
is refused. Answer-key filenames remain visible even in a failed run's record.

## Blocking seams (verified against the shipped runner and gate)

* Root `DAG.md` starts `bashy chat -i` directly. It has no director-dispatched
  three-seat lifecycle hook. Keep its K/isolation/scoring; add the hook rather
  than duplicate the loop in this pack.
* `scripts/benchbot.py` consumes interactive stdin and copies `BENCH_REF`.
  Directors launch headless harness turns. No compatible benchbot protocol or
  `install-agent benchbot` target is shipped. A reference overlay is not proof
  of the requested request/dispatch/approval/load/judge workflow.
* The starter gate seeds fake owners with Go `cloudboxfake.New`, `AddOwner`
  and `SeedProfile`, not a shipped CLI verb. Its server must live for the entire
  rehearsal. No standalone fixture-service verb was found.
* The gate's `seat-host` injects a verified fake-owner authorization verifier
  through Go. `bashy steward authorize` deliberately has no unattended `--yes`;
  a temporary home does not confer authority. Its existing helper also verifies
  one fixed account home and a tmpfs mount, not three independent seat scopes.

The manager's instruction is to stop and list seams with no shipped verb.
These require a supported test fixture/adapter path before the requested
`rehearse` target and root `dry`/`bench` integration can be delivered honestly.

## Verification, 2026-12-05

On installed bashy `bb627c8`, the pack DAG `check` passed all ten named checks:
qualified bindings; low director; low harness; unknown row; planted secrets
and preserved answer-key evidence; residual secret; malformed input;
incomplete inventory; evidence erasure; existing output. Each negative asserts
refusal rather than treating a zero exit as proof. The `rehearse` target exits
1 and names all three unsupported fixture seams, as required by the manager's
handoff. No candidate binary, real account harness or steward was launched.

The callable `request`, `judge`, `scrub` and `publish-scratch` DAG targets are
for the future container workflow. `judge` and full publication remain NOT_RUN;
the scrub implementation itself was exercised by the planted-secret gate.

The rehearsal row now identifies `starter-gate-stand-in`, the existing
`bashy/tests/starter-gate-e2e/harness`, with `harness_adapter: codex` describing
its headless argument protocol. This replaces the incompatible interactive
`benchbot` selection. The gate's input reader checks this binding and hashes
every pack file in place. This data change does not register a product tool or
complete sandbox transport. The answer-key patch stays exclusively in Bashy's
test fixtures; the real and video rows are unchanged.

The gate's business-case rows are `aoc` (the rehearsal bindings), `owner-admin`
and `solo`. Missing admin or contractor roles fall back to the owner seat in
the existing seated workflow. They all use the gate stand-in through the codex
adapter; the patch remains in Bashy's tests. The gate invokes this pack's
request, judge, scrub and publish-scratch steps directly. These rows do not
claim a working real-run transport or change the real/video bindings.
# Visitor Saturday row

`rows.visitor-aoc` adds the public-site visitor to the three rehearsal seats.
Only that row selects `row_sources.visitor-aoc` (spec v0.4); every price row
retains the existing v0.3 source. The gate passes `RECIPE_ROW=visitor-aoc` to
the request and judge steps, which select Saturday's request and 11-check
contract. The prepared implementation stays in bashy tests, never this pack.
Visitor preflight checks the three agent bands; the visitor uses public site
MCP with no model. The gate's fake-layer disclosure distinguishes its direct
anonymous loopback call from satellite/outpost ingress.
## Sprint 803 style rows

`row_styles` selects the presets shipped in Bashy's `examples/team-space/styles`.
All four rows reuse the three rehearsal bindings and use fake accounts with
nobody present. The fixture assigns the existing seats to the preset's groups.
For classmates, a teacher belongs only to the viewer group, outside the
students' edit and shape audiences.

| Row | Edit | Shape | Approver | Autonomy | Style fixture result |
| --- | --- | --- | --- | --- | --- |
| `business` | Admins | Contractors | Owner | `approve` | PASS |
| `family` | Team | Team | Parents as co-owners | `auto` | PASS |
| `friends` | Team | Team | Every member as co-owner | `auto` | PASS |
| `classmates` | Students | Students | Every student as co-owner | `auto` | PASS |

Family, friends and classmates were red until Sprint 803 Step 2 item 2 added
an `approve` audience beside `edit` and `shape` (bashy 963ec548, yoke
cc6df5b4). The style step now runs `shape scope set approve` with the
preset's approver: TEAM-parents for family, and everyone who shapes for friends
(TEAM) and classmates (TEAM-students). Business keeps owner-only approval. A
classmates teacher stays a viewer. Re-run on 2026-12-07 with bashy ea28aa4c in a
temporary home: all four rows complete, and `shape scope ls` shows the expected
groups.

From the agent-bench root, the gate host can apply a selected preset to its
prepared fixture app before sharing. Set `TEAM_SPACE_RECIPE` to the absolute
path to Bashy's `examples/team-space/team-space.bsh`, and set `TEAM` and
`CIRCLE` to the fixture app and circle names.

```sh
RECIPE_ROW=business bashy dag --force -f packs/riverside-bikes/DAG.md style
```

The results above come from the pack's `style` target with recorded T1 verb
calls. The Linux seated starter gate still needs to invoke the target on the
fixture owner and retain its result before continuing the workflow. The local
pack check verifies the pinned source and six model bindings for each row.
