# Development

The runtime consists of the QML plugin, the compiled Ruby/Spinel collector and
optional Python helpers for city search and GeoIP installation. Node and the
Python test harness are development tools. No Ruby interpreter is needed to run
the compiled collector.

## Build the Ruby/Spinel collector

Requirements: Linux, a C compiler, `make`, `cmake`, `flock`, Spinel revision
`66ae8c07f2d94f86f31fe7902650e796a79895fc`, and static libmaxminddb 1.12.2.
Prepare tools outside system directories:

```bash
ruby_tools=$(mktemp -d /tmp/outbound-ruby-tools.XXXXXX)
git clone https://github.com/matz/spinel.git "$ruby_tools/spinel"
git -C "$ruby_tools/spinel" checkout --detach 66ae8c07f2d94f86f31fe7902650e796a79895fc
make -C "$ruby_tools/spinel" deps
make -C "$ruby_tools/spinel" -j4
git clone --depth 1 --branch 1.12.2 https://github.com/maxmind/libmaxminddb.git "$ruby_tools/maxmind"
cmake -S "$ruby_tools/maxmind" -B "$ruby_tools/maxmind/build" \
  -DBUILD_TESTING=OFF -DMAXMINDDB_BUILD_BINARIES=OFF \
  -DCMAKE_INSTALL_PREFIX="$ruby_tools/maxmind-install"
cmake --build "$ruby_tools/maxmind/build" -j4
cmake --install "$ruby_tools/maxmind/build"
export SPINEL="$ruby_tools/spinel/bin/spinel"
export MAXMIND_PREFIX="$ruby_tools/maxmind-install"
backend/ruby/build.sh
```

Downloads occur only during explicit tool preparation. Keep those directories to
rebuild later. `SPINEL` defaults to `spinel` on PATH; without `MAXMIND_PREFIX`, the
builder uses `pkg-config` to find a system static libmaxminddb. Build output is
ignored under `backend/ruby/build/`. Use `--force` to rebuild unchanged sources.
See the [Ruby source guide](../backend/ruby/README.md) and
[dependency notices](../backend/DEPENDENCIES.md).

## Run the live interface

```bash
./run-ui.sh
OUTBOUND_DATABASE=/absolute/path/to/country.mmdb ./run-ui.sh
```

The launcher rebuilds when sources change and opens a fresh isolated preview.
`OUTBOUND_BACKEND` can explicitly select another compatible executable. The
launcher overrides any backend path saved by an earlier preview.

The preview uses installed Omarchy `Commons`/`Ui` modules, but a simulated host:
it does not install a plugin or change the bar. It collects real sockets and
has no demo mode. Saved preview settings live in
`${XDG_CONFIG_HOME:-$HOME/.config}/outbound/preview.ini`.
`OUTBOUND_BACKEND` and `OUTBOUND_DATABASE` override saved paths.

To request one real snapshot from the terminal:

```bash
./run-backend.sh
./run-backend.sh --database /absolute/path/to/country.mmdb
```

## Install the plugin

```bash
omarchy plugin add https://github.com/simoz/omarchy-outbound.git --enable
```

`omarchy plugin add` clones and validates the repository; it never runs
scripts or downloads the collector. Enabling changes the desktop bar.

### Prebuilt collector

When the collector is missing, the globe shows **Install collector**; Settings →
Collection offers **Install / update prebuilt collector** at any time. Only that
explicit click runs `tools/install_engine.py`, which:

- reads the version and per-architecture SHA-256 pinned in
  `tools/engine-release.json` (`x86_64` or `aarch64`, from `uname -m`);
- downloads `outbound-engine-VERSION-linux-ARCH.tar.gz` from the matching
  GitHub release over HTTPS, with HTTPS-only redirects, a 15-second socket
  timeout, a 120-second deadline and a 32 MiB limit;
- rejects a checksum mismatch before unpacking, accepts only regular files
  inside the expected top-level directory and runs `outbound-engine --help`;
- publishes `engine/versions/VERSION-ID/` with the binary, license notices and
  `provenance.json`, then atomically switches the
  `bin/outbound-engine` symlink and removes older versions.

Everything lives under `${XDG_DATA_HOME:-$HOME/.local/share}/outbound/`. Failures
leave the previous collector unchanged. Success selects the default path (unless
the backend field changed meanwhile) and restarts collection. Closing the last
panel/window cancels the download. Without an asset for the machine, the helper
exits with status 3 and the interface says that no prebuilt collector is
published yet, pointing to a plugin update or the source build; status 4 means
another installation is already running. From a terminal:
`python3 -B tools/install_engine.py [--data-dir /absolute/path]`.

### Reinstall from scratch

`./reinstall.sh` removes the plugin (and with it its bar entry and settings),
deletes `${XDG_DATA_HOME:-$HOME/.local/share}/outbound/` unless `--keep-data` is
given, adds the plugin again from GitHub and restarts the Omarchy shell. The
restart matters: the shell's automatic plugin reload can keep the previous QML
in memory. It asks for confirmation unless `--yes` is given.

### Collector built from source

Build the collector first and place it at the default runtime path:

```bash
install -Dm755 backend/ruby/build/outbound-engine \
  "${XDG_DATA_HOME:-$HOME/.local/share}/outbound/bin/outbound-engine"
```

A custom absolute executable path can be saved in Settings → Collection instead.
To install from a working copy without `omarchy plugin add`, copy into an
**unused** `~/.config/omarchy/plugins/io.github.simoz.outbound/` directory,
preserving paths:

- `manifest.json`, `LICENSE`, root `*.qml` and `*.js` files.
- `ui/` and `assets/`.
- `tools/search_city.py`, `tools/update_geoip.py`, `tools/install_engine.py`
  and `tools/engine-release.json`.

