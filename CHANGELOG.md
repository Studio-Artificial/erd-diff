# Changelog

## 0.8.0

- Create an ERD with the new **New ERD** command. It is in the Command Palette, in **File > New File...**, and in the menu when you right-click a folder in the Explorer.
- Choose the database when you create an ERD. New ERDs no longer start as PostgreSQL without asking.
- Open an existing file with the new **Open ERD File** command.
- When no folder is open, the Explorer shows buttons to create an ERD, open one, or open the sample.
- An empty ERD shows buttons to create a table or import SQL.
- Command names are available in English and Korean.

## 0.6.0

First public release.

- Edit ERDs stored as `.erdjson` files in a visual editor.
- See git changes on one merged diagram: green for added, amber for modified, red for removed.
- Compare any two commits, branches or tags.
- Generate `CREATE`, `DROP` and migration SQL.
- Import existing DDL. Tables and columns that keep their names keep their IDs.
- PostgreSQL support, with experimental support for TimescaleDB and MariaDB.
- Switch databases, with a list of what will be lost or changed.
- Files saved in a newer format open as read-only, so an older version cannot damage them.
- English and Korean interface.
