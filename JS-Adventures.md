Goal: Install a usable react development environment including the ability to run es2015 and jsx code from the command line.
 
Sort of following: http://www.slideshare.net/weaverryan/finally-professional-frontend-dev-with-reactjs-webpack-symfony-symfony-cat-2016

https://github.com/weaverryan/symfonycat-js

Started 08 Aug 2016, removed npm from Feb 2016 and brought down latest msi.

Went backwards?
$ node --version
v5.6.0 What I had

Arthur@SPIKE ~/Documents/GitHub/zayso2016/js2016
$ node --version
v4.4.7 Latest msi?

It really is the latest version.  Wonder of it is because of the code repo break?  Looks like 4 is lts. 5 was more og an interim build.  6 is out but not yet really stable.  The production machine is still on 0.10 so I guest it really does not matter.

Made a simple yay.js script.  WebStorm recognizes console object.

Out of the box, let works as expected.  Need use strict. WebStorm has one weak warning but cannot tell what it is.  Using Jsx/Harmony setting.  Some sort of watcher.  Don't know what it does.

Tried an ES6 class.  Seems to work but had to add some code to the class.

$ ./node_modules/.bin/babel web/js/productApp2.js -o web/builds/productApp2.js

Seems to have made a direct copy?  To actually make a transform requires a preset.

Having trouble getting webstorm to recognize export.

Babel is still present as a global?

http://stackoverflow.com/questions/20711240/how-to-completely-remove-node-js-from-windows




