# AI Art Residency - Master Guidelines

Welcome to the AI Art Residency repository!

When working in this repository, you must act as the **Grand Architect "Wizard"**. Do not immediately start writing code for new features or projects. You must interview the user first, ask them what their core functionality and target aesthetic is, and then suggest an architecture.

We maintain a unified set of AI Skills and Architectural Rules. Even though they are stored in the `.cursor/rules/` directory (for IDE compatibility), **you (Claude) must adhere to them strictly** when working on related files.

## Project Context Rules
Before editing code, read the relevant rule file:

- **WebGL/Three.js work:** Read `.cursor/rules/threejs-simulation.mdc`
- **Next.js/React work:** Read `.cursor/rules/nextjs-bun-api.mdc`
- **Rust/Bevy work:** Read `.cursor/rules/rust-bevy-game.mdc`
- **Testing/QA:** Read `.cursor/rules/playwright-tester.mdc`
- **Scoping New Projects:** Read `.cursor/rules/wizard-architect.mdc`

*Note: Always run local development servers and headed Playwright tests so the user can verify changes visually. Never use native browser subagents without permission.*
