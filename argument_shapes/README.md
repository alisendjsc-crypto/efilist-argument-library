# argument_shapes/ -- the same objection, a different argument (V1)

Seat l, V1, 2026-09-26. **Not served** (`site/` is the served tree) and **not canon**. V2 (2026-10-03)
drafted the pilot: 10 shapes over the six R-V4 nodes. gate2 judged it in V3 (2026-10-03): 5 ACCEPT, 2 AMEND,
3 REJECT, and his word adopted the judgment. V2b (2026-10-03) redrafted the two AMENDs in a new file, which
supersedes the pilot's two shapes of the same ids. gate2 judged them in round two (V3b, 2026-10-04):
soul-making ACCEPT as (d); the golden rule AMEND, owed a third redraft in a new file. V5 (2026-10-04) drafted
that third pass in `shapes_redrafts_v0_2.json`, which supersedes v0_1's golden rule; gate2 judges it in its
next round. Then, on his word, V4 puts the (a) shape in the corpus and renders it on the flagship.

Built from the variations design v0_1, sections 3 and 4 (`design/variations/VARIATIONS_design_v0_1.md`,
md5 `fcf6f6fe`). His word on its six rulings: *"Go with your leans on all of the rulings."* That word is
recorded in canon v38.42, `adversarial_map.variations_rulings_V0`.

## Files

| file | what it is |
|---|---|
| `argument_shapes_schema_v0_1.json` | The contract, as a JSON Schema. It covers a staging file (`{meta, shapes}`) and the shape object that a corpus node carries in its top-level `argumentShapes` list. |
| `shape_validator_v0_1.py` | The validator: 18 checks. It runs over staging files, or over the corpus's own shapes with `--embedded`. |
| `shape_validator_control_v0_1.json` | The self-test record: 59 cases, the unmutated control first, and every one of the 18 checks turned RED by a mutation. It is byte-identical under two hash seeds. |
| `shapes_pilot_v0_1.json` | The pilot (V2): 10 shapes, `bound_for: "staging"`, phase S, pinned to corpus `7b6e65e5`. Classes a2 b2 c1 d5. Validator PASS, 0 violations. |
| `shapes_pilot_measure_v0_1.json` | The pilot's measurement (design section 5): the cross-node share, the classes against R1, words per shape, the bar for a different shape, each (d)'s bedrock copied from the map and register, the collision check with the drafter's reading, the dropped candidates. |
| `build_shapes_pilot.py` | Builds both from the shapes it holds; `--check` reproduces them byte for byte. |
| `shapes_pilot_judgments.json` | gate2's judgment (V3): 23 rows, append-only. Each shape read four ways (the routing by R1's method, the strongest form, a shape and not a surface, the source makes the move) plus its class; the three pulls; the measurement. Every quote verbatim at pinned bytes. |
| `shapes_judgments_gate.py` | The gate on that record: pins, coverage, routes, quotes, figures, append-only history. `--self-test` runs `shapes_judgments_gate_control_v0_1.json` (16 cases, the unmutated record first). |
| `shapes_judgment_reading.py` | gate2's reading instrument: every figure the record states, recomputed from the judged artifacts at their md5s, into `shapes_judgment_reading_v0_1.json`; `--check` reproduces it. Needs the game's repository (the scholar lines). |
| `shapes_redrafts_v0_1.json` | The two redrafts the judgment owed (V2b): the golden rule now states Hare's duty as weighed, other things equal, and soul-making is carried as (d). Each supersedes the pilot's shape of the same id, so the file repeats the pilot's ids and validates alone. Validator PASS, 0 violations. Drafted, not judged. |
| `shapes_redrafts_record_v0_1.json` | Their record: the pilot shape each supersedes and the judgment row it answers, the fields that changed, each (d)'s terminus copied from the map and the register, the sources checked for Hare, and three validator runs (the file alone, the pilot with the two replaced, and the seven shapes his word kept). |
| `build_shapes_redrafts.py` | Builds both from the pilot and the judgment record at their pinned md5s; `--check` reproduces them byte for byte, validator runs included. |
| `shapes_redrafts_judgments.json` | gate2's round-two judgment (V3b): 11 rows, append-only, its own record (the round-one record is never edited). Each redraft read four ways plus its class; the supersession scheme; the six source records, fetched again; the three pulls; the record's third note; a forward correction of round one's Hare source read. Every quote verbatim at pinned bytes, or a fetched excerpt of at most 15 words. |
| `shapes_redrafts_judgments_gate.py` | The gate on that record: pins, coverage of both redrafts and every pull, routes against the map, the register and the redrafts record, quotes, figures recomputed (four validator runs included), append-only history. `--self-test` runs `shapes_redrafts_judgments_gate_control_v0_1.json` (17 cases, the unmutated record first). Needs the game's repository (the scholar lines). |
| `shapes_redrafts_v0_2.json` | The golden rule's third pass (V5), owed by RJ-001: Hare's total stated as a limit on the duty, the shares held, and the halt before the worst-off fall below a life just worth living; Hare 1975 added to its attestation. One shape; it supersedes v0_1's golden rule (RD-01), so it validates alone. |
| `shapes_redrafts_record_v0_2.json` | Its record: the row it answers (RJ-001) and the v0_1 redraft it replaces, by file and md5; the terminus copied from the map and the register; the premise-sharers read before carrying the route; five pulls for gate2; six source records with short verbatim excerpts; validator runs alone, over the 10-shape and 7-shape views, and a control that must FAIL on shape-id. |
| `build_shapes_redrafts_v0_2.py` | Builds both at pinned md5s; `--check` reproduces them byte for byte, validator runs included. |

