#Sprint 4#

##Meeting 1: Location/Time##
+ Location: Engineering Library
+ Sunday, Apr 21st, 2016
+ 2:00pm to 3:15pm

##Attendees##
1. Dale Brauer
2. Gaofei Zhao
3. Kenny Clark
4. Robert Fink
5. Xiang Li

##Meeting 2: Location/Time##
+ Location: Student Center 1st Floor
+ Sunday, Apr 24th, 2016
+ 7:15pm to 8:15pm

##Attendees##
1. Dale Brauer
2. Gaofei Zhao
3. Kenny Clark
4. Robert Fink
5. Xiang Li

#Sprint 4 - Milestone Targets#
##General##
###Sprint Documentation###
+ Continued to combine Sprint documentation + RAD.
+ Continued to update Table of Contents both on the Wiki and the documentation.

##User Interface##
###Completed Views###
1. Login page: [http://linkedin.td9175.com/SWE-Group11/index.php?id=login-form](http://linkedin.td9175.com/SWE-Group11/index.php?id=login-form) or you may simply use the navbar login on most pages. 
    + Please use the username: dale@td9175.com password: over9000 
2. Registration page: [http://linkedin.td9175.com/SWE-Group11/index.php?id=reg-choose](http://linkedin.td9175.com/SWE-Group11/index.php?id=reg-choose)
    + At this moment please do not use the organization registration. 
    + Allows registration; however, sometimes throws the user back out onto the homepage, requiring the user to login again (We're looking into why this is happening). 
3. Profile page: [http://linkedin.td9175.com/SWE-Group11/index.php?id=profile](http://linkedin.td9175.com/SWE-Group11/index.php?id=profile)
4. Search results page: [http://linkedin.td9175.com/SWE-Group11/index.php?id=searchResults](http://linkedin.td9175.com/SWE-Group11/index.php?id=searchResults)
    + This is a search results page for the name Brian, feel free to search for other names (searches only by first name at the current moment)
    + User must be logged in to search, otherwise the search bar disappears from the navbar; and following the link requires a login. 
    
+ Note: We will continue to work on these views until our presentation, and we're required that they are more functional than those showcased by groups who present earlier than ours. 

###Continued UI Work###
+ About page - Gaofei, Li
+ Registration page redesign - Dale
+ Edit Profile page - Goafei, Li
+ Messanger/Chat page - Robert
+ Search - Robert
+ Navbar tweaks - Dale

##Other##
###Application is Web Accessible###
+ Here is the link to our application: [http://linkedin.td9175.com/](http://linkedin.td9175.com/)

###Data Visualization###
+ A majority of this information was covered/available on the Sprint 3 documentation.
+ To expand on this:
    + We have now definitely decided to use 
        + [D3.js](https://d3js.org/)
            + We've had some experience using these in past assignments in this class.
            + We believe, that Justin is a fan of D3.js; thus, if he is, then his office hours will be a great resource to get any help if we can't find a solution to a problem on the web.
    + Our perceived method of implementing this at the time is: 
        + We will dedicate a page of the web application to displaying this data; thus, we will avoid increasing load-times if we would have this data on a user's profile page.  
        + Our system keeps a timestamp attached to user when they register. We hope to easily just pull those timestamps from all of the users, and simply count and organize them into days on the visualization.
        + We don't how scalable this is, if the system has to run through all of our users constantly, maybe we can figure out some way to store these values somewhere, and then simply add the new data to them as users continue to register; however, that is not a priority. We would probably have to create a new table, and some php functions at the registration page to add to this table.
    + We will further expand upon this section prior to our presentation.

##Testing##
###Internal Testing###
+ We continue to test our application as we continue to develop it. We're constantly running into small bugs here and there, especially when dealing with our PHP functions. Some of these are:
    + Random registration page throwback after registration instead of automatic login.
    + Wrong input into registration page under organization throws the user onto a registration page with no formatting.
    + There are more; however, we're doing our best to try to fix them prior to our presentation.  

###External Testing###
+ We have not yet asked anyone outside of our group to test our application. We believe we'll do this closer to our presentation date. 

##Documentation##
###Readme###
+ Updated the GitHub readme - Kenny
    + Link to `Readme.md`: [Click Here](https://github.com/dmbyrd/SWE-Group11/blob/master/README.md)
    + Have not completed the *License* section, because we're unsure of what to put into that section. 
    + This will be attached to our documentation after the Sprint 4 section. 
