# aRustyDev Platform

Platform consumes independently released Skyaflaum Workers. The Tenjin Dev candidate pairs the published tracking-only Metadata Core with the Gateway bundle tested in the same Worker CI run.

The exact Core version, npm URL and integrity are in [package-lock.json](package-lock.json). The [Dev release manifest](infra/tenjin/dev-release.json) pins the upstream commit, Gateway artifact and per-file digests, Core archive SHA-256, entry points, compatibility date, and D1 migrations. [Worker CI qualification](https://github.com/skyjaflaum/dev/actions/runs/52178040667)

Run `npm ci --ignore-scripts` to install the lockfile-pinned package. Before deployment, verify the Core archive SHA-256 and the Gateway artifact and file digests. Apply the two packaged tracking migrations in order to the isolated Dev D1 database. Keep Core reachable only through the private Gateway binding. Exercise the tracking journey with synthetic credentials and capture hosted OBS-v1 for the exact serving versions.

Deploy through a separately authorized Dev dispatch. Stage and Prod promotion require separate authorization and release evidence.
