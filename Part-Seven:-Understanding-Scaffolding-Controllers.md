Go to the next section of the MVC tutorial project, to improve the creation date display and input and examine attributes used to make those improvements. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/examining-the-edit-methods-and-edit-view

###Lab Questions:

**Q1:** Which HTTP verb is used to load the Edit form?

**A1:** GET, which is the HTTP verb corresponding to a read action (as in the R of CRUD: Create, Read, Update, Delete).

**Q2:** Which HTTP verb is used to store updates?

**A2:** POST, which is the HTTP verb corresponding to a create action (as in the C of CRUD).  I was somewhat surprised this did not seem to be a PUT (update) action, which caused me to think more about the difference between what is being done in the back end database and what is being done at the HTTP level.

**Q3:** Name 4 Razor directives that can help build a form to edit an item in your model.  Describe what each of them do.

**A3:** Razor directives ("helpers") used in this project include:

**@Html.EditorFor(model => model.Title, new { htmlAttributes = new { @class = "form-control" } })**

declares use of a new instance of form-control htmlAttributes to control editing within the web form.

**@Html.LabelFor(model => model.<field>, htmlAttributes: new { @class = "control-label col-md-2" })**

declares how the table field's header labels for the list of Movies will look.

**@Html.ValidationMessageFor(model => model.Title, "", new { @class = "text-danger" })**

declares how problems detected with validation are handled and the validation problem messages, e.g. "The field Price must be a number." when something other than a number is entered in the Price field of the edit web form.

**@Html.AntiForgeryToken()**

When paired with "[ValidateAntiForgeryToken]" in the controller method dweclarations, is used to prevent to help protect an application against cross-site request forgery.