# Script commands for database related operations

<details>
<summary><code>Quick Navigation</code></summary>

- [Create database tables for active environment](#create-database-tables-for-active-environment)
- [Generate Models](#generate-models)
- [Run Migrations](#run-migrations)
</details>

### Create database tables for active environment

- `npm run db:create -- development` Creates database table using `development` config.

- `npm run db:create -- test` Creates db table using `test` config (relevant for running test locally)

   > NOTE: If you'll need to run the above command locally for test, make sure you set `NODE_ENV=test`.
   > e.g `NODE_ENV=test npm run db:create -- test`.
   >
   > But then, you'll face an error about missing ENV config variable(s), so make sure to also set config for `DB_CONNECTION`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`.

### Generate Models

```bash
npm run make:model <name> --attributes <attribute>:<type>
```

Where `name` is the name of the model, `attribute` is the attribute of the model and `type` is the attribute data type.

**Example:**

```bash
npm run make:model User --attributes username:string,email:string
```

Above command generates a `User` model with a migration, you can find newly created files in the `/models` and `/database/migrations` folders respectively. 

> Take a look at the **[gist](https://gist.github.com/devdbrandy/19d42ad5aae76d0f090a8e274e463f28)** for a `User` model sample in es6.

### Run migrations

- `npm run migrate` - Runs the migrations.

- `npm run migrate:reset` - Resets the migrations.

- `npm run migrate:refresh` - This runs two commands behind the scene, `npm run migrate:reset` and `npm run migrate`, which refreshes the datatable tables.


