We couldn't get node PG to play nicely with local databases, so we went back to familiar ground and just used the Ruby gem Rake to do our database admin. 

The basic rake syntax of a db command is this:

```
task :name_of_task do
  p "RAKE: this will print what the task is doing to the command line"
  con = PG.connect :dbname => 'name_of_database' 
  con.exec('CREATE TABLE table_name (name_of_column_1 DATA_TYPE_OF_COLUMN_1, name_of_column_2 DATA_TYPE_OF_COLUMN_2);')
end
```

The above will: 

1) make a connection (called 'con' to the database called 'name_of_database'
2) execute an SQL command that creates a table called 'table_name', with two columns of data called 'name_of_column_1' and 'name_of_column_2', set to datatypes 'DATA_TYPE_OF_COLUMN_1' and 'DATA_TYPE_OF_COLUMN_2'

An example of a real rake db admin task is this:

```
task :create_user_table do
  p "RAKE: creating bnb_users table"
  con = PG.connect :dbname => 'bnb_test'
  con.exec('CREATE TABLE bnb_users (id SERIAL PRIMARY KEY, username VARCHAR(100));')
end
```
  
Rake commands are run from the command line, in the root folder of the project. You run them by entering *rake name_of_task*, e.g. to run the above, enter *rake create_user_table*.