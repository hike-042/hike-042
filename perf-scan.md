# Performance scan (2026-12-25)

One project found. No project files changed; this report is the only new file.

| Rank | Project | Metric | Current (5 runs) | Bottleneck | Expected gain | Effort | Risk |
|---|---|---|---|---|---|---|---|
| 1 | hike-042 (GitHub profile README) | Load time, until all images are shown | **1,242 ms median**, 905–3,021 ms | `streak-stats.demolab.com` card, 847–1,221 ms, last to finish in 4 of 5 runs | About 0.5 s off a typical load (estimate) | Low | Low |

**Verdict: borderline skip.** Text shows without waiting for images, and half a second on badges is hard to notice.
The broken activity graph below is more visible than any speed problem.

## Project facts

- **Stack:** Markdown, SVGs, 4 scheduled GitHub Actions workflows. No application code.
- **How to run:** nothing to build or start; GitHub renders `README.md`.
- **Tests:** none.
- **Git:** clean before the scan, level with `origin/main` at `14b1752`.

## Runs

| Run | Time | Last image to finish |
|---|---|---|
| 1 | 3,021 ms | gitskins hero, 2,944 ms (not in its CDN cache) |
| 2 | 1,025 ms | streak-stats, 958 ms |
| 3 | 1,276 ms | streak-stats, 1,221 ms |
| 4 | 1,242 ms | streak-stats, 1,180 ms |
| 5 | 905 ms* | streak-stats, 847 ms |

*Both capsule-render banners failed in run 5, so it had less to draw.

## Profiler proof (Chromium trace and resource timings)

- **Waiting on the network dominates.** Images are requested together, so the slowest one sets the finish time.
- **streak-stats is not edge-cached.** It returned `cf-cache-status: DYNAMIC` every time. The next slowest image in runs 2–5 took 470–742 ms, which is where the 0.5 s estimate comes from.
- **gitskins is slow only when uncached.** Its 6 cards took 1,855–2,944 ms uncached (run 1) and 80–463 ms cached.
- **Your own SVGs are fine: skip.** The 5 repo-hosted images alone load in 162 ms median (154–460 ms, 5 runs). `metrics.svg` is 192 KB but about 11 KB compressed.

## Broken, not slow

- **Activity graph is dead.** `github-readme-activity-graph.vercel.app` returns `402 DEPLOYMENT_DISABLED` on every request, so its image cannot load.
- **capsule-render is intermittent.** Header and footer failed in 1 of 5 runs; 3 later requests succeeded. Cause unknown.

## Limits

- Measured from a cloud container, not from India or a phone.
- github.com's page is blocked here, so the README's HTML was loaded in a bare page straight from the image hosts. Visitors get third-party images through GitHub's image proxy, whose caching can make real times differ.
- The profile-view counter (`komarev.com`) was excluded to avoid inflating it.
- Light mode, 1280x900, fresh browser each run. CDN caches were not cleared between runs.
