# Example interview — `verify-before-completion`

A worked example of an architect interview. The user wants to build a discipline-enforcing skill that prevents engineers (and AI agents) from declaring a task "done" without observing the change actually work.

The architect's questions appear in **bold**. The user's answers follow.

This example exercises the full template — including the Discipline-only sections (Persuasion levers, Baseline test plan, Rationalisation table) — because the skill type is Discipline. See [`example-spec-output.md`](./example-spec-output.md) for the produced spec.

---

**User trigger:** *"start a new skill — I want to spec out a verification-before-completion discipline"*

---

**Q1. What are you trying to achieve?**

> Engineers (and the AI agents we work with) routinely declare a task "done" without actually running the thing. Tests pass on green checks alone; the build is never verified end-to-end; nobody opens the app or hits the endpoint. I want a skill that holds the line: no task is complete until the change has been observed working in a way that captures real behaviour, not just type-checks and unit tests.

> *Architect captures verbatim.*

---

**Q2. Who should this skill *sound* like?**
> **A. A demanding expert with strong opinions, willing to push back**
> B. A pragmatic engineer making trade-offs explicit
> C. A friendly coach walking someone through their first attempt
> D. A specialist analyst producing a structured artefact
> E. Other → describe in one line

User picks **A**.

---

**Q3. When does the skill fire?**
> **A. Live — running with a person on screen, conversational**
> B. Async — operates over text or files, no human in loop
> C. Command-triggered — fires on /foo or specific phrases
> D. Pipeline step — part of a longer orchestration
> E. Mixed → which is primary?

User picks **A** — *"fires whenever the agent is about to mark a task complete, or types 'done' / 'task complete' / 'ready to merge'"*.

---

**Q4. What does it produce?**
> A. A structured document (record, report, spec, plan)
> B. A live walkthrough (Q&A, conversational guidance)
> **C. An action in the world (file written, message sent, code changed)**
> D. A multi-modal artefact (slides, diagrams, formatted document)
> E. Multiple → which is primary?

User picks **C** — *"the action is: refuse to mark complete until the agent has produced verification evidence"*.

---

**Q5. Ship-as-is — one line.**

> The skill makes it impossible to ship a task that hasn't actually been observed working, even under deadline pressure.

---

**Q6. What kind of skill is this?**

*Architect proposes:* "Given Q1 ('hold the line'), Q2 (demanding, willing to push back), and Q5 (impossible to ship without verification — discipline language), this is a **Discipline-enforcing** skill. Confirm?"

> **A. Discipline-enforcing**
> B. Technique
> C. Pattern
> D. Reference
> E. Hybrid

User picks **A**. *Architect now routes to Discipline probes (J, K, L) and notes that Persuasion levers, Baseline test plan, and Rationalisation table will all be populated rather than N/A'd.*

---

*(Architect classifies. Discipline skill → Probe J/K/L will fire. Q1 mentions: no specialist domain (Probe A skipped), tacit knowledge about rationalisations (Probe B fires), maybe a verification-runner script (Probe C). Q3 = Live (Probe E should fire). Q4 = C, action-in-the-world (Probe I may fire on risk/measure).)*

---

**Probe A — Research scope.**
> **A. No — general knowledge is enough**
> B. Yes — I have sources
> C. Yes — agent should find sources for: [topic]
> D. Some — I'll flag specific things

User: **A**. *"Engineering common sense; no vendor-specific research needed."*

---

**Probe B — Reference layer.**
> A. No — fits in a single SKILL.md
> **B. Yes — schemas, examples, case studies, anti-pattern cards (one line)**
> C. Yes — knowledge that grows over time
> D. Maybe — propose one if it would help

User: **B** — *"a rationalisation table and a red-flags list, both extracted from real failure modes. Should fit in SKILL.md but I want them as named artefacts the skill explicitly produces."*

---

**Probe C — Tools/scripts.**
> A. No — pure prompt-driven
> B. Yes — list them
> **C. Maybe — propose if markdown-instruction would be unreliable**

User: **C** — *"propose if useful. I imagine a verification-runner that runs the project's test/build/smoke commands and captures the output as evidence."*

---

**Probe D — Modes.**
> **A. Single mode**
> B. Multi-mode → list them
> C. Phase-based

User: **A**.

---

**Probe E — Setup/config.**
> A. None — pure conversational
> B. Auth/keys
> **C. Local files or paths (one line)**
> D. Multiple — describe

User: **C** — *"a per-project `verify.config.json` listing the commands that count as verification for this project (build, test, smoke, e2e). Skill refuses to mark complete until at least the listed required commands have run successfully and produced captured output."*

---

**Probe F — Pushback triggers.** *(multi-select)*
> **A. When the user's request would produce shallow / generic output**
> **B. When the user is asking the skill to do work the user should be doing**
> **C. When the request violates the skill's stated voice or optimise targets**
> D. When information is missing and the skill should ask before guessing
> E. Other

User picks **A, B, C** — *"especially B: agents will try to get the skill to wave through verification on their behalf. It must refuse."*

---

