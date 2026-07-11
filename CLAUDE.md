# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this project is

**fancyss** is a "科学上网" (anti-GFW / proxy) plugin for **AsusWRT / AsusWRT-Merlin
based routers** that ship the **koolshare software center** (软件中心, firmware
version ≥ 384). It bundles many proxy clients and DNS/routing tooling behind a
web UI that plugs into the router's admin panel.

- Supported proxy clients: Shadowsocks, ShadowsocksR, V2ray, Xray, Trojan, NaïveProxy.
- Modes: gfwlist, mainland-whitelist (大陆白名单), game mode, global, and "return to
  China" (回国) mode; plus KCP/UDP acceleration, DNS anti-pollution, subscriptions,
  load balancing, failover, and scheduled tasks.

This repo is **not a compiled application** — it is a **packaging project**. It
takes shell scripts, web assets, prebuilt binaries, and rule files, and produces
per-platform `.tar.gz` installers that are deployed onto routers. All binaries are
**pre-compiled and committed** (mostly static builds) so packages run across many
firmware/kernel versions without a build toolchain.

The active development branch is **`3.0`** (this is the default branch, not `master`).

## Repository layout

```
fancyss/                <- plugin source; the entire tree is packaged into installers
  install.sh            <- on-router installer (platform/kernel checks, file copy, dbus defaults)
  uninstall.sh          <- on-router uninstaller
  bin-hnd/  bin-qca/  bin-arm/  bin-hnd_v8/   <- prebuilt binaries, one dir per platform
  ss/
    ssconfig.sh         <- MAIN control script / daemon (~220KB); dispatches start|stop|restart|...
    version             <- plugin version string (single source of truth, e.g. 3.0.5)
    rules/              <- runtime rule files (gfwlist, chnroute, smartdns configs, acl, etc.)
    dohclient/          <- static web page (HTML/JS/CSS) for the DoH client UI
    postscripts/        <- user hook scripts (P<num><name>.sh) run on start/stop; ships an example
  scripts/              <- ss_*.sh helper scripts (see "Runtime scripts" below)
  res/                  <- static web assets served by the router (ss-menu.js, *.css, *.png, qrcode.js)
  webs/                 <- router web UI pages (Module_shadowsocks*.asp)
binaries/               <- SOURCE for online-updatable binaries (v2ray, xray, kcptun, ss_rust)
  Makefile              <- `make` in this dir refreshes each binary via its get_latest.sh
  <tool>/get_latest.sh  <- downloads latest upstream release + writes latest.txt + md5sum.txt
  scripts/update_include.sh  <- shared helpers for the get_latest.sh scripts
packages/               <- BUILD OUTPUT: the 6 installer tarballs + version.json.js (with md5s)
rules/                  <- master rule files (gfwlist.conf, chnroute*.txt, cdn.txt, ...)
  auto_update/          <- scripts that regenerate the master rule files (fwlist.py, update_rules.sh)
  rules.json.js         <- rule metadata (dates, md5, counts) served for online rule updates
build.sh                <- the packaging script (see "Build & packaging")
Makefile                <- top-level: `make` = update_binaries (binaries/) + build (build.sh)
README.md               <- user-facing docs (Chinese): supported models, install, packaging
Changelog.txt           <- release notes (Chinese)
```

### Platforms

Three platforms, each producing a **full** and a **lite** package (6 tarballs total):

| Platform | Binary dir | Typical models | Kernel (`uname -r` prefix) |
| -------- | ---------- | -------------- | -------------------------- |
| `hnd`    | `bin-hnd`  | RT-AC86U, RT-AX88U, GT-AX6000, XT12, TUF-AX3000_V2, ... | `4.1` / `4.19` |
| `qca`    | `bin-qca`  | RT-AX89X | `4.4` |
| `arm`    | `bin-arm`  | RT-AC68U, RT-AC88U, RT-AC5300 (old Merlin) | `2.6` |

`bin-hnd_v8` holds a small set of armv8-optimized binaries (multi-core / TFO) that
supplement `bin-hnd`. During packaging the chosen `bin-<platform>` dir is renamed to
`bin/`, the others are deleted, and a `.valid` file records the platform name (read
back by `install.sh`).

## Build & packaging

Requires a Linux host (project targets Ubuntu 20.04+), `bash`, `jq`, `md5sum`, `tar`.

