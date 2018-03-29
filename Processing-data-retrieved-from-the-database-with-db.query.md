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