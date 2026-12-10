# Changelog


## [0.5.6](https://github.com/aimuzov/kumiko/compare/v0.5.5...v0.5.6) (2026-12-10)

### Bug Fixes

* **hotkeys:** use Ctrl+Alt for workspace selection, directional focus and stacking in the recommended profile.

## [0.5.5](https://github.com/aimuzov/kumiko/compare/v0.5.4...v0.5.5) (2026-11-22)


### Bug Fixes

* **wm:** recover pending resize checks for resizable windows ([601ba1c](https://github.com/aimuzov/kumiko/commit/601ba1c211a5d4224a534ba42b84eecc33f5c59c))
* **wm:** recover pending resize checks from observed window changes ([e79e351](https://github.com/aimuzov/kumiko/commit/e79e3513f697f287bfb3041e43192ff7b30e6bd2))
* **wm:** verify applied AX sizes after write errors ([0a9288d](https://github.com/aimuzov/kumiko/commit/0a9288d81df76a82de0cbd3ff2ced6e5590a68c0))

## [0.5.4](https://github.com/aimuzov/kumiko/compare/v0.5.3...v0.5.4) (2026-11-15)


### Bug Fixes

* **input:** preserve modifiers and reset interrupted keyboard state ([cc3b2d3](https://github.com/aimuzov/kumiko/commit/cc3b2d30c750c08e5526072e92aefdefa191f6cf))
* **input:** preserve modifiers and reset interrupted keyboard state ([d1474fe](https://github.com/aimuzov/kumiko/commit/d1474fecc629e3f63016b6e1aad960e2c1c2c46a))
* **input:** stop remaining actions when the input session changes ([df1d37c](https://github.com/aimuzov/kumiko/commit/df1d37cf412ea641ecfd9698ffd1ebb3758c39cd))
* **input:** stop remaining actions when the input session changes ([04f58f4](https://github.com/aimuzov/kumiko/commit/04f58f4163ec389f098137381c93ce751b0e3138))

## [0.5.3](https://github.com/aimuzov/kumiko/compare/v0.5.2...v0.5.3) (2026-11-15)


### Bug Fixes

* **wm:** float windows with a fixed axis and remove Steam workarounds ([d57faee](https://github.com/aimuzov/kumiko/commit/d57faeeeadb2f70bb0ede5dc6f9b1c70794271a4))
* **wm:** keep fixed-axis windows floating and remove Steam workarounds ([7428a01](https://github.com/aimuzov/kumiko/commit/7428a01ff9b8df4ee31943b26dd86b9a0afe61f6))
* **wm:** refresh stale tiling eligibility without losing probe state ([c603418](https://github.com/aimuzov/kumiko/commit/c6034181fc5071680478c1ccec3af30785153595))
* **wm:** refresh stale tiling eligibility without losing probe state ([e41da61](https://github.com/aimuzov/kumiko/commit/e41da615e47b75b599459439941931cdcb90d458))

## [0.5.2](https://github.com/aimuzov/kumiko/compare/v0.5.1...v0.5.2) (2026-11-09)


### Bug Fixes

* **wm:** reconcile shadow changes queued during a scan ([c46adb8](https://github.com/aimuzov/kumiko/commit/c46adb8cdbf2a15695650603a48fe01ccffd1eda))
* **wm:** restore missing window shadow suppression ([e0b177e](https://github.com/aimuzov/kumiko/commit/e0b177e616fd6f981145377bcc0b4f700dce59c7))
* **wm:** restore missing window shadow suppression ([69d8351](https://github.com/aimuzov/kumiko/commit/69d8351c0b8506435718d171b92102687f00b36c))

## [0.5.1](https://github.com/aimuzov/kumiko/compare/v0.5.0...v0.5.1) (2026-11-07)


### Bug Fixes

* build universal releases for Intel and Apple Silicon ([827f959](https://github.com/aimuzov/kumiko/commit/827f95948abe99eef3b92b1817111bd98f2b49b9))

## [0.5.0](https://github.com/aimuzov/kumiko/compare/v0.4.2...v0.5.0) (2026-11-01)


### Features

* add Sparkle app updates ([17a1079](https://github.com/aimuzov/kumiko/commit/17a1079bc5f4d90f7ec381f21a0b8fa5cd99dd42))


### Bug Fixes

* address Sparkle update review findings ([9c25cd0](https://github.com/aimuzov/kumiko/commit/9c25cd06b5008efe15be7b28b469c1f9ffc5d7f0))

## [0.4.2](https://github.com/aimuzov/kumiko/compare/v0.4.1...v0.4.2) (2026-11-01)


### Bug Fixes

* keep hotkeys working in password fields and clear stale bar hover ([6dee5b1](https://github.com/aimuzov/kumiko/commit/6dee5b1803a8429f207d9af0af9c20070f4bba02))
* preserve hover on unchanged bar items when switching workspaces ([7bdbbcd](https://github.com/aimuzov/kumiko/commit/7bdbbcd9cbbca379a4d528c14258c7b6c1fe68b7))

## [0.4.1](https://github.com/aimuzov/kumiko/compare/v0.4.0...v0.4.1) (2026-10-29)


### Bug Fixes

* count a drag along one axis as a drag when the other size shifts ([2d38ea7](https://github.com/aimuzov/kumiko/commit/2d38ea76d7d52a23d5871534e58c603b7c7a1649))
* keep an app's windows in the layout until its unhide shows in them ([a036fd3](https://github.com/aimuzov/kumiko/commit/a036fd34161b3a840ad8bea29a3727621fd613e7))
* keep the grid when two windows swap places ([25b86b1](https://github.com/aimuzov/kumiko/commit/25b86b10606cd299c5d4ed26e0262db409a15c51))
* keep the grid when two windows swap places ([8483162](https://github.com/aimuzov/kumiko/commit/84831624986a0a142db653efc1fb9868d961b7eb))
* keep the windows behind a stack in place through resizes, cycles and leaving the layout ([297efdd](https://github.com/aimuzov/kumiko/commit/297efddf2482b99e9e084c9c8e59a57b6952d97b))
* keep the windows behind a stack out of sight ([f974bc3](https://github.com/aimuzov/kumiko/commit/f974bc38ea6b65bf46e63dd1b59e0925bf404c70))
* keep the windows behind a stack out of sight ([5dfe19d](https://github.com/aimuzov/kumiko/commit/5dfe19db4bed21a28e06a0b9e64980b1b225a40b))
* keep the windows of an app being unhidden in the layout ([95c216b](https://github.com/aimuzov/kumiko/commit/95c216b50517143227278dfa8c4c97ce14926dc2))
* let a window back in a stack go off screen again before its float frame lands ([b9d6500](https://github.com/aimuzov/kumiko/commit/b9d65000720e3c5cbf707a213f61a69ea504ee17))
* resend a frame still on its way and finish a cycle onto the focused window ([77fd11f](https://github.com/aimuzov/kumiko/commit/77fd11f4779903351c108e442d6f3f19564aa08d))

## [0.4.0](https://github.com/aimuzov/kumiko/compare/v0.3.0...v0.4.0) (2026-10-27)


### Features

* apply recommended settings from the General page ([c0c71a4](https://github.com/aimuzov/kumiko/commit/c0c71a4faf27a84516a679138a583c74dcf73a67))
* apply recommended settings from the General page ([93c880c](https://github.com/aimuzov/kumiko/commit/93c880caa7a2ff8bc23e9680df9ab059a2ce96ab)), closes [#86](https://github.com/aimuzov/kumiko/issues/86)
* edit the borders' exceptions in settings ([69de11c](https://github.com/aimuzov/kumiko/commit/69de11cf3becf0dac3211c5d28722b8b455ce4f6))
* edit the borders' exceptions in settings ([ba63edb](https://github.com/aimuzov/kumiko/commit/ba63edbadc3da9a6d5c6e200da0b996135e73cc1)), closes [#81](https://github.com/aimuzov/kumiko/issues/81)
* follow the reviewed preset: two modes, own frame colour, no rare apps ([576c10a](https://github.com/aimuzov/kumiko/commit/576c10aeecb980b0b2c319f383f6f6a62f979727))
* leave a forgotten hotkey mode on a timeout, a click or another app ([4f4c29d](https://github.com/aimuzov/kumiko/commit/4f4c29d955e7998d72ce48b3cae0c8e0d2e02a70))
* send crash reports to Sentry ([2810fb7](https://github.com/aimuzov/kumiko/commit/2810fb77a7f1b3a58b31dd4031b531fc80948f88))
* send crash reports to Sentry, off with [telemetry] crash_reports = false ([2077c5f](https://github.com/aimuzov/kumiko/commit/2077c5f5d235dc6642d6bbb879be51abcfefc5ca))
* switch the system appearance from the menu and the CLI ([f07fee6](https://github.com/aimuzov/kumiko/commit/f07fee67e681a3fa63fd9b8d06c930a5431020a3))
* switch the system appearance from the menu and the CLI ([cdd994b](https://github.com/aimuzov/kumiko/commit/cdd994bfb8c69f661955852fd21503e65c9a1128))


### Bug Fixes

* drop the hotkey mode line from the status bar menu ([5764b74](https://github.com/aimuzov/kumiko/commit/5764b74de0d2d9c899aeb1820121f9c79b0cecdf))
* drop the hotkey mode line from the status bar menu ([4b57fe6](https://github.com/aimuzov/kumiko/commit/4b57fe6043c9299fe3e0ba6568cfde24ab052c3c)), closes [#87](https://github.com/aimuzov/kumiko/issues/87)
* give a square window a square frame ([062f87a](https://github.com/aimuzov/kumiko/commit/062f87a1a52fd835fd56ef59d0a6d5718668dee3))
* hide a helper's windows along with the app that owns them ([9a7e75e](https://github.com/aimuzov/kumiko/commit/9a7e75eba7fbab729ebed2c8f9fa057bcbbfb896))
* keep an app shown while its helper has a window on a shown workspace ([4dd4f47](https://github.com/aimuzov/kumiko/commit/4dd4f47538dd45b30a749070a17709c080294609))
* keep earlier backups when the preset is applied again ([e7ff79a](https://github.com/aimuzov/kumiko/commit/e7ff79ae3aedadbcf09c920d3d107695aa6be4a3))
* show one bar icon for an app and its helper ([9cce076](https://github.com/aimuzov/kumiko/commit/9cce0767c12e4d9dcc0f0f26d07ee5dc7e462bcf))
* show the settings' workspace when cmd-tab brings kumiko forward ([14d0502](https://github.com/aimuzov/kumiko/commit/14d0502ea076c455e75b5c9c0ccec7fcddced84f))
* show the settings' workspace when cmd-tab brings kumiko forward ([565f26a](https://github.com/aimuzov/kumiko/commit/565f26a06d6f9fec41d225fd6eae5c8c934f38c0)), closes [#83](https://github.com/aimuzov/kumiko/issues/83)
* tile windows that an app draws in a helper process, like Steam's ([35ffebb](https://github.com/aimuzov/kumiko/commit/35ffebb5823ae6a2c5bede3b9554908c737a4478))
* tile windows that an app draws in a helper process, like Steam's ([920f1c1](https://github.com/aimuzov/kumiko/commit/920f1c1bf92eec9c1d68cc00f9cc349ed75a13da)), closes [#79](https://github.com/aimuzov/kumiko/issues/79)

## [0.3.0](https://github.com/aimuzov/kumiko/compare/v0.2.0...v0.3.0) (2026-10-27)


### Features

* keep floating windows on screen after a drag ([5813d75](https://github.com/aimuzov/kumiko/commit/5813d7522a740b7bf311d3fbd69e97e40ca6a134))


### Bug Fixes

* leave a window alone if its workspace was hidden during the drag ([1936c6a](https://github.com/aimuzov/kumiko/commit/1936c6ab94a70be481001bf9ac852c9c3b6fb257))

## 0.2.0 (2026-10-26)

The first release: kumiko tiles windows into workspaces, draws a bar and a frame, takes hotkeys and
Vim modes, and edits all of its config from a settings window.

### Windows and workspaces

* Windows split the screen, sit in one stack or float, chosen per workspace.
* A workspace lives on a display: `main`, `external`, `builtin` or a screen's name, and `main` is
  the one System Settings calls main.
* Apps open on their workspace in the order the file lists them, each with a size of its own.
* Window rules pick windows by app, title or window ID. Settings windows and windows that cannot be
  resized float on their own.
* A group of native tabs takes one place in the layout instead of one per tab.
* Floating windows stay above the tiled ones and window shadows can go, with the scripting addition
  in Dock.
* Pressing a window's edge resizes it instead of clicking the desktop.

### Settings window

* Every section of the config is edited here, and only the lines that change are written.
* Workspaces sit in islands per display and move by dragging; each has its layout and app sizes.
* Window rules take exceptions picked from open windows by title or ID.
* Hotkeys are recorded by pressing them, actions come from a list, and modes come and go.
* The Vim page sets the apps it stays out of, its start commands and the Russian layout in Normal
  mode.
* Menu bar items move between shown and hidden by dragging.
* Cmd-W closes the window, a rule can tile it, and it looks right in full screen.

### Bar

* Built in, in place of sketchybar, looking like the macOS menu bar, with a scale.
* A click on a workspace shows it, on an app's icon focuses its window, on the time opens Calendar
  on its workspace, on the battery shows its percentage, on the input source switches it.
* A plus after the workspaces adds one, and icons grow under the pointer like the Dock's.
* Labels over the items and a highlight under the pointer.
* The icons and numbers of hidden workspaces are easier to see.
* Caffeinate stays on across restarts.

### Also

* A frame around the focused window, in the accent colour unless one is picked.
* Hotkeys with modes and key remaps, and Vim modes in any text field.
* Menu bar items hide the way Ice hides them.
* The menu bar icon shows the workspaces and the hotkey mode, and can pause kumiko.
* kumiko has an icon of its own.
