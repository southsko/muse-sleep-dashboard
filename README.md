# Muse S Sleep Dashboard

Turn overnight [Muse S Athena](https://choosemuse.com/) EEG recordings into sleep staging
and a browsable web dashboard, self-hosted on your LAN.

**Everything runs on one Raspberry Pi** (tested on a Pi 5, 64-bit Raspberry Pi OS):

- **Recorder** — records the headband over Bluetooth with
  [OpenMuse](https://github.com/DominiqueMakowski/OpenMuse) and writes hourly CSVs to
  `~/recordings/`. See [`pi/`](pi/).
- **Live status page** — `http://<pi>:8080/`, reads the recorder's file (no second
  Bluetooth link).
- **Analysis + dashboard** (this directory) — YASA sleep staging each morning, dashboard
  at `http://<pi>:842/`.

No separate server or Docker is needed. A Docker image is still included if you'd rather
run the analysis on another machine (see [Running on a separate server](#running-on-a-separate-server-docker)).

---

## Quick start (on the Pi)

1. Set up the recorder first: copy [`pi/`](pi/) to the Pi and run `bash install.sh` there.
2. Install the analysis stack in its own venv. Every package has a prebuilt aarch64 wheel
   on [piwheels](https://www.piwheels.org/), so nothing compiles:

   ```bash
   python3 -m venv ~/muse-analysis-env
   ~/muse-analysis-env/bin/pip install --extra-index-url https://www.piwheels.org/simple \
       -r requirements.txt
   ```

3. Copy the code and enable the service:

   ```bash
   mkdir -p ~/muse-analysis ~/eeg-output
   cp -r analyze.py app.py db.py charts.py report.py entrypoint.sh templates ~/muse-analysis/
   sudo cp pi/muse-analysis.service /etc/systemd/system/
   sudo systemctl daemon-reload && sudo systemctl enable --now muse-analysis
   journalctl -u muse-analysis -f
   ```

`pi/muse-analysis.service` assumes user `joey` and `TZ=America/Los_Angeles` — edit `User`,
`Group`, the `/home/joey` paths and `TZ` for your setup.

Then browse to `http://<pi>:842/`.

### The recorder always wins

The Pi is also holding the Bluetooth link all night, so the analysis service is capped:
`Nice=15`, 2 of 4 cores (`CPUQuota=200%`), `MemoryMax=2800M`, low IO weight and a high OOM
score. One night stages in about 20–40 s; reprocessing every night takes ~15 min.

## Layout

| | Path on the Pi |
|---|---|
| Recordings (written by the recorder) | `~/recordings/overnight_*.csv` |
| Raw Bluetooth captures (for re-decoding) | `~/recordings/raw/*.txt` |
| Code | `~/muse-analysis/` |
| Results + database | `~/eeg-output/` |
| Dashboard | port `842` |

```
eeg-output/
├── sleep.db          # SQLite; the dashboard reads this
├── good/             # scored nights: .edf, _hypnogram.png, _proba.png,
│                     #   _bandpower.png, _stats.json, _stats.txt
├── failed/           # unusable nights — EDF still kept for inspection
└── raw/              # copies of the source CSVs
```

Source recordings are never moved, renamed or deleted — the recorder owns that directory.

---

## Configuration

Settings are environment variables in `pi/muse-analysis.service` (or `docker-compose.yml`).

| Variable | Default | Meaning |
|---|---|---|
| `MODE` | `cron` | see below |
| `RUN_AT` | `09:00` | local time of the daily batch |
| `RUN_ON_START` | `1` | also run once when the service starts |
| `RESCAN_HOURS` | `1` | re-scan during the day so a night is complete soon after its last segment |
| `N3_WEIGHT` | `3.0` | multiplies the N3 probability before picking a stage; `1.0` = plain YASA |
| `TZ` | — | **matters**: decides the run time and which calendar night a recording is filed under |

| Mode | Behavior |
|---|---|
| `cron` *(default)* | Dashboard runs continuously; batch runs daily at `RUN_AT` and once on start. |
| `once` | Run the batch and exit. No dashboard. |
| `web` | Dashboard only, no scheduler. |
| `watch` | Poll `INPUT_DIR` every `WATCH_INTERVAL`s; a file is only processed once its size has held steady for a full interval, so a half-copied CSV is never analyzed. |

The scheduler is a loop in `entrypoint.sh`, not a cron daemon, so all output reaches the
journal (or `docker logs`).

### By hand

```bash
PY=~/muse-analysis-env/bin/python
$PY ~/muse-analysis/analyze.py ~/recordings -o ~/eeg-output            # one batch
$PY ~/muse-analysis/analyze.py ~/recordings -o ~/eeg-output --force    # reprocess everything
$PY ~/muse-analysis/analyze.py ~/recordings/some_night.csv -o ~/eeg-output   # one file
```

Processed recordings are skipped. Skip detection keys off `schema_version` in each
`_stats.json`, so bumping `SCHEMA_VERSION` in `analyze.py` invalidates old results and they
reprocess automatically without `--force`. Files modified in the last 10 minutes are left
for the next pass (`STABLE_MINUTES=0` to override).

---

## What the pipeline does

1. Reads the CSV (`timestamps, TP9, AF7, AF8, TP10`). Derives start time from the first
   timestamp and measures the true sample rate from the **total span** — not the median
   delta, which reads a bogus 250 Hz because timestamps are millisecond-precision and
   1/256 s rounds to 0.004.
2. µV → V, MNE Raw, `standard_1020` montage, bandpass 0.5–40 Hz.
3. Exports EDF of the **whole** recording with `physical_range="channelwise"` — with the
   default, railed ±1000 µV ear channels set the range for every channel and crush the
   frontal channels' resolution.
4. **Detects the worn window** (see below) and restricts all scoring to it.
5. Judges channel quality *inside* that window: *railed* (>20 % of samples beyond ±900 µV),
   *flat* (std < 1 µV), else *usable*.
6. Picks a staging channel: **AF7 → AF8 → TP9 → TP10**, first usable wins. Frontal first;
   the ear electrodes routinely lose contact overnight.
7. Runs `yasa.SleepStaging`, writes hypnogram / stage-probability / band-power plots.
8. Computes statistics, awakenings and clock times; writes a row to `sleep.db`.

One bad recording never takes down the batch: failures are caught, logged, recorded, and
the run continues.

### Sleep detection

Scoring is **not** run over the whole recording. Recordings routinely start before the band
is on and continue after it comes off; those epochs are electrically dead but YASA will
still label them `WAKE`, which inflates time-in-bed and destroys sleep efficiency for
reasons that have nothing to do with sleep.

`detect_wear_window()` marks each 30 s epoch where a frontal channel is alive, bridges
dropouts up to 2 minutes (a shift in bed shouldn't split the night), and takes the longest
contiguous run. Quality is judged inside that window too — otherwise an hour on the
nightstand would push a perfectly good night over the railed threshold and discard it.

Three efficiency figures are reported, because they answer different questions:

| Metric | Meaning |
|---|---|
| `SE_worn` | TST ÷ time the band was worn. **The dashboard default.** |
| `SE_recording` | TST ÷ whole recording. Shows recording overhead. |
| `SME` | TST ÷ sleep period time (yasa). Ignores time awake before sleep and after final waking. |

None of these is a clinical time-in-bed efficiency — there is no way to know when you got
into bed. Wear detection is *electrical*: a band on your head while you read in bed counts
as worn. `SME` is the metric least affected by that.

---

## Dashboard

- **Overview** — last night's hypnogram, headline tiles with delta vs a trailing 30-night
  median plus 14-night sparklines, quality badge, and trend charts (7 / 30 / 90 / all).
- **Night detail** — hypnogram, stage probability, band power, full statistics with
  baseline deltas, per-electrode quality, EDF/CSV download, prev/next navigation.
- **Nights** — sortable table; failed nights are flagged inline, never hidden.

Overview and trend charts are inline SVG; night-detail charts are PNGs the analyzer bakes.
No CDN, no JS build step, nothing fetched at runtime, so it works with the LAN offline. Baselines need ≥3 prior nights and say
"no baseline" until then; windows with <3 nights say so rather than drawing a confident
trend line.

Quality badge is three-state: `good`, `ear-contact-lost` (frontals fine, ears railed —
still fully scoreable), `failed` (nothing usable). A sensor problem is never presented as
a sleep result.

---

## Dependencies

`requirements.txt` holds top-level pins. On the Pi they install from piwheels as prebuilt
wheels. yasa's classifiers ship inside the wheel (`yasa/classifiers/*.joblib`, loaded from
local disk), so staging needs no network.

## Running on a separate server (Docker)

If you'd rather keep the analysis off the Pi, the same code builds a container. The Pi's
`install.sh` already shares `~/recordings` over Samba; the container mounts that share
read-only.

```bash
docker compose build          # smoke test runs here; green build == working pipeline
docker compose up -d
docker logs -f muse-analysis
```

On Unraid, `install-mount.sh` makes that share mount survive reboots (Unraid rebuilds its
rootfs from RAM each boot). The image installs `requirements.lock`, the full frozen tree:

```bash
docker compose run --rm --entrypoint pip muse-analysis freeze > requirements.lock
docker compose build
```

Don't run the analysis on both machines at once — each keeps its own database.

### The build-time smoke test

`docker build` ends by running four synthetic recordings end-to-end through real staging
and asserting the results. This is the most valuable part of the build — it has already
caught four genuine breakages (an edfio version that mne couldn't import, `np.trapz`
removed in numpy 2, a missing band-power plot, and the wear-window ordering bug). A red
build means the pipeline is broken; a green one means it demonstrably works.

Fixtures: clean night, railed ears, all-flat, and band-on-the-nightstand-at-both-ends.
They prove code paths only — **they are not realistic sleep and thresholds must never be
tuned against them.**

---

## Notes

- `yasa.sleep_statistics()` (the module-level function both briefs reference) was removed
  in yasa 0.7. It is now `Hypnogram.sleep_statistics()`. Don't "fix" it back.
- `SleepStaging.predict()` returns a `Hypnogram` carrying `.proba`. Do **not** call
  `predict_proba()` — it is deprecated and hangs indefinitely on real recordings.
- sklearn logs an `InconsistentVersionWarning` for yasa's pickled `LabelEncoder`. It is
  benign: probability columns decode as `WAKE, N1, N2, N3, REM` in the correct order.
- `report.py` still writes a static `output/index.html`. The dashboard supersedes it; it
  remains only as a fallback when the dashboard isn't running.
