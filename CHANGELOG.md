# Change Log

All notable changes to the extension will be documented in this file.

## [v0.7.0] - 2026-05-22

- Avoid xarray object refresh retries before a notebook kernel is usable, reducing
  startup churn around Jupyter kernel initialization.
- Add `erlab.restoreWatches` to reconnect saved ImageTool Manager watched rows from
  the command palette, notebook context menu, and xarray Objects panel.
- Add ImageTool Manager target selection for watch, restore, and ImageTool actions,
  including a manager Quick Pick when multiple manager targets are available.

## [v0.6.0] - 2026-04-27

- Add `erlab.kernel.commandTimeoutMs` to configure ERLab kernel command timeouts, with
  safer timeout handling that avoids interrupting unrelated queued user code.
- Fix ERLab GUI tool launches so a started Qt window can continue opening after the
  local command timeout instead of showing a misleading timeout error.
- Fix xarray discovery with older `erlab` versions by hiding unavailable watch controls
  instead of failing the Objects panel query.
- Keep xarray Objects, Detail, hover, and context actions tied to the correct notebook
  as focus changes, background executions finish, or stale refreshes complete.
- Keep cached xarray entries visible after temporary refresh errors and wait before
  retrying the kernel query.
- Prevent ERLab-owned timers and kernel waits from delaying VS Code shutdown.
- Harden HTML fallback parsing for marimo kernel errors and restrict GitHub Actions
  token permissions.

## [v0.5.0] - 2026-02-15

- Add marimo notebook support for xarray workflows and ERLab interactive tools,
  including watch/unwatch via the latest erlabpy watcher API. Marimo integration
  requires `erlab>=3.20.0`.
- Remove the hard `ms-toolsai.jupyter` manifest dependency so marimo-only setups do not
  require Jupyter to be installed.
- Standardize kernel error handling across Jupyter and marimo with structured envelope
  execution so errors surface reliably with concise alerts.
- Show an explicit upgrade message when watch/unwatch or watched-status APIs are used
  with `erlab<3.20.0`.

## [v0.4.2] - 2026-02-01

- Fix a regression introduced in v0.4.1 where queued kernel timeouts could interrupt
  user code before the queued execution started.

## [v0.4.1] - 2026-02-01

- Add a queue timeout for kernel output executions so a kernel that never starts running
  the requested code no longer hangs indefinitely.
- Increase the xarray cache refresh debounce to 300ms to reduce rapid refresh churn when
  switching notebooks.
- Add CI matrix testing against VS Code Insiders to catch API changes early.
- Add Jupyter API contract tests to detect breaking changes in kernel type structures.

## [v0.4.0] - 2026-01-21

- Hide ERLab magic actions and ImageTool status bar items when the `erlab` package is
  not available in the active kernel, while keeping xarray inspection features active.
- Open the xarray Detail panel from the Jupyter Variables view.
- Add the `erlab.openDetail` command with command palette support and a variable picker
  when invoked without arguments.
- Add a filter button in the xarray Objects panel to show/hide DataArray, Dataset, and
  DataTree entries.

## [v0.3.2] - 2026-01-21

- Add timeouts for kernel output queries with best-effort kernel interrupts and warn on
  slow kernel executions in logs.
- Hide "Show in ImageTool" button for Datasets and DataTrees.
- Make xarray list refreshes lightweight and refresh per-variable metadata on demand for
  hovers.
- Clear the xarray detail panel when the selection is cleared in the xarray Objects view.
- Select the corresponding row in the xarray Objects view when opening details from a hover.

## [v0.3.1] - 2026-01-14

- Fix xarray objects disappearing after watch/unwatch or ImageTool actions, and make
  refresh re-query the kernel to restore list state.

## [v0.3.0] - 2026-01-14

- **Breaking**: Rename command namespace from `erlab.dataArray.*` to `erlab.xarray.*`
  and settings from `erlab.dataArray.*` to `erlab.xarray.*`.
- Add support for `xr.Dataset` and `xr.DataTree` in the xarray Objects panel, hover
  provider, and detail view.
- Rename "DataArrays" panel to "xarray Objects" and "DataArray Detail" to "xarray
  Detail".
- Dataset and DataTree objects can be pinned and inspected, but Watch and ImageTool
  features remain DataArray-only.
- Add "More..." button to DataArray hover menu with quick access to additional tools:
  `ktool`, `dtool`, `restool`, `meshtool`, `ftool`, and `goldtool`.
- Show persistent icons in the xarray tree view: an eye icon for watched DataArrays and
  type-specific icons for DataArray, Dataset, and DataTree.

## [v0.2.1] - 2026-01-13

- Add settings to configure DataArray HTML representation verbosity:
  `erlab.dataArray.displayExpandAttrs`, `erlab.dataArray.displayExpandCoords`, and
  `erlab.dataArray.displayExpandData`.
- Increase performance and reliability of DataArray detection in hover provider.
- Add logging to the extension output channel for easier debugging.

## [v0.2.0] - 2026-01-12

- Add DataArrays and DataArray Detail panels for browsing and inspecting DataArrays.
- Enrich hover actions to open details, pin, watch, and open ImageTool.

## [v0.1.0] - 2026-01-12

- Extend compatibility down to VS Code 1.99.0.
- Rename `erlab.manager` to `erlab.itool`.
- Add `erlab.itool.useManager` setting to control ImageTool manager usage.
- Show a notebook cell status bar button to open DataArray variables in ImageTool.

## [v0.0.2] - 2026-01-10

- Add an icon for the extension.
- Update packaging information in `package.json`.

## [v0.0.1] - 2026-01-10

- Initial release of the extension.
