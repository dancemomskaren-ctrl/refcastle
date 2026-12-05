# Contributor smoke tests

Use this guide for manual regression checks before changing discovery, source adapters, the gallery or saved-run handling. These are **expected behaviors**, not a record of passed tests. Use synthetic prompts; public sources may be temporarily unavailable.

## Setup

Use Node.js 22 or newer, run `npm ci`, then `npm run check` from the repository root. Start the built local application with `npm start` and open http://127.0.0.1:4318. Never commit the local .env file. Prefer mocked providers for automated tests. Local Jev discovery needs your own provider key and may consume its allowance; the hosted preview does not use Jev for discovery.

## Manual regression matrix

| Scenario | Procedure | Expected result |
| --- | --- | --- |
| Cancellation | Start discovery with a synthetic prompt, then press Stop while a batch is active. | Previously collected references remain; the cancelled run stops collecting new results. Already-collected thumbnails may finish loading. |
| Run isolation | Stop a run, change the prompt, start another run. | Results and asynchronous callbacks from the previous run do not contaminate the new collection. |
| Source failure | Use a mocked adapter that returns an error, timeout or empty batch. | Available results remain usable; failures are not silently represented as successful retrievals. |
| Duplicate identity | Supply repeated IDs and known URL-size variants in fixture records. | They do not inflate unique reference counts. Unrelated metadata is not assumed to mean visually identical images. |
| Gallery stability | Allow several batches to arrive, then inspect earlier cards. | Earlier positions do not change when more cards arrive. |
| Video lifecycle | Use a video search, switch tabs, return, and open a detail player. | Background playback pauses while hidden or during detail playback; no more than eight previews play concurrently. |
| Saved-run replay | Save a completed search, reopen it and compare its displayed record. | Reopening presents recorded results and timings rather than claiming a new live retrieval. |
| Keyboard and reduced motion | Enable the OS reduced-motion preference; navigate the available controls by keyboard. | Motion preferences are respected and core controls remain reachable. |
| Export privacy | Use synthetic settings and export a saved search. | The exported record excludes provider keys and retains available reference provenance. |

## Reporting a result

Record the commit SHA, browser/OS, local versus hosted environment, commands run, fixture or synthetic prompt, and observed outcome. Report unavailable sources separately from application regressions. Do not include real credentials, raw private search records or restricted media. For security problems, follow [SECURITY.md](../SECURITY.md).

Automated regression tests should reproduce failures with deterministic fixtures wherever possible. Avoid assertions that require an external collection to return a fixed number of results or an external model to choose a particular response.
