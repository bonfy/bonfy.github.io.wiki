# webpack + vue 总结

[Vue.js](http://vuejs.org/) is a library for building interactive web interfaces.Author is Evan You.

[Webpack](http://webpack.github.io/)  takes modules with dependencies and generates static assets representing those modules.

总结来说 Vue.js 是一个轻型的 MVVM 前端框架，而Webpack总是一个强大的构建工具，两者结合可以方便开发前端。

### Webpack
```cmd
$ npm install webpack --save-dev
$ npm install webpack-dev-server --save-dev
```

### vue & babel
```cmd
$ npm install vue
$ npm install babel-loader babel-core babel-preset-es2015 --save-dev
$ npm install babel-plugin-transform-runtime vue-hot-reload-api vue-html-loader vue-loader --save-dev
```

### css-loader
```cmd
$ npm install css-loader style-loader --save-dev
```

### 测试工具
```cmd
$ npm install mocha --save-dev
$ npm install should --save-dev
$ npm install should-http --save-dev
```

### 编译css 

entry.js

```javascript
require("./style.css");
document.write(require("./content.js"));
```
```cmd
$ webpack ./entry.js bundle.js --module-bind "css=style!css"
```


## Dev Tools
If you want to use dev tools you should install it:
```cmd
$ npm install webpack-dev-server --save-dev
```

### DEV mode

A PRETTIER OUTPUT
If the project grows the compilation may take a bit longer. So we want to display some kind of progress bar. And we want colors…

We can achieve this with

```cmd
$ webpack --progress --colors
```

### WATCH MODE
We don’t want to manually recompile after every change…
```cmd
$ webpack --progress --colors --watch
```
Webpack can cache unchanged modules and output files between compilations.

When using watch mode, webpack installs file watchers to all files, which were used in the compilation process. If any change is detected, it’ll run the compilation again. When caching is enabled, webpack keeps each module in memory and will reuse it if it isn’t changed.

### DEVELOPMENT SERVER
The development server is even better.
```cmd
$ npm install webpack-dev-server -g
$ webpack-dev-server --progress --colors
```
This binds a small express server on localhost:8080 which serves your static assets as well as the bundle (compiled automatically). It automatically updates the browser page when a bundle is recompiled (socket.io). Open http://localhost:8080/webpack-dev-server/bundle in your browser.