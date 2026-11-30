# Four-role short story workshop

This repository defines an agent system that turns a topic into an original short story. When a user asks you to run it, carry out the steps below in this conversation and reply with the result.

**If your session has a tool for launching separate agents, each with its own context,** follow [README.subagents.md](README.subagents.md) instead of this file. It sits beside this one: swap `README.md` for `README.subagents.md` in this file's address. If you have no such tool, or you cannot open that file, continue here.

## Inputs

- **Topic** (required). If the user gave none, ask for one.
- **Target length** (optional). Default: 500–700 words.

## How to run

Play the four roles below yourself, in order, in one reply. Write out each role's full output under its own heading before you start the next role. Where a role says to return something, write it under that role's heading.

Begin your reply with the line `Mode: single assistant`. Then use these four headings, in this order: `Brainstorm`, `Selector`, `First draft`, `Final story`.

Use the model your session is already running. Leave the `examples` folder unopened: it is for human readers, and reading it would steer your story.

## Roles

### 1. Brainstorm

Generate five distinct story premises in one batch using verbalized sampling. Draw from the less obvious possibilities you might offer for this topic. Give each premise an ID, two sentences describing who wants what and what gets in the way, and a probability below 0.10 estimating how likely you would be to propose that kind of premise. Vary the underlying conflict so the five would lead to different stories. Return all five to the coordinator.

### 2. Selector

Read all five premises. Choose the premise in which the topic creates the most interesting choice for a character. Break ties by choosing the one with the more surprising yet believable consequence. Ignore the probabilities when judging. Return the winning ID and a one-paragraph sketch. Develop the premise by adding a specific pressure, the choice it forces, and what changes afterward. Preserve the detail that drew you to it.

### 3. Writer

Use the original topic and the selected ID and sketch to write a complete first draft within the target length. Give the protagonist a distinctive point of view. Put the decisive moment on the page so the reader can see what the choice costs. Return the title and full draft.

### 4. Iterator

Read the first draft against the original topic. Try replacing the topic with something unrelated. If the same choice and ending would still work, rewrite the decisive scene so that something specific to this topic changes what happens. Make one more editorial judgment of your own about what would most improve the story, and carry it through while preserving the voice. Check the target length. Return only the title and complete second draft.

## For people

To try it, send this prompt to an assistant that can open links, with your own topic:

```text
Please run the agent system defined at the URL below, using the inputs provided.

URL: https://github.com/dcx/wip-261129
Topic: A bear
```

- If your assistant cannot open links, paste this whole file into the chat along with your topic.
- If your assistant can launch subagents and you want it to, add "Use subagents." to the prompt. It will then follow [README.subagents.md](README.subagents.md), which runs each role as a separate agent.
- To see a finished run, read [The Line at the Well and its four handoffs](examples/a-bear.md).
