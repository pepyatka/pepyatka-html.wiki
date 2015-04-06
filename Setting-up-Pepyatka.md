Setting up your environment
---------------------------

Install nodejs

Running the application
-----------------------

1. Run ```npm install```
1. Run ```node index.js``` in the first terminal
1. Run ```jake watch``` in your second terminal
1. Open [http://localhost:3333/](http://localhost:3333/)

Assets
------

This application uses AMD/RequireJS to separate files to controllers, routers, models and templates. To bundle all of them to a single bundle you need to install RequireJS in your system and then run: r.js -o build.js. This will build scripts and put them to ./dist folder. After this you need to copy ./dist/config.js and ./dist/main.js to ./public/js folder.

For any additional options feel free to look into build.js file. By default it generates two files: common.js which includes all libraries like emberjs, handlebars, etc and main.js which is custom pepyatka application.