```bash
# Full pipeline: refresh online-updatable binaries, then build all packages
make

# Just build the 6 installer packages from current sources
sh build.sh          # or: make build

# Build including extra *_debug packages
sh build.sh debug
```

`build.sh` (`make()` at the bottom) does, per platform × {full, lite}:

1. `papare()` — wipes `packages/`, copies master `rules/` into `fancyss/ss/rules/`
   (`cp_rules`), syncs v2ray/xray binaries from `binaries/` into the `bin-*` dirs
   (`sync_binary`), and seeds `version.json.js` from `fancyss/ss/version`.
2. `gen_folder()` — copies `fancyss/` → `shadowsocks/`, keeps only the target
   platform's `bin` dir, and applies **full-vs-lite transforms** (see below).
3. `build_pkg()` — tars `shadowsocks/` into `packages/fancyss_<platform>_<type>.tar.gz`
   and appends its md5 to `version.json.js`.
4. `do_backup()` — copies the tarball into a sibling `../fancyss_history_package/`
   checkout if present (used by the maintainer to publish history; harmless if absent).

**Full vs lite is produced entirely by `sed` transforms in `build.sh`, not by
separate source trees.** Editing web UI / scripts, be aware of these markers:

- `#@` prefix — lines uncommented for **full** only (in `ss_proc_status.sh`, `ss_conf.sh`).
- `//fancyss-full`, `<!--fancyss-full-->` — lines/comments kept for full, stripped for lite.
- `fancyss_full_1 ... fancyss_full_2` and `fancyss_naive_1 ... fancyss_naive_2` — block
  markers; everything between the pair is deleted in **lite**.
- `fancyss-hnd`, `fancyss-dns`, `naiveproxy` tags — conditionally removed per platform/type.
- `fancyss_platform_type` — placeholder in `Module_shadowsocks.asp` replaced with the real
  package id (e.g. `fancyss_hnd_full`).
- lite additionally deletes many binaries, scripts (`ss_lb_config.sh`, `ss_v2ray.sh`,
  `ss_rust_update.sh`, `ss_socks5.sh`, `ss_udp_status.sh`), pages, and DNS rule files.

There is **no automated test suite and no CI** in this repo. "Verification" is building
the packages and installing on a real/emulated router. Do not add a test framework
unless asked.

### Updating a bundled binary

