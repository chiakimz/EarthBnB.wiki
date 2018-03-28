Below is a basic method for pushing data into our database based on a GET request with params taken from a form.

**EXPRESS SYNTAX**
```
app.get('/add_property_to_database', function(request, response) {
  var imgsrc = request.query.imgsrc
  var description = request.query.description
  var queryString = `INSERT INTO bnb_properties(imgsrc, description) VALUES
  ('${imgsrc}', '${description}')`;
  pool.connect(function(err, client, done) {
    if (err) {
      throw err;
    } else {
      client.query(queryString, function(err, res) {
        if (err) {
          console.log(err.stack);
        } else {
          console.log(queryString + ' sucessful!')
        };
      });
    }
  })
  response.redirect('/properties')
});
```

The data dealt with above was created from a form, which looked like this:

**HTML Form**
```
<form action="/add_property_to_database" method="get">
      Image URL:<br>
      <input type="text" name="imgsrc" value="please enter image URL here"><br>
      Property Description:<br>
      <input type="text" name="description" value="please describe your property here"><br>
      <input type="submit" value="Submit">
    </form>
```

In the **express syntax** the line `var imgsrc = request.query.imgsrc` creates a variable called 'imgsrc' and assigns the value in the 'imgsrc' parameter that was in the GET request that the **HTML form** sent.

The line `var description = request.query.description` creates a variable called 'description' and assigns the value in the 'description' parameter that was in the GET request that the **HTML form** sent.

These two were then added to an SQL query string using string interpolation: `INSERT INTO bnb_properties(imgsrc, description) VALUES('${imgsrc}', '${description}')`;

String interpolation in javascript is tricky! You have to start and end your string with **backticks** (`), which look very similar to apostrophes('), then you insert the thing you want to insert within ${}.

The SQL query string, called 'queryString', is then passed into our pool.connect query. That part is still a bit of a black box. We're working on it!

