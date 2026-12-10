# Fork plan — AI companion (AIRI base, Windows-first)

Ship a desktop AI companion: avatar (VRM/Live2D), speech in and out, and Windows computer
control. Built on [moeru-ai/airi](https://github.com/moeru-ai/airi) (MIT).

Upstream pin: `3f651a6a5` — `main`, `@proj-airi/stage-tamagotchi@0.16.0`.

**Status 2026-12-10:** M0 complete. The desktop app builds and runs on this machine with a
rendering Live2D avatar, tray icon and live renderer. Next blocking decision is the voice.

## What we inherit (do not rebuild)

- **Desktop shell** — `apps/stage-tamagotchi`: Electron via `electron-vite`, eight windows
  (main / chat / settings / spotlight / caption / controls-menu / workspace / beat-sync),
  tray, global shortcuts, auto-update scaffolding.
- **Avatars** — VRM via `packages/stage-ui-three`, Live2D via `packages/stage-ui-live2d`,
  plus MMD / Spine / tachie lanes. Sample `AvatarSample_A/B.vrm` and Live2D `hiyori`
  auto-download into `packages/stage-ui/src/assets` on first dev run.
- **Voice** — ~60 provider definitions in `packages/provider-inference/src/providers/`
  (cloud + local), audio pipeline in `packages/pipelines-audio`, mouth shapes in
  `packages/model-driver-lipsync`.
- **Chat + memory** — `packages/stage-ui` stores, `packages/core-agent`,
  `packages/memory-pgvector`.
- **Desktop control** — `services/computer-use-mcp` with a real policy layer
  (`approvalMode`, `allowApps`/`denyApps`, `allowedBounds`, `maxOperations`, audit root).

Lipsync is amplitude- and vowel-driven (`packages/model-driver-lipsync/src/shared/wlipsync/`),
so it works with any TTS output. Voice choice is not constrained by the avatar.

## The gap we must close

1. **No native Windows executor.** `services/computer-use-mcp/src/config.ts#parseExecutor`
   accepts `macos-local | linux-x11 | auv | auv-wayland` and silently falls back to
   `dry-run` for anything else. On Windows the only real path is `auv` — an external daemon
   plus Windows Runner, selected with `COMPUTER_USE_EXECUTOR=auv`. There is no in-process
   Win32 implementation.
2. **The desktop lane is macOS-first.** `docs/desktop-lane-status.md` states the direction as
   "macOS only". Treat every Windows behaviour as unproven until measured.
3. **Persona, voice and memory defaults are generic.** A fresh install must feel like a
   specific character, not a framework demo.

## Stack decisions

| Layer | Choice | Rationale | Status |
| --- | --- | --- | --- |
| Brain | **Ollama** (`localhost:11434/v1/`) | Already installed and running here; zero cost, offline, no key | decided |
| Brain model | Q4_K_M 12–14B daily; keep the 27B IQ2 as fallback | 27B at IQ2_M is the most lossy quant tier — slow and mushy for spoken chat on 16 GB | to pull |
| Voice out | **ElevenLabs** `eleven_multilingual_v2`, or **Microsoft/Azure Speech** `pl-PL` | The character speaks **Polish**. ElevenLabs lists `pl` among its 29 languages and carries the most character; Azure has the cheapest reliable `pl-PL` neural voices | **open — pick one** |
| Voice in | **Whisper via OpenAI-compatible transcription, or Azure** | Sherpaw ships `zh`/`en` models only, so it cannot hear Polish. Voice input needs Polish-capable ASR, or none at all | **changed** |
| Avatar | Live2D `hiyori` for dev, VRM for ship | Live2D is fastest to iterate; VRM gives full 3D presence | decided |

Rejected: cloud LLM as the default (couples a companion that runs all day to a billing
account); AivisSpeech and VOICEVOX (Japanese voices only — no use for Polish); IndexTTS
(needs a vLLM server, and there is no WSL on this machine). The honest offline route for
Polish is **Piper** `pl_PL` behind an OpenAI-compatible TTS endpoint, reached through the
`openai-compatible-audio-speech` provider.

## Machine baseline (verified 2026-12-10)

| | |
| --- | --- |
| CPU / GPU | RTX 5060 Ti, **16 311 MiB** VRAM, driver 621.24 |
| Node / pnpm | 26.15.0 / 11.24.0 (repo-pinned; global 12 self-switches) |
| Ollama | 0.40.21 running, one model: `Qwen3.8-27B-Heretic-Abliterated-Uncensored:IQ2_M` (10 GB) |
| Absent | VOICEVOX, AivisSpeech, LM Studio, WSL, Docker |

`Win32_VideoController.AdapterRAM` reports 4 GB on this card — 32-bit overflow. Trust
`nvidia-smi`.

## Branch and upstream policy

This decides whether the fork survives six months.

- `main` is a **read-only mirror of upstream**. Never commit to it.
- All work lands on `companion`; features branch from `companion`.
- `origin` = `macieqzz/airi`, `upstream` = `moeru-ai/airi`.
- Sync weekly; rebase `companion` so upstream merges stay trivial.
- GitHub refuses a branch named `dev` on this fork with `directory file conflict`, while the
  same commit pushes fine as `companion`. Do not rename it back.

```powershell
# one-time (done)
git remote rename origin upstream
gh repo fork moeru-ai/airi --clone=false     # created macieqzz/airi
git remote add origin https://github.com/macieqzz/airi.git
git push -u origin companion

# weekly
git fetch upstream
git switch main && git merge --ff-only upstream/main
git switch companion && git rebase main
```

Rules that keep rebases cheap:

- Touch upstream files as little as possible; prefer new files in existing folders.
- Do not reformat or "fix" upstream code in passing.
- One upstream-facing change per commit, so it can be cherry-picked or offered upstream.

## Where our work lands

| Change | Path |
| --- | --- |
| Windows executor | `services/computer-use-mcp/src/executors/win32-local.ts` (new) + one branch in `config.ts` |
| Windows policy defaults | `services/computer-use-mcp/src/config.ts` |
| Character / persona | `packages/stage-ui/src/stores/` + `apps/stage-tamagotchi/src/renderer/` |
| Voice defaults | `packages/stage-ui/src/stores/providers/` |
| Windows packaging / brand | `apps/stage-tamagotchi` builder config, `build/` |
| Desktop UX | `apps/stage-tamagotchi/src/renderer/pages/`, `layouts/` |

`AGENTS.md` holds upstream conventions — read it before committing. UI work follows
`.agents/skills/enforce-rules-for-ui-motion/SKILL.md`. Decisions go in `docs/ai/adr/`.

## Windows dev environment

Two traps, both verified here.

**1. A stale nvm shim poisons `PATH`.** `C:\Users\mcqz\scoop\persist\nvm\.nodejs` holds
dangling `node.exe` / `pnpm.exe` shims, so any child process (pnpm lifecycle scripts, git
hooks) dies with *"No active Node.js version is configured"*. Strip it per shell:

```powershell
$env:PATH = ($env:PATH -split ';' | Where-Object { $_ -and $_ -notmatch 'scoop\\persist\\nvm' }) -join ';'
```

Permanently: drop that directory from the user `PATH`, or `nvm use 26.15.0`.

**2. `postinstall` must succeed or the app breaks at runtime.** It runs `simple-git-hooks`
plus `build:packages` (turbo, 40 projects). The `server-runtime`, `computer-use-mcp` and
`cap-vite` bins ship `dist/` that the app needs. If install fails, run
`pnpm run build:packages` directly and confirm 40/40 tasks.

Desktop app:

```powershell
cd C:\Users\mcqz\src\airi
pnpm run dev:tamagotchi     # install-electron && electron-vite dev  (dev mode, HMR, 5173)
pnpm -F @proj-airi/stage-tamagotchi start   # production bundle, no dev server
```

Dev mode serves the renderer from `http://localhost:5173`; first launch may 404
`pages/index.vue` while Vite's optimizer runs — relaunch once. `start` runs
`electron-vite preview`, which **rebuilds and then loads `out/bundle/renderer/index.html`
from disk** — no Vite server, no HMR, no DevTools, no port 5173. Takes ~45s to come up
because the rebuild runs first. For an installable `AIRI Setup.exe`, use `pnpm run build:win`.

## Milestones

| # | Slice | Done when |
| --- | --- | --- |
| **M0** | Baseline build | window opens, Live2D avatar renders, tray live — **done 2026-12-10** |
| M1 | Voice loop | she answers out loud and her mouth moves, using Ollama + the chosen TTS |
| M2 | Windows executor | "what's my battery?" and "open notepad" work with no AUV daemon |
| M3 | Policy hardening | destructive actions always prompt; audit log is replayable |
| M4 | Character | fresh install has our persona, voice, memory behaviour, branding |
| M5 | Packaging | a stranger installs the Windows build and it updates itself |

M1 steps: Settings → Providers → Ollama (default URL already correct) → pick model →
add TTS provider → set it as the speech provider → send a message and confirm audio plus
mouth movement. Then swap in a Q4_K_M model and compare latency.

## Out of scope (for now)

Mobile (`apps/stage-pocket`), web (`apps/stage-web`), the MMD/Spine/tachie avatar lanes,
Steam distribution, hosted auth. All inherited; none are on the critical path.

## Risks

- **Upstream velocity.** 5k+ commits and an active desktop-overlay lane;
  `docs/desktop-lane-status.md` will go stale. Re-read before building on overlay internals.
- **AUV dependency.** If `auv` is the only Windows path today, decide early: ship the daemon
  or write the executor. Pin it; assume nothing about its stability.
- **Quantisation trap.** The installed 27B is 2-bit. Judge the product on a Q4 model, or
  latency and coherence will both mislead.
- **Asset licensing.** Sample VRM/Live2D assets are dev-only. Verify the licence of any
  character shipped to users.
- **Native deps.** `isolated-vm`, `electron-native-backdrop` and friends compile locally; CI
  must build on `windows-latest` or the installer ships broken.
