At the moment, we have no web interface for adding or removing data from the database on our actual heroku app at https://earthbnb.herokuapp.com. To manually edit the database from a command line, you can enter this in a console in the root folder of the app:

```
heroku pg:psql
```

 This will let you run psql commands on the database attached to our app. See here (http://www.cheat-sheets.org/sites/sql.su/) for a list of SQL commands, for instance type in `\dt' to see all the tables in our database.