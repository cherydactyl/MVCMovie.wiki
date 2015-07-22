Go to the next section of the MVC tutorial project, in which we will ensure that the validation rules are enforced any time a user  attempts to create or edit a movie using the application. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/adding-validation

Lab Questions:

**Q1:** What C# language feature manages validation?

**A1:** System.ComponentModel.DataAnnotations: DataAnnotations provides a built-in set of validation attributes that can be applied declaratively to any class or property. By adding such annotations inside the model's base class to its member properties, the corresponding javascript/jQuery validations are created for form views, such as the Create or Edits views in this project.

**Q2:** What property tells you if the model has errors or not?

**A2:** ModelState.IsValid

**Q3:** What Razor attributes help to generate error messages in the view?

**A3:** @Html.EditorFor(model =\> model.\<property\> and @Html.ValidationMessageFor(model =\> model.\<property\>)

