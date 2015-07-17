Go to the next section of the MVC tutorial project on a movie database, to add a view and explore Razor syntax.  This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/adding-a-view

### Lab Questions:
**Q1:** What is a shared view? Which shared view are you using in your application?

**A1:** A shared view is a kind of template, and it includes elements that appear throughout the application site.  This application uses Views>Shared>_Layout.cshtml as its shared template.

**Q2:** What is the ViewBag?

**A2:** It is a dynamic container object for parameters and other information to be passed within the application. The dynamic property allows it to hold a diverse collection of items (objects). 

**Q3:** What does the @Html directive do?  What does the ActionLink method generate in your page? 

**A2:** It is the directive that instructs that HTML code specified by views to actually be generated and passed back, connecting ActionLink objects to the template(s) in which they are rendered.  The methods are those that specify what HTML code gets generated.

