---
name: agent-desktop-macos
tags: macos-automation, accessibility, ax, tcc, ai-agent, gui-automation, cli
requirements:
  - agent-desktop
description: >
  macOS setup and troubleshooting for agent-desktop: accessibility permissions,
  native element identity, application-owned surfaces, and headless refusals.
---

# agent-desktop on macOS

Use the core skill's headless observe, act, verify workflow. A platform capability
never authorizes `--headed`; only the user's explicit request does.

## Setup and permissions

The sandbox provider on macOS is `macos`: a macOS VM that needs an Apple Silicon Mac, macOS 13 or later on the host and in the guest, and Xcode Command Line Tools. The first setup needs a person in the guest window; clones need none. See `agent-browser.dev/desktop/sandboxes/macos`.

`agent-desktop status` reports `permissions` and `supported_surfaces`. Accessibility must be `granted` for observation and actions; Screen Recording must be `granted` for screenshots, including session screenshot artifacts. Grant access to the app that launches the CLI and to the binary if listed separately. Ask the user to change the relevant privacy permissions, then confirm with `agent-desktop permissions`. A new CLI call sees a new grant; a batch retains its process's cached report.

`permissions` does not prompt. Requests use a bounded isolated helper.
The permission guide opens a visible settings page and guide panel, so ask the
user before starting it. It offers the app that started agent-desktop's process
tree: under tmux, the app that started the tmux server, which can differ from
the terminal you attach from; under SSH, the real `agent-desktop` binary (an npm
symlink resolves to the file macOS records the grant against). Automation may report
`unknown` when consent would require a prompt, and while System Events is not running; `permissions --request` starts System Events first, and the prompt gets at most 5 seconds (`PERM_DENIED`, `details.kind` `automation_permission_pending`: answer it, then run `permissions` again); a System Events that does not start returns `APP_UNRESPONSIVE` with `details.kind` `automation_target_unavailable`. `status` reports `session.state`; on `screen_locked` or `no_console_session` a failed command returns `ACTION_FAILED` with that `details.kind` and keeps its delivery disposition, so ask the user to unlock the Mac. `press` sends letters and punctuation on the keys that type them in the active layout (`press cmd+a` works on AZERTY) and refuses a `cmd` combo when the layout cannot be read.

## Platform behavior

