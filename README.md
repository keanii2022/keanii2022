### Hi, I'm Keani

I build AI agents that are safe to trust with real actions. Each agent gets a narrow job, plain code sets the hard limits, a person signs off on the risky calls, and tests prove the limits hold.

I build mostly with Claude Code. Every project here has a `CLAUDE.md` with the rules it works under. Software engineering bootcamp grad (2022).

Looking for AI engineering roles in agent evals, AI solutions, and automation.

**Pinned projects**

- **[approval-desk](https://github.com/keanii2022/approval-desk)**: a refund helper for a made-up shop. The AI reads the customer's email and fills in a form, then 14 rules in code decide if it gets paid, blocked or sent to a person. Built with Next.js, TypeScript and SQLite. I had other AIs try to trick it into wrong refunds, then added rules for the holes they found. [Try it live](https://approval-desk-g3lz.onrender.com).
- **[content-pipeline](https://github.com/keanii2022/content-pipeline)**: three AI agents turn a clip into a finished short video, and a person approves at five points, including every publish. One test fails if an agent's instructions drift from the rules the code enforces.
- **[build-board](https://github.com/keanii2022/build-board)**: a desktop board that tracks my projects' build plans, with an MCP server so Claude Code reads the same board.
- **[agent-hub](https://github.com/keanii2022/agent-hub)**: a pixel-art village on my desktop where each project is a house. I click one to chat with the agents working on it, and I can approve what they ask for there or on my phone. Built in TypeScript on top of Claude Code, with my own MCP server handling the approvals. If I don't answer in 15 minutes, it counts as a no.
- **[yeti-survival](https://github.com/keanii2022/yeti-survival)**: a 3D browser game built one planned step at a time, with a family playtest after each step. 321 tests, [playable here](https://keanii2022.github.io/yeti-survival/).
- **[Box Cutter SF](https://boxcuttersf.com)**: my small-business service. It has a 3D homepage built with three.js, free tools for owners, and a customer portal in English and Spanish built with Next.js, TypeScript and Supabase. Jack, the assistant, reads the owner's Gmail and QuickBooks and drafts replies, and sends nothing without their OK. The code is private.
