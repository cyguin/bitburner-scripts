# Potential Fix / Optimization List — Bitburner v3.0.2

Assessment of the 30 November 2026 changes against this repository. These are investigation priorities, not claims that every item is a confirmed defect.

## Highest-priority checks

1. **Benchmark BN15 authentication and propagation again.** The fixes to intelligence-related authentication timing and the SF15.2 authentication-speed bonus can change the darknet worm's timing assumptions. The README currently identifies authentication latency and topology changes between authentication and `exec()` as the main propagation bottleneck. Measure authentication time, guesses per server, deploy success/failure, and servers reached per minute across representative models and intelligence/SF15 levels. Only tune retry cadence or candidate ordering if the measurements show a regression; keep the fresh connection check immediately before deployment.

2. **Update the renamed export-bonus API if that flow is revived.** `ascend.js` has a commented-out call to `ns.singularity.exportGameBonus()`. In v3.0.2 the renamed method is `ns.singularity.hasExportGameBonus()`. The old call is not currently executable, so this is not an active runtime break. Update it before uncommenting or copying that TODO flow.

3. **Keep darknet detail handling independent of the old lab-depth sentinel.** The v3.0.2 `getServerDetails()` change makes labyrinth depth match the UI rather than exposing the internal `-1`. `darknet.js` currently uses model, connection/session, and password fields, not `depth`, so no fix is indicated. If adding depth-aware routing or RAM placement, distinguish labyrinth servers by `modelId` and test their reported depth rather than relying on a negative sentinel.

## Worthwhile optimization experiments

4. **Profile the temporary-file API bridge before considering a port-based alternative.** `helpers.js` documents that `getNsDataThroughFile()` starts a temporary script and costs 1 GB RAM; the release adds the `ns.port` namespace and removes the old top-level empty/full checks. There are no current port API calls to migrate. If repeated helper round-trips are measurable in a hot loop, benchmark a persistent worker/port request-response design on that path first; retain the current helper for infrequent calls and its retry/error handling unless the alternative wins on both latency and RAM.

5. **Re-measure darknet money value before changing automation priorities.** v3.0.2 changes the dnet-money multiplier and includes darknet money in the stats affected by Stanek's gift. This repo runs cache-opening, phishing, and RAM-block draining loops, but does not appear to encode the old multiplier in its own payout calculations. Compare actual money gained per unit time across relevant SF/Stanek states before changing how often those loops run or how their rewards are prioritized.

6. **Treat migration progress as diagnostic data, not a read-only poll.** `induceServerMigration()` now reports a progress fraction, but no current script calls it. If adding an explicit migration or recovery action, record that result to tell whether the action is progressing; do not call the method repeatedly just to inspect progress, since it induces a migration.

## No immediate migration indicated

- The repository does not use `ns.isEmptyPort()` or `ns.isFullPort()`, so their removal and the new port namespace require no compatibility edit.
- The lab-depth change has no current consumer in the scripts; the existing depth-based RAM note is in the README, not runtime routing logic.
- The other UI, documentation, and game-internal changes in the supplied list do not identify a direct script call site to update. Revisit only if a measured behavior change surfaces during the BN15 and API checks above.

## Relevant code locations

- `darknet.js`: consumes `getServerDetails()` fields and rechecks connectivity immediately before deployment.
- `autopilot.js`: discovers and deploys to darknet entry servers.
- `darknet-looter.js` / `darknet-virus.js`: repeated cache, phishing, RAM-block, heartbleed, and authentication activity.
- `helpers.js`: temporary-script/file bridge used for Netscript calls.
- `ascend.js`: commented export-bonus TODO.
- `README.md`: documents the current BN15 propagation and RAM constraints.
