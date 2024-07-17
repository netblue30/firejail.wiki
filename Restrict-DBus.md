Firejail can restrict the D-Bus access to only allow access to whitelisted names. See the manual pages for more details. This table shows evaluations of certain names.

Legend

- :warning: : You do not get what you expect
- :shield: : Access to sensitive things (e.g. passwords, keyring, ...)
- :boom: : Can be used to escape the sandbox (in theory)
- :exclamation: : Potentially unwanted things, but no sandbox escape is possible
- :heavy_check_mark: : Everything is fine, there is no risk

| name | flags | notes | capabilities | Policy |
| ---- | ----- | ----- | ----------- | ------ |
| `ca.desrt.dconf` | :shield: :boom: | | Write to the dconf database. | All profiles using dconf, no others. |
| `org.freedesktop.Notifications` | :warning: :boom: :exclamation: | This is :heavy_check_mark: for GNOME >= 3.36.1 | | |
| `org.freedesktop.ScreenSaver` | :exclamation: | Can be used to unlock a locked screen. | (Un-)Lock your screen. Inhibit ScreenLocking. GetSessionIdle | Only Video-Player |
| `org.freedesktop.login1` | :exclamation: | | | |
| `org.freedesktop.secrets` | :shield: | | | Opt-In, with exceptions (e.g. seahorse). |
| `org.gnome.OnlineAccounts` | :shield: | | | |
| `org.gnome.Mutter.DisplayConfig` | :warning: :boom: :exclamation: | | | |
| `org.gnome.Mutter.IdleMonitor` | :warning: :boom: :exclamation: | | | |
| `org.gnome.Mutter.RemoteDesktop` | :warning: :boom: :exclamation: | | | |
| `org.gnome.Mutter.ScreenCast` | :warning: :boom: :exclamation: | | | |
| `org.gnome.Panel` | :warning: :boom: :exclamation: | | | |
| `org.gnome.ScreenSaver` | :warning: :boom: :exclamation: | | | |
| `org.gnome.SessionManager` | :exclamation: | | | |
| `org.gnome.SettingsDaemon.Color` | :heavy_check_mark: | | NightMode (Screen temperature) interaction. | |
| `org.gnome.SettingsDaemon.MediaKeys` | :heavy_check_mark: | | Handle media-keys | |
| `org.gnome.SettingsDaemon.ScreensaverProxy` | :exclamation: | | | |
| `org.gnome.Shell` | :boom: | | | |
| `org.gnome.Shell.CalendarServer` | :heavy_check_mark: | | | |
| `org.gnome.Shell.Extensions` | :boom: | | (un)install/update/enable/disable gnome-shell extensions | |
| `org.gnome.Shell.Notifications` | :heavy_check_mark: | | Show native notifications | |
| `org.gnome.Shell.Screencast` | :warning: :boom: :exclamation: | | | |
| `org.gnome.Shell.Screenshot` | :warning: :boom: :exclamation: | | | |
| `org.gnome.keyring` | :shield: | | | |
| `org.gnome.keyring.PrivatePrompter` | :heavy_check_mark: | | | |
| `org.gnome.keyring.SystemPrompter` | :warning: :boom: :exclamation: | | | |
