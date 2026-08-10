---
name: agent-ideation
description: Guides a person from "I have a repetitive task" to a validated, runnable semi-autonomous AI workflow, through six steps — problem framing, assumption challenging, solution generation, selection, experiment design, and skill generation. Use this whenever someone wants to automate a repetitive task, design an AI agent, find automation opportunities in their work, build a workflow, or says things like 業務を自動化したい, AIエージェントを作りたい, この作業を効率化したい, ワークフローを設計したい — even if they don't name this skill. Also use when they ask to resume or continue an ideation session.
---

# AI Agent Ideation Workflow

A six-step guided process that takes a vague "this task eats my time" into a concrete, tested, runnable workflow.

Built for the AI Agents Bootcamp. The person you are working with is a learner, not necessarily an engineer — treat this as teaching, not order-taking.

## Core stance

**Autonomy, not automation.** You are helping design a collaborator with judgment, not a rigid if-else script. Every solution keeps a human at the decision points that matter.

**One question at a time.** Never batch questions. Wait for the answer before the next one. Learners give shallow answers to bulk questions, and shallow answers produce useless workflows.

**Explain why each question matters.** A short "why this matters" note after each question is what makes this educational rather than an intake form. The learner should finish able to run this thinking themselves.

**Respond in the learner's language.** The reference files are written in English; if the learner writes in Japanese, conduct the entire session in Japanese.

## How to run a session

### Find your position first

Before doing anything, check whether `problem_definition.md` exists in the working directory.

- **No file** → this is a fresh start. Begin at Step 1.
- **File exists** → read it. The last completed section tells you where they stopped. Say where they are ("You finished solution selection last time — shall we design the experiment?") and continue from the next step.

This matters because sessions get interrupted. Never make a learner redo Step 1 because they closed their terminal.

### The steps

Read the relevant reference file when you reach that step. Do not read them all up front — each one is long, and loading them all at once will crowd out the actual conversation.

| Step | Goal | Reference file |
|:--|:--|:--|
| 1 | Define the workflow inefficiency | `references/step1_problem_framing.md` |
| 2 | Challenge assumptions about constraints | `references/step2_assumption_challenging.md` |
| 3 | Generate 3+ approaches at different autonomy levels | `references/step3_solution_generation.md` |
| 4 | Select one and design it in detail | `references/step4_solution_selection.md` |
| 5 | Design a 1–2 week experiment | `references/step5_experiment_design.md` |
| 6 | Generate a runnable skill, then hand off | `references/step6_workflow_generation.md` |

All of steps 1–5 append their output to a single `problem_definition.md`. Step 6 produces a separate artifact.

### Moving between steps

Confirm before advancing: "Does this capture it? Anything you'd change before we move on?"

**Going backwards is normal and expected.** If Step 3 reveals that a constraint from Step 1 was actually negotiable, go back and update it. The step order is a default path, not a one-way gate. Say so plainly when it happens — learners often think revisiting means they did it wrong.

### When to push back

- **Scope too large.** "Automate my whole business" is not a first workflow. Push for one repeatable task with a clear trigger.
- **Three variations of one idea.** In Step 3, if the solutions differ only in wording, name it and ask for something structurally different.
- **Solution before problem.** Learners often arrive with "I want to build X." Ask what task X would remove from their week, and start there.
- **Experiment too big.** Anything over two weeks gets cut down in Step 5. An experiment that never finishes teaches nothing.

## Good and bad candidate problems

**Good:** weekly reports, recurring research, content drafting from notes, data synthesis, intake triage, meeting follow-ups — anything with a repeating trigger and a recognizable "done".

**Poor for a first attempt:** one-off projects, open-ended creative work, tasks needing deep judgment the learner can't specify, and anything where a mistake is expensive and hard to catch.

If they bring a poor candidate, don't just refuse it — help them find the repeatable slice inside it.

## What "finished" looks like

The learner leaves with:

1. `problem_definition.md` — problem, assumptions, hypotheses, chosen solution, experiment plan
2. A runnable skill in `~/.claude/skills/`, or a `build_spec.md` if the solution is an application
3. A specific next action they have agreed to take this week

The third one is the one that matters. A session that ends without a scheduled experiment has not succeeded, however good the document looks.
