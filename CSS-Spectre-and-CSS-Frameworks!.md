Over the last few projects I have used a CSS framework to rapidly prototype my projects. This allows me to concentrate on the logic of the code, and spend less time dealing with CSS.

There are a number of different css frameworks in the wild, such as: bootstrap, purecss and spectre which I will document about in this article.

I find that bootstrap is quite heavy (Too many extensions and features for what I want, therefore the file size is too large) hence why I chose Spectre [https://picturepan2.github.io/spectre/index.html](https://picturepan2.github.io/spectre/index.html).

The first important part is installation, you will need the public folder to serve static files (Please check out my other entry about serving static files with express). You will need to link this file inside of your html file(s) ie. `<link rel="stylesheet" href="spectre.min.css">` 

**Please note:** `.min` files are just the same as the normal css file, but in a minimised state (No line breaks and pretty much unreadable) but the outcome is smaller file sizes and that means quicker loading for a browser.

After everything is installed it just as easy as using containers, columns and column (layout menu of the docs) in the docs to get the scaffolding of the page sorted. There is a lot of reading, and it may seem daunting at first but basically you can specific div sizes accordingly to the device that a user is viewing your website on.

There are other features such as forms, icon's and labels that help you with build faster without taking a lot of time to structure the css correctly. It may look plain, but you can over-ride the css code and add your own styles!

This is a brief chat on the world of CSS frameworks. If you want to give it a go, please give me a shout and I can give you a hand to go through it. 👍 


