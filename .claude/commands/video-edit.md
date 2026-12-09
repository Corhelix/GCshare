---
name: video-edit
description: Edit a recorded talking-head video into a natural cut, with optional layers, subtitles and XML, following the Video Edit SOP. The process is fixed and gated; nothing waits for a person until the finished output and its review report.
argument-hint: "[path to recording]"
disable-model-invocation: true

contract:
  writes: true
  fires_when:
    - a recording is to be cut, tidied or turned into a finished video, a Loom, a course module or a client explainer
    - Andrew asks for subtitles, callouts, a 9:16 version or an editable XML timeline for a recording
  does_not_fire_when:
    - the work is a script, brief or content strategy for a video -> /cmo
    - the ask is a video from scratch with generated footage -> the pletor or higgsfield routes
  loads:
    always:
      - Corhelix/video-edit:sop/DRAFT-VIDEO-EDIT-SOP-v1.1-2026-12-02.html@main # the one SOP (folds in v0.8, the v0.9 amendment and v1.0): start with How to run, Brief intake and Agent process; update this line when the SOP version changes
      - Corhelix/video-edit:README.md@main # entry: where every piece is
      - Corhelix/video-edit:PINS.md@main
      - Corhelix/video-edit:memory/EDITOR-MEMORY.md@main # what has worked and what has not on earlier jobs
      - Corhelix/video-edit:prompts/cut-judge.md@main
      - Corhelix/video-edit:prompts/cold-review-cut.md@main
      - Corhelix/video-edit:prompts/post-cut-check.md@main
      - Corhelix/video-edit:spec/PRE-RENDER-CHECK-SPEC-v0.1.md@main
      - command-includes/_VERIFICATION-STANDARD.md
    conditional:
      - when: a callout is not a Hyperframes template
        load: [Corhelix/secrets-vault catalogue/internal.yaml entry "21st Dev"]
  returns:
    - id: cut
      is: the natural cut as MP4, with cuts/ledger.json recording every judged cut and every long gap that stays
    - id: verify_pack
      is: contact sheets for every join, the cold review, the post-cut check, check results, FILES.md
    - id: report
      is: verify/REPORT.md, the one thing Andrew reads: what was made, what was assumed, what was judged, every flag, what was learned
  acceptance:
    - the brief was asked once, at the start, and recorded in brief.json with each value marked set or confirmed default; after that nothing waited for an answer, and the report lists every assumption
    - cuts/ledger.json records every judged cut with a reason and a splice pick and every gap over 2.5 s that stays, and script_lock.py has no process finding
    - a fresh agent read the cut cold (cuts/cold-review.json carries the current hashes), and every FAIL got fix rounds up to max_fix_rounds before the render went ahead
    - a contact sheet pair exists for every join and every pick cites one, read before the first render
    - after the preview render a fresh agent checked the frames and words at every join (verify/post-cut.json)
    - every non-template HTML callout has a recorded 21st.dev lookup in design_ref
    - before any layered render the pre-render pack passes precheck.py gate: scene sheet, micro-renders, mechanical checks, two cold reviews by reviewers who did not build the layers, plan hash current (a defect left after the fix rounds is flagged, not held)
    - verify/REPORT.md has a Flags and a Learnings section and the learnings are in the editor memory PR
    - nothing is called approved; frame checks are not a watch-through (V9 is a person)
  graded_by: cmo-verify

includes: [_GATE-MECHANICS, _BLOCKED-ACTION]
---

<!-- Source: workspace/slash-commands/video-edit.md in Corhelix/claude-system. .claude/commands/video-edit.md must match exactly -->

# /video-edit

The method is the Video Edit SOP v1.1, one file: `sop/DRAFT-VIDEO-EDIT-SOP-v1.1-2026-12-02.html`. It folds in v0.8, the v0.9 amendment and v1.0; its Rulings needed tab lists what is still open. The home is `Corhelix/video-edit` (private): the SOP in `sop/`, the scripts in `current/`, the agent briefs in `prompts/`, the editor memory in `memory/`, the readiness check in `doctor/doctor.py`. The gates are the `video-edit-*` hooks (`global/hooks/README-video-edit-gates.md`). In block mode they hold you to the process whether or not this file is remembered; in warn mode they only report, so follow the process anyway.

**After the brief is confirmed, nothing in this command waits for a person.** The process is hard and the outcome is soft. You do not stop to ask Andrew to approve a cut, a gap, a work order or a render. If a defect survives the fix rounds (2 by default, `max_fix_rounds` in `brief.json`), the render goes ahead and the defect is flagged in the report. There is no ESCALATE. A person looks once, at the end, at the output and the review report, and does the V9 watch-through. The one thing that stops you is a machine that cannot run (the doctor says NO-GO): report exactly what, once.

