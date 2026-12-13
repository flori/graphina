# Changes

## 2026-12-13 v0.8.0

### Features
- Added `cpu_clock_bzy` panel to `x86_64-linux.yml` defaults, utilizing
  `turbostat` to display busy-core clock speed.
- Added `cpu_package_power` and `cpu_core_power` panels to `x86_64-linux.yml`
  defaults, utilizing `turbostat` to display package and core power
  consumption.
- Added `as_integer` formatter to `Graphina::Graph::Formatters` to round
  numeric values and return their string representation, intended for unitless
  integer displays such as fan RPM.

### Improvements
- Updated `case_fan_rpm`, `cpu_fan_rpm`, `pump_fan_rpm`, and `gpu_fan_rpm`
  panels in `x86_64-linux.yml` to use the `as_integer` formatter instead of
  `as_default`, removing trailing `.0` from RPM values.
- Added `-n` flag to all `sudo` invocations in `x86_64-linux.yml`,
  `x86_64-darwin.yml`, and `arm64-darwin.yml` to prevent TTY password prompts
  from blocking the render loop; missing credentials now result in an empty
  panel.

### Documentation
- Added a note to `README.md` recommending a scoped `NOPASSWD` rule under
  `/etc/sudoers.d/` for `turbostat` and `powermetrics` to support
  non-interactive `sudo` usage.

## 2026-12-13 v0.7.0

### Features
- Enter and exit alternate screen mode in `Graph#start` and `Graph#stop` to
  preserve the terminal state.
- Add `exit_alternate_screen` to the `at_exit` handler in
  `Graph#install_handlers` for clean terminal restoration on exit.

### Build & CI
- Update `term-ansicolor` dependency from `~> 1.11` to `~> 1.13`.
- Bump GitHub Actions: `actions/checkout` to **v7**,
  `actions/configure-pages` to **v6**, `actions/upload-pages-artifact` to
  **v5**, and `actions/deploy-pages` to **v5**.
- Update `ruby-version` to **4.0** in the static pages workflow.
- Bump `rubygems_version` to **4.1.2** and `gem_hadar` to **>= 2.28.1** in
  `graphina.gemspec`.

## 2026-11-19 v0.6.0

### Improvements
- Removed the unused `normalize_value` method from `Graph`.
- Explicitly supported the `:single` resolution mode in
  `Graph#draw_graph` by replacing the `else` clause with `when
  :single`.

### Documentation
- Corrected the YARD documentation for `Graph#initialize`, including
  a typo fix and adding a missing `@raise` tag for
  `adjust_brightness`.
- Added YARD documentation for the private `Graph#perform` method.
- Added a missing `@raise` tag for dimension mismatches in
  `Display#-` and fixed missing periods in the `Display` class
  documentation.
- Added `@attr` documentation for the `Panel#title` accessor.
- Added documentation for the `true_coloring` parameter in
  `Graph#initialize`.
- Replaced the `yard.md` cheatsheet with a documentation guide
  for AI assistants, including a complete `Document` class example.

## 2026-01-12 v0.5.0

### Features
- Added GPU monitoring sections for fan, clock, and temperature
  metrics to the `x86_64-linux.yml` configuration.
- Enhanced `x86_64-linux.yml` with hardware fan monitoring support
  for case, CPU, and pump fans.
- Added comprehensive CPU and memory monitoring sections to all
  platform configurations.
- Included proper sensor command support for AMD GPU monitoring in
  `x86_64-linux.yml`.

### Improvements
- Standardized color schemes across all platform configurations.
- Updated memory usage color from `#689d6a` to `#fabd2f` in
  `x86_64-linux.yml`, `arm64-darwin.yml`, and `x86_64-darwin.yml` for
  better visual contrast and readability.
- Introduced new documentation headers for `arm64-darwin.yml`,
  `x86_64-darwin.yml`, and `x86_64-linux.yml`.

### Documentation
- Added detailed inline documentation and a `usage` method with
  comprehensive help text for the `graphina` command.
- Included descriptive comments at the top of the file explaining
  Graphina's purpose and features.

### Build & CI
- Added `CHANGES.md` to the list of files included in the gem.
- Updated the `Rakefile` to include `CHANGES.md` in the gem build
  process.
- Added a `CHANGES.md` file to track version history and changes.

## 2025-12-19 v0.4.1

### Build & CI
- Updated `gem_hadar` development dependency from **2.8** to **2.10**.

## 2025-12-18 v0.4.0

### Improvements
- Bumped `tins` dependency from **1.45** to **1.49**.
- Refactored `as_hertz` to use the `:si_uc` format option from
  `tins`, replacing manual SI prefix construction.

### Build & CI
- Updated `rubygems` requirement from **3.7.2** to **4.0.2** in the
  gemspec.

## 2025-12-16 v0.3.0

### Features
- Add support for the `arm64-darwin` platform in `Graphina::Setup`.
- Introduce `arm64-darwin.yml` default panel configuration for Apple
  Silicon macOS systems.
- Update CPU clock command for `x86_64-darwin` to use `powermetrics`
  with `-i 100 -n 9` flags.

### Improvements
- Enhance the `as_hertz` method in `Graphina::Graph` to use custom
  prefixes instead of `Tins::Unit.format`.
- Standardize titles for `x86_64-darwin.yml` and `x86_64-linux.yml`.
- Change the title format for all metrics from "(%)" to "%" for
  consistency.

### Build & CI
- Add `lib/graphina/panel/defaults/arm64-darwin.yml` to `s.files` in
  `graphina.gemspec`.

### Documentation
- Update `README.md` to reflect that installation now includes config
  inference and installation.
- Simplify CPU usage extraction command in `README.md` by removing the
  `grep` step.
- Refactor temperature sensor data extraction in `README.md` to use a
  single `awk` command.

## 2025-12-13 v0.2.0

### Features

- Added a `structure` namespace with a `tree` command for project
  layout analysis.
- Introduced `Graphina::Setup` to handle installation of default
  panel configurations.
- Added a `-S` command-line option to install predefined panel
  configs from `lib/graphina/panel/defaults/`.
- Included default panel configurations for `x86_64-darwin` and
  `x86_64-linux` platforms.

### Improvements

- Renamed `cpu` panel to `cpu_usage_percentage` in documentation.
- Renamed `memory` panel to `memory_usage` in documentation.
- Added a `memory_usage_percentage` panel with percentage
  calculation.
- Renamed `temperature` panel to `cpu_temperature` in documentation.

### Build & CI

- Updated `VERSION` file from **0.1.1** to **0.2.0**.
- Modified `graphina.gemspec` to reflect version **0.2.0** and added
  `lib/graphina/setup.rb` to `extra_rdoc_files` and `files`.
- Updated `lib/graphina/version.rb` from **0.1.1** to **0.2.0**.

### Documentation

- Updated `README.md` with documentation for panel configuration
  setup and usage.

## 2025-11-29 v0.1.1

### Improvements
- Replaced the generic degree symbol with the specific `℃`
  Unicode character for Celsius temperature display.
- Added platform-specific `panels.yml` configuration examples,
  including Linux monitoring commands, to the documentation.

### Build & CI
- Updated the gemspec to include `img/graphina.png` in the
  package files.

### Documentation
- Added a `Screenshots` section to the README with a reference
  to `img/graphina.png`.

## 2025-10-30 v0.1.0

### Features
- Added `Graphina::Panel` class to manage graph display settings.
- Added `Graphina::Panel::Chooser` module for interactive panel selection.
- Added `Graphina::GraphinaConfig` module for XDG-compliant configuration
  management.
- Added `-P PANEL` command-line option to select predefined panel
  configurations.
- Added interactive panel selection when no panel is specified.
- Added `const_conf`, `amatch`, and `search_ui` dependencies.

### Improvements
- Updated `format_value` to accept `String` types in addition to `Symbol`
  for method calls.
- Reorganized gem requires to follow proper dependency order.

### Documentation
- Added YARD documentation guidelines and cheatsheet to project context
  files.
- Documented panel configuration system and interactive selection.
- Updated README to reflect XDG base directory specification.
- Documented the `-e` option for executing external data commands.
- Improved examples to show proper usage with system commands like `top`
  and `free`.
- Removed incorrect parameter documentation from the `clear` method.

## 2025-10-27 v0.0.0

- Start
