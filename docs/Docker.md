# MySQL with Docker (optional learning guide)

Docker is optional if you already have a MySQL 8.0.16 or later server.
In this setup, Docker runs **MySQL**; the console application runs separately
with .NET. Install and start Docker Desktop before using the commands below.

## Start an existing container

In Git Bash, list your containers:

```bash
docker ps -a
```

Start your MySQL container if it is stopped:

```bash
docker start YOUR_CONTAINER_NAME
docker port YOUR_CONTAINER_NAME 3306
```

For example, if your existing container is named `mysql-kurs`, run
`docker start mysql-kurs`. Container names are local to your computer; they
are not included in the repository. Check the host port shown by `docker port`
when setting the connection string in [HolidayMakerRun.md](./HolidayMakerRun.md).

## Create a MySQL container

If you do not already have a suitable server, you can create one with the
official MySQL image. Choose a **new** container name and volume name if the
ones below are already in use. These commands create an empty `holiday_maker`
database and a user with access to it:

```bash
read -rs -p "Choose a MySQL root password: " MYSQL_ROOT_PASSWORD
echo
read -rs -p "Choose a password for the holidaymaker user: " MYSQL_PASSWORD
echo
export MYSQL_ROOT_PASSWORD MYSQL_PASSWORD

docker run -d --name holiday-maker-mysql \
  -p 127.0.0.1:3306:3306 \
  --mount source=holiday-maker-mysql-data,target=/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD -e MYSQL_PASSWORD \
  -e MYSQL_DATABASE=holiday_maker -e MYSQL_USER=holidaymaker \
  mysql:8.4

unset MYSQL_ROOT_PASSWORD MYSQL_PASSWORD
```

If host port 3306 is already in use, replace `127.0.0.1:3306:3306`
with, for example, `127.0.0.1:3308:3306`, and use port `3308` in the
connection string. Wait for MySQL to finish starting before connecting; use
`docker logs holiday-maker-mysql` to check its progress.

The connection string for this example uses `Server=127.0.0.1`,
`Database=holiday_maker`, `User ID=holidaymaker`, your chosen user password,
and the host port you selected. Set it as described in
[HolidayMakerRun.md](./HolidayMakerRun.md), then start the application. The app
creates the tables and sample data in the empty database on first start.

The created user has access to `holiday_maker`, not automatically to the
separate `dev`, `test`, or `prod` databases. An administrator must create
those databases and grant access if you want to use those options.

Docker stores container environment variables, including these passwords, in
the local Docker configuration. Do not commit credentials or use this example
as a production secrets setup. The named volume keeps database files when
the container stops; removing the container or volume can affect your data.
Do not delete a volume unless you are certain you no longer need its data.

## Automated tests

The tests need a separate MySQL test server or account with permission to
create and drop temporary databases. The `holidaymaker` user above only has
access to its own database and is **not** sufficient for the full test suite.
See [Testing.md](./Testing.md) for the test connection and commands.

If you already created a test container named `holiday-maker-test-mysql`, start
it with `docker start holiday-maker-test-mysql`. The container and its
credentials are local to your computer and are not provided by the repository.
