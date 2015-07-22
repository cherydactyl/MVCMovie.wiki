Go to the next section of the MVC tutorial project, to add capabilities to search the movie database. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/adding-search

###Lab Questions:

**Q1:** Does the Search function use a GET or a POST?  Why?

**A1:** Basic search only requires a GET, because we are merely reading and filtering the Movies, not altering individual movie entries.  However, during the lab, we altered the code to use a POST so that the URL could be updated with a search string, in order to make search URLs able to be saved or bookmarked.  So, search can be accomplished with either a GET or a POST depending on the system behavior desired.

**Q2:** How does the controller filter the movie results?

**A2:** As the controller method for the Index iterates over the Movies, it checks each for whether they match the filtering criteria (genre matches exactly and/or title string contains the search parameters).

**Q3:** How does the controller know if the user just pressed search (or is looking at all the movies)?

**A3:** Pressing the filter button on the page initiates a reload (via the POST action at the jQuery form specification).  If the filter fields are empty, no apparent change occurs.  But if at the time the filter button is clicked there is new data in the filter form, it will be used when reloading (re-rendering) the index.