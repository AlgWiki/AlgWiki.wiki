This is a basic introduction to the technologies used in EdgeCase and why they are used.

### [TypeScript](https://www.typescriptlang.org/)

* Both the client (web pages) and server are written in the TypeScript programming language
* Basically it is JavaScript with types (which helps catch errors and makes it clear what certain variables contain)
* It is transpiled into JavaScript at build time
* Because the client and server are written in the same language, they can share source code

### [Node.js](https://nodejs.org/)

* The engine which runs the server and most of the build tools
* It's Google Chrome's V8 JavaScript engine but runs locally without HTML/DOM support and has bindings for JS to access OS level operations

### [Yarn](https://yarnpkg.com/)

* Package manager for JavaScript
* Allows external modules plus all their dependencies and correct versions to easily be included in the project with `yarn add PACKAGE_NAME`
* The included packages are registered in the `package.json` file at the root of the project as `dependencies`
* These dependencies are not included when the source code is distributed (eg. `git clone`) and must first be downloaded into the `node_modules` folder by running `yarn`
* NPM is the package manager that comes with Node.js but Yarn is better in general

### [Webpack](https://webpack.js.org/)

* The tool which builds the client and server as JavaScript and HTML
* It decides which tool should be used to compile a file, decides where `import`s point to, etc.
* It is the most popular JavaScript bundler and very versatile
* _Tree shaking_ allows it to exclude unused source code from the built files

### [React](https://reactjs.org/)

* A _declarative_ JavaScript UI library
* Allows the UI to be defined in the JavaScript source instead of HTML
* _JSX_ syntax allows React elements to be declared like HTML but inside a JavaScript file (like `<MyElement />`)
* It allows the UI and logic to live side-by-side instead of wiring the separate HTML and JavaScript files together which can get awkward in complex applications

### [GraphQL](https://graphql.org/)

* Client-server communication language
* Commonly used by the client for querying information from the database on the server
* Intelligently caches and optimises requests
* The [_Apollo_ implementation](https://www.apollographql.com/) used in EdgeCase also allows storing state locally (all information about the current state which would normally be stored in a global variable is stored and queried using GraphQL)