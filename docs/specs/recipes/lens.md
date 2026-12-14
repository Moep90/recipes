# Lens

Covers: the recipe `lens`.

For every recipe: [recipe-format.md](../recipe-format.md), [sources.md](../sources.md), [proof.md](../proof.md) and [security.md](../security.md).

Named here, defined in other files:

- [included-recipes.md](../included-recipes.md): RCP-47, RCP-51
- [recipe-format.md](../recipe-format.md): RCP-40, RCP-261, RCP-262
- [security.md](../security.md): RCP-18, RCP-19
- [sources.md](../sources.md): DEC-10, DEC-11

Lens, BerriAI/lens, records the traces of AI agents and the calls of a LiteLLM gateway, shows them in a web UI and investigates failures. Agents send OTLP traces to it, a gateway sends spend logs, and the API and the UI share port 4318. Lens keeps everything in ClickHouse, and it needs a Keeper there. BerriAI/lens is MIT, except its directory `enterprise/`. It publishes the Helm chart `oci://ghcr.io/berriai/charts/lens` and the image `ghcr.io/berriai/lens`. The chart 0.5.0 is `sha256:cf74775db2fe7d9bb5c3e6f1ebc7789bbee101b140dfe02c9f870debd57bf33d` and pulls without credentials. Its `appVersion` is 0.5.0, whose image tag is an index for amd64 and arm64, `sha256:b9c572dbec3d293c46cbec0d0d968125d63e0cda2cabc254e56d405c805c9496`, built from the commit `cf002c7db96ae4eca1542cf26fee7b083d8d3859` of its label `org.opencontainers.image.revision`. BerriAI/lens had released 0.9.0 on 2026-12-03, so the pin is not the newest release, and Renovate moves it.

DEC-481: `lens` is a chart recipe on `oci://ghcr.io/berriai/charts/lens:0.5.0` (DEC-10). The project ships a chart that it publishes with the image, so the recipe is not designed on the image (DEC-11). The compose file `deploy/lens/compose.yaml` of the same release is no source either, because its service `credentials` has `network_mode: none` and bind-mounts the directory `.`, which Compose sources stop on. The chart's ClickHouse is a template of Lens's own chart and renders as the StatefulSet `lens-clickhouse`. The recipe does not take it. It sets the chart's `clickhouseSecret` in `tests/values.yaml`, which suppresses the bundled ClickHouse and its init container `wait-for-clickhouse` and makes the chart read `CLICKHOUSE_URL` from a Secret. The recipe `clickhouse` runs the server instead (DEC-482).

DEC-482: `lens` includes the recipes `clickhouse` and `clickhouse.keeper` in its `init.yml`, as `nextcloud` includes `postgresql` and `valkey` (Included recipes). Lens does not start without ClickHouse, so the include is no option, unlike `postgresql` of `litellm`, which LiteLLM can run without. The recipe reads `CLICKHOUSE_URL` from the key `url` of the Secret `clickhouse` and `CLICKHOUSE_DATABASE` from `applications.clickhouse.database`. A parent may not write the parameters of an included recipe (RCP-18), so a target sets `applications.clickhouse.user`, `database` and `password` and the README names them (RCP-51). `lens` includes the option `keeper` as well, because Lens creates KeeperMap tables at its start. On a server without a configured KeeperMap it stops with `StateStorage(StateFailed { status: 400, code: Some(36) })`, as the README of the chart documents. The recipe `lens` writes nothing into the component `clickhouse`, which RCP-18 forbids as well. Lens has no init container that waits for ClickHouse. The pod restarts until ClickHouse answers, as the chart's README describes for an external ClickHouse. An external ClickHouse through `clickhouseSecret` of the chart is not part of the recipe. Without the include there is no object to prove it with.

DEC-483: `lens` requires `applications.lens.public_url`, `applications.lens.admin_token`, `applications.lens.gateway_secret` and `applications.lens.service_token`. The chart generates the three secrets at install with `randAlphaNum 64` and `lookup`, which a recipe cannot do. The gateway needs the same values as LiteLLM's `LENS_GATEWAY_SECRET` and `LITELLM_LENS_SERVICE_TOKEN`, and the administrator needs the token, so the recipe takes them from the target as refs and renders the Secrets `lens-admin`, `lens-gateway` and `lens-service` with the keys of the chart. Lens refuses a token of fewer than 32 characters. It stopped with `setup token must contain at least 32 characters` in a first run of the smoke test, and the chart's README asks for 32 for the other two. `public_url` is `LENS_PUBLIC_URL` and, as in the chart, `LITELLM_LENS_PUBLIC_URL`. The chart's default is `http://localhost:4318`, which no pod's browser reaches. The recipe renders the chart's gateway variables, as `gateway.enabled: true` does. An option `gateway` with those two variables and two Secrets was considered. The chart lists them before `CLICKHOUSE_URL`, and a class that an option adds would append them after it. `check` reports a different order of `env` as a difference outside its classes. A Lens without a gateway sets two arbitrary values of 32 characters.

