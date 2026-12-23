# Unreal agent starter

A bare Unreal Engine 5.9 project that is already set up for the build-and-stream loop with an AI coding agent:
you (or the agent) push to GitHub, [Buildpixel](https://buildpixel.io) compiles and packages the project in the cloud,
[Streampixel](https://streampixel.io) streams the result to a browser, and the agent reads what went wrong and pushes again.

What is in here:

- `Starter.uproject` with the Pixel Streaming 2 plugin enabled and Windows as the target platform.
- `AGENTS.md` and `.claude/skills/streampixel/SKILL.md`: the instructions an agent (Claude Code, Codex, Cursor, …) reads
  in this folder. Written by `streampixel init`; run it again after an update of the command line.
- `CLAUDE.md` pulls `AGENTS.md` in for Claude Code.

## Use it

1. Create a repository from this template on GitHub and clone it.
2. Install the command line: `npm install -g @streampixel/cli` (Node.js 20.3 or later).
3. `streampixel login`: one browser Allow signs you in to Streampixel and Buildpixel.
4. `streampixel build setup --streampixel-project <your Streampixel project id> --wait-for-github`: connects the
   repository to Buildpixel and writes `streampixel.json`. It tells you when a step is yours to do (installing
   Buildpixel's GitHub App on the repository, creating a Buildpixel team).
5. Open the folder with your coding agent and ask for a change. Every push builds; `streampixel build wait latest`
   follows it and hands back the problems with file and line.

Nothing here needs Unreal Engine installed on your own machine: the cloud build does the compiling and packaging.
With Unreal installed on a Windows PC, `streampixel doctor`, `package`, `upload` and `deploy` do the same locally.
