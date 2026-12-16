# Troubleshooting

## Piers RC2 tries to open an older database

**Example:** On Piers RC2, Kodi can report `MyVideos150` while KSCleaner is configured to open an older local file. `MyVideos143.db` is not a built-in 1.0.10 default.

![KSCleaner startup dialog naming the old MyVideos143.db file](https://raw.githubusercontent.com/wiki/kcook98765/plugin.program.kscleaner/images/kscleaner-stale-filename.png)

*Example startup message reproduced with an old saved filename on Piers RC2.*

First decide which database you meant to open. If you are deliberately targeting a historical database, use **Manual** and enter its verified filename. Some interim Piers builds predate Kodi’s Auto detection. Do not clear a deliberate selection.

If you intend to open the active RC2 library, check whether a local filename was previously saved. In a disposable RC2 profile, a saved filename took precedence even when Auto detected the active name. This shows how the override can behave; the same error message alone does not tell you how another installation was configured. KSCleaner 1.0.10a changes artwork validation, not this selection logic.

1. Open **KSCleaner → Settings → General**.
2. Temporarily set **Kodi Database Selection Mode** to **Manual** to show **Local Video Database Name**.
3. Only if the filename is an unwanted override, clear it by setting the value to `None`. Check **Local Music Database Name** separately if the reported problem concerns music.
4. On a Kodi build that supports detection, return to **Auto**, save, and reopen the add-on. Otherwise use **Default** for the built-in name or **Manual** for your verified historical filename.
5. If the error persists, note the requested filename and whether it appeared immediately or only when opening a specific tool.

![Manual mode reveals the Local Video Database Name field containing MyVideos143.db](https://raw.githubusercontent.com/wiki/kcook98765/plugin.program.kscleaner/images/kscleaner-database-manual.png)

*Manual mode reveals the saved filename. Keep intentional overrides and clear only ones you do not want.*

Do **not** rename, move or delete a database to make it fit the error message.

## Startup or connection errors

- Check [Database setup](Database-Setup) for the expected version and database type.
- For a local library, confirm that the current Kodi profile has initialized its library and that both the video and music database selections are correct.
- For MySQL, first verify that Kodi itself can see the shared library. Check that the active Kodi profile is using the intended server and schema. Stock releases can include credentials in debug output, even for failed attempts.

## Share a useful report

Include the Kodi version/build, platform, KSCleaner version, Local or MySQL, selection mode, whether an explicit filename was saved, menu path and the exact error with sensitive values removed. Share only the relevant lines from Kodi’s log or the add-on’s [Log Viewer](https://github.com/jbinkley60/plugin.program.kscleaner/wiki/View-Logs). Remove account names, passwords, tokens, connection strings and private paths before posting.

[Back to wiki home](Home)
