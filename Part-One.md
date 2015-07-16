## Part One: Intro to MVC
Following introductory MVC tutorial found at http://www.asp.net/mvc/overview/getting-started/introduction/getting-started

### Lab Questions:
**Q1:** What method in what class gets called when you run your application and it displays its first page?

**A1:** HomeController.Index() generates the index aka home or main page
 
**Q2:** What port is your application running on?

**A2:** 50031, but by default this is randomized upon first running and therefore potentially individual to each different per each student's machine.  It can be found in the web address/URL bar after "localhost:" when the application is run.

**Q3:** What methods get called when you click on the "About" and "Contact" menu items?

**A3:** HomeContorller.About() and HomeController.Contact() respectively, each of which causes the view to change to the default, unpopulated version of those pages.