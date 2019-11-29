### One bug will not generally impact another
* Due to the number of bugs, it is not feasible to ensure that every possible permutation of bugs will not interfere with one another, but we have reason to believe that this will not occur or at the very least the resultant meta-bug will not fundamentally compromise the testing value.

### Our mechanism for introducing new bugs is not too difficult
* We were unable to determine a method for introducing bugs that was as easy as we had hoped, but we believe the current method still isn't too hard.
* Essentially we call our bugCheck function and execute either the a bugged line of code pulled from the database or the original, correct line of code. This means updating a bug is extremely easy and can be done from the web interface by editing the line stored in the database. However, adding a new bug does require placing in the copy-pasted conditional branching code around target lines of code that wish to be bugged.
* This is easier than needing to generate entirely new php files or handle new page linking, as well as allowing multiple bugs per page with ease, but it does still require direct editing of the source files each time a new bug is added. However, in our case it took us between 2 and 5 minutes to add a new bug, so we believe it to be easy enough to satisfy our customer's needs.

### Substance over style
* We put in some effort to make our website look good, but as it was secondary to making the page function as intended and have as many bugs as possible, there are many places where the aesthetics are lacking sheerly due to priority management.