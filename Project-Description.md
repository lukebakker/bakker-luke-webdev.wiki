I decided it would be much easier to do all the description in 1 wiki (also thats how the project 5 description tells us to do it) so the instructions for testing will all be in this wiki.

---------------------


TESTING THE API:
IMPORTANT: when I was integrating this with my app I found that I needed to have a chrome add on called CORS. So if you're having trouble getting this to work then I think it needs to be on a browser with a CORS add on. I would say chrome is best so please use chrome for best results.

In order to test the API you first should log in. After that you should be on the home page. The home page should populate with new art related to the art that you have previously favorited. You then can favorite them if you wish. If you click the little fire icon on the navbar then you can load up what is currently trending. Using the search field in the nav bar you can search for art by tags. A good example is 'star wars' or 'GOT' or 'landscape' really anything should work though.

Thats pretty much it. If you have a diverse bunch of favorites you can try refreshing the page or navigating away and then coming back to load different results based on some of your other favorites.


---------------------


TEST USER INFO:

To test the user info you will need to log in as any user(admin has the most features). Once you log in you should see the home page. If you click the profile icon you should see a page with the users: first name, last name, username(immutable), email, and date of birth. If you change any of them you need to click update in order to save them when you leave the page.

Users have albums. If you want to see the albums that belong to a user you should navigate to the profile page and then click 'view my albums' in the upper left corner. This will display the albums that belong to that user. You also have the option to create a new album. If you press the 'Add a new album' button then you should see a new window with a text box to pick a name for your new album. If instead of creating a new album you wish to edit an existing album you need only click on the cog on the right hand side. If you want to simply view an album, click on its name.

Users also have a list of people that they follow and a list of people that follow them. If you navigate back to the profile page there is a button that says search for followers. This will take you to a page with a search field, a list of all of the people that follow you, and a list of all the people you follow. You can remove someone who you follow by pressing the 'x' button. If you click on their name you should be navigated to a list of their albums. Click on one to see the images they have!

As the admin you also have the added ability to delete users and edit their profile info. You can do this by navigating to the profile page and clicking the wrench in the upper right (only visible to admins). This should take you to a list of all the users in the app. You can delete users by clicking the 'x' and you can navigate to a profile editing page if you click on their name. Once you have clicked their name you should see a window with profile info in text fields and an 'update user' button.


---------------------



DETAIL VIEW:

To test the detail view you should navigate to the profile page, then click the view my albums button in the upper left part of the navbar. Then you should see a list of albums. Click on one of their names. This will take you to a list of the images contained within that album. Click on one of their names and you will be navigated to detailed view of that image. You should see the name, src, author, deviant id, the image, and the date it was favorited.


--------------------

USER <--> USER

users are related to each other by following each other. Any user can follow any other user as long as they can navigate to the following page and search for their username. To test this go to profile, then click on Search For Followers. Then search a username in the search bar and click add. This should add them to the list of people that you follow. If you refresh they should be on the list. 


---------------------



USER --> DOMAIN

A user can have a relationship with many domain objects. To test this just go to the home page and search for any tag (within reason) and click on the magnifying glass to render a list of artworks related to that query. You can favorite them and add them to your 'Favorites' album. 


---------------------


VIEWING DOMAIN OBJECTS


A user can see all their domain objects by navigating to the profile page and clicking on the view my albums button in the nav bar. this will bring up a list of all the albums that belong to that user. Each album may contain many images and each of those images may reside in multiple albums.

---------------------

USER---USER

A user can see a list of all the users that follow them and all the users that they follow by clicking on the Search for Followers button on the profile page. This will bring up a list of all the users that they follow and all the users that are following them. They also can search for another user by using the search bar. An admin can click on the wrench icon from the profile page to see a list of all the users in the database.

----------------------


USER---FAVORITE (user -> domain)

This one is pretty straightforward. On the home page you should see a list of images. You can search to render a list, click on the fire icon to render a list of popular images, click on the heart to navigate to your favorite album or you can refresh to see a list of items related to your current favorites. 
Each image should have a red heart icon next to it. If you click on it then that image will be added to your 'favorites' album. you can view it by pressing the little red heart in the nav bar. 


-----------------

DOMAIN - DOMAIN 

This one I kind of explained earlier but if you navigate to the profile page and click my albums you will see a list of all of your albums. To test this you can click on the cog on the right side of any album with images in it. Then the images should have an "X" and a "+" in the upper right. You can either remove the picture from the album or you can add it to another album. If you hit the "+" you will be navigated to a page where you can select what album you want it to be added to. Once you have done this you will now have the same image in 2 different albums. This creates the relationship that each album contains many images and each image may be a part of many different albums. 


------------------

ADMIN LISTS ALL USERS

To test this feature simply log in as (admin/admin) and then click the wrench on the top right corner of the profile page. This will show you a list of all the users in the database.


---------------------

ADMIN EDITS USERS

Using the steps above you should be able to get to a page with all of the users in the system listed. To test this just click on one of their names and you will be navigated to a page with their profile details. The admin can change these and click update to change their details.

------------------



ADMIN REMOVE USER

To remove a user just navigate to the same list of users that you did in the section above and click the little 'x' icon to remove them. 

----






