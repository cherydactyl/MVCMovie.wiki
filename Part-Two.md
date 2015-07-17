## Part Two: Adding a Controller

Following introductory MVC tutorial found at http://www.asp.net/mvc/overview/getting-started/introduction/adding-a-controller

### Lab Questions

**Q1:** Explain the Default route in an MVC application (controller, action, id).  Give an example controller name, action name, and parameter.

**A1:**  Each MVC application has a default route that can be configured that will be executed when no controller is specified in the browsed url. The default controller for an MVC applicaton, unless changed after creation / redefined, is Home, and the default action is Index.  By default, the id (parameter) part of the route is defined as optional, meaning that it is not required to be specified and can be left off.  This results in the application starting at a consistent start page when no additional information is specified, sometimes called the Home page of the site/application, sometimes called the Index.  


**Q2:** What are the default Controller and Action?

**A2:** The default default controller for an MVC applicaton is Home, and the default action is Index.


**Q3:** What are two different ways to reach action methods with two or more parameters?  Describe how you would use each.

**A3:** First, the ASP.NET MVC model binding system will map any named parameters that are identified in the address bar as query strings into those of the method.  A '?' is used to separate parameters from the rest of the URL, and ampersands ('&') separate each named parameter when there is more than one.  Secondly, parameters can be passed as route data.  This requires that the application has a route specification template that defines the order in which parameters are specified.
