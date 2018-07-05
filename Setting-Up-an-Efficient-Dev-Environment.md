This page is designed for people who want to work on Alg.Wiki with an optimal workflow or are new to the technologies used in it. It may look like a lot to get started, but investing a little time to install these tools and learn vaguely what they do will make things _a lot_ easier to get started.

* Install [VS Code](https://code.visualstudio.com/)
  * This is a fairly new free and open-source IDE made by Microsoft
  * It is a solid choice for programming in general but is definitely the best for writing [TypeScript](https://www.typescriptlang.org/) (the language AW is written in)
  * Once it is installed, there are a few extensions you will want to install. Go to the _extensions_ page inside VS Code and type the names of the following extensions into the search and install them:
    * **Prettier - Code formatter**
      * Once it is installed, open settings and set `editor.formatOnType` and `editor.formatOnSave` to `true`
      * This is used to enforce correct code formatting and can also automatically format your code as you type
    * **vscode-styled-components**
      * This does CSS syntax highlighting and code completion for styled components
    * **GraphQL for VSCode**
      * Syntax highlighting and code completion for GraphQL queries
* Install [nvm](https://github.com/creationix/nvm)
  * This is a version manager for [Node.js](https://nodejs.org/en/)
  * It will let you install the correct version of Node.js for this project
* Install [avn](https://github.com/wbyoung/avn)
  * This will automatically add the correct version of Node.js to your path when you enter the AW directory in a terminal
* Install [Yarn](https://yarnpkg.com/en/docs/install)
  * Yarn is a package manager for Node.js
  * NPM is the default package manager but Yarn is faster and generally better
  * _Note for MacOS users: If you install Yarn using `brew`, make sure you add the `--without-node` option!_
* Download the source code of the project: `git clone https://github.com/jakzo/alg-wiki.git`
  * Install [Git](https://git-scm.com/) first if it is not already installed
* Install dependencies by running `yarn` in the root folder of the project
  * All the packages which AW uses to build and run will be installed inside the `node_modules` folder
* Launch the AW web server locally by running `yarn dev`
  * VS Code users can also use the _"Dev Server"_ command from the _debug_ tab to start it with the debugger enabled
  * If everything works you should see a link in your terminal!

Congratulations! You are now ready to start hacking at the code. If you want a quick introduction to the technologies used in Alg.Wiki, check out the [Introduction to Technologies](Introduction-to-Technologies) page.