Go to the next section of the MVC tutorial project, to work through accessing the movie database. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/accessing-your-models-data-from-a-controller

### Lab Questions:

**Q1:** What file handles validation for numbers in this application?

**A1:** The new controller's actions methods that take and use input from the user (Create and Edit) check to see if the model state is valid using the boolean property ModelState.IsValid.  This property of the model is set to true when the requirements of the model's associated class, in this case Movies, are met.  Based on this note in the tutorial:
>Note: You may not be able to enter decimal points or commas in the Price field. To support jQuery
>validation for non-English locales that use a comma (",") for a decimal point, and non US-English
>date formats, you must include globalize.js and your specific cultures/globalize.cultures.js file
>(from https://github.com/jquery/globalize ) and JavaScript to use Globalize.parseFloat. I'll show
>how to do this in the next tutorial. For now, just enter whole numbers like 10."

it seems that ultimately validation is handled at by jQuery, as the mediator of the web form.

**Q2:** What is the Razor directive to repeat each movie?

**A2:** "@foreach (var item in Model) {...}" which iterates over all of the Movies in the Model.

**Q3:** In what folder is your database stored?

**A3:** According to the tutorial, "Typically, LocalDB database files are kept in the App_Data folder of a web project," which is exactly where I found the Movies.mdf file.