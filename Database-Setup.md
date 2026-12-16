# Database setup

Open the add-on’s **Settings → General**. Choose the database type separately for video and music. A typical standalone Kodi install uses **Local** (SQLite) for both. If your Kodi library already uses a shared MySQL server, select **MySQL** for the corresponding database. Changing this setting does not migrate a library.

![KSCleaner General settings with database selection mode set to Auto and both databases set to Kodi Local](https://raw.githubusercontent.com/wiki/kcook98765/plugin.program.kscleaner/images/kscleaner-database-auto.png)

*Auto is available on Piers builds that provide database detection, including RC2.*

## Choose the naming mode

| Mode | When to use it |
| --- | --- |
| **Auto** | Use on a Kodi build that supports database detection, such as Piers RC2. KSCleaner can read the names Kodi reports. Check for any saved local filename override before relying on the detected name. |
| **Default** | Use KSCleaner’s built-in names for the Kodi major version. It does not choose a different filename for each interim build. |
| **Manual** | Enter a verified filename or schema explicitly. This is the way to target a historical database on an interim Piers build that predates detection. Confirm that you mean to work on that database; an old file in the folder may not be the active library. |

For a standard installation, the expected **local** filenames are:

| Kodi version | Video | Music |
| --- | --- | --- |
| 19 Matrix | MyVideos119.db | MyMusic82.db |
| 20 Nexus | MyVideos121.db | MyMusic82.db |
| 21 Omega | MyVideos131.db | MyMusic83.db |
| 22 Piers RC2 | MyVideos150.db | MyMusic84.db |

The table lists built-in defaults, not the database reported by every Kodi build. In particular, the Piers default in 1.0.10 is `MyVideos150.db`; `MyVideos143.db` is not its default. Older interim Kodi builds may lack Auto detection altogether. On a disposable Kodi 21.3 profile, 1.0.10 reset the mode to Default when detection was unavailable. A separately saved local filename can still take precedence, so check the target before running maintenance. If you intend to work on the active RC2 library and KSCleaner names another file, [check the saved local filename](Troubleshooting#piers-rc2-tries-to-open-an-older-database).

## Shared MySQL library

Set up and verify Kodi’s library connection first using the [Kodi MySQL guide](https://kodi.wiki/view/MySQL/Setting_up_Kodi). KSCleaner looks at the active Kodi profile’s `advancedsettings.xml` for the relevant connection settings. Database type, video and music configuration, and the actual schema on the server all matter. If you use a custom database name, confirm which schema Kodi actually opens before analyzing or cleaning it.

Take a server-side backup before using tools that change shared data. Do not paste your `advancedsettings.xml` or raw logs into a public thread.

[Back to wiki home](Home)
