**The Problem**

We can use Rake to automate database admin tasks (creating/destroying tables, adding or removing data to tables, etc), but we don't (yet) know how to do this for the Heroku database that our web app uses.

**The Solution**

We have made a branch of our project (*purge_v2*) that replaces the proper site with a single page with buttons to perform various database tasks. To use this, run the following commands from a console in the root folder of the app:

```
git checkout purge_v2
git push heroku -f purge_v2:master
``` 

This will overwrite the current web app with the data admin version. when you go to https://earthbnb.herokuapp.com you should see a page with buttons for:  
  
**Purge Tables** - this will remove all data from the users and properties tables.  
**Destroy Tables** - this will delete all tables.  
**Build Tables** - this will build all tables.  
**Populate Tables** - this will add some fake data to the tables.  

These actions need to be done in order - if you want to rebuild the tables, you have to destroy them first! These buttons simply execute the SQL queries that are in the index.js file. To change their actions (e.g. if you want to add columns to a database), go into the index.js file and alter the query strings accordingly.

When you have finished adjusting the database, run this to return the app to normal state:

```
git push heroku -f master
```