DEC-484: `lens` runs as UID, GID and `fsGroup` 65532 under `security_profile: restricted` with a read-only root filesystem and the memory-backed `emptyDir` `tmp` of 1Gi at `/tmp`, with the probes, the resources and the Service port `otlp` of the chart. 65532 is the user `nonroot` of the image, which the chart sets as well. The recipe sets neither `command` nor `args`, so the image's entrypoint `/usr/local/bin/node /app/agent-chat/dist/supervisor.js` runs. A target sets `components.lens.command` and `components.lens.args` to start Lens differently, such as after a wait for the gateway, and `components.lens.env` for the variables the chart does not set, such as `LENS_GATEWAY_URL`.

- RCP-568: `lens` MUST render the Deployment `lens` and the Service `lens` as the chart of its `Source` line does with `tests/values.yaml`, with the Service port `otlp` 4318, UID, GID and `fsGroup` 65532 and the read-only root filesystem with the `emptyDir` at `/tmp` (DEC-484).

  - Test: `check lens --level renders`; CI `check` job
  - Since: #214

- RCP-569: `lens` MUST set `CLICKHOUSE_URL` from the key `url` of the Secret `clickhouse` and `CLICKHOUSE_DATABASE` from `applications.clickhouse.database`. It MUST set `LENS_PUBLIC_URL` and `LITELLM_LENS_PUBLIC_URL` from `applications.lens.public_url`, and `LENS_ADMIN_TOKEN`, `LENS_GATEWAY_SECRET` and `LITELLM_LENS_SERVICE_TOKEN` from the Secrets `lens-admin`, `lens-gateway` and `lens-service`, whose values are `applications.lens.admin_token`, `applications.lens.gateway_secret` and `applications.lens.service_token`. It MUST leave the four parameters unset (DEC-483).

  The compile stops with `Interpolation key ... not found` until the target sets each parameter, the three secrets as refs (RCP-19, RCP-40).

  - Test: `check lens --level renders`; `check lint` (RCP-262)
  - Since: #214

- RCP-570: `lens` MUST include `recipes.clickhouse` and `recipes.clickhouse.keeper`, and its README MUST name `applications.clickhouse.user`, `applications.clickhouse.database` and `applications.clickhouse.password` as required parameters (RCP-51, DEC-482).

  - Test: `check lint` (RCP-47, RCP-261); CI `check` job, report lines `included clickhouse`
  - Since: #214

- RCP-571: `lens` MUST NOT set `command` or `args` of the component `lens`, and a target that sets them MUST get them in the container (DEC-484).

  - Test: manual: compiled with `components.lens.command` and `components.lens.args` set in a target, the container has both
  - Since: #214

- RCP-572: The `tests/smoke` of `lens` MUST require no Pod Security warning from a server-side dry run of the label `pod-security.kubernetes.io/enforce: restricted` on its namespace. From a pod of the Lens image under that profile and through the Service `lens`, it MUST get `/health/ready` and `/ui/`, get 401 from `/lens` without the admin token of `tests/target.yml` and an empty list of lenses with it. It MUST create a tracing key, send a trace with it to `/v1/traces` and list that trace with the admin token. Once the pod `clickhouse-0` was deleted and the Deployment `lens` restarted, it MUST list the trace again.

  The trace reaches ClickHouse only through the connection string of the Secret `clickhouse`, and Lens creates its tables with KeeperMap, so the test proves the include of RCP-570. After the restart the trace comes from the claim `data` of the included recipe.

  - Test: CI `check` job, report line `smoke`
  - Since: #214

- AC-534 (RCP-568 to RCP-572): `check lens --level deploys` passes in CI on each Kubernetes minor, and its smoke test lists the trace after the restart. `tests/target.yml` without `applications.lens.public_url`, `admin_token`, `gateway_secret`, `service_token` or `applications.clickhouse.user`, `database` or `password` stops the compile with `Interpolation key` and that key.

Not proven: the connection of a LiteLLM gateway, the sign-in with LiteLLM, investigations with an analysis model, signals, the calculation sandbox, a route or Ingress in front of the Service, an external ClickHouse, and a Lens without a gateway.

## Implementation inventory

| Value | Setting |
|---|---|
| lens | chart `lens` 0.5.0 of BerriAI/lens at `oci://ghcr.io/berriai/charts/lens` (DEC-481), includes `clickhouse` and its option `keeper` (DEC-482), `public_url`, `admin_token`, `gateway_secret` and `service_token` required (DEC-483), UID 65532 under `restricted` with a read-only root filesystem, no `command` or `args` set (DEC-484), `kubernetes` generator 1.18.0, level `deploys` (RCP-568 to RCP-572) |