- Native AX element tokens identify individual controls, including twins, and name the process that owns the element, so a hosted control such as a permission password field works while its owner runs. A stale token never falls back to a look-alike search; refs from older binaries keep the host check. Elements without a token follow the core skill's uniqueness rule.
- A snapshot of an `AXTable` or `AXOutline` keeps only the rows on screen, reports the total in `children_count` and sets `data.complete` false. `snapshot --root <ref>`, `find` and `wait` read every row.
- `launch` takes a display name, the name in the Mac's own language (`Calculadora`) or a bundle ID. On a running app, `--env` and a non-path `--arg` refuse with `not_delivered`.
- `list-windows` also lists a floating or panel window an app raises above the normal level, as accessory apps do with settings and panels, while it is on screen.
- `list-windows` also lists a window on another Space or in full screen. `snapshot` and ref actions reach it without switching Spaces; `screenshot` returns `ACTION_FAILED` until its Space is active.
- `move-window` and `resize-window` report a window the system holds short of the request as `delivered_unverified` with `details.position_held` or `details.size_held`.
- `menu` and `menubar` observations are application-owned and can omit `data.window`. An app without an ordinary window may still expose process-owned surfaces. Inspect `supported_surfaces` rather than assuming every surface exists.
- `supported_surfaces` lists 10 macOS kinds: `window`, `focused`, `menu`, `menubar`, `sheet`, `popover`, `alert`, `dock`, `menu-bar-extras`, and `notification-center`. `open-system-surface` opens only `notification-center` on macOS: a closed center opens through the Clock status item and needs `--headed`, returning `delivered_verified` with `data.window` carrying the panel's `w-<id>`, while an open center succeeds headless with `not_delivered` and the same `data.window`. `dock` and `menu-bar-extras` are always visible and return `INVALID_ARGS`; read them with `snapshot --surface`.
- A web popup of `menuitem` nodes with no menu container is a `context_menu` surface, unless a landmark holds it. `click` stops at the first delivered action; only `select` goes on to `AXShowMenu` and `AXOpen`, and it closes a menu a failed try left open.
- `click` never runs `AXOpen` on a member of a selectable collection: an element that reports `AXSelected`, or one below an element that reports `AXSelectedChildren`, `AXSelectedRows` or `AXSelectedCells`, such as a file icon. It selects the member. Use `double-click` to open it.
- `press --app` headless: `return` and `escape` run as accessibility actions on the focused element. Any other key needs a focused element in the app (`ACTION_FAILED`, `details.check: process_focus`, `not_delivered` otherwise). A modifier shortcut never runs a menu item: `click` the item.
- `agent-desktop press escape --app <app>` closes an open menu or popover with its cancel action when no focused element takes Escape, and reads that it closed; with `--window-id <id>` it closes the surface that window or the app shows. A popover can appear a moment after the click that opens it: read it with `snapshot --app <app> --surface popover`.
- `list-surfaces` lists the open menus and overlay or panel surfaces of the selected application instance: window-owned sheets, alerts, and popovers, status-bar menus under `AXExtrasMenuBar` (direct or grouped), and system panels such as Control Center and Notification Center (classified as `alert`). Ordinary windows are listed by `list-windows`. `list-surfaces`, `wait --surface`, `snapshot --surface`, and saved-ref resolution share one classifier, and every `w-<id>` surface it reports is readable with `snapshot --surface <type> --app <app>` or `--window-id <id>`, `snapshot --surface window --window-id <id>`, `list-surfaces --window-id <id>`, `find --surface <type> --app <app>`, and `wait --surface <type> --app <app>`.
- Clicking a status-bar extra verifies the menu or system panel it opens and reports it in `data.surfaces`. Open status-bar menus under `AXExtrasMenuBar` are found by `snapshot --surface menu --app <app>`, `wait --surface menu --app <app>`, `wait --menu --app <app>`, and `press escape --app <app>`. Control Center dismisses the whole panel on Escape, even from inside a module view.
- `mouse-click --window-id <id> --window-xy X,Y` is headless: live window frame, presses the element under the point, else posts a click to the app (the posted click is refused unsent if another window covers the point); a click that would show a menu or open a dialog (a right click, a Ctrl-click, a popup button, a menu button, a combo box, a label ending in an ellipsis, an element or ancestor that cannot be read) is refused with `POLICY_DENIED` without `--headed`; never raises the window or moves the pointer. Prefer `click` on a ref. In a native file panel, click a sidebar cell, `select <list ref> <file name>`, then click Open.
- Notifications read Notification Center. `list-notifications` refuses with `POLICY_DENIED` while Notification Center is closed because opening it takes focus, and works headless once the panel is open. Use `snapshot --surface notification-center` to read the open panel; a closed center returns `WINDOW_NOT_FOUND` with an open suggestion. Detection checks the panel's `AXSystemDialog` window and ignores desktop widgets. On layouts with a grouped menu bar clock, a headed open requires the clock to be visible and unobstructed. `dismiss-notification`, `dismiss-all-notifications` and `notification-action` always require `--headed`; use `--headed` only when the user asks.
- Headless menu-opening and dialog-opening actions can refuse before delivery. A label ending in an ellipsis predicts a
  dialog; it does not prove one exists. A click on a button inside a popover refuses with `kind: popover_command`: a
  share item starts a service whose window takes the front. Stop on a headed-only refusal rather than changing mode.
  Headless `restore` of a minimized window and headless `minimize` of the focused window refuse with `POLICY_DENIED`;
  the system raises or moves focus.
- A file-name text field is not a file-system rename interface. Value-write actions refuse it because a changed field
  could falsely imply a renamed file.
- A tab button (`AXRadioButton`, subrole `AXTabButton`) is selected by press rather than writing `AXValue` (which
  crashes Chromium); if a web tab ignores that press, report it and use `click --headed` only when the user asked.
- Chromium accessibility is enabled by the adapter when needed. A sparse or incomplete read still needs another
  observation, not an assumption of absence.
- A table cell carries its grid address in `native_id` (kind `grid_cell`, for example `B7`), or its own identifier when
  it has one; the address finds it either way. Get one cell with `find --role cell --native-id B7 --root '<table ref>'`.
  A cell that spans several rows or columns has no address.
