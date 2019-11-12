Handlebars.js

 is a popular templating engine that is powerful, simple to use and has a large community. It is based on the Mustache template language, but improves it in several important ways. With Handlebars, you can separate the generation of HTML from the rest of your JavaScript and write cleaner code. and we can add it to our projects by just go to http://handlebarsjs.com/ , and click the download button to get the latest version. Now all you have to do is to include the library in our html with a regular <script> tag.
 Templates :
 The recommended way of adding templates to your page is by including them in <script> tags with a special type. The type attribute is important, otherwise the browser will attempt to parse them as JavaScript (which they are not).the templates have an easy to grasp syntax. They can contain HTML and text, mixed with Handlebars expressions. Expressions are wrapped in double or triple curly braces {{}}. Expressions tell Handlebars to include the value of variables or to execute helper functions. Templates need to be compiled to a JavaScript function before use.
Expressions:
 any data that you print out in an {{ }} expression, will automatically get HTML escaped by handlebars. This is a great security feature, but some times when we might wish to print raw HTML. In this case we will use the triple curly brace expression {{{ }}}.
Helper : 
Handlebars doesn't allow us to write JavaScript directly within templates. Instead, it gives us helpers. These are JavaScript functions that we can call from our templates, and help us reuse code and create complex templates. To call a helper, just use it as an expression - {{helpername}}. we can pass parameters as well - {{helpername 12345}}, which are passed as parameters to our helper function .

Flexbox

The main idea behind the flex layout is to give the container the ability to alter its items' width/height (and order) to best fill the available space (mostly to accommodate to all kind of display devices and screen sizes). A flex container expands items to fill available free space or shrinks them to prevent overflow.
Most importantly, the flexbox layout is direction-agnostic as opposed to the regular layouts (block which is vertically-based and inline which is horizontally-based).
Since flexbox is a whole module and not a single property, it involves a lot of things including its whole set of properties. Some of them are meant to be set on the container (parent element, known as "flex container") whereas the others are meant to be set on the children (said "flex items").
Items will be laid out following either the main axis (from main-start to main-end) or the cross axis (from cross-start to cross-end). 