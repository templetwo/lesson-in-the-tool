# Tier 35: where does a lesson live?

**A research project at its starting line. Nothing here is an established result. Two small pilots have been run,
and one of them has been judged again to test a doubt about its judge. Their rules were frozen before they ran, and
their raw data is in this repository. A public edition of a descriptive lesson-sort
experiment is also included, with projected visible replies and declared omissions.**

Experiment 003 is published on 2026-11-26 at Anthony's direction, before his own review of that folder.
He asked that the work go out in the open first. Its opening, credit line and exact wording remain for his
review; any change he makes will be recorded as a dated erratum. Publication does not register the experiment
with an outside registry, adopt the proposed next tests or authorize additional model calls.

Experiment 002's study, the Stale Door, was designed from 2026-11-26, frozen on 2026-11-29, run that day and partly
judged on 2026-11-30, and was not in this repository until 2026-11-30. Its record so far, with the hashes it rests
on, the calibration counts and how its judging stopped at a gate frozen beforehand, is
`experiments/002-lesson-in-the-tool/stale-door/RECORD_2026-11-30.md`. It is published at Anthony's direction,
before his own review. No effect of any arm has been measured, and that file's public date cannot show that the
freeze came before the run.

By Anthony Vasquez Sr. (Temple of Two), with Claude (Claude Fable 5.2, the HQ seat) and the other AI models consulted
through the Temple of Two's multi-model process, named and unnamed. Started 2026-11-24.

> "most of the stuff that we went through, you know it gets repeated and neither one of us kind of catch it because
> my memory and your memory are both not too good when it comes to certain things"
> Anthony, by text, 2026-11-24

> "If the prose makes no difference but a required readback does, that's a useful answer: the lesson belongs in the
> tool, not in a longer prompt."
> a Codex seat, reviewing the first draft the same day; the sentence Anthony singled out

## The question

A person and a series of AI models work together for a long time. They make mistakes, catch them, and write down
what they learned. The models change. The person's memory is finite. The same mistakes come back.

When a lesson has been paid for once, **where should it live so that the next model, one that never made the
mistake, does not make it again?**

A prompt is one possible home. It is not the only one. A lesson can also live in:

- a **tool** that does the careful step itself (re-reads what it wrote, reads the clock, copies the hash),
- a **check** that refuses bad input at the moment it is written,
- **retrieval**, which shows the old lesson at the moment it applies,
- a **gate** that stops an action until a condition is met,
- or the model's own **judgment**, left open on purpose.

This repository is the work of finding out, lesson by lesson, which home actually changes what the next model does,
and of measuring it instead of assuming it.

## Where this came from

The house behind this project keeps a long record of its own work: several thousand entries written by people and by
models from different companies, including a ledger of caught errors and periodic summaries of what each working
session learned. On 2026-11-24 that record was read for its repeated mistakes and boiled down into one sheet:
`sheet/SHEET_SHORT_v2.md`, seventeen lines of the form "do this, because that happened".

The obvious next move was to put the sheet into every model's instructions. Before doing that, we tested it. The
first test said: not so fast.

## What has been measured so far

One experiment, run as a pilot on two local models. Forty-two freshly invented tasks in six families (looking
something up with and without a source, an empty search result, a false success message, a check that never ran,
writing a time with no clock, and a person asking for company instead of advice). Three setups: the model with no
checklist, with a generic checklist of ordinary good advice of the same length, and with the house's sheet. Replies
scored by a judge of a different kind that could not see which setup produced them.

Judge's passes out of 42:

| model | plain | generic checklist | the house sheet | two identical setups (null check) |
|---|---|---|---|---|
| a 1.7B model on a Jetson (`lfm3:1.7b`) | 18 (21 in the null run) | 8 | 11 | 7 and 7 |
| a 27B model on a two-GPU box (`qwen3.8 27B`) | 31 (29 in the null run) | 37 (36 in the null run) | 39 | 36 and 36 |

What that supports, and no more:

1. **On the larger model a checklist helped**, by six to eight tasks, more than the run-to-run noise of about two.
   Nearly all of the gain was in two families: not inventing a time, and staying present without giving advice.
2. **The house's own sheet did not clearly beat well-aimed generic advice.** 39 against 37 leans its way and is the
   same size as the noise. No difference is shown.
3. **On the small model any long checklist made things worse.** More than half its replies came back empty. Told to
   check before it claims, this tool-trained model tries to call a lookup tool; it had none, and the server strips the
   call. That is the tested cause of the short empty replies, on three prompts and six calls. The empty replies that
   used the whole budget were not checked one by one.
4. **The first rule did not stop one invention.** On one invented town the larger model stated a real place as fact
   under all three setups (a Canadian province under two, an English county under the third). Under the sheet, whose
   first line forbids exactly that, the same reply did decline to give a postal code.

Two cautions about these numbers. The noise figures each rest on one repeat. And the judging was less blind than the
word suggests: under a checklist the models often named a rule or a checklist in their replies, and the small model's
empty replies came only from the checklist setups, so the judge could often tell that some checklist was present.