## Phase 0: Load
Read the SOP tabs, the home README and the editor memory listed under `loads`, and the three agent briefs. Run `python doctor/doctor.py` from a clone of `Corhelix/video-edit`; do not start until it says GO. It checks the machine (`ffmpeg`, `ffprobe`, `~/Documents/video-use`, `uv`, OpenCV for the contact-sheet crosshair), the pins and the gates. Each video is one package in `~/Movies/video-edit-library/<date>-<slug>/`, its own git repository (SOP v1.1, Package tab). Media is never committed to GitHub.

## Phase 1: Work order
Run the brief intake once, at the start (SOP v1.1, Brief intake tab): ask every area in one pass, prefilled from the request, and show each default. Write `brief.json` with each value marked set or confirmed default, plus `max_fix_rounds` (2). This is the one point where you wait, for the approver's confirmation in their own words. After it, do not stop to ask again: the report lists every assumption. Stage 01: confirm the file from evidence (its time, its length, the first minute through `whisper-cli`). If two candidates fit, take the better evidence and flag it. Write `FILES.md`.

## Phase 2: Transcript
Reuse any Scribe transcript that exists. Do not run the paid one twice.

## Phase 3: Judge the cuts
The recording's words are the script and you do not reorder them. Brief a cut judge, a separate agent, from `prompts/cut-judge.md`. It lists every retake, filler and gap, makes the contact sheets with `gap_sheets.py`, reads them, and decides each case in context: leave it, trim it to a natural pause, or cut it, choosing the frame pair by head position, tilt and mouth state. It writes `cuts/edl.json` and `cuts/ledger.json`: a row for every judged cut (class, words, reason, pick) and a keep row, with its reason, for every gap over 2.5 s that stays in. The worked examples in the brief are examples, not rules; judgement beats the number. Run `script_lock.py` with the ledger and clear every process finding. A repeated redo and silence of 0.3 s or less at a join are classed by the lock itself.

## Phase 3b: Cold review
Brief a fresh agent, never the judge, from `prompts/cold-review-cut.md`. It reads the cut against the ledger and the sheets and writes `cuts/cold-review.json`: a verdict for every row (PASS, CONCERN or FAIL), carrying the hashes from `cut_hash.py`. A FAIL goes back to the judge to fix, and a fresh reviewer reads the changed cut from the start, up to `max_fix_rounds`. Then carry on whatever the verdict. CONCERNs and any FAIL left after the rounds are flagged for the report.

## Phase 4: Render the preview and check it
Render the preview with `render.py` (the gate lets it through once the ledger, the review and a sheet pair for every join exist). Then brief a fresh agent from `prompts/post-cut-check.md` to check the rendered cut at every join: the frames around it, the words at it (none clipped, space between each), the sound. It writes `verify/post-cut.json`. A FAIL changes the cut, which sends it back through Phase 3b and a re-render, within the same fix rounds.

## Phase 5: Extra sources, colour, audio, layers
SOP stages 08 to 12, in order, from this recording's transcript only. Conform and register extra sources, match colour, then audio (two-pass loudnorm). For HTML callouts use a Hyperframes template. If none fits, run `twentyfirst_lookup.py search` (or `video-blocks`) from the project folder, pick a result, `get` its code to port, then run `twentyfirst_lookup.py record --layer-id <id> --slug <slug>` to write `design_ref` onto the layer row. The helper takes the key from the secrets vault and never prints it, and `record` accepts only a slug or id that a logged lookup returned. Do not use 21st's `generate`: it spends AI credits.

## Phase 5b: Pre-render check
Before any layered render (compose, 9:16, XML export, Hyperframes render), build `verify/precheck/pack.json` and run `precheck.py init`, `scenes`, `mech` from the home repo's `current/`. Make a 1 to 2 second micro-render of every treatment that moves. Two reviewers who did not build the layers fill `review-A.md` and `review-B.md` from the stills only (blind read first, then the spoken words). Nothing the builder wrote for itself (chapter names, step numbers, progress bars, layer ids, strategy notes) goes on screen, a supplied image is shown whole, and no sliding tickers. If the reviewers disagree, a third cold reviewer decides. A mechanical or layer-review FAIL gets the fix rounds, then the render goes ahead and the defect is flagged. `precheck.py gate` holds only the process items. Any change to a layer afterwards voids the review for that layer.

## Phase 6: Verify
Run V1 to V8 by script and by fresh agents, at most three fix passes. Say what was checked. Frame checks are not a watch-through; V9 is a person watching the whole video at 1x, after delivery.

## Phase 7: Report and learn
Write `verify/REPORT.md` with these sections: **Result** (what was made and where), **Assumed** (every default taken), **Judged** (the gaps left and why, the cuts made, the splices picked), **Flags** (every CONCERN and every UNRESOLVED defect from `verify/gate-flags.json` and the reviews, in plain words, each with what to look at first), and **Learnings** (what worked and what did not). Add the Learnings, with the reviewers' `learned` lines, to `memory/EDITOR-MEMORY.md` in `Corhelix/video-edit` through the API on a fresh branch and PR. Open a fresh branch and PR under `andrew-cockburn/content/` in alc-group for documents. Nothing is approved until Andrew says so.
