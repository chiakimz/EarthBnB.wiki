**The problem**

Post requests have their parameters hidden within the body of the request. The body is a really, really large list of key-value pairs, weird data objects, probably incredibly important stuff, but also pretty hard to understand. To get our parameters out, we need to add a `body parser` - a package that can read the body of a post request and  return the parameters we are interested in. To install the body parser we need to run this command in a console in the root folder of the app: 

```
npm install --save --exact body-parser
```

This will both install the body-parser module and add it to the package.json file. NB - since I have already done this on the master branch, unless you're starting again from scratch, you SHOULD just have to run this: 

```
npm install
```

To setup the body parser in the main app file (index.js in our case), first add a line requiring it at the top of the file: 

```
var bodyParser = require('body-parser')
```

Then, **underneath the line where the express app is defined** (i.e. underneath this line: var app = express();), add the following:

```
app.use( bodyParser.json() );       // to support JSON-encoded bodies
app.use(bodyParser.urlencoded({     // to support URL-encoded bodies
  extended: true
}));
app.use(express.json());       // to support JSON-encoded bodies
app.use(express.urlencoded()); // to support URL-encoded bodies
```

All this stuff configures the body-parser so it can understand JSONs (the hash-like thing that javascript likes) and URLs. With all that stuff added, the body of the post request is nicely organised, and the parameters of a post request can be simply extracted using the following syntax:

```
var varname = request.body.name_of_parameter;
```

e.g., to get a parameter called 'description' that was passed as a post request from a form, use this syntax:

```
var description = request.body.description;
```