`binaries/<tool>/get_latest.sh` fetches the newest upstream release, drops the arch
variants (armv5/armv7/arm64) into a version folder, writes `md5sum.txt`, and updates
`latest.txt`. Run via `make -C binaries` (or the tool's script directly). `build.sh`'s
`sync_binary()` then copies the version named in `latest.txt` into the `bin-*` dirs at
build time. Other binaries in `bin-*/` are committed directly and updated by hand.

## Runtime model (how it behaves on a router)

Understanding this is essential for editing the scripts correctly.

- Everything installs under **`/koolshare/`**: binaries → `/koolshare/bin/`, scripts →
  `/koolshare/scripts/`, `ss/` tree → `/koolshare/ss/`, pages → `/koolshare/webs/`,
  assets → `/koolshare/res/`.
- **Configuration is stored in koolshare `dbus`** — a simple key/value store, *not*
  D-Bus. Read/write with `dbus get <key>` / `dbus set <key>=<val>` / `dbus export ss`.
  Plugin keys are prefixed **`ss_`** (e.g. `ss_basic_enable`, `ss_basic_node`,
  `ss_basic_advdns`). Per-node account keys use `ssconf_basic_<field>_<node>`.
- **Entry point:** `/koolshare/ss/ssconfig.sh <action>` where action ∈
  `start | stop | restart | flush_nat | start_nat`. Symlinked from koolshare init dirs
  (`S99shadowsocks.sh`, `N99shadowsocks.sh`) so it runs on boot and on WAN/NAT events.
- **Web UI → script bridge:** `Module_shadowsocks*.asp` calls helper scripts (e.g.
  `ss_update.sh`, `ss_config.sh`) that respond via the koolshare `http_response "$1"`
  convention and stream logs to `/tmp/upload/ss_log.txt`. The sentinel string
  `XU6J03M6` marks end-of-output for the web console.
- **Locking:** long operations take a `flock` on `/var/lock/fancyss.lock`
  (`set_lock`/`unset_lock` in `ss_config.sh` and `ssconfig.sh`).
- Traffic redirection is done with **iptables** chains named `SHADOWSOCKS*`
  (`SHADOWSOCKS_GFW`, `_CHN`, `_GAM`, `_GLO`, `_EXT`). `flush_nat` tears them down.
- **User hooks:** any `/koolshare/ss/postscripts/P<num><name>.sh` is invoked `start`
  (ascending) after the plugin starts and `stop` (descending) before it stops. See
  `fancyss/ss/postscripts/change_my_name.sh` for the template.

### Key runtime scripts (`fancyss/scripts/`)

| Script | Role |
| ------ | ---- |
| `ss_base.sh` | **Sourced by everything.** Exports all `ss_`/node config, derives DNS/UDP mode flags, and provides shared helpers (`detect_running_status`, `__valid_ip`, `__valid_port`, `number_test`). |
| `ss_config.sh` | Web start/stop dispatcher (locking, kills stuck procs, calls `ssconfig.sh`). |
| `ss_update.sh` | Plugin self-update: checks `version.json.js` on GitHub, verifies md5, reinstalls. |
| `ss_rule_update.sh` | Downloads/updates gfwlist/chnroute/cdn rule files. |
| `ss_rust_update.sh` | Online update of the shadowsocks-rust binary. |
| `ss_online_update.sh` | Large online-update engine (binaries + rules). |
| `ss_proc_status.sh`, `ss_status*.sh`, `ss_udp_status.sh` | Status/health reporting for the UI. |
| `ss_conf.sh`, `ss_lb_config.sh`, `ss_socks5.sh` | Config generation (proxy, load balancer, socks5). |
| `ss_v2ray.sh`, `ss_xray.sh` | v2ray/xray config + launch. |
| `ss_dns_test.sh`, `ss_ping.sh` | Connectivity / DNS diagnostics. |
| `ss_reboot_job.sh` | Scheduled reboot/subscription/update cron jobs. |

The single largest and most important file is `fancyss/ss/ssconfig.sh` (~220KB): it
builds all configs, sets up iptables/dnsmasq/DNS, launches every proxy/DNS binary, and
implements the `start/stop/restart/flush_nat/start_nat` actions.

## Conventions

- **Shell:** scripts are POSIX-ish `#!/bin/sh` targeting **BusyBox `ash`** on the router
  (`build.sh`, `get_latest.sh` use `bash` because they run on the build host). Avoid
  bashisms in anything under `fancyss/` that runs on-device. Match the surrounding style.
- Every runtime script sources `/koolshare/scripts/base.sh` and usually
  `/koolshare/scripts/ss_base.sh`, and defines the `echo_date` alias for timestamped logs.
- **Comments and user-facing strings are in Chinese** — keep new ones consistent.
- Config access always goes through `dbus`; never hardcode a config value that a user
  sets in the UI.
- **The version lives in `fancyss/ss/version`.** Bump it there (and add a `Changelog.txt`
  entry) when releasing; `build.sh` propagates it into `version.json.js`.
- Editing web UI or shared scripts, respect the full/lite `sed` markers documented above,
  or you will break one variant of the build.
- Keep new binaries static and per-arch, placed in the correct `bin-<platform>` dir(s).

## Doing common tasks

- **Change proxy/DNS/routing behavior** → edit `fancyss/ss/ssconfig.sh` and/or the
  relevant `fancyss/scripts/ss_*.sh`; test by rebuilding and installing.
- **Change the web UI** → `fancyss/webs/Module_shadowsocks*.asp` + `fancyss/res/ss-menu.js`
  / `shadowsocks.css`; mind full/lite markers.
- **Update rules** → regenerate under `rules/` (via `rules/auto_update/`), refresh
  `rules/rules.json.js` metadata; `build.sh` copies them into the package.
- **Update a downloadable binary** → `binaries/<tool>/get_latest.sh` (+ `latest.txt`).
- **Cut a package** → bump `fancyss/ss/version`, update `Changelog.txt`, run `sh build.sh`,
  find output in `packages/`.

## Git / branch workflow

- Base development on the **`3.0`** branch (the default branch). `master` is legacy.
- `packages/*.tar.gz` and `version.json.js` are checked in and regenerated by `build.sh`;
  expect large binary diffs when you rebuild. `packages/.gitignore` excludes `*_debug.tar.gz`.
- Do **not** commit `.idea/` (git-ignored).
