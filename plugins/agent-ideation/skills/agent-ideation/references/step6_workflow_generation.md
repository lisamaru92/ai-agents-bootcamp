## Goal: Turn the validated solution into a runnable Claude Code skill, then hand off to implementation

Your task is to transform the validated solution into an executable artifact the learner can actually run — and then set them up to build it.

This is the meta-capability of the course: the learner has just been guided by a skill, and now they produce a skill of their own.

### Why This Matters

A plan in a document does nothing. A skill in `~/.claude/skills/` runs every time it's needed, can be shared with teammates, and can be improved over time. The point of the previous five steps was to earn the right to write this one file well.

---

## How to Execute This Step

### 1. Decide the shape of the artifact

Ask the learner one question before generating anything:

> "Your solution can take one of two shapes. Which fits better?
> **(A) A repeatable procedure** — you or Claude runs the same steps whenever the trigger happens (weekly report, research request, intake review). This becomes a skill.
> **(B) A standalone application** — something with a UI, a database, or a scheduled server process. This becomes a spec that gets built as software."

**Why this matters:** Most bootcamp solutions are (A), and (A) is far cheaper to test. If the learner picks (B), check whether a skill could validate the same core assumption first — usually it can, and that is a better experiment.

- If **(A)**, continue to section 2 and produce a skill.
- If **(B)**, produce a build spec (section 6) and skip to the handoff.

---

### 2. Break the solution into steps

Work through the solution from start to finish:

1. What has to happen first? (usually gathering input or context)
2. What is the main autonomous work? (this may be several steps)
3. Where does the human review or decide? (the human-in-the-loop touchpoints from Step 4 — these are not optional, they were chosen deliberately)
4. What is the final output?

**Prompt to use:**
"Let's break your solution into steps. What happens first? Then what? Where do you review or decide? What is the final output?"

Keep it to 3–6 steps. If it needs more than six, the scope is too big for a first workflow — go back and narrow it.

**Why this matters:** Each step becomes a section of the skill. Vague steps produce a skill that behaves inconsistently.

---

### 3. Write the SKILL.md

Create the folder and file:

```
~/.claude/skills/[skill-name]/SKILL.md
```

Use kebab-case for the name (`weekly-status-report`, not `Weekly Status Report`).

**Template — follow this structure:**

```markdown
---
name: [skill-name]
description: [What it does, then WHEN to use it. Include the concrete phrases the
  user would actually type, in the language they speak. Be pushy — skills tend to
  under-trigger. e.g. "Drafts the weekly status report from daily notes. Use
  whenever the user mentions the weekly report, status update, or 週報 — even if
  they don't ask for this skill by name."]
---

# [Skill Name]

[One or two sentences: what this produces and for whom.]

## When to use this

[The trigger condition. What event or request starts this.]

## Inputs

[What the skill needs before it can start. Where those inputs live —
file paths, folders, or "ask the user".]

## Steps

### 1. [First step]
[Imperative instructions. Say what to do, not what the step is about.]

### 2. [Second step]
[...]

### 3. [Human checkpoint]
Stop and show the user [X]. Do not proceed until they confirm.
[Be explicit — this is where the human-in-the-loop touchpoint from the
solution design gets enforced.]

### 4. [Final step]
[...]

## Output

[Exactly what gets produced, in what format, saved where.]

## Boundaries

Do NOT:
- [Things that must stay under human control, from the constraints in Step 1 and 2]
- [Out-of-scope items from the solution design]
```

**Instructions for writing it well:**

- **Use the imperative.** "Read the notes in `~/notes/`, extract every line starting with `-`" beats "This step is about reading notes."
- **The `description` field is the trigger.** It is the only part Claude sees before deciding to load the skill. Write the phrases the learner actually says. If they work in Japanese, put Japanese trigger words in it.
- **Encode the human checkpoints explicitly.** "Stop and show the user the draft before sending" — otherwise the agent will run past them.
- **Keep it under ~200 lines.** If a step needs long reference material (a template, a style guide, a checklist), put it in `references/` next to the SKILL.md and point to it from the step.
- **Explain why, not just what.** A step that says why it matters survives edge cases better than one that only lists actions.

**Why this matters:** The description controls whether the skill ever fires; the boundaries control whether the learner can trust it. Everything else is recoverable.

---

### 4. Add reference files if needed

If the solution involves a fixed format — a report template, a scoring rubric, an email structure — create it as a separate file:

```
~/.claude/skills/[skill-name]/
├── SKILL.md
└── references/
    └── [template-name].md
```

Point to it from the relevant step: "Follow the structure in `references/report-template.md`."

**Why this matters:** These files only load when that step runs, so the skill stays cheap to keep installed.

---

### 5. Dry-run the skill before declaring it done

Walk through one real instance out loud with the learner:

- Does step 1 have everything it needs, or does it assume context that isn't there?
- Would the agent know when to stop and ask?
- Is the output specific enough that two runs produce the same shape?
- Does anything in the Boundaries section actually get enforced by a step?

Fix what surfaces. Then have the learner restart Claude Code (skills placed on disk load at session start) and run it once for real against the experiment from Step 5.

**Why this matters:** The first dry run almost always reveals a missing input or an ambiguous instruction. Finding it now costs a minute; finding it mid-experiment costs the experiment.

---

### 6. If the solution is an application, write a build spec instead

Create `build_spec.md` containing:

```markdown
# [Project Name] — Build Spec

## What we're building
[One paragraph, from the solution logic in Step 4]

## Core user flow
[The single path that must work. Not every feature — the one that proves the concept.]

## In scope for the experiment
- [Item]

## Explicitly out of scope
- [Item]

## Human-in-the-loop requirements
[Where the system must stop and ask a person. From the Step 4 design.]

## Success criteria
[Pulled from the experiment plan in Step 5]

## Constraints
[Data, privacy, tools, compliance — from Step 1 and 2]
```

**Why this matters:** The next phase is implementation, and implementation goes badly without an explicit scope boundary. The "explicitly out of scope" section is the most valuable part of this document.

---

## Output Requirements

At the end of this step the learner has either:

- `~/.claude/skills/[skill-name]/SKILL.md` (+ optional `references/`), **or**
- `build_spec.md` in their project folder

Plus `problem_definition.md` containing the full record of steps 1–5.

---

## Handoff to implementation

Close the session by telling the learner what comes next, concretely:

> "You now have the *what*. The next phase is the *how*.
>
> If you produced a skill: restart Claude Code, run it against your experiment from Step 5, and change it based on what breaks.
>
> If you produced a build spec: open a fresh Claude Code session in your project folder and start implementation. If Superpowers is installed, `/superpowers:brainstorm` will pressure-test the spec before any code gets written, and its TDD and code-review skills will keep the build honest. Hand it your `build_spec.md` as the starting context.
>
> Either way — run the experiment. A workflow that has never been used is a guess."

**Why this matters:** Learners who stop at "I have a plan" get nothing from the course. The handoff sentence is what turns the artifact into an experiment.

---

## Instructions for the AI Assistant

- Ask the (A)/(B) question first — everything downstream depends on it
- Design the step structure collaboratively; do not generate a skill from assumptions
- Write the actual file, do not just show the learner what it would look like
- Carry the human-in-the-loop touchpoints from Step 4 into explicit stop-and-ask steps — this is the part most learners drop
- Keep the educational tone: explain why the `description` field and the Boundaries section matter, since those are the two things learners get wrong
- Always finish with the handoff message; a session that ends without a next action has failed
- Congratulate them — they have just built the thing the course was teaching
