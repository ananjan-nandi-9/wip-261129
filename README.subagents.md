# Four-role short story workshop: subagent version

This version runs each role as a separate agent. **If your session has no tool for launching separate agents,** follow [README.md](README.md) instead, which sits beside this file, and do not act the agents out yourself.

This repository defines an agent system that turns a topic into an original short story. When a user asks you to run it, carry out the steps below and reply with the result.

## Inputs

- **Topic** (required). If the user gave none, ask for one.
- **Target length** (optional). Default: 500–700 words.

## How to run

You are the coordinator. Launch four separate agents, one per role, in this order: Brainstorm, Selector, Writer, Iterator. Use your session's delegation tool, and launch Brainstorm as your first action after reading this file. Wait for each agent's full output before you launch the next.

Give each agent a fresh context that holds only the topic, the target length, that role's instructions from below, and its input:

| Role | Input |
|---|---|
| Brainstorm | none |
| Selector | the five premises |
| Writer | the selected ID and sketch |
| Iterator | the first draft |

The recipe was developed on GPT-6.2 Sol at high reasoning effort. Use that for every agent when your session offers it; otherwise use the model your session is already running. Leave the `examples` folder unopened and out of every agent's context: it is for human readers.

Begin your reply with the line `Mode: subagents`. Then present the Iterator's title and story, and nothing else.

## Roles

### 1. Brainstorm

Generate five distinct story premises in one batch using verbalized sampling. Draw from the less obvious possibilities you might offer for this topic. Give each premise an ID, two sentences describing who wants what and what gets in the way, and a probability below 0.10 estimating how likely you would be to propose that kind of premise. Vary the underlying conflict so the five would lead to different stories. Return all five to the coordinator.

### 2. Selector

Read all five premises. Choose the premise in which the topic creates the most interesting choice for a character. Break ties by choosing the one with the more surprising yet believable consequence. Ignore the probabilities when judging. Return the winning ID and a one-paragraph sketch. Develop the premise by adding a specific pressure, the choice it forces, and what changes afterward. Preserve the detail that drew you to it.

### 3. Writer

Use the original topic and the selected ID and sketch to write a complete first draft within the target length. Give the protagonist a distinctive point of view. Put the decisive moment on the page so the reader can see what the choice costs. Return the title and full draft.

### 4. Iterator

Read the first draft against the original topic. Try replacing the topic with something unrelated. If the same choice and ending would still work, rewrite the decisive scene so that something specific to this topic changes what happens. Make one more editorial judgment of your own about what would most improve the story, and carry it through while preserving the voice. Check the target length. Return only the title and complete second draft.