## The rules it enforces

- **Where a shape lives:** `argumentShapes` is a top-level node key, beside `objectionSubforms` (R-V1).
  It is never under `responses`, because the game embeds `responses` whole.
- **What the corpus may carry:** class (a) shapes only (R-V2). A staging file may hold (a), (b), (c) and (d)
  shapes, and must say which class each one is. A file with `meta.bound_for: "corpus"` fails on anything
  that is not (a).
- **The answer:** every (a) and (b) shape names at least one answering locus as `<node-id>#<locus>`, with
  an anchor. The anchor is at most 15 words and verbatim at that locus (F5: a routing names the answering
  sentence, not only its locus).
- **The same code as the map:** loci are checked by map validator v0_6's `locus_valid`, loaded at its
  pinned md5 `c002e938`. So `archetypeVariants.<slot>` and `note` are existence-gated exactly as they are
  on the map. v0_6 has no anchor function: it computes its anchor rule inline. `anchor_ok()` restates that
  one expression over v0_6's own `locus_text` and `wc`.
- **Attestation:** each `attested_by` item is either a `realWorldExamples` `instance_id` attached to *this*
  node, or `{"citation": "author, title, year, locator"}`.
- **The statement:** 30-70 words, ASCII, and no standalone dash token (v0_6's `DASH_TOKEN_RE`).
- **The label:** 3-6 words.
- **The cap:** at most 3 shapes per node, across every file loaded together.
- **Coverage:** `meta.shape_coverage` is required, and it is gated against its own file alone (ccclxx).
- **Provenance:** the phase is `S`, a new letter kept disjoint from the map's PHASES.
- **The corpus pin:** a staging file pins its corpus by whole-file md5 (`meta.source_corpus_md5`), and
  optionally by the objections digest. The validator reads the corpus at that md5 through
  `adversarial_map_staging/r1/pinned.py`, so a later pin cannot turn a true file RED.

## Run it

```bash
python3 argument_shapes/shape_validator_v0_1.py --self-test --check
```

```bash
python3 argument_shapes/shape_validator_v0_1.py --embedded
```

```bash
python3 argument_shapes/shape_validator_v0_1.py <fragment.json> [...]
```

`--embedded` passes on today's corpus with 0 shapes: it proves the key is absent, nothing more.
`--self-test --write` regenerates the record. Do that only after a deliberate change to the validator,
and never to make a check pass.

## Not done here, on purpose

- **The map validator is not bumped.** `argumentShapes.<shape_id>` becomes an existence-gated map locus at
  the successor map's validator bump (R0194's sequence). Until then, the map cannot hold an adversarial
  entry against a shape.
- **Some checks are gate2's, not the machine's.** The validator cannot tell whether a shape is really a
  different argument from the trigger, the layman line and the scholar line, or whether its statement is
  the strongest form (K346). Nor can it tell whether the source really makes the move. Those are gate2's
  reads in V3 (design section 4).
- **The "one sentence" in `differs_by` is not machine-checked.** The validator checks only that it is a
  non-empty ASCII string.

## Why `--self-test` failed here, and the two real causes (fixed 2026-10-30)

For part of 2026-10-30 this gate could not run on deck and the first diagnosis was that its pinned
canon had been pruned by the rename convention. **That diagnosis was wrong**, and the correction
matters because the wrong version had been written into this README.

Two ordinary environment faults, both now fixed:

1. **Deck's clone of this repository was shallow — six commits, with `.git/shallow` present.** The
   canon `project_canon_v38_48.json` at md5 `c971855b` was never pruned; deck simply did not have the
   history that `pinned.py` reads. `git fetch --unshallow origin` brought 367 commits and the lookup
   resolved immediately.
2. **The game repository was absent from deck.** With the canon resolved, the gate then failed with
   `the scholar file is not readable at 20999eb9 here` and exit 2, because it reads
   `data/flagship/scholar-objections_v1_1.json` out of `~/D/Argue the Argument` at commit
   `76cbbd13`. It was copied over from titan, where it already sat at that commit.

After both: `python3 argument_shapes/shapes_judgments_gate.py --self-test` → **exit 0, 16 of 16**.

**The lesson is about diagnosis, not about this gate.** "The pinned canon is missing" and "this
clone is shallow" produce the identical `LookupError`. The distinguishing test is one command —
`ls .git/shallow` — and it costs a second. Run it before concluding anything about pruned history,
and check the pin's own error text: a genuine prune names a file that a *sibling* checkout also
lacks, while a shallow clone names a file that the remote's history has all along.

**Before concluding an instrument is broken, run it on the host that has the dependencies.** The
same gate was green on titan the whole time.
