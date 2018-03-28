# The fix:
`connectionString: process.env.DATABASE_URL || 'postgres://localhost:5432/bnb_test',`
The last addition after the or statement fixed our issue with heroku knowing which database to use. `process.env.DATABASE_URL` is a node env variable and heroku somehow sets it to its own config var `heroku config`. In our own computer this is not set. So by adding the or statement now `postgress node` now know which database to connect to!


***
# The issue:

The problem: when a new pool of PG database clients is created, it needs to know what database to connect to. This is done in our code with the connection string in this statement, which contains a connection path to a database as the node environmental variable *process.env.DATABASE_URL*:

```
const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
});
```

The process.env file is a list of environmental variables that node uses. You can view it from the console by entering *node*, then once node is running, entering *process.env*. To add the database URL for the local database, quit node (if you are still in node), and enter this in the command line: 

```
export DATABASE_URL=postgres://localhost:5432/bnb_test 
```

This will allow the local heroku app to communicate the with the test database that the rake file will set up.

**NB** the export command above is only a TEMPORARY FIX. The value stored in DATABASE_URL will be deleted as soon as the you close the bash window, and the local heroku app will not be able to find its database until you open a new bash window and enter the export command again. This is annoying, and we are trying to fix it.
