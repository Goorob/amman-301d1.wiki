EJS Partials
we use when we want to reuse the same HTML across multiple views.it make large websites easier to maintain as you don’t have to go and change a piece of text in every page it appears in.
They are particularly useful for reusing the same markup between different views, layouts, and even other partials.
Partials are basically just views that are designed to be used from within other views.
<%- partial('./partials/head.ejs') %>
This should render the partial located at views/partials/head.ejs .
in head.ejs we can add the head for all the pages that we want , then we include it in the pages like above .
