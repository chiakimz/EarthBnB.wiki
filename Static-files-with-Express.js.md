# **Enabling static files with express.js**

To enable CSS and Image files to be available from a folder within the home directory we need to enable express.js to serve static files. **NOTE: No Important files such as ENV variables, Passwords etc. should be put in this folder as it will be accessible by the public.**

You need to have a folder inside of the home directory called public. Then in your express.js index file you need to add the following code:

`app.use(express.static(__dirname + '/public'));`

To access a image(test.jpg) stored in  the public directory you can use the following code:

`http://localhost:5000/test.jpg`

Note: You do not need to indicate the public folder in the path only the subfolders that contain your image.

**NO!**
`http://localhost:3000/public/images/kitten.jpg`

**YES!**
`http://localhost:3000/images/kitten.jpg`


Official Documentation
[https://expressjs.com/en/starter/static-files.html](https://expressjs.com/en/starter/static-files.html)
