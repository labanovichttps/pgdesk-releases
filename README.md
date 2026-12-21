# PgDesk

[Download PgDesk 0.1.0 · Preview 1](https://github.com/labanovichttps/pgdesk-releases/releases/tag/v0.1.0-preview.1)

PgDesk is a desktop database client for browsing schemas, editing SQL, and inspecting query results. This repository hosts preview installers and release notes.

| Platform | Installer | Installation |
| --- | --- | --- |
| Windows x64 | [Download EXE](https://github.com/labanovichttps/pgdesk-releases/releases/download/v0.1.0-preview.1/PgDesk-x64-setup.exe) | Run the installer. Microsoft Edge WebView2 is required. |
| macOS on Apple Silicon | [Download DMG](https://github.com/labanovichttps/pgdesk-releases/releases/download/v0.1.0-preview.1/PgDesk-Apple-Silicon.dmg) | Open the disk image and drag PgDesk Community Core into Applications. |

The Windows installer is unsigned. The Mac app has an ad hoc signature and is not notarized by Apple. Your operating system may block installation. Follow your organization's software approval process.

Use a test database to evaluate this preview. Choose **New Connection**, select PostgreSQL, and enter your test database settings. Expand the schema in Database Navigator, double-click a table to inspect its properties, or choose **View Data** from its context menu. In SQL Editor, press **Ctrl+Enter** to run a statement.

PgDesk is an independent project that uses resources from [DBeaver Community](https://github.com/dbeaver/dbeaver). Attribution and license files are included in the application.
