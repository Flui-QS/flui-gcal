# Flui Plugin: Calendar Sync (`gcal-sync`)

Concurrent multi-provider, multi-account calendar sync for [Flui](https://github.com/caveman210/Flui) (Google, Outlook, Apple iCloud, Proton, CalDAV, iCal).

## How It Was Built
- **UI / QML:** Uses `Flui.Styles`, `Flui.Services`, and `Flui.Core` named QML modules (no relative shell path coupling).
- **Backend:** Standalone Python script (`gcal.py`, requires `python3`) with per-account secret isolation and atomic JSON writes under `~/.cache/quickshell/gcal-sync/`.
- **Background service:** `Service.qml` syncs enabled accounts periodically, pauses during system suspend (`SleepService`), refreshes on wake, and dispatches per-event `notify-send` reminders.

## Structure
Follows Flui's Plugin Directive (`docs/PLUGIN_DIRECTIVE.md`):

```text
gcal-sync/
├── plugin.json             # Manifest (id, entry, panel, extensions, deps)
├── Service.qml             # Background sync & notification scheduler
├── GCalService.qml         # QML singleton state wrapper around gcal.py
├── gcal.py                 # Multi-provider Python backend
├── CalendarSetupView.qml   # Full island panel view (panel.view)
├── AuthPanel.qml           # Account connection & OAuth/CalDAV setup UI
├── DayEventsPanel.qml      # Per-day event list view
├── PreferencesPanel.qml    # Calendar sync & notification preferences
├── GCalAgenda.qml          # Slot: calendar.events
├── Settings.qml            # Inline plugin settings (entry.settings)
├── SettingsRow.qml         # Slot: settings.rows
├── qmldir                  # Local singleton registration
├── LICENSE                 # MIT License
└── README.md
```

## Installation
- **Submodule (Flui default):** Tracked under `plugins/gcal-sync` in Flui's `.gitmodules`.
- **Home Manager:** Add this repo (flake input or local path) to `programs.flui.extraPlugins`.
- **Manual / non-Nix:** Add this folder's path to `~/.cache/quickshell/external-plugins.json`.

## License
MIT — see [LICENSE](LICENSE).
