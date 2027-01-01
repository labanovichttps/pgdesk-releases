# PgDesk

PgDesk is a desktop database client for writing SQL, browsing schemas and editing data. It brings the DBeaver Community workflow to a Rust application with native PostgreSQL support and a JDBC bridge for other databases.

**[Download for Windows x64](https://github.com/labanovichttps/pgdesk-releases/releases/download/v0.1.0-preview.3/PgDesk-x64-setup.exe)** · **[Download for Apple Silicon](https://github.com/labanovichttps/pgdesk-releases/releases/download/v0.1.0-preview.3/PgDesk-Apple-Silicon.dmg)** · [Preview 3 release notes and checksums](https://github.com/labanovichttps/pgdesk-releases/releases/tag/v0.1.0-preview.3)

![PgDesk showing Database Navigator, a SQL join and ten rows of order data](images/pgdesk.png)

*Database Navigator, SQL Editor and a result grid with synthetic order data.*

## Install

| Platform | Installer | Steps |
| --- | --- | --- |
| Windows x64 | `PgDesk-x64-setup.exe` | Run the installer. Microsoft Edge WebView2 is required. |
| macOS on Apple Silicon | `PgDesk-Apple-Silicon.dmg` | Open the disk image and drag **PgDesk Community Core** into Applications. |

**Preview 3** is intended for evaluation with test databases. Save your work and quit PgDesk before replacing an older build. The Windows installer is unsigned. The Mac app is ad hoc signed without Apple notarization. Your operating system may block installation.

**PostgreSQL** works without Java through the native driver. For **JDBC** connections, including SQLite, MySQL, MariaDB and SQL Server, install **Java 21 or later**. The first connection may need internet access to download driver libraries.

## New in Preview 3

- Edit supported SELECT results directly in the grid. Review changes before committing them.
- Export several queries to a single CSV, SQL, TXT or XLSX file. Check file names and encodings before running interactive SQL exports.
- Review imported DBeaver transfer tasks, run CSV batches and inspect output paths in task history.

## Run your first query

Choose **Help → Create Sample Database**, select a project and connect to **Storefront**. The built-in SQLite sample contains synthetic data. Open a SQL editor on that connection and run the following query with **Ctrl+Enter** on Windows or **⌘+Enter** on macOS.

```sql
SELECT region, customer, orders, revenue
FROM customer_totals
ORDER BY revenue DESC, customer;
```

The result lists six customers. Open **Projects → Scripts → Storefront** for more examples, including a 50,000-row result. To try PostgreSQL instead, choose **New Connection → PostgreSQL**, enter the settings for a test database and select **Test Connection**.

## Import from DBeaver Community

| What you have | Choose in the File menu |
| --- | --- |
| A DBeaver data directory, `workspace6` or a project folder | **Import DBeaver Workspace** |
| A `data-sources.json` or legacy `data-sources.xml` file | **Import DBeaver Connections** |
| An exported `.dbp` project | **Import DBeaver Project Archive** |

1. Open **Import Report** in the status bar. Filter by project, driver or reason to review skipped items.
2. For JDBC profiles, choose **Prepare drivers… → Download and check**.
3. Open **Edit Connection…**, re-enter credentials where needed and check local file paths, authentication and TLS settings.
4. Select **Test Connection** before opening a table. External authentication and network profiles may need manual setup.

## Working with data

| Task | How |
| --- | --- |
| Inspect a table | Double-click it in **Database Navigator** to see properties, or right-click and choose **View Data**. |
| Edit a value | Press **Enter** in a writable cell, **Shift+Enter** for the full editor, or **Esc** to cancel an inline edit. |
| Edit a timestamp | Switch between **Text** and **Calendar**. Editing the date preserves fractional seconds and the UTC offset. |
| Check changes before committing | Select **Manual commit** before editing. **Save** the row changes, then **Commit** or **Rollback** in the same editor. |
| Share results | Choose **Export Result…** and select a format such as CSV, XLSX, JSON or SQL. |

## Downloads and feedback

[All releases](https://github.com/labanovichttps/pgdesk-releases/releases) include installer links and SHA-256 checksums. GitHub's source archives here contain the download page and its image. Choose the EXE or DMG to install PgDesk.

When reporting an issue, include the preview version, operating system, database driver, steps and exact error. Remove passwords, hostnames and private database details before sharing.

PgDesk is an independent project using resources from [DBeaver Community](https://github.com/dbeaver/dbeaver). The application includes attribution and license files.
