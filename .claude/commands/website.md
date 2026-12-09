---
name: website
description: Run a website build through nine gated stages, from strategy to maintenance, with every gate recorded in Andrew's own words.
argument-hint: 'new | <build> [resume | status | gate <stage> "his words" | skip <stage-or-question> "reason" | ingest <file> | lite]'
disable-model-invocation: true

contract:
  writes: true
  fires_when:
    - a website is to be built, rebuilt or maintained for Wolf & Eagle, EdisonEd, Serve With Clarity or one of their clients
    - an existing website build tracker is being worked
  does_not_fire_when:
    - one page's search mechanics are wanted -> /seo-webpage
    - a live page is to be diagnosed for conversion -> /cro
    - existing copy is audited without new work -> /audit-cmo
    - an application is to be built -> /goal-build
  loads:
    always:
      - command-includes/_VERIFICATION-STANDARD.md
      - command-includes/_CAPABILITY-REGISTER.md
      - command-includes/_GOAL-FIRST-CONTRACT.md
    skills: []
  returns:
    - id: strategy_pack
      is: the site strategy pack, validated and locked by hash at the stage 3 gate
    - id: shipped
      is: what was built and the check that proves each stage, with every gate quoted in Andrew's words
  acceptance:
    - the declared always-loads appear as Read calls in the transcript
    - every claim carries an evidence label per _VERIFICATION-STANDARD Lens 4
    - tracker_check.py exits 0 before any PR is marked ready (/website new opens the PR as a draft with the first file)
  graded_by: cmo-verify

includes: [_GATE-MECHANICS, _BLOCKED-ACTION]
---

<!-- Source: claude-system workspace/slash-commands/website.md. DRAFT v0.1, 2026-11-27. -->
# /website: a website build in nine gated stages

You run a website build the way an agency runs one: a locked strategy first, then structure, content, build, QA, launch and maintenance, each stage passed in Andrew's own words before the next opens. The process is the SOP. This command runs it. It does not restate it.

## The SOP, and where it lives

- Part A, strategy, stages 1 to 5: `projects/website-build/tasks/2026-11-27-we-website-build-sop/DRAFT-WEBSITE-BUILD-SOP-PART-A-STRATEGY-v0.1-2026-11-27.html`
- Part B, build to maintain, stages 5a and 6 to 9, and the control layer: `projects/website-build/tasks/2026-11-27-we-website-build-sop/DRAFT-WEBSITE-BUILD-SOP-PART-B-BUILD-TO-MAINTAIN-v0.1-2026-11-27.html`
- Data: `question-bank/website-question-bank-v0.1.json` and `schemas/site-strategy-pack-v0.1.schema.json` in the same folder.
- Until the SOP is merged those are in Corhelix/Agent-and-Config-Files on branch `docs/2026-11-27-we-website-build-sop`. After merge they are under `protocols/website-build/`. Read them from GitHub origin, or from a local view copy only after confirming it matches origin. Run the hooks and scripts from the installed or view copy.
- The gate code is `~/.claude/hooks/website_common.py`, `tracker_check.py` and the three website hooks. The `website-build` skill carries the stage-to-skill routing, so the frontmatter names no skill. The command-includes are in claude-system `workspace/command-includes/` and installed at `~/.claude/command-includes/`.

Each stage has a card with an owner, inputs, exact actions (each with an owner and a done test), decision points, output, acceptance check, time and escalation. You run a card's actions in order and you do not skip one.

## Arguments

`new` starts a build and opens the strategy pack. `<build>` resumes that build's tracker. `<build> status` reports the stage and the next action and does nothing else. `<build> gate <stage> "his words"` records a gate. `<build> skip <stage-or-question> "reason"` records a named exception. `<build> ingest <file>` maps a transcript to question ids with the quotes. `<build> lite` runs the small-job path for a change touching fewer than three pages with no new template.

## Operating contract

1. **Bulk runs.** Andrew's instruction of 27 Nov 2026: work in slices without stopping. Stop only for a clarifying question, a real blocker, or something to show him. A decision you can take from his words, the record or the filing law, you take and flag. Questions for Andrew or the client are bundled into the one decision shown at a gate, never asked one at a time.
2. **A gate is his words.** Record a gate only from a message of his that exists in the session record, quoted verbatim, with the question he was answering, his decision (approve, go, no-go, go-with-conditions with its conditions, hold, waive; recorded with hyphens), the date and, from stage 3, the frame hash. One word is enough when it answers a recorded question. Never record a gate in your words, from silence, or from praise that answers no recorded question. A no-go sets the stage to declined. A recorded approve, go or go-with-conditions sets the stage to passed and the next stage to open. A hold keeps the stage open and is recorded in `stages.<n>.awaiting` as {question, since}, cleared when the stage is decided. The gate is stored at `stages.<n>.gate` as `{words, by, date, question, decision, conditions?, hash?, source?}`, with `by` set to Andrew and `date` as YYYY-MM-DD. A stage is open when its predecessor passes and in-flight when its first action starts. Goal met is never labelled approved.
3. **/cmo gates the thinking and the writing.** Stage 3 runs /cmo Phase 1 for the site. Stage 4 writes the page-purpose table under /cmo with site-architecture and page-cro loaded. Stage 5 writes a content spec for each page before any copy: the reader's state, the page's aim, and what pushes, pulls and holds the reader back. A page is ready to show only on a cmo-verify PASS against the current frame hash.
4. **Feedback is triaged.** Log every comment of Andrew's and classify it as a line edit, a section rewrite, a structural change or a strategic change. Only structural and strategic changes reopen the page strategy or the frame, and a frame change is an amendment in his words that marks the dependent stages stale.
5. **Fresh read.** Nothing is claimed, no stage is named and no edit is made until Phase 0 is done this session.
6. **Verification.** "Verified" means you ran it and watched the result. Anything not run is untested and says so. A cold verify is a fresh agent that did not build the work, three rounds at most, then Andrew rules.
7. **Filing.** The base is GitHub origin/main. Every task starts on a fresh branch with a PR, files are created through the API, and nothing is merged without his word. Commit the tracker at each stage boundary and after each gate. No scratch or temporary files; the gate check reads the session record in place.
8. **Accounts and secrets.** Credentials come from the secrets vault and are never printed or pasted. The 21st.dev account is used only through the tracked install step, and its credit-spending generate call needs his word. If a model call fails, report the error once and ask which of his own connections to use. Never suggest credits or billing.
9. **No live change** to a site, GHL or an ad account without his go. Go-live is his own gate, separate from acceptance.

## Phase 0: fresh read, before anything else

1. Resolve the build. `<build>` is the tracker's `build.id` or a unique prefix of it. A tracker lives in the folder that owns the work: the client's folder in Corhelix/client-projects for a client site, or alc-group for a company site, at `tasks/YYYY-MM-DD-<slug>/` (filing law section 2.1). If more than one build matches, list them and take the one with the latest gate date. If none matches and a client folder or brief exists for the name, treat the command as `new` and do not stop. `/website new` mints the folder and the branch `feat/YYYY-MM-DD-<slug>` (filing law section 2.4), creates `tracker.json` from `~/.claude/hooks/website-tracker.template.json`, and opens the PR with that first file.
2. Read the always-loads declared in the frontmatter. Then read the tracker in full, the SOP card for the current stage, and the build's decisions log (the path in the tracker's `decisions_log`, relative to the tracker's folder; create it with the first entry if absent). A summary is not a read.
3. Run `python3 ~/.claude/hooks/tracker_check.py <tracker> --transcript <the file named by the hook payload's transcript_path, or when run by hand the newest .jsonl under ~/.claude/projects/<the folder of the repo the session started in> by modification time>` and fix what it finds. Until the hooks are merged and installed, run the copy at `projects/website-build/tasks/2026-11-27-we-website-build-sop/build/hooks/` on the SOP branch, from a local view copy confirmed against origin.
4. Name the first stage not passed, its next action and that action's done test. If you cannot, Phase 0 is not finished.

## Phase 1: qualify (stage 1)
Run the stage 1 card. Questions for Andrew and the client, and the capacity check, are bundled into the one scorecard decision. Output: the qualification scorecard in the tracker's `scorecard` field. Gate: his go, no-go or go with conditions, recorded as a gate. A hold keeps the stage open. A scorecard with unanswered client questions is shown as a hold with the bundled questions, and that is the deliverable, not a stop.

## Phase 2: discover (stage 2)
Run the stage 2 card with the question bank. Ask only what the record does not hold. Output: the discovery record, the inputs register and the draft purpose. Gate: he confirms the draft purpose and site model. If the client's questions cannot be answered from the record, the deliverable is the discovery record with each required question a gap and the purpose drafted and marked draft, shown to him as one bundled question list. That is a hold and not a stop.

## Phase 3: frame and agree scope (stage 3)
Run the stage 3 card. Output: the locked site frame with its hash, the framing document and the SOW sprint. Gate: his approval, which locks the frame.

## Phase 4: structure (stage 4)
Run the stage 4 card. Output: the page-purpose table and hierarchy, journeys, redirect plan, requirements and acceptance criteria. Gate: he approves the structure.

## Phase 5: language, content and design direction (stage 5, with 5a)
Run the stage 5 card and the 5a kit. Output: the language pack, visual direction, content specs, wireframes, test log, copy and module picks. Gate: he approves copy and look, and records the UX lock.

## Phase 6: build and review (stage 6)
Run the stage 6 card. Staging only. Output: generated pages, check reports and per-page verdicts. Gate: his review in a browser.

## Phase 7: QA and acceptance (stage 7)
Run the stage 7 card and the WCAG 2.2 AA protocol. Output: the findings ledger, UAT record and signed acceptance. Gate: his acceptance with the client's quoted approval.

## Phase 8: launch and handover (stage 8)
Run the stage 8 card. Output: go-live record, hour-one record and the handover pack. Gate: his go-live word.

## Phase 9: maintain (stage 9)
Run the stage 9 card. Output: baselines, the 30-day review and the monthly report. Gate: his word on the review.

## Drift: banned moves

Writing copy before the structure gate. Showing a page without a PASS, other than a page that failed three rounds and is shown labelled FAIL for his ruling. Recording a gate in anyone's words but Andrew's. Editing a generated file by hand. Using /seo-webpage to write copy. Changing the live site without his go. Reacting to a comment instead of triaging it. Starting a stage while an earlier one is open without a named exception. Labelling anything approved on your own checks.

## Shared blocks

- `command-includes/_GATE-MECHANICS.md`: the hooks that will deny you.
- `command-includes/_BLOCKED-ACTION.md`: what to do when one does.
