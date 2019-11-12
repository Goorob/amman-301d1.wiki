JQUERY 


jQuery is a javascript file that include in web pages . is making it easy to find elements using CSS-style selectors and then do something with the elements using jQuery methods .jQuery doesn't do anything you cannot achieve with pure JavaScript. It is just a JavaScript file but estimates show it has been used on over a quarter of the sites on the web, because it makes coding simpler.
jQuery mean simple selector , common tasks in less code .


jQuery selection 


single element : if a selector returns one element , the jQuery object contains a reference to just one element node .
multiple elements: if a selector returns several element , the jQuery object contains a references to each element . 
Get information : if jQuery selesction holds more than one element and a method is used to get information from the selected elements , it will retrieve information from only the first element in the matched set . 
Set information : if jQuery selesction holds more than one element and a method is used to update information on the page  , it will update all of the elements in matched set , not just the first one . 


Loading jQuery from a CND 


If jQuery has not loaded, then the document .write () method is used to add a new <script> tag into the page. This will load a version of jQuery from the same server as the rest of the website.
When a page loads jQuery from a CDN,  It starts with a <script> tag that tries to load the jQuery file from the CDN. 
 This is known as a protocol relative URL. If the user is looking at the current page through https, then they will not see an error that tells them there are unsecure items on the page. 

