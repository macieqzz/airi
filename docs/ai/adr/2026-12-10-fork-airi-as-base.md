# Fork AIRI as the base instead of writing the companion from scratch

Status: accepted

## Context

The product needs a desktop window with a character rendered on it, speech in both
directions, conversation memory, and control of the Windows desktop. Those are four
unrelated hard problems before any character work starts.

AIRI already carries all four: an Electron desktop shell with eight windows and a tray
(`apps/stage-tamagotchi`), avatar renderers for VRM and Live2D (`packages/stage-ui-three`,
`packages/stage-ui-live2d`), roughly sixty cloud and local provider definitions
(`packages/provider-inference`), and a computer-use MCP service with a policy layer
(`services/computer-use-mcp`). It is MIT licensed and TypeScript throughout.

Building from scratch means writing avatar loaders, an audio pipeline with lipsync, provider
integrations and an Electron packaging pipeline first, and reaching a character demo months
later. A Live2D-only shell would be lighter but still leaves voice, memory and desktop
control manual. A commercial character SDK would remove the control we want over the
character and the desktop loop.

## Decision

Fork `moeru-ai/airi`, pinned at `3f651a6a5`, and change it rather than wrap it.

- `main` stays a read-only mirror of upstream; `dev` carries our work and is rebased weekly.
- We accept the inherited stack — Vue, Electron, pnpm 11.24, Node 26 — including its
  constraints, instead of porting it to a preferred stack.
- The computer-use policy layer is inherited and extended, not replaced. Only the missing
  Windows executor is ours to write.

## Consequences

- We owe upstream a weekly rebase. Keeping our diffs small and confined to new files is a
  standing cost of this decision, not a one-off task.
- Desktop computer-use is macOS-first upstream, so Windows support is our work and cannot be
  assumed to arrive from upstream.
- The build environment carries two Windows-specific traps (a stale nvm shim on `PATH`, and a
  `postinstall` that must build 40 workspace packages). Both are documented in `FORK.md` and
  must be reproduced in CI.
- Because the base is MIT, we can ship commercially as long as the upstream copyright and
  licence notice are retained.
- A Windows executor written here is a plausible upstream contribution, which is the cheapest
  way to keep a diverging file small.
