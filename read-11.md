EJS
EJS simply stands for Embedded Javascript. It is a simple templating language/engine that lets its user generate HTML with plain javascript. It offers an easier way to interpolate (concatenate) strings effectively.
we can use it  whenever you have to output html with a lot of javascript, if you’re dealing with generating dynamic contents or offering something that has to do with real time updates.
_ <% %>: This is used to embed javascript codes that do return outputs e.g control flow, conditionals, variable declaration, include statements .
_ for loops : 
<%for (var i=0;i<supplies.length; i++){%>
     <li>
         <a href='supplies/<%= supplies[i] %>'></a>
         <%=supplies[i]%>
     </li>
   <%}%>
_ for if statement : 
<% if (user) { %>
    <h2  ><%= user.name %></h2>
<% } %>

_Layouts
Currently EJS has no notion of blocks, only compile-time includes, however you may still utilize this feature to implement "layouts" by simply including a header and footer like so:

<% include head %>
<h1>Title</h1>
<p>My page</p>
<% include foot %>
