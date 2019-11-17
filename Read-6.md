Read 06: Node, Express, and APIs
revisionNode Is Built on Google Chrome’s V8 JavaScript EngineThe V8 engine is the open-source JavaScript engine that runs in the Chrome, Opera and Vivaldi browsers.
It was designed with performance in mind and is responsible for compiling JavaScript directly to native machine code that your computer can execute.
Node comes bundled with a package manager called npm.
To check which version you have installed on your system, type npm -v.
In addition to being the package manager for JavaScript, npm is also the world’s largest software registry. 
There are over 600,000 packages of JavaScript code available to download, with approximately three billion downloads per week. 
Let’s take a quick look at how we would use npm to install a package.
Installing a Package LocallyWe can also install packages locally to a project, as opposed to globally on our system. Create a test folder and open a terminal in that directory. 
Next type:npm init -y This will create and auto-populate a package.json file in the same folder.
What Is Node.js ?
Used For?Now that we know what Node and npm are and how to install them, we can turn our attention to the first of their common uses: they’re used to install (npm) and run (Node) various build tools — tools designed to automate the process of developing a modern JavaScript application.
These build tools come in all shapes and sizes, and you won’t get far in a modern JavaScript landscape without bumping into them. They can be used for anything from bundling your JavaScript files and dependencies into static assets, to running tests, or automatic code linting and style checking.Node is also event-driven, which means that everything that happens in Node is in reaction to an event.
For example, when a new request comes in (one kind of event) the server will start processing it. 
If it then encounters a blocking I/O operation, instead of waiting for this to complete, it will register a callback before continuing to process the next event. When the I/O operation has finished (another kind of event), the server will execute the callback and continue working on the original request.**Node uses the libuv library to implement this asynchronous (i.e. non-blocking) behavior.**###Advantages Another of Node’s big pluses is that it speaks JSON. JSON is probably the most important data exchange format on the Web, and the lingua franca for interacting with object databases (such as MongoDB). JSON is ideally suited for consumption by a JavaScript program, meaning that when you’re working with Node, data can flow neatly between layers without the need for reformatting. 
You can have one syntax from browser to server to database.Other Uses of NodeAnd it doesn’t stop at the server. 
There are many other exciting and varied uses of Node.js!
For example it can be used as a scripting language to automate repetitive or error prone tasks on your PC. 
It can also be used to write your own command line tool, such as this Yeoman-Style generator to scaffold out new projects.Node.js can also can be used to build cross-platform desktop apps and even to create your own robots.