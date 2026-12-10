# Fork Plan — AIRI-based AI companion (Windows-first)

Goal: ship a desktop AI companion with a VRM/Live2D avatar, TTS voice, and Windows
computer control, built on [moeru-ai/airi](https://github.com/moeru-ai/airi) (MIT).

Upstream pin: `3f651a6a5` (`main`, `@proj-airi/stage-tamagotchi@0.16.0`).

## What we inherit (do not rebuild)

- **Desktop shell** — `apps/stage-tamagotchi`: Electron via `electron-vite`, multi-window
  (main / chat / settings / spotlight / caption / controls-menu / workspace / beat-sync),
  tray, global shortcuts, auto-update scaffolding.
- **Avatars** — VRM via `packages/stage-ui-three`, Live2D via `packages/stage-ui-live2d`,
  plus MMD/Spine/tachie lanes. Sample `AvatarSample_A/B.vrm` and the Live2D `hiyori`
  models auto-download into `packages/stage-ui/src/assets` on first dev run.
- **Voice** — TTS, ASR, lipsync and audio pipeline across `packages/pipelines-audio`,
  `packages/model-driver-lipsync`, `packages/stage-ui/src/stores/providers/`.
- **Chat + memory** — `packages/stage-ui` stores, `packages/core-agent`, `packages/memory-pgvector`.
- **Desktop control** — `services/computer-use-mcp` with a real policy layer
  (`approvalMode`, `allowApps`/`denyApps`, `allowedBounds`, `maxOperations`, audit session root).

## What is missing for us (the actual work)

1. **No native Windows executor.** `services/computer-use-mcp/src/config.ts#parseExecutor`
   accepts `macos-local | linux-x11 | auv | auv-wayland` and otherwise falls back to
   `dry-run`. On Windows the only real path is `auv`, an external daemon + Windows Runner
   selected via `COMPUTER_USE_EXECUTOR=auv`. There is no in-process Win32 implementation.
2. **Desktop computer-use is macOS-first.** `docs/desktop-lane-status.md` states the lane
   direction as "macOS only". Treat Windows behaviour as unproven until measured.
3. **Persona/voice defaults** are generic; we want a specific character, voice and long-term
   memory behaviour out of the box.

## Branch and upstream policy

This is the part that determines whether the fork survives six months.

- `main` is a **read-only mirror of upstream**. Never commit to it.
- All work lands on `dev` and feature branches cut from `dev`.
- `origin` = our fork, `upstream` = `moeru-ai/airi`.
- Sync weekly; keep `dev` rebased so upstream merges stay trivial.

```powershell
git remote rename origin upstream
git remote add origin <our fork url>
git fetch upstream
git switch -c dev
```

Weekly sync:

```powershell
git fetch upstream
git switch main && git merge --ff-only upstream/main
git switch dev && git rebase main
```

Rules that keep rebases cheap:

- Touch upstream files as little as possible; prefer new files in existing folders.
- Keep custom code in clearly-owned paths (see map below) so conflicts are rare.
- Do not reformat or "fix" upstream code in passing.
- One upstream-facing change per commit, so it can be cherry-picked or upstreamed.

## Where our work lands

| Change | Path |
| --- | --- |
| Windows executor | `services/computer-use-mcp/src/executors/win32-local.ts` (new) + one branch in `config.ts` |
| Windows policy defaults | `services/computer-use-mcp/src/config.ts` |
| Character / persona defaults | `packages/stage-ui/src/stores/` + `apps/stage-tamagotchi/src/renderer/` |
| Voice defaults | `packages/stage-ui/src/stores/providers/` |
| Windows packaging / brand | `apps/stage-tamagotchi/electron-builder` config, `build/` |
| Desktop UX | `apps/stage-tamagotchi/src/renderer/pages/`, `layouts/` |

Upstream conventions are documented in `AGENTS.md` — read it before any commit. UI work
must follow `.agents/skills/enforce-rules-for-ui-motion/SKILL.md`; architecture decisions go
in `docs/ai/adr/`.

## Windows dev environment (verified on this machine)

- Node 26.15.0, git 2.56.1, git-lfs 3.8.1, Rust 1.100.1, ~230 GB free.
- pnpm **11.24.0** is required (`packageManager` field). A global pnpm 12 is fine — it
  self-switches. Installed at `C:\Users\mcqz\AppData\Roaming\npm\pnpm.cmd`.
- **Trap:** a stale nvm-windows symlink dir `C:\Users\mcqz\scoop\persist\nvm\.nodejs`
  (contains `node.exe`, `pnpm.exe`) sits on `PATH` and breaks `pnpm exec` inside lifecycle
  scripts with "No active Node.js version is configured". Strip it for any pnpm command:

```powershell
$env:PATH = ($env:PATH -split ';' | Where-Object { $_ -and $_ -notmatch 'scoop\\persist\\nvm' }) -join ';'
```

- Root `postinstall` runs `simple-git-hooks` + `build:packages` (turbo, ~40 packages). If
  it fails, run `pnpm run build:packages` directly; workspace `dist/` outputs are required
  by `server-runtime`, `computer-use-mcp` and `cap-vite` bins.

## Milestones

| # | Slice | Done when |
| --- | --- | --- |
| M0 | Baseline: fork cloned, deps installed, packages built, desktop app runs | window opens with a VRM avatar and chat UI |
| M1 | Configure a provider + voice; confirm end-to-end reply with speech | she answers out loud, lips move |
| M2 | Windows executor: in-process Win32 observation + input, replacing the AUV daemon dependency | "what is my battery?" and "open notepad" work without AUV |
| M3 | Policy hardening for Windows: approval gate, path/app allowlists, audit log | destructive actions always prompt; log replayable |
| M4 | Character: persona, default voice, memory behaviour, branding | a fresh install feels like our character |
| M5 | Packaging: Windows installer, code signing, auto-update | someone else can install and run it |

## Risks

- **Upstream velocity.** 5k+ commits; the desktop overlay lane is under active work and
  `docs/desktop-lane-status.md` will go stale. Re-check before building on overlay internals.
- **AUV dependency.** If `auv` is the only Windows path today, decide early between shipping
  the daemon or writing the executor ourselves. Pin it, do not assume it stays stable.
- **Model licensing.** Sample VRM/Live2D assets are for development only. Verify the licence
  of any character shipped to users.
- **Native deps on Windows.** `isolated-vm`, `electron-native-backdrop` and other modules
  compile locally; CI must build on `windows-latest` or you will ship a broken installer.
