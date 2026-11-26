# PiGallery2 Tester Environment

Fork-owned deployment baseline. Canonical fork:
`https://github.com/sma-rl-dev/pigallery2` (branch `tester-env-baseline`).
Upstream: `https://github.com/bpatrik/pigallery2` at tag 3.8.0
(`940d328089a4c9fda92655b43568388f47a89da7`).
Submodule: `apps/pigallery2` in the training corpus.

## Quick Start

```bash
./tester-env deploy    # Build image from source, start container, seed + index
./tester-env seed      # Copy 6 demo photos into Media folder, run IndexingJob
./tester-env verify    # Assert heartbeat, admin/admin login, exact seed listing
./tester-env reset     # Remove containers + data volume (image kept)
./tester-env stop      # Stop containers (data preserved)
./tester-env status    # Container state, URL, heartbeat
./tester-env logs      # Tail app logs
```

## Deployment

- **Baseline:** tag 3.8.0, commit `940d328089a4c9fda92655b43568388f47a89da7`
  (latest stable non-prerelease GitHub Release, published 2026-11-18).
  Pinned by SHA because the tag ref is mutable.
- **Dockerfile:** `Dockerfile.tester-env` mirrors upstream
  `docker/debian-trixie/selfcontained/Dockerfile` (node:26 builder with
  libvips-dev + `npm ci` + `npm run create-release`, slim runtime with
  ffmpeg + libvips42, upstream `--run-diagnostics` self-check) but COPYs the
  checked-out source instead of git-cloning, so mutations rebuild
  deterministically. The `npm ci` layer is cached separately from source.
- **Compose overlay:** `docker-compose.tester-env.yml` (single SQLite
  container; does not shadow upstream compose). Named volume
  `pigallery2-data${suffix}` -> `/app/data` (db, images, tmp, config).
- **Image:** `${IMAGE_TAG:-tester-env-pigallery2:dev}` (honours `IMAGE_TAG`
  from `scripts/rl-env`; `RUN_ID` scopes only containers/volumes, never the
  image name).
- **Ports:** host `${PORT:-18137}` -> container 80.
- **Env:** `NODE_ENV=production`, `PI_DOCKER=true`,
  `default-Database-dbFolder=/app/data/db`,
  `default-Media-folder=/app/data/images`,
  `default-Media-tempFolder=/app/data/tmp`,
  `Users-suppressDefUserWarn=true` (silences the default-admin banner).
- **Browser origin:** `BASE_URL` defaults from `TESTER_ENV_BROWSER_ORIGIN`,
  falling back to `http://localhost:$PORT`.
- **Build cost (measured):** image 1.36GB including the diagnostics
  self-check (sharp/libvips format tests pass). Cold wall-clock unmeasured
  (ran alongside other work); rebuild is fully cached.

## Deterministic Setup

- Login: `admin` / `admin` (fresh SQLite DB auto-creates it;
  `src/backend/model/database/SQLConnection.ts`). `enforcedUsers` in
  config.json can provision further users deterministically.
- Seed: 6 tracked `demo/images` photos docker-cp'd into the Media folder
  (`IMG_1252.jpg`, `IMG_1401.jpg`, `IMG_5910.jpg`, `IMG_6220.jpg` at root;
  `dupl/big_ben_only_time.jpg`, `dupl/sydney_opera_house.jpg`) + full
  IndexingJob `soloRun` via `/pgapi/admin/jobs/scheduled` API, polled to
  finished (state=5). No browser steps, no random data.
- Seed manifest: `scenarios/pigallery2/seed.manifest.json` in the corpus
  (5 requirements: admin-credentials, gallery-root-four-photos,
  dupl-folder-two-photos, photo-detail-exif, sort-toggle).

## Browser verification targets

Use `http://localhost:18137/` on the host with `admin` / `admin`.

1. Gallery root shows 4 media plus a `dupl` folder with 2 (6 photos total).
2. Photo detail (EXIF panel) for `IMG_5910.jpg` shows Canon EOS 600D, ISO 3200.
3. Date sort flip visibly reorders the root gallery.
4. `verify` asserts the exact listing over the API: root lists exactly the
   4 seeded names, `dupl/` lists exactly the 2 seeded names.

## Reset Path

`./tester-env reset` runs `docker compose ... down -v --remove-orphans` and
removes the data volume (image kept). Next `deploy` starts fresh and re-seeds.
Proven: two `reset -> deploy -> verify` cycles, each ending with
`root mediaCount=4, recursiveMediaCount=6, dupl/` present; plus three
consecutive `seed -> verify` runs on the live stack with an identical
signature (4 exact root names, `dupl/` present, 2 exact dupl names).

## Submodule deployment proof

Verified from the fork-backed submodule at `apps/pigallery2`, not from the prospect
checkout (2026-11-26):

```bash
cd apps/pigallery2
./tester-env status    # RUNNING at http://localhost:18137, Heartbeat OK
./tester-env verify    # exit 0: exact 4 root names + dupl/ with exact 2 names
RUN_ID=probe PORT=18138 ./tester-env deploy   # cached build, seed + index to finished
RUN_ID=probe PORT=18138 ./tester-env verify   # exit 0, identical exact listing
RUN_ID=probe PORT=18138 ./tester-env reset    # probe removed; default stack untouched
```

Both instances verified the identical signature (root exactly
`IMG_1252.jpg IMG_1401.jpg IMG_5910.jpg IMG_6220.jpg`, `dupl/` exactly
`big_ben_only_time.jpg sydney_opera_house.jpg`). Reset removed only the
probe container/network/volume; the default instance and shared browser
infrastructure were untouched.

## Environment

| Variable | Default | Purpose |
| --- | --- | --- |
| `IMAGE_TAG` | `tester-env-pigallery2:dev` | Image tag; set by `scripts/rl-env` |
| `RUN_ID` | `default` | Suffixes container/compose project/volume names |
| `PORT` | `18137` | Host port |
| `APP_USER` / `APP_PASSWORD` | `admin` / `admin` | Deterministic credentials |
| `BASE_URL` | `TESTER_ENV_BROWSER_ORIGIN` or `http://localhost:$PORT` | Browser-visible origin |

## Caveats

- Indexing/thumbnail jobs are async (JobManager schedules, SSE progress):
  assertions must poll for indexed state, never sleep-fixed.
- Map/geocoding oracles (Mapbox, node-geocoder) need external network:
  exclude from scenarios.
- Default `admin`/`admin` raises a banner warning; suppressed via
  `Users-suppressDefUserWarn=true` in the compose overlay.
- Photo display order under the default sort stays unasserted; only the
  sort-toggle state change is asserted.

## Scenario Integration

`scenario.meta.json` `deploy.copy_paths` must include `Dockerfile.tester-env`
and `docker-compose.tester-env.yml` (the CLI is `app_cli = "tester-env"`,
relative to the submodule root). `url_template`: `http://localhost:{port}/`.
Reset/deploy/seed are all CLI-driven:
`./tester-env reset && ./tester-env deploy` for a clean slate.
