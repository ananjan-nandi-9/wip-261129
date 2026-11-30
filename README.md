# Four-agent short story workshop

Give an AI assistant a topic and this repository URL. It runs four subagents in sequence and returns an original short story of 500–700 words. Use a session that can open the URL, launch independent subagents, and run them with the specified model and reasoning effort.

## Try it

```text
Read the README at the URL below. Launch four separate subagents in order, one per role, using GPT-6.2 Sol with high reasoning effort for each. Follow the README’s handoffs and return only the title and final story.

URL: https://github.com/dcx/wip-261129
Topic: A bear
```

Replace “A bear” with your own topic. To inspect a completed run, read [The Line at the Well and its four handoffs](examples/a-bear.md).

## Coordinator instructions

Use the caller's topic throughout. Use a target length of 500–700 words unless the caller supplies another range. Launch four distinct subagents sequentially, each using GPT-6.2 Sol (`gpt-6.2-sol`) with high reasoning effort. Use the session’s delegation tool to launch Brainstorm as the first action after reading the recipe. If the tool is absent or a required setting is unsupported, identify the specific limitation. A single-assistant walkthrough is a separate exercise that the caller can request.

Give each agent a fresh context containing the original topic, target length, its role instructions below, and its specified input. Wait for the full handoff before launching the next role. The example is for readers and should be excluded from agent contexts.

### 1. Brainstorm

Generate five distinct story premises in one batch using verbalized sampling. Draw from the less obvious possibilities you might offer for this topic. Give each premise an ID, two sentences describing who wants what and what gets in the way, and a probability below 0.10 estimating how likely you would be to propose that kind of premise. Vary the underlying conflict so the five would lead to different stories. Return all five to the coordinator.

### 2. Selector

Read all five premises. Choose the premise in which the topic creates the most interesting choice for a character. Break ties by choosing the one with the more surprising yet believable consequence. Ignore the probabilities when judging. Return the winning ID and a one-paragraph sketch. Develop the premise by adding a specific pressure, the choice it forces, and what changes afterward. Preserve the detail that drew you to it.

### 3. Writer

Use the original topic and the selected ID and sketch to write a complete first draft within the target length. Give the protagonist a distinctive point of view. Put the decisive moment on the page so the reader can see what the choice costs. Return the title and full draft.

### 4. Iterator

Read the first draft against the original topic. Try replacing the topic with something unrelated. If the same choice and ending would still work, rewrite the decisive scene so that something specific to this topic changes what happens. Make one more editorial judgment of your own about what would most improve the story, and carry it through while preserving the voice. Check the target length. Return only the title and complete second draft.

## Final response

Present the Iterator's title and story directly to the caller.
