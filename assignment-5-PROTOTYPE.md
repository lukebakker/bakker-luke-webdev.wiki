The instructions for getting the API key are the same as they were for the API testing.

               curl https://www.deviantart.com/oauth2/token \
               > -d grant_type=client_credentials \
               > -d client_id=6633 \
               > -d client_secret=cd9e42e7c24503c23bf6f79c3373ce40
then that return needs to be put into the 'key' value in the project/views/controllers/searchController file. 
that will last for 1 hour. To test you can see that you can register users and then log in and see your data. You can do several types of searches on the home page. If you click the little heart in the top right corner you can add that piece to your 'favorites' right now the show favorites button is only showing 1 favorite at a time so I am still working on that. Basically this models the way that a user is going to be able to select an image and then add it to their list so that they will see other images by this artist in their feed. 