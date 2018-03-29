**The Problem**

The following syntax will extract data from our database using our db.query function:
```
var username = request.body.username;
  var password = request.body.password;
  var foo;
  var queryString = `SELECT * FROM bnb_users WHERE username = '${username}'`;
  db.query(queryString, function(err, res) {
    if (err) {
      console.log(err.stack);
    } else {
      res;
      }
    };
  });
```
BUT!!!! if you try and use the value **res** (which is the results of the query) externally, it is not accessible. I.E this DOES NOT WORK:

```
data = db.query(queryString, function(err, res) {
    if (err) {
      console.log(err.stack);
    } else {
      return res;
      }
    };
  });
 if (data.rows.length === 0) {
        request.session.signinError='Username not found.';
        response.redirect('/signin')
      }else if (data.rows[0].password != password){
        request.session.signinError='Password wrong.';
        response.redirect('/signin')
      } else {request.session.username=username;
        response.redirect('/properties')
      }
```

The 'data' object will have no rows and no contents. In fact, if you print it with console.log, all you will see is 'undefined'. This is because the query is ASYNCHRONOUS, i.e. it will return its results when it is good and ready, and not before. The rest of the code runs fine, so you have assigned the variable data a value that will not exist until the query completes, but have tried to print it's value immediately. 

**The Solution**

Turns out you just put everything in a **callback** function - this is the 'function(err,res)' bit in the db.query call. This callback function will not execute until the query has returned its value. So the following, with all the conditional logic for the query response moved to the callback function, works: 

```
app.post('/session/signin_user', function(request, response) {
  var username = request.body.username;
  var password = request.body.password;
  var foo;
  var queryString = `SELECT * FROM bnb_users WHERE username = '${username}'`;
  db.query(queryString, function(err, res) {
    if (err) {
      console.log(err.stack);
    } else {
      if (res.rows.length === 0) {
        request.session.signinError='Username not found.';
        response.redirect('/signin')
      }else if (res.rows[0].password != password){
        request.session.signinError='Password wrong.';
        response.redirect('/signin')
      } else {request.session.username=username;
        response.redirect('/properties')
      }
    };
  });
});
```

TL:DR - ALL PROCESSING involving the results of a database query have to be done WITHIN THE CALLBACK FUNCTION!!