The problem: when a new pool of PG database clients is created, it needs to know what database to connect to. This is done in our code with the connection string in this statement, which contains a connection path to a database as the node environmental variable *process.env.DATABASE_URL*:

```
const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
});
```

The process.env file is a list of environmental variables that node uses. You can view it from the console by entering *node*, then once node is running, entering *process.env*. To add the database for the local 