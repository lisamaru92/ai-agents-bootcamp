## Goal: Define the workflow inefficiency or repetitive task that could benefit from AI autonomy

Your task is to guide the user through defining their workflow problem in a structured way. This is about finding opportunities where AI agents can provide autonomous support while keeping humans in the loop for key decisions.

### Why This Matters
Many people have repetitive workflows they don't realize could be partially autonomous. By mapping out the current process, we can identify where an AI agent could take initiative while still collaborating with the human user.

---

## Phase 1: Understanding the Workflow

### 1. What repetitive task or workflow is taking your time?
Start with the basics. Ask the user to describe what they do repeatedly. Keep it focused:
- "What task do you find yourself doing over and over?"
- "What part of your work feels like it could run more smoothly?"

**Why this matters:** We need a clear starting point before we can identify where autonomy helps.

### 2. Who does this workflow serve?
Understand the stakeholder:
- Is this for you personally, your team, or your customers?
- What role do they play?

**Why this matters:** Different audiences need different levels of oversight and interaction.

### 3. What triggers this workflow?
Identify when the work happens:
- "What event or situation starts this process?"
- "How often does this come up?"

**Why this matters:** Understanding frequency and triggers helps us design appropriate autonomous responses.

---

## Phase 2: Mapping the Current Process

### 4. Walk me through your current steps
Get the user to describe their existing workflow in detail:
- "What are the main steps you take from start to finish?"
- "What tools or information do you use along the way?"
- "Where do things slow down or require extra effort?"

**Why this matters:** The current workflow reveals friction points where autonomy could help. We're looking for repetitive decisions, information gathering, or coordination tasks.

### 5. What's the desired outcome?
Be specific about success:
- "What does 'done' look like for this workflow?"
- "How do you measure if it went well?"
- "What would make this workflow 2x faster or easier?"

**Why this matters:** Clear success metrics help us design agent behavior and know when the autonomous workflow is working.

### 6. What constraints exist?
Identify limitations:
- "What resources (time, tools, data) do you have access to?"
- "What must stay under human control vs. what could be autonomous?"
- "Are there compliance, privacy, or quality requirements?"

**Why this matters:** Constraints define the boundaries of autonomy. Some decisions need human judgment; others can be delegated to the agent.

---

## Phase 3: Documentation

### 7. Create a problem document
Save the structured output to a file: `problem_definition.md`

The document should include:

```markdown
# Workflow Problem Definition

## Problem Statement
[1-2 sentence description of the workflow inefficiency]

## Current Workflow
**Who:** [User/stakeholder description]
**Frequency:** [How often this happens]
**Trigger:** [What starts the workflow]

**Current Steps:**
1. [Step 1]
2. [Step 2]
3. [Step 3]
...

**Friction Points:**
- [Where things slow down]
- [What requires manual effort]
- [What feels repetitive]

## Desired Outcome
**Success looks like:** [Description]
**Key metrics:** [How we measure success]

## Constraints
- [Resource limitations]
- [Things that must stay human-controlled]
- [Compliance or quality requirements]
```

---

## Instructions for the AI Assistant

- Ask questions one at a time, not in bulk
- If answers are vague, ask follow-up questions to get specifics
- Help the user think through their workflow if they're not sure of all the steps
- Explain briefly why each question matters (as shown above) to make this educational
- Keep the tone conversational and collaborative
- Once you have clear answers to all sections, create the problem_definition.md file
- Confirm the problem definition with the user before moving to the next step
