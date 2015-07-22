Go to the next section of the MVC tutorial project, in which we will look more closely at the Details and Delete controller methods and views. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/examining-the-details-and-delete-methods

###Lab Questions:

**Q1:** How does the application indicate that a movie is not found?

**A1:** If the database does not contain a movie with the ID, it returns a 404 page not found error.  The only way such a query could happen with our current application is if the user manipulates the URL parameter, e.g. to replace a valid id with an invalid one, e.g., one that has never existed (higher ID number than has been created) or does not currently exist (an ID that corresponds to a database entry that has been deleted)

**Q2:** How does the application confirm delete operations?

**A2:** The Delete action on the main index list uses a GET action and takes the user to a page to confirm deletion.  The deletion confirmation button on that page initiates a POST action, which is handles by a differently-named method (public ActionResult DeleteConfirmed(int id)) that has been labeled as having the HTTP ActionName of Delete ([HttpPost, ActionName("Delete")] directive before the method definition.  Effectively this redirects POST actions of Delete to this method, despite the method itself not being named Delete.

**Q3:** How do you create and Action Method whose name does not match the Action URL?

**A3:** By using a lable declaration of the type above ([HttpPost, ActionName("\<actionName\>")]), an action can be (re)directed to a method who's name does not itself match the name of the action.