# Run the console application

The application requires .NET 10, a running MySQL 8.0.16 or later server, and
your own MySQL connection details. You can install MySQL directly; Docker is
not required. After setting the connection string below, run
`dotnet run --project Holiday-Maker.csproj`.

[Docker.md](./Docker.md) is an optional learning guide for running MySQL in a
container.

If the database named in the connection string does not exist, the application creates it. This requires `CREATE` database permission. The application user also needs permission to create tables, read and write data, and query
`information_schema`. If the account cannot create databases, an administrator can create the database and grant access before the first run.

On first start, the app creates the tables if the selected database is empty.

It then inserts the sample data if all five project tables are empty.
An initialization marker prevents sample data being inserted again on later
starts. If project tables already contain data, the app keeps it and does not try to fill missing sample data. If only some required tables exist, setup stops with an error; inspect the database rather than deleting existing data.

MySQL table creation is not transactional, so an interrupted schema creation may also need manual inspection.

Alternatively, run [CreateDatabase.sql](../database/CreateDatabase.sql) in DBeaver to create `holiday_maker`, refresh the connection, select the database, and run [Schema.sql](../database/Schema.sql) followed by [Data.sql](../database/Data.sql).

Those scripts use the selected database; they do not hard-code its
name. Run them only on a new, empty database, and run the entire data script only once. If it fails, stop execution and run `ROLLBACK` in the same SQL session before investigating. Neither normal app startup nor these scripts drop the database.

For a single-file setup instead, import [HolidayMaker-sample-dump.sql](../database/HolidayMaker-sample-dump.sql) into your running MySQL server, for example using DBeaver's SQL editor. The dump creates and selects `holiday_maker`, then creates its tables and inserts the original sample data. Use it only when that database does not exist or is empty; it is not intended to update an existing installation. After importing, set the connection string below to `Database=holiday_maker` and run the application normally. Choose either the dump, the three SQL scripts, or automatic first-start setup, not more than one for the same database. The dump was generated from the scripts, not from an existing customer database.

Each person running the project should use their own MySQL server or an
authorized account on a shared server. Prefer a dedicated MySQL user with
access only to the project database rather than using `root`.

The app reads its connection details from the `HOLIDAY_MAKER_CONNECTION_STRING` environment variable. Do not put real
passwords or connection strings in source code, documentation, or files
committed to Git.

**Git Bash in VS Code:**

```bash
read -rs -p "MySQL connection string: " HOLIDAY_MAKER_CONNECTION_STRING
echo
export HOLIDAY_MAKER_CONNECTION_STRING
```

At the prompt, enter a connection string in this format:

```text
Server=localhost;Port=3306;Database=holiday_maker;User ID=YOUR_MYSQL_USER;Password=YOUR_MYSQL_PASSWORD;
```

Replace the placeholders with your own MySQL username and password, and adjust the server and port if needed. The input is not shown on screen or saved in shell command history. The variable is available only in the current terminal session and is inherited by processes started from it. Close the terminal or
run `unset HOLIDAY_MAKER_CONNECTION_STRING` when finished. Environment
variables are not an encrypted secrets vault.

**Optional: save it once in `.env.local`.** Instead of setting the variable in every terminal, create a file named `.env.local` in the project folder (where you run `dotnet run`) containing one line:

```text
HOLIDAY_MAKER_CONNECTION_STRING=Server=localhost;Port=3306;Database=holiday_maker;User ID=YOUR_MYSQL_USER;Password=YOUR_MYSQL_PASSWORD;
```

The file is ignored by Git, but it stores the password as plain text, so keep it private. If the environment variable is set, it takes precedence over the file. The test run can use a separate connection string from `.env.test.local`.

## Run manual tests against a separate database

Normal runs use the database in your connection string. To keep manual test
bookings separate from that data, start the app with `test`:

```bash
dotnet run --project Holiday-Maker.csproj -- test
```

This selects `holiday_maker_test`. It uses
`HOLIDAY_MAKER_TEST_CONNECTION_STRING` from the environment or
`.env.test.local`, so it can connect to a separate test MySQL container such
as one mapped to port `3307`. A test connection string is required; the app
does not fall back to the normal connection. Every test run drops and
recreates `holiday_maker_test` before starting, which deletes all data in that
database and restores the sample data. The test account therefore needs
permission to drop and create databases. The normal database is not affected.
Exit any other app sessions using the test database before starting a new test
run.

Without `test`, the app uses the database in the connection string:

```bash
dotnet run --project Holiday-Maker.csproj
```

The two databases have independent data. Check which database the app prints
before entering or changing bookings. An empty database is initialized with
sample data. `dotnet test` runs the automated test suite; it is separate from
the app's `-- test` option and uses temporary test databases.

The program supports registering/selecting customers, searching and filtering available rooms, creating bookings, viewing bookings, changing guest counts and cancelling bookings. Room availability is checked again inside a transaction when a booking is saved.