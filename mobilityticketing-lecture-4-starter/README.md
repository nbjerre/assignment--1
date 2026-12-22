# MobilityTicketing: Lecture 4 starter

Give products stable IDs without breaking existing tickets or the application code that still uses product codes.

You need Docker Desktop with Compose. Start the database from this directory:

Set `POSTGRES_PASSWORD` to a unique local password in your shell or in an untracked `.env` file next to `compose.yaml` before running Compose. For an existing database, change the role password with `\password mobility` in psql first. Updating the environment alone only affects new databases.

```bash
docker compose up -d
docker compose ps
```

Connect to `127.0.0.1:5432` with database and user `mobility` and your local `POSTGRES_PASSWORD`.

Read [the lab](docs/lab.md) for the tasks and commands. You will find:

- the starting schema and data in `database/postgres/init/`;
- migration examples to complete in `database/postgres/migrations/`;
- queries, inserts and experiments in `database/postgres/experiments/lecture04/`.

The database contains three tickets covering two products. One DAY ticket was bought for 65 DKK; the catalogue now lists 80 DKK. Your migration must keep the price paid.

Leave the initialization files unchanged and put your changes in migrations. If you use your own repository, keep your earlier constraints and check for reporting views or functions that depend on the columns you change.

To stop the database:

```bash
docker compose down
```

To discard your lab data and load the starting data again:

```bash
docker compose down -v
docker compose up -d
```
