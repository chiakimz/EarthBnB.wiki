EJS "Effective JavaScript" is a great way to generate HTML markup \<h1> etc. with plain Javascript.

You can iterate through large lists, and the syntax is really similar to the ERB templating system used in Sinatra. To send data through to the front end we need to do the following in our express route.

`response.render('properties', { results: res.rows });`

Response.render is a express function, which basically compiles your template, inserts the data `results:res.rows` and creates an html output from those two things.

You need to have EJS installed and the data needs to be in a object format wrapped in an array.
