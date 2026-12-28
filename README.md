# aRustyDev Platform

Platform consumes independently released Skyaflaum Workers. The Tenjin Dev candidate pairs the published tracking-only Metadata Core with the Gateway bundle tested in the same Worker CI run.

The exact Core version, npm URL and integrity are in [package-lock.json](package-lock.json). The [Dev release manifest](infra/tenjin/dev-release.json) pins the upstream commit, Gateway artifact and per-file digests, Core archive SHA-256, entry points, compatibility date, and D1 migrations. [Worker CI qualification](https://github.com/skyjaflaum/dev/actions/runs/52178040667)

Run `npm ci --ignore-scripts` to install the lockfile-pinned package. Before deployment, verify the Core archive SHA-256 and the Gateway artifact and file digests. Apply the two packaged tracking migrations in order to the isolated Dev D1 database. Keep Core reachable only through the private Gateway binding. Exercise the tracking journey with synthetic credentials and capture hosted OBS-v1 for the exact serving versions.

The [Stage release manifest](infra/tenjin/stage-release.json) promotes the same Core archive and Gateway bundle from the verified Dev release. Stage uses dedicated private Workers and D1. Use the authorized Stage dispatch to deploy, run the tracking smoke, and capture fresh OBS-v1 for the Stage versions. Prod promotion requires separate authorization and release evidence.

The [Prod canary manifest](infra/tenjin/prod-canary-release.json) pins the verified Stage artifacts for a dedicated private Gateway, Core and D1. Run the smoke through the authorized synthetic caller and capture OBS-v1 for the canary versions. Broader traffic requires separate approval.

The [Tracking pilot manifest](infra/tenjin/tracking-pilot-release.json) pins the same artifacts for one supervised tester using generated data only. Use a separate private Gateway, Core and D1 on Woven. Keep the existing canary's two unbound 404 fallbacks active. After activation, wait at least 60 seconds and require a credential-free 401 through the actual private pilot ingress. Match its native trace to the pinned Gateway version and verify zero Core calls and D1 effects. Independently verify hosted OBS-v1 for both Workers before opening tester forwarding. Stop forwarding at 20 requests, 30 minutes, or any unexpected response, missing telemetry or scope drift. Revoke the pilot credential, dispose the caller, and restore the pilot Gateway and then Core to their verified unbound 404 versions.
