Read 11: EJS
<====================>
What is EJS?
EJS or Embedded JavaScript Templates is a simple templating language that lets developers generate HTML markup with js.

To begin with, using EJS as templating engine we need to install EJS using given command:

(npm install ejs --save)

It is used with the Expess.js framework. 
EJS provides fast compilation and rendering and includes both server and browser support

const express = require('express');

const app = express();

app.set('view engine', 'ejs');

<------ index page ------------->

app.get('/', function(req, res) {

res.render('pages/index');
});

Options:

cache Compiled functions are cached, requires filename
filename Used by cache to key caches, and for includes
context Function execution context
compileDebug When false no debug instrumentation is compiled
client Returns standalone compiled function
delimiter Character to use with angle brackets for open/close
debug Output generated function body
_with Whether or not to use with() {} constructs. 
If false then the locals will be stored in the locals object.
localsName Name to use for the object storing local variables when not using with Defaults to locals
rmWhitespace Remove all safe-to-remove whitespace, including leading and trailing whitespace. 
It also enables a safer version of -%> line slurping for all scriptlet tags (it does not strip new lines of tags in the middle of a line).
escape escaping function used with <%= construct. 
It is used in rendering and is .toString()ed in the generation of client functions. 
(By default escapes XML).
outputFunctionName Set to a string (e.g., 'echo' or 'print') for a function to print output inside scriptlet tags.
async When true, EJS will use an async function for rendering. 
(Depends on async/await support in the JS runtime).

Tags :
<% 'Scriptlet' tag, for control-flow, no output
<%_ ‘Whitespace Slurping’ Scriptlet tag, strips all whitespace before it
<%= Outputs the value into the template (HTML escaped)
<%- Outputs the unescaped value into the template
<%# Comment tag, no execution, no output
<%% Outputs a literal '<%'
%> Plain ending tag
-%> Trim-mode ('newline slurp') tag, trims following newline
_%> ‘Whitespace Slurping’ ending tag, removes all whitespace after it.

Resources: 
https://scotch.io/tutorials/use-ejs-to-template-your-node-application
https://scotch.io/tag/node 
https://www.geeksread.com/what-is-ejs-html-page-using-nodejs-express-framework/
<====================>
THE END OF Read-11