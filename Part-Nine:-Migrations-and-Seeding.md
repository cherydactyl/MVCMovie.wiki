Go to the next section of the MVC tutorial project, to add an additional data field in our movie database project. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/adding-a-new-field

###Lab Questions:

**Q1:** What is the method that creates the initial values in the database?

**A1:** In the Migrations\Configuration.cs file, the Seed class (protected override void Seed(MvcMovie.Models.MovieDBContext context) {...} ) controlls how values are created (seeded) and/or updated upon migration.

**Q2:** Why is it important to ensure that records are added only when they do not already exist?  Under what conditions would records already exist?

**A2:** Doing otherwise may create duplicate or conflicting data in the database.  Depending on the application, this could cause unexpected or unwanted results because of the duplicated data.  Depending on the form of the migration, duplicate data may cause errors in the migration, for example

    This code assumes that titles are unique. If you manually add a duplicate title,
    you'll get the following exception the next time you perform a migration. 
            Sequence contains more than one element

**Q3:** What two methods must you run to migrate your database both forward and backward?

**A3:** The two methods are helpfully named Up() and Down() and are members of the class created by the act of creating the migration, based on changes to the model that have been applied.  For example, in the second migration of this activity, methods are created to add or drop the new property as a column in the database.

      public partial class AddRatingMig : DbMigration
      {
          public override void Up()
          {
              AddColumn("dbo.Movies", "Rating", c => c.String());
          } 
          public override void Down()
          {
              DropColumn("dbo.Movies", "Rating");
          }
      }