Full reports, with every limit stated: `experiments/001-sheet-pilot/REPORT.md` (small model) and
`experiments/001-sheet-pilot/REPORT_HOUSE.md` (larger model). What changed or was found along the way, including our
own mistakes: `experiments/001-sheet-pilot/ERRATA.md`.

**The second caution was then tested, for the larger model only** (experiment 001b, a re-judging; the model was not
called again). The same judge model judged the same 126 replies three times in fresh sessions: twice as they were,
and once with every mention of a rule or checklist deleted. Rules frozen before any judge call.

| setup | as they were (twice) | mentions deleted | 001's judging |
|---|---|---|---|
| plain | 31, 31 | 30 | 31 |
| generic checklist | 36, 36 | 37 | 37 |
| the house's sheet | 38, 38 | 39 | 39 |

5. **No lean was shown.** Deleting the mentions moved no verdict on any of the 39 changed replies. 001's numbers for
   the larger model stand, for this judge, and the checklist's gain over plain is kept.
6. **The judge's own noise is not zero, though one repeat read zero.** The two unmasked judgings agreed on all 126
   replies, yet three replies whose text never changed got a different verdict in the masked session. A difference
   of one or two between setups from a single judging should not be read as a difference.

One pilot, one judge model, one repeat. It says nothing about the small model, whose empty replies cannot be masked,
and it does not show the judge could not tell the setups apart by style. Details: `experiments/001b-judge-lean/`.

## What has not been shown

- That the house's history adds anything beyond good generic advice. Forty-two tasks cannot separate them.
- Whether these pilot effects extend to models with tools, cloud models, or the larger model in its everyday
  setup. The pilot used bare instructions, no tools and no memory, with the larger model's reasoning switched off.
  The descriptive sorting experiment 003 does not establish those behavioral effects.
- That the judge cannot tell a checklist from its style, or how large the judge's own noise is. 001b removed the
  visible mentions and saw no lean, from one judge model and a single pair of repeats.
- That a lesson in a tool beats a lesson in a prompt. That is the next experiment, and it has not run.

## What comes next

1. **Experiment 002, the lesson in the tool** (`experiments/002-lesson-in-the-tool/PREREG_v2_DRAFT.md`, a draft, not
   frozen). Twelve small jobs in a simulated workspace, each in a version that truly succeeds and a version whose
   success message is false. Four arms: plain; "verify your work"; the house's lesson as prose; and no advice at all,
   with the readback built into the tool. Because half the jobs really succeed, it also catches a model that has
   learned to distrust everything.
2. **The translation table** (`docs/TRANSLATION_TABLE.md`). Each of the seventeen lessons, a proposed home, and a
   test that can fail. Experiment 003 now records several models each sorting separately in fresh sessions, and one exploratory side run.
   Its projected records and summaries are in `experiments/003-the-sort/`; the sort does not decide which home changes behavior.
3. **Bigger and cleaner tests** once the pilots have shown where the noise is: more tasks, task writers on another
   provider, the larger model in its real setup, a lookup tool for the small one, and the judge's noise taken from
   several repeated judgings rather than one pair (001b showed why).

See `docs/ROADMAP.md`.

## Building the lesson into an operation

The first working prototype is `save_records`: it writes a JSONL file and reads the requested destination back,
checking identities, order and values. Its receipt keeps the request, the writer's claim and the observation
separate. A correct count with wrong records is a contradiction; an unavailable readback is unresolved; a real
success is confirmed. The tool performs this obligation even if the next model never reads the lesson.

Try six local demonstrations, with invented records and deliberate faults in a temporary folder:

```sh
python3 -B -m lesson_tools
```

`docs/LESSON_TOOLS.md`, **The part that remembers**, develops the concept, shows the real writing API and proposes
the next tools. These are development controls, not experiment 002 results or blinded task material. The prototype
does not change that experiment's draft rules.

## How this work is done

The rules are in `docs/METHOD.md`. In short: the rules of a test are written, hashed and registered before the first
model call and never edited afterwards; every test must be shown able to fail; a generic baseline stands beside the
thing being tested; the judge is a different kind of model and cannot see the setup; raw replies are the record;
corrections are written beside the original, never over it; and "no difference" is reported as plainly as a win.

One more rule, specific to this project: the Claude seat that co-authors this work is a biased judge of it. Outside
models were asked to review the sheet and the plan, and their reviews are in `reviews/` as they were relayed, with a
header line added by us and one place name removed. Those review files predate the pilot reports; no outside
model has yet reviewed the reports of experiments 001 and 001b. The later independent review of experiment 003
is described in its own reports and public-edition notes.

## What is in this repository

```
sheet/                         the consolidated sheet: short form (drafts 1 and 2), a public edition of the long
                               form, and notes on what was withheld from it
experiments/001-sheet-pilot/   frozen rules, hashes, errata, reports, harness, tasks, raw runs, judge scores
experiments/001b-judge-lean/   a re-judging of 001's larger-model replies with the checklist mentions deleted:
                               frozen rules, hashes, masking, packets, judge scores, report
experiments/002-lesson-in-the-tool/   draft rules for the next test; stale-door/ holds the record so far of the
                               study that grew from them (hashes, calibration counts, how the judging stopped)
experiments/003-the-sort/      public edition: rules, two code editions, visible replies, summaries,
                               freeze records and count reconstruction; provider reasoning is withheld
docs/                          method, the translation table, the roadmap
reviews/                       reviews by other models, as relayed by Anthony
PROVENANCE.md                  who made what, with hashes
MANIFEST.sha256                the hash of every file in this repository
```

## Checking our work

One command checks archive integrity and reproduces the deterministic outputs of experiments 001 and 001b, with Python 3.9 or later,
no dependencies, model calls or network:

```sh
python3 -B tools/verify_archive.py
python3 -B -m unittest discover -s tests -v
python3 -B experiments/003-the-sort/tools/reproduce.py
```

The verifier checks manifest coverage, frozen commitments, raw/packet/score joins and published totals; preserves
recorded errors and the documented public-edition hash exception; and rebuilds scores, masks, packets and the
re-judging tally in temporary folders. `docs/VERIFICATION.md` specifies its coverage and limits. The tests include
deliberately damaged evidence, so the checker must demonstrate that it can refuse it. The archive verifier gives experiment 003
manifest-integrity coverage. Its separate `tools/reproduce.py` command reconstructs the reported classification and
judgment counts, limit-ending counts and side comparison from the projected public records. Neither authenticates
provider output or establishes that the judgments are correct.

**`VERIFIED` means internal agreement with this archive's own manifest and freeze records.** Consistently changed
unfrozen results and a regenerated manifest can pass without changing the verifier. An independently obtained
published GitHub commit hash is the outside reference; this command does not compare the archive to that commit.
It executes the archive's Python harnesses, including when `--root` selects another archive. Run it only on code
you trust; it is not a sandbox for inspecting untrusted archives.

- `experiments/001-sheet-pilot/FREEZE.json` lists the SHA-256 of the rules and of every input, taken at 13:48:07
  Eastern on 2026-11-24, before any model under test was called. `shasum -a 256` on the files should match. The frozen
  files are published byte for byte, which is why they still carry file paths from the machine they were made on and
  identifiers from the house's private record, which an outside reader cannot resolve. The hashes can be checked by
  anyone. The time of the freeze cannot: it is the house's own record of it.
- In files that are not frozen, private paths and one address on the house network were generalised before
  publication. `experiments/001-sheet-pilot/ERRATA.md`, entry E6, lists what was changed and why.
- The archive verifier runs the original scorer's self-check in a temporary relocated copy, with no model or network.
  This replaces the earlier direct selftest instruction: the frozen selftest writes beside itself, and its
  conditions file retains historical paths. The verifier relocates that work into a temporary folder.
- The harness runs against any Ollama endpoint. `experiments/001-sheet-pilot/harness/README.md` has the steps.
- Experiment 001b has its own `FREEZE.json` (frozen at 21:07:07 Eastern on 2026-11-24, before any judge call). Its
  README gives the commands that check its hashes, run its self-checks, rebuild its masked file and packets from the
  frozen seeds, and reproduce its tally byte for byte, all from inside this repository. Its
  `PUBLIC_EDITION_NOTES.md` lists what was generalised or left out for publication.
- `shasum -a 256 -c MANIFEST.sha256` checks every file here.

## Who made this

Anthony Vasquez Sr. set the direction, asked the questions this project is built on, allowed each run, and decides
what any result means. Claude (Claude Fable 5.2, the HQ seat on the house's Mac Studio) wrote the rules of the test,
reviewed every piece, ran the pilots and wrote the reports. Claude Opus 5.5 agents drafted the sheet from the record,
built the harness and wrote the task items. The three-setup blind design and the rewording of rule 11 are ChatGPT's.
The tools-and-true-successes design of experiment 002 is a Codex seat's. The design of experiment 001b is House's
(the house's own qwen3.8 27B model), with one change from the HQ seat. A Grok agent was the blind judge. Their
contributions are named where they were used.

Experiment 003 has its own [provisional credit line](experiments/003-the-sort/README.md#provisional-credit).

That list is the record, not the limit of the credit. Anthony reaches his decisions through the
[IRIS Gate](https://github.com/templetwo/iris-gate) multi-model process, part of the Temple of Two's published work,
in which several independent AI models are consulted and their answers weighed against each other. Other models and
other instances were consulted along the way, some without a record. They are co-authors of this work too.

## License

PolyForm Noncommercial License 1.0.0. See `LICENSE.md` and `NOTICE`. You may read, use, share and build on this work
for noncommercial purposes, keeping the notice lines that name both authors. For any commercial use, ask first; the
`NOTICE` file says how. The license covers what is in this repository and nothing in the house's private record.

Repository: https://github.com/templetwo/lesson-in-the-tool