Then validate and enable the plugin:

```bash
omarchy plugin validate ~/.config/omarchy/plugins/io.github.simoz.outbound
omarchy-shell shell rescanPlugins
omarchy plugin enable io.github.simoz.outbound
```

Do not overwrite an existing installation without preserving its
configuration. Installed collection settings use the host's inline plugin
configuration.

The bar alone does not collect data. An open panel/window starts collection at
the configured 1–60 second interval unless manually paused. Pause survives view
transitions and reopening. Closing the last open view stops collection, clears
the connection snapshot and cancels helper downloads and city searches. See
[architecture](architecture.md).

## Release

1. Set the new version in `manifest.json` and commit. Leave
   `tools/engine-release.json` on the previous release until step 4.
2. Push a `vVERSION` tag. `.github/workflows/release.yml` builds on native
   Ubuntu 22.04 x86_64 and ARM64 runners (glibc 2.35 baseline), runs
   `backend/ruby/check.sh`, packages each binary with `LICENSE`, the Spinel and
   libmaxminddb notices and `NOTICE.txt`, and creates a draft release with
   `SHA256SUMS`.
3. Check the draft: glibc requirement in the job summary, assets and notes.
4. Publish the draft, then commit the `tools/engine-release.json` printed in its
   notes to `main`. Installed plugins receive the new pins with
   `omarchy plugin update`.

Checksums are known only after the tag is built, so the pins live on `main`
rather than in the tagged commit. Until step 4, installs keep using the
previous pinned release; draft assets are not downloadable, so the pins must not
be committed before publication. The first release has no previous pins:
**Install collector** reports that no prebuilt collector is available until
step 4.

## Automated checks

With the build tool environment above:

```bash
backend/ruby/check.sh
node --test tests/*.test.cjs
python3 -B -m unittest discover -s tests -p 'test_*.py'
QT_QPA_PLATFORM=offscreen QT_QPA_PLATFORMTHEME=basic \
  /usr/lib/qt6/bin/qmltestrunner -input tests -import tests/stubs -o -,txt
python3 -B tests/check_transport.py
python3 -B tests/check_geoip_ui.py
python3 -B tests/check_engine_ui.py
python3 -B tests/check_origin_search.py
python3 -B tests/check_preview_settings.py
python3 -B tests/check_panel_ui.py
omarchy plugin validate .
git diff --check
```

`tests/run` runs every check above except `backend/ruby/check.sh` and
`omarchy plugin validate .`, so it needs no collector build toolchain.

The backend suite covers native framing, protocol validation, process identity,
shared descriptors, Unicode, scope, synthetic GeoIP, bounds and controlled
IPv4/IPv6 sockets. Socket tests need ordinary loopback/netlink access. A sandbox
permission failure is not a passing integration test.

QtTest uses a minimal `qs.Commons` facade. The Python integration scripts use
real Quickshell and local helpers without modifying personal settings or
contacting public providers. Synthetic connection data lives in `tests/fixtures/`
and is never copied into the runtime. The panel check simulates the layer-shell surface while using the installed
host button and controller. Physical multi-monitor behavior and the
real bar still require testing in the installed host.

## Visual checks

Assemble a fresh preview after source changes:

```bash
outbound_preview=$(python3 -B tools/prepare_preview.py)
QT_QPA_PLATFORM=offscreen QT_QPA_PLATFORMTHEME=basic \
  OUTBOUND_THEME=light OUTBOUND_CAPTURE=/tmp/outbound-light.png \
  qs -p "$outbound_preview"
```

Supported controls: `OUTBOUND_THEME` (`light`/`dark`, otherwise the installed
theme), `OUTBOUND_WIDTH`, `OUTBOUND_HEIGHT` and `OUTBOUND_BENCHMARK=1`. The benchmark rotates the globe
for 120 ticks and reports timings and idle repaint counts; these are not GPU
frame-rate guarantees. A normal preview uses real connections: inspect captures
before sharing them. Offscreen rendering is not a real desktop integration test.

### Screenshots and launch video

`demo/run` renders README stills and videos offscreen from the fictional
collector `demo/fixtures/outbound-engine`, in temporary Quickshell and XDG
directories with `TZ=UTC`; it never starts the real collector or changes the
bar. Stills are saved as undithered 256-color palette PNGs through `ffmpeg`,
about a third of the lossless size. Regenerate them after visible UI changes:

```bash
DEMO_SCENE=Screenshots DEMO_STILLS=/tmp/outbound-shots demo/run
cp /tmp/outbound-shots/overview.png preview.png
cp /tmp/outbound-shots/{country,connections}.png docs/screenshots/
```

Without `DEMO_SCENE`, or with `DEMO_SCENE=Launch`, it renders the 28.8 s launch
video; pass a soundtrack with `DEMO_AUDIO` and its start offset with
`DEMO_AUDIO_START`. Audio and rendered videos are not versioned.

## Performance and manual connections

Measure the current collector using controlled local sockets:

```bash
python3 -B tools/benchmark_backends.py --samples 30
# Compare a previously built Ruby binary:
python3 -B tools/benchmark_backends.py --reference-ruby /path/to/previous/outbound-engine
```

The harness reports aggregate timings, CPU, memory, descriptors and counts;
it does not save observed IPs, names or raw snapshots. No external requests are
made. `--pairs`, `--samples` and `--idle-seconds` control the workload.

For a deliberate live HTTPS test, run `./test-connections.sh` with the UI open.
It sends HEAD requests to up to five public targets for two minutes, reconnecting
at most once every five seconds. Ctrl+C stops it. Filter by `python3`; DNS/CDNs
determine the actual countries. This manual helper is not part of the offline
suite. `--duration` and `--host` select duration and targets.
