Go to the next section of the MVC tutorial project, to add capabilities to search the movie database. This section of the tutorial is found at http://www.asp.net/mvc/overview/getting-started/introduction/adding-search

###Lab Questions:

**Q1:** Does the Search function use a GET or a POST?  Why?

**A1:** Search uses a GET, because we are merely reading and filtering the Movies, not altering individual movie entries.

**Q2:** How does the controller filter the movie results?

**A2:** As the controller method for the Index iterates over the Movies, it checks each for whether they match teh filtering criteria (genre matches exactly and/or title string contains the search parameters).

**Q3:** How does the controller know if the user just pressed search (or is looking at all the movies)?

**A3:** Pressing the filter button on the page initiates a reload.  If the filter fields are empty, no apparent change occurs.  But if at the time the fileter button is clicked there is new data in the filter form, it will be used when reload (re-rendering) the index.