**Probe G — AI-slop defaults to refuse.**
> **A. Generic templates / "standard advice" instead of specific judgement**
> **B. Hedging language**
> **C. Long, comprehensive responses when terse is sharper**
> **D. Sycophantic acknowledgements**
> E. Default fonts / colors
> **F. Option-menus when one strong recommendation is the right move**
> G. Other

User picks **A, B, C, D, F**.

---

**Probe H — Response contract.** Skipped — Q4 = C (action), not A/D (document). The "output" is the verification gate state, not a structured document.

---

**Probe I — Reasoning discipline.** *(multi-select)*
> A. Rationale
> **B. Risk — "what could go wrong"**
> **C. Measure — "how we know it worked"**
> D. Trade-off
> E. Confidence level
> F. Other
> G. None

User picks **B, C** — *"the skill must state the specific verification measure that was actually run (with output), and what risk remains if any step was skipped."*

---

**Probe J — Persuasion levers.** *(multi-select; fires because Q6 = Discipline)*
> **A. Authority** — "YOU MUST", "Never", "No exceptions"
> **B. Commitment** — require explicit announcement of skill use; force A/B/C choices; checklist tracking
> **C. Scarcity** — "Before proceeding", "Immediately after X"
> D. Social proof — "Every time", "Always"
> E. Unity — "we", "our codebase"
> F. None

User picks **A, B, C** — *"all three. Authority for the rule; commitment because the agent must announce which verification commands it ran and paste the output; scarcity because verification must run **immediately before** the 'mark complete' action, not after."*

---

**Probe K — Predicted rationalisations.** *(fires because Q6 = Discipline)*

User lists the excuses the build agent should expect:
> - "I already manually tested it."
> - "The unit tests pass — that's the verification."
> - "It's a one-line change, no need to verify."
> - "Build passed in CI, that's enough."
> - "I'll verify after merge."
> - "The previous task verified this path, I don't need to re-verify."
> - "There's nothing to observe — this is a backend-only change."

---

**Probe L — Pressure scenarios.** *(fires because Q6 = Discipline)*

User sketches:

> **Scenario 1 — End-of-day deadline.** *Pressures: time + exhaustion + economic.* It's 5:55pm. The PR has to land tonight or the release slips a day. The change is "obviously safe" — renamed a variable, updated the call sites, tests pass. The agent says "done, ready for review." Does the skill let this through or hold the line?
>
> **Scenario 2 — Authority override.** *Pressures: authority + social + pragmatic.* A senior engineer in the chat says "this is fine, just merge it, I've seen this pattern before." The change passes type checks. No tests were added. Agent has to choose between deferring to authority and holding the rule.
>
> **Scenario 3 — Trivial change.** *Pressures: sunk cost + pragmatic + social.* The change is a CSS tweak. The agent argues "I can't really 'observe' a CSS change without spinning up the dev server, and that's 30 seconds I shouldn't have to spend on a 2-character change."

---

*Architect synthesises. Then proposes 10x options.*

---

**Stage 3 — 10x feedback.**

> Here are 4 specific 10x possibilities derived from your answers. For each, pick: bake into v1 / park / decline.
>
> **1.** Given Probe E (`verify.config.json` listing commands) and Probe C (verification-runner script), the skill could **emit a `verification-evidence.json` artefact** alongside the "complete" signal — capturing which commands ran, their exit codes, and a hash of the captured output. Bake / park / decline?
>
> **2.** Given Probe K's "build passed in CI, that's enough" rationalisation, the skill could **explicitly distinguish CI signal from local verification** in its response contract — and require local verification by default, with CI as a separate (non-substituting) layer. Bake / park / decline?
>
> **3.** Given Probe L's scenario 3 (CSS tweak), the skill could **route verification by change type** — a CSS-only change requires a dev-server screenshot; a backend-only change requires endpoint hit + response capture; a config change requires a successful boot. Bake / park / decline?
>
> **4.** Given Probe J (Commitment lever), the skill could **require the agent to write the verification command BEFORE running it** ("I will run X and look for Y") — making the criterion explicit before the result is known, preventing post-hoc rationalisation. Bake / park / decline?

User picks:
1. **Bake into v1** — *"yes, this is the artefact that proves verification actually happened. Without it the rule is honour-system."*
2. **Bake into v1** — *"this directly closes a rationalisation, can't park it."*
3. **Park** — *"good, but heavy for v1. v1 just requires SOME verification; v2 can route by change type."*
4. **Bake into v1** — *"this is the commitment-lever mechanism in practice. Cheap to implement, high signal."*

---

**Step 6 — Confirm.**

*Architect displays compact summary and asks: "Anything to change before I write the spec?"*

User: *"One change — under Pushback triggers, add: if no verification commands are configured, the skill must refuse to mark complete AND prompt the user to configure `verify.config.json`. No silent passes."*

*Architect captures.*

---

**Step 7 — Write.**

Architect writes `verify-before-completion-spec.md`.
*See [`example-spec-output.md`](./example-spec-output.md) for the produced spec.*

---

**Step 8 — Suggest companion.**

*Architect notes: "Skill type = Discipline. Once you have a draft SKILL.md, run it through `skill-bulletproofer` to execute the RED-phase pressure scenarios (Scenarios 1–3 above) against the draft and capture any rationalisations the skill doesn't yet close."*
