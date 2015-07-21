Go to the next section of the MVC tutorial project, to work through accessing the movie database. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/accessing-your-models-data-from-a-controller

### Lab Questions:

**Q1:** What file handles validation for numbers in this application?

**A1:** The new controller's actions methods that take and use input from the user (Create and Edit) check to see if the model state is valid using the Boolean property ModelState.IsValid.  This property of the model is set to true when the requirements of the model's associated class, in this case Movies, are met.  The Views called by the Create and Edit methods in the controller each generate and validate the forms, and ultimately that validation is provided by a jQuery plugin, found in the file jquery.validate.js and documented at http://docs.jquery.com/Plugins/Validation/Methods/number .

**Q2:** What is the Razor directive to repeat each movie?

**A2:** "@foreach (var item in Model) {...}" which iterates over all of the Movies in the Model.  This is found inside the Movies\Index view.

**Q3:** In what folder is your database stored?

**A3:** According to the tutorial, "Typically, LocalDB database files are kept in the App_Data folder of a web project," which is exactly where I found the Movies.mdf file.