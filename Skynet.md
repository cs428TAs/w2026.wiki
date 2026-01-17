# Skynet
## Pitch

Agentic AI systems are capable of generating code and with [tool calling](https://blog.cloudflare.com/code-mode/#anatomy-of-a-tool-call) are also capable of executing code. Therefore, it stands to reason that an agentic system should be able to extend its own functionality by modifying its own code and executing self-injected code. 

## Summary of features (tentative)

This project would explore how to build AI agents that autonomously update themselves to adapt to a user's needs. I took a stab at a similar project [here](https://github.com/kennionblack/prompt-engineering/tree/main/skynet).

- Session persistence (e.g. storing and loading code written across multiple interactions)
- Containerized code execution environments
- Agent orchestration layer managing handoff/async execution of different specialized subagents
- Web and command line interface


