# Changelog

## 0.3.1 - 2026-12-11

- Update the development dependencies `cross-spawn`, `brace-expansion`, and `js-yaml` to patched versions.
- Remove vulnerable `glob` from the lint toolchain by updating `flat-cache` to a version that no longer depends on `rimraf`.
- No changes to exporter behavior, configuration, or runtime dependencies.

## 0.3.0 - 2026-09-11

- Add an exporter session start metric for VictoriaMetrics alert rules that need to ignore event-driven states received before the current Signal K/plugin session.

## 0.2.3 - 2026-07-14

- Reduce CPU usage for string-valued metrics by replacing full-store scans with direct string-series indexing.
- Avoid flattening object subtrees that cannot match a whitelist.

## 0.2.2 - 2026-07-03

- Ignore empty Signal K paths to avoid invalid Prometheus metric names.
- Avoid repeated Prometheus HELP and TYPE lines for multi-source metrics.
- Reduce all-sources CPU usage by avoiding full-store preferred-source scans.
- Prune stale metrics while processing deltas.

## 0.2.1 - 2026-07-03

- Keep `signalk_path` set to the original Signal K path when object values are flattened into scalar metrics.

## 0.2.0 - 2026-07-03

- Add a source export policy option with preferred-only and all-sources modes.
- Add a `preferred` metric label when all sources are exported.

## 0.1.7 - 2026-07-03

- Use the Signal K subscription manager for delta subscriptions.

## 0.1.6 - 2026-07-03

- Add the original Signal K path as a `signalk_path` metric label.

## 0.1.5 - 2026-07-02

- Add Signal K App Store screenshot metadata.
- Include a Prometheus query screenshot in the published package.
- Add release notes for published package versions.

## 0.1.4 - 2026-07-02

- Maintain the fork under the `signalk-prometheus-exporter-macjl` package name.
- Add automated Signal K plugin CI coverage across supported Node.js platforms.
- Replace legacy development tooling with maintained StandardJS linting.
- Add tests for Prometheus metric rendering, filtering, label escaping, and lifecycle cleanup.
- Document the Prometheus scrape endpoint and example output.