- `set-value` and `clear` on a table cell that lists `SetValue` write its value directly when the cell takes one. Any
  other cell is written through its own editor and committed with Return, without activating the app. Text and Return go
  only to that editor. An application that moves a value into an editor of its own, as a spreadsheet does with a formula
  that starts with `=`, leaves it typed and open, and the write fails as `delivered_unverified`: commit it with
  `press return --app <app>`. The cell is read after the commit: a cell that still shows nothing fails as
  `ACTION_FAILED` with `delivered_unverified`, and one that shows another value stays `delivered_unverified`. An
  application that gives its cell editor no keyboard input from a press always takes that failure; type there with
  `--headed` only if the user explicitly asked for that. The write also commits an edit that is open in another cell.
- AX success alone does not prove an application effect. Verify the result independently, especially after a menu action or value write. `expand` on an `AXComboBox` that offers neither `AXExpand` nor a settable `AXExpanded` tries `AXShowMenu`, then `AXPress`, and reads the expanded state after each; a pop-up or menu button opens through its menu child. A click that `AXOpen`s a file in a sheet is `delivered_verified` once the owning window no longer lists the sheet. A headless scroll that sets the bar value is verified only when the content moved (`scroll_content_unmoved` otherwise). A disabled target in a background app fails after 1 second with `target_disabled_app_inactive`: report it, and use `--headed` only when the user asked.

## Troubleshooting

Read the disposition before applying a fix. Match both the code and message.

| Code and message pattern | Cause and fix |
| --- | --- |
| `PERM_DENIED`: Accessibility or Screen Recording permission | The launching app lacks the relevant grant. Ask the user to grant it, then check `permissions` in a new CLI call. |
| `POLICY_DENIED`: interaction policy, menu, dialog, or physical route | The operation cannot run headless. Stop and tell the user which operation needs headed mode; do not add `--headed`. |
| `ACTION_NOT_SUPPORTED`: `The field shows a file's name` | A value write cannot prove a rename. Use the app's exposed rename operation or an authorized file-system operation, then verify the file itself. |
| `STALE_REF`: `Element not found` (`resolution_complete_absence`) | The adapter could not land the ref. Take a fresh snapshot in the same session; do not infer delivery from the missing target. |
| `APP_UNRESPONSIVE`: accessibility action did not complete | A modal action may already have landed. If retry is unsafe, inspect the relevant surface and live state without repeating it. |
| `WINDOW_NOT_FOUND`: no window or requested surface | A running process need not own a window. Read `list-windows` and `list-surfaces`; wait for the needed surface instead of activating the app. |
| `PERM_DENIED`: `private file parent is accessible by group or other users` | The state root is not private. Run `chmod 700 "${AGENT_DESKTOP_HOME:-$HOME/.agent-desktop}"`, or use a new state root and let the tool create it. |
| `PERM_DENIED`: `private file parent is not owned by the effective user` | The directory belongs to another user. Point `AGENT_DESKTOP_HOME` at a new directory under your home and let the tool create it; do not take over someone else's state. |
| `needs_setup` from `sandbox status` for a sandbox that worked before | The guest agent, `agent-desktop-guest`, is not running in the guest, or Accessibility is off for it. Run `sandbox stop <name>`, then `sandbox start <name> --window`. In the guest, turn on automatic login, run `sh "/Volumes/My Shared Files/guest-setup.sh"` in Terminal, and switch on **agent-desktop-guest** in System Settings > Privacy & Security > Accessibility. Then check `status` on the host. A sandbox set up by agent-desktop 1.3.0 needs this once. |
| `ACTION_NOT_SUPPORTED`: `The packaged macOS clipboard helper is missing or invalid` | Every clipboard command runs the packaged `agent-desktop-macos-helper` beside the binary, and it is checked before launch: a regular file (not a symlink) owned by you, executable, one link, no group or world write, no ACL that lets someone else change it, under directories owned by you or root that are not group or world writable unless sticky. A symlinked `agent-desktop` is resolved first, so a Homebrew `bin` link finds the helper in the Cellar, and a directory that only the `admin` group can write (the Homebrew prefix layout) is accepted. `details.kind` is `clipboard_helper_invalid` or `clipboard_helper_not_found`, and `platform_detail` names the failed rule. Repair the install; the clipboard is not empty. |
