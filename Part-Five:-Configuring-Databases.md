Go to the next section of the MVC tutorial project, to add a class Movie and another to contain the database context to store the movies. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/creating-a-connection-string

### Lab Questions:

**Q1**: How does your DbContext derived class find the database?

**A1:** It will used the defined connectionStrings that we added with name "MovieDBContext" in the Web.config file.  However, if we did not create such a named connection, according to the documentation a default connection to the LocalDB would be created anyway for the context MoviesDbContext.

**Q2:** Where are ConnectionStrings stored?

**A2:** They are declared in the \<connectionStrings\> section of the \<configuration\> found in the project Web.config file.

**Q3:** What is the format for a connection string?

**A3:** A valid connection string contains several property definitions, including the name and version of the data source, the filepath and name of the .mdf file, and may contain other attribute definitions such as security.  Separate attribute assignments in the string are separated by a semicolon.
