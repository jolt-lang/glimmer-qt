# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-24

### Changed

- glimmer is pinned to v0.2.5. Its reconciler skips an element whose hiccup
  equals the last render's, so a controlled `:text`, `:checked` or `:value` is
  no longer reapplied over a native edit when nothing on that element changed.
  It is still reapplied when any prop or handler on it did. (#9)
- The release workflow leaves a release made by hand for a tag as it is. (#7)

## [0.1.1] - 2026-11-12

### Changed

- glimmer is pinned by its v0.1.8 tag. It was pinned to the untagged v0.1.7
  commit, and v0.1.8 adds only a regression test and a README note. (#3)

## [0.1.0] - 2026-11-09

### Added

- A Qt Quick backend for glimmer, with a native bridge built by `jolt native`
  or `./build-native`. Roots, widgets, callbacks and timers have explicit
  lifetimes, and reload and teardown detach subscriptions at once.
- Typed Qt property marshalling with explicit reset semantics, typed QObject
  methods and owned signal subscriptions.
- Custom QML and native Qt control registration, application image providers
  and factory completion hooks.
- Independent windows, layout geometry and overlay primitives, and
  monitor-aware overlay window controls.
- Pointer events, wheel propagation and drag capture. Focus, accepted key
  events and scoped shortcuts.
- Scrolling and Unicode-aware multiline text controls, sliders and progress
  controls, image binding, and a Qt Multimedia playback surface.
- Owned dialogs and a native image chooser, a system tray with native menu
  actions, and a typed clipboard and desktop service facade.
- Owned GUI scheduling and repeating timers.
- Counter and hello examples, and a shared test runner (`jolt test` or
  `./bin/test`).
- Container children are ranked with sparse integers, and removing a subtree
  invalidates only that subtree's handles, so keyed shuffles, row removal and
  disposal stay cheap on large lists.
- A dependency on upstream jolt-lang/glimmer. Jolt 0.8.22 or newer is needed
  for linear reconciliation of children, because earlier releases give every
  atom the same hash.
