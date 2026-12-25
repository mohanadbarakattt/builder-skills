---
name: desktop-eyes
description: Use when you need to see the Windows screen or click through an app that has no API, CLI or MCP. Needs the AI Pet Creator app running.
---

# Let Claude Code see your screen

Run these from the ai-pet-creator folder:

- `node bin/pets.js look` takes a screenshot and prints its path. Read that image to see the screen.
- `node bin/pets.js do "task"` has the pet do a task with the mouse and keyboard, then report back.
- `node bin/pets.js say "text"` makes the pet say something on screen.

Rules:

- Use `look` when you only need to see something. Use `do` only for clicking and typing.
- Write each task in full: the app, the steps and what to report back. The pet does not share your context.
- Risky steps show an Allow or No card. If the answer is no, do not try again.
- Never ask the pet to type passwords or keys, send messages or pay for anything.
