# ERD Diff

Edit your database diagram in VS Code, keep it in git as a single JSON file, and review schema changes **on the diagram itself**.

[한국어 설명](README.ko.md)

![A schema change shown on one diagram: added tables in green, modified columns in amber, removed tables in red](images/screenshots/diff.png)

- **Visual diff.** Open a changed `.erdjson` file from Source Control and see one merged diagram: green is added, amber is modified, red is removed.
- **Renames stay renames.** Every table and column has a permanent ID, so renaming a column is not reported as a delete plus an add.
- **Migration SQL.** Turn the difference between two versions into `ALTER TABLE` statements.
- **SQL in and out.** Import existing DDL, or generate `CREATE` and `DROP` scripts.
- **PostgreSQL, TimescaleDB and MariaDB.** Switch between them and see what would be lost before you confirm.

## Getting started

Requires VS Code 1.133 or later.

**Try the sample:** open the Command Palette and run **ERD Diff: Open Sample**. With no folder open, the Explorer also shows buttons to create an ERD, open one, or open the sample.

**Start your own diagram:**

1. Right-click a folder in the Explorer, choose **New ERD**, and type a name. You can also run **ERD Diff: New ERD** from the Command Palette or choose **File > New File... > New ERD**. These create the file in the open folder, or ask where to save it when no folder is open. Creating an empty `.erdjson` file yourself works too.
2. Click your database on the canvas: PostgreSQL, TimescaleDB or MariaDB.
3. Add tables in one of two ways:
   - Click **Create Table** on the empty canvas, or right-click the canvas and choose it.
   - Choose **SQL → Import from SQL…** and paste your existing `CREATE TABLE` statements.
4. Save the file and commit it to git.

## Editing the diagram

![The ERD editor showing an online shop schema](images/screenshots/editor.png)

| To do this | Do this |
|---|---|
| Add a table | Right-click the canvas → **Create Table** |
| Add a column, rename or delete a table | Right-click the table |
| Edit or delete a column | Right-click the column |
| Rename a column quickly | Double-click its name |
| Create a foreign key | Drag from the referenced column to the other table. Drop on a column to use it, or on the table to add a new foreign key column. |
| See a relation's details | Hover over the line |

![The Edit Column dialog](images/screenshots/edit-column.png)

Tables are arranged automatically, with referenced tables on the left. Undo, redo and save work as they do in any other editor.

In the table header, **G** means the value is generated automatically and **N** means the column is nullable. **P**, **F** and **U** mark primary key, foreign key and unique columns.

## Reviewing changes

**Uncommitted changes:** click the `.erdjson` file in the Source Control view. The diagram opens with every change coloured, and modified columns show the old and new values.

**Any two versions:** open the file, click **Compare**, then pick a base and a target. You can choose commits, branches, tags or your working copy.

Both views are read-only.

### Generate a migration

While viewing a diff, choose **SQL → Migration SQL (base → target)**.

![Migration SQL generated from a diff](images/screenshots/migration-sql.png)

Review the script and test it on a copy of your database before running it. It can contain statements that delete data, such as `DROP TABLE`.

## Importing SQL

Choose **SQL → Import from SQL…** and paste your DDL. The SQL dialect is detected automatically, and you can change it.

![Importing SQL, with a warning that lists the tables to be deleted](images/screenshots/import-sql.png)

An import replaces the whole diagram. If the file already has tables, you see which ones will be deleted before anything changes. Tables and columns that keep their names also keep their IDs, so the next diff shows only real changes.

## Switching databases

The current database is shown at the top right. Click it to choose another one. A dialog lists what will be lost or changed, and nothing happens until you confirm.

![Switching from PostgreSQL to MariaDB, with a list of what will change](images/screenshots/switch-dbms.png)

| Database | Status | Database-specific features kept in the file |
|---|---|---|
| PostgreSQL | Supported | Custom types, extensions, partitions, identity and generated columns, partial and expression indexes |
| TimescaleDB | Experimental | Hypertables, compression and retention policies, continuous aggregates |
| MariaDB | Experimental | `UNSIGNED`, `ENUM`, `ON UPDATE`, engines and character sets, full-text indexes, partitions |

*Experimental* means the SQL follows the official documentation but has not yet been run against a real server. Check it before you use it.

## Good to know

- **Not supported:** views, functions, triggers and stored procedures. The importer skips them.
- **Not editable on the canvas:** primary keys, indexes, constraints, `ON DELETE` rules and removing a relation. Change these in the JSON or by importing SQL.
- **PostgreSQL ↔ MariaDB:** there is no `ALTER` path between them, so the migration contains the full new schema. Move the data separately.
- **Language:** the interface is in English or Korean, depending on your system.

**To edit the JSON as text,** right-click the editor tab and choose **Reopen Editor With… → Text Editor**.

## Feedback

Report bugs and request features in [Issues](https://github.com/Studio-Artificial/erd-diff/issues). This repository holds the documentation only. It does not contain the source code.

## License

[MIT](LICENSE)
