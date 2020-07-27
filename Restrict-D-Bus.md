Firejail can restrict the D-Bus access to only allow access to whitelisted names. See tha man-pages for more details. This table shows evaluations of certain names.

Legend
- :warning: : you don't get what you expect
- :shield: : access to sensitive things (e.g. passwords, keyring, ...)
- :boom: : (theoretical) can be used to escape the sandbox
- :exclamation: : possible unwanted things, but no escape
- :heavy_check_mark: : every things fine, no risk

| name | flags | notes | capabilities | Policy |
| ---- | ----- | ----- | ----------- | ------ |
| `ca.desrt.dconf` | :shield: :boom: | | Write to the dconf database. | All profiles using dconf, no others. |
| `org.freedesktop.Notifications` | :warning: :boom: :exclamation: | This is :heavy_check_mark: for GNOME >= 3.36.1 | | |
| `org.freedesktop.ScreenSaver` | :exclamation: | Can be used to unlock a locked screen. | (Un-)Lock your screen. Inhibit ScreenLocking. GetSessionIdle | Only Video-Player |
| `org.freedesktop.secrets` | :shield: | | | Opt-In, with exceptions (e.g. seahorse). |
| `org.gnome.OnlineAccounts` | :shield: | | | |
| `org.gnome.ScreenSaver` | :warning: :boom: :exclamation: | | | |
| `org.gnome.SessionManager` | :exclamation: | | | |
| `org.gnome.SettingsDaemon.Color` | :heavy_check_mark: | | NightMode (Screen temperatur) interaction. | |
| `org.gnome.Shell` | :boom: | | | |
| `org.gnome.Shell.Extensions` | :boom: | | (un)install/update/enable/disable gnome-shell extensions | |
| `org.gnome.Shell.Notifications` | :heavy_check_mark: | | Show native notifications | |
| `org.gnome.Shell.Screenshot` | :warning: :boom: :exclamation: | | | |
