# Script commands for database related operations

<details>
<summary><code>Quick Navigation</code></summary>

- [Create database tables for active environment](#create-database-tables-for-active-environment)
- [Generate Models](#generate-models)
- [Run Migrations](#run-migrations)
</details>

### Create database tables for active environment

- `npm run db:create` By default creates database table using `development` config

- `npm run db:create -- production` Creates db table based using `production` config (live server only)

### Generate Models

```bash
npm run make:model <name> --attributes <attribute>:<type>
```

Where `name` is the name of the model, `attribute` is the attribute of the model and `type` is the attribute data type.

**Example:**

```bash
npm run make:model User --attributes username:string,email:string
```

Above command generates a `User` model with a migration, you can find newly created files in the `/models` and `/database/migrations` folders respectively

### Run migrations

- `npm run migrate` - Runs the migrations.

- `npm run migrate:reset` - Resets the migrations.

- `npm run migrate:refresh` - This runs two commands behind the scene, `npm run migrate:reset` and `npm run migrate`, which refreshes the datatable tables.


