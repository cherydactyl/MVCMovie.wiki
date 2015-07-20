Go to the next section of the MVC tutorial project, to add a model. This section of the tutorial is found at
http://www.asp.net/mvc/overview/getting-started/introduction/adding-a-model

### Lab Questions:
**Q1:** What is DBContext, and what is indicated by DbSet\<Movie\>? (Use C# names "generics" and "collections.")

**A1:** MovieDBContext is set up during the tutorial as a child of (inherits from) the class DbContext, from the System.Data.Entity library.  Inside the MovieDbContext class definition, DbSet\<Movie\> is used to define the type of the property Movies as a collection of that type, and that the objects that this collection class will hold will be of the generic type Movie.

**Q2:** What is the {get; set;} syntax and what does it do?

**A2:** It declares that the methods inherited from the parent class DbContext for getting and setting the contents of the DbSet collection of Movies will be used, and ensures that the get and set methods for the new class are public methods.