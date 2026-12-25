# Changelog

All notable changes to this Home Assistant add-on are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the add-on uses `<emqx-version>-<revision>` versioning.

This add-on is maintained as **two parallel version lines** (see `CLAUDE.md`):

- **5.x line** — tracked on `main`, the stable release (EMQX 5.x LTS).
- **6.x line** — tracked on `feature/emqx-6.x`, labelled "(Preview)" (EMQX 6.x LTS).

Both lines share the `ghcr.io/hassio-addons/debian-base` base image.

## 6.x line (`feature/emqx-6.x`, Preview)

### 6.3.4-0 — 2026-12-25
- Upgrade EMQX to 6.3.4 (Enterprise 6.x LTS patch release: better retained
  message delivery under load, durable session recovery and listener behaviour
  during reconnect storms).
- Upstream behaviour changes worth knowing (see the EMQX 6.3.4 release notes):
  - Retained messages for exact-topic subscriptions bypass the delivery rate
    limit; wildcard subscriptions still use it.
  - `mqtt.idle_timeout` no longer controls how often client statistics refresh;
    use `mqtt.stats_emit_interval` (default 15 seconds).
  - `file://` secrets must be regular UTF-8 text files of at most 1MB.
  - A listener mountpoint template that renders to a value containing `+` or
    `#` now causes the connection to be refused.
- The retainer settings this add-on overrides are unchanged, so its defaults
  (`disc`, `100000/s`) still apply.

### 6.3.3-2 — 2026-11-27
- Upgrade base image to `debian-base` 9.6.0: Debian 13.7 → 13.8 and bashio
  0.20.0. The bashio functions this add-on uses are unchanged.

### 6.3.3-1 — 2026-11-12
- Rename the `map` entry `addon_config:rw` to `app_config:rw`, the name used
  since Home Assistant Supervisor 2026.07.1. This silences the Supervisor
  warning "uses legacy map type 'addon_config'". Both names mount the same
  folder at `/config` inside the container, and the add-on keeps all of its
  state under `/data`, so no path or stored data changes. Supervisor
  2026.07.0 and older do not know `app_config`.

### 6.3.3-0 — 2026-11-12
- Upgrade EMQX to 6.3.3 (Enterprise 6.x LTS patch release: lower CPU and
  memory use, 42 enhancements and 130 bug fixes).
- Upstream security fix: cluster RPC no longer falls back to sending the
  Erlang cookie to the peer when the challenge-response handshake fails.
