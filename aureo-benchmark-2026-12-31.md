# Aureo Browser — Benchmark Results

**Version tested:** v1.8.3 (unpublished build, run from source — nothing was released)
**Date:** 31 December 2026
**Where:** Linux VM (AMD EPYC, 4 vCPU, 8 GB RAM, virtual display/Xvfb, GPU disabled) — **not** your Windows laptop. Your laptop (i7-2620M, 12 GB) will give different numbers, almost certainly slower startup. Windows numbers and the real Cookie-Editor test are still pending.

## Results

| Test | Aureo v1.8.3 | Headless Chromium 161 (reference only) |
|---|---|---|
| Cold startup, fresh profile (median of 5) | **766 ms** (runs: 862, 873, 748, 766, 677) | 95 ms — *not comparable, see note* |
| Memory, idle 1 tab (new-tab / blank) | **290 MB** | 160 MB |
| Memory, 1 tab (local page) | **313 MB** | 173 MB |
| Memory, 5 tabs (local pages) | **381 MB** | 242 MB |
| Memory, 10 tabs (local pages) | **468 MB** | 328 MB |
| Memory after closing 10 → 5 tabs | **372 MB** (memory is released) | — |
| Cost per extra tab | **~17 MB/tab** | ~17 MB/tab |
| Tab open → page loaded (local page) | **61–184 ms**, median ~151 ms (10 opens) | — |
| Tab close | **~180 ms**, of which 170 ms is the closing animation by design | — |
| Ad-block check speed | **~647,000 checks/sec** (default), **~496,000/sec** with tracker shield on | — |
| Ad-block sample correctness | **17/17** test URLs classified as expected | — |
| Installer size | **121.9 MB** (v1.8.2 installer, measured on disk; v1.8.3 not packaged) | — |
| App code size | 1.2 MB (the rest of the installer is the Electron/Chromium runtime) | — |

## How to read this

- **Per-tab memory is the same as Chromium's** (~17 MB per simple page tab). Aureo's extra ~130–140 MB is fixed overhead: the Electron runtime plus Aureo's own UI process. It does not grow per tab.
- **Startup under a second** on this VM with a fresh profile, to the new-tab page being ready. A second batch of 5 runs earlier gave a 739 ms median, so the number is repeatable here. Expect slower on the laptop, especially first launch after boot.
- **Ad-block speed confirms the earlier partial number** (~497,871/sec before; ~496,000/sec now with tracker shield on). Honest caveat: the rule list is small (30 blocked hosts + patterns), nothing like Brave/uBlock's lists — so this measures check speed, not blocking coverage.
- **The Chromium column is a headless shell** (no window, no browser UI) because the desktop Chrome build in this VM refuses to launch standalone. Its 95 ms startup and lower memory are therefore **not** Chrome/Brave desktop numbers — it's only a rough floor for what the engine alone costs. No Brave/Chrome desktop figures are claimed.

## Method

- Aureo run from a scratch copy of `~/workspace/aureo-browser/` (v1.8.3) with Electron 45.8.2 under Xvfb, `--no-sandbox --disable-gpu`, fresh profile directory for every startup run. Startup = process spawn → renderer `readyState: complete` with tab UI present, measured over the DevTools protocol.
- Memory = sum of PSS (proportional set size, so shared pages aren't double-counted) across the whole process tree, median of 3 samples 1s apart after settling.
- Tabs opened the app's own `openTab()` on identical local test pages (14.5 KB HTML article, no network), so there's no internet variance. Real websites will use more memory per tab.
- Ad-block: `shouldBlock()` from `src/adblock.js`, 100,000 checks over a mixed set of 20 realistic URLs, 3 rounds, median reported. Correctness samples include ad hosts, YouTube ad endpoints, the video stream URL (must **not** be blocked), normal sites, tracker mode, and blocker-off mode.

## Still untested (needs your laptop)

- Real Windows startup time and memory on the i7-2620M.
- Cookie-Editor extension actually working in the installed build.
- Real websites (YouTube, Facebook) memory and ad-skip behaviour.
- v1.8.3 as an installed app — this test ran it from source; nothing was published or released.