- Upstream behaviour changes worth knowing (see the EMQX 6.3.3 release notes):
  `$queue/...` and `$stream/...` subscriptions no longer auto-create a queue or
  stream; on MQTT WebSocket listeners, `websocket.max_frame_size = infinity`
  now means twice `mqtt.max_packet_size` (2MB with this add-on's 1MB default).
- The retainer configuration schema is unchanged, so this add-on's retainer
  defaults (`disc`, `100000/s`) still apply.

### 6.3.2-5 — 2026-11-10
- Security: draw a random Erlang node cookie once per installation and keep it
  in `/data/emqx/node.cookie`, instead of deriving it from the hostname. The
  add-on uses host networking, so the node's distribution port is reachable
  from the LAN and a hostname-based cookie was guessable. Set
  `EMQX_NODE__COOKIE` through `env_vars` to use a specific cookie.
- Security: no longer log the values of `env_vars` entries (only their names),
  since they may hold secrets.
- Correct the base image reference in the README to `debian-base` 9.5.2.

### 6.3.2-4 — 2026-11-06
- Raise the EMQX Retainer delivery and publish rate limits to `100000/s`
  (upstream EMQX defaults both to `1000/s`). At the upstream default, a wildcard
  subscription matching many retained messages (e.g. Home Assistant discovery)
  could exceed the limit and have retained messages dropped on delivery. Add
  `retainer_delivery_rate` and `retainer_max_publish_rate` options to override;
  the deviation from the EMQX defaults is documented and noted in the service
  script.

### 6.3.2-3 — 2026-11-06
- Default the EMQX Retainer storage backend to `disc` (upstream EMQX defaults to
  `ram`). Retained messages now persist across broker restarts instead of being
  lost in memory. Add a `retainer_storage_type` option (`disc` | `ram`) to
  override; the deviation from the EMQX default is documented in DOCS/README and
  noted in the service script.

### 6.3.2-2 — 2026-11-05
- Upgrade base image to `debian-base` 9.5.2.

### 6.3.2-1 — 2026-10-23
- Upgrade base image to `debian-base` 9.5.1.
- Add `CLAUDE.md` with architecture and release guidance.
- Update README to EMQX 6.3.2 and `debian-base` 9.5.1.

### 6.3.2-0 — 2026-10-23
- Upgrade EMQX to 6.3.2 (Enterprise 6.x LTS).
- Clean up image metadata and labels.

### 6.3.1 — 2026-10-11
- Introduce the 6.x line: adapt the add-on to EMQX Enterprise 6.3.1 LTS.
- EMQX 6.x downloads from `packages.emqx.io/emqx-ee/`.
- Note: EMQX 6.x uses a new durable-storage engine, so 5.x durable session
  state is reset on upgrade — this line is kept as a separate preview.

## 5.x line (`main`, stable)

### 5.10.6-0 — 2026-12-11
- Upgrade EMQX to 5.10.6 (Enterprise 5.10 patch release: lower memory use for
  idle connections, shared-subscription recovery after cluster partitions,
  bundled Erlang/OTP 27.3.4.2-11 with an HTTP client memory-leak fix).
- Download EMQX from `packages.emqx.io/emqx-ee/e<version>/`: the GitHub
  release for 5.10.6 carries no files. The download now fails the build on an
  HTTP error (`curl -f`) instead of passing an error page to `tar`.
- Upstream behaviour changes worth knowing (see the EMQX 5.10.6 release notes):
  CONNECT must be the first MQTT packet and carries at most 100 User Property
  pairs by default; the Dashboard, REST API and WebSocket listeners limit HTTP
  headers; `rpc.insecure_fallback` now defaults to `false`.
- The retainer configuration schema is unchanged, so this add-on's retainer
  defaults (`disc`, `100000/s`) still apply.

### 5.10.5-9 — 2026-11-27
- Upgrade base image to `debian-base` 9.6.0: Debian 13.7 → 13.8 and bashio
  0.20.0. The bashio functions this add-on uses are unchanged.

### 5.10.5-8 — 2026-11-12
- Rename the `map` entry `addon_config:rw` to `app_config:rw`, the name used
  since Home Assistant Supervisor 2026.07.1. This silences the Supervisor
  warning "uses legacy map type 'addon_config'". Both names mount the same
  folder at `/config` inside the container, and the add-on keeps all of its
  state under `/data`, so no path or stored data changes. Supervisor
  2026.07.0 and older do not know `app_config`.

### 5.10.5-7 — 2026-11-10
- Security: draw a random Erlang node cookie once per installation and keep it
  in `/data/emqx/node.cookie`, instead of deriving it from the hostname. The
  add-on uses host networking, so the node's distribution port is reachable
  from the LAN and a hostname-based cookie was guessable. Set
  `EMQX_NODE__COOKIE` through `env_vars` to use a specific cookie.
- Security: no longer log the values of `env_vars` entries (only their names),
  since they may hold secrets.
- Record the running EMQX version in `/data/emqx/.version`, so that a later
  move to the 6.x line can detect the 5.x → 6.x upgrade (previously only the
  6.x line wrote this file, so the upgrade notice could never fire).
- Correct the base image reference in the README to `debian-base` 9.5.2.

### 5.10.5-6 — 2026-11-06
- Raise the EMQX Retainer delivery and publish rate limits to `100000/s`
  (upstream EMQX defaults both to `1000/s`). At the upstream default, a wildcard
  subscription matching many retained messages (e.g. Home Assistant discovery)
  could exceed the limit and have retained messages dropped on delivery. Add
  `retainer_delivery_rate` and `retainer_max_publish_rate` options to override;
  the deviation from the EMQX defaults is documented and noted in the service
  script.

### 5.10.5-5 — 2026-11-06
- Default the EMQX Retainer storage backend to `disc` (upstream EMQX defaults to
  `ram`). Retained messages now persist across broker restarts instead of being
  lost in memory. Add a `retainer_storage_type` option (`disc` | `ram`) to
  override; the deviation from the EMQX default is documented in DOCS/README and
  noted in the service script.

### 5.10.5-4 — 2026-11-05
- Upgrade base image to `debian-base` 9.5.2.

### 5.10.5-3 — 2026-10-23
- Upgrade base image to `debian-base` 9.5.1.
- Add `CLAUDE.md` with architecture and release guidance.
- Update README base image reference.

### 5.10.5-2 — 2026-10-11
- Add SSL certificate, telemetry toggle, and max packet size UI options.

### 5.10.5-1 — 2026-10-11
- Upgrade base image to `debian-base` 9.5.0.

### 5.10.5 — 2026-10-11
- Upgrade EMQX to 5.10.5 (final 5.10 minor of the 5.x LTS line).

### 5.10.4-1 — 2026-10-11
- Add log persistence, Dockerfile tuning, and the UI configuration schema.

### 5.10.3-1 — 2026-06-02
- Upgrade base image to `debian-base` 9.3.0.

### Earlier (inherited from the upstream fork)
- 5.10.4 (2026-06-13), 5.10.2 (2025-11-13), 5.10.1 (2025-10-25) — EMQX version
  bumps carried over from the frenck/hassio-addons community add-on this
  project was forked from.

## Shared changes

- **2026-10-23** — Added `CLAUDE.md` to both lines.
- **2026-10-11** — Added Renovate config and a weekly upstream-release
  monitoring workflow (`.github/workflows/check-upstream-updates.yaml`).
