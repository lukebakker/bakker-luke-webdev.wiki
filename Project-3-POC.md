In order to use this you are going to need to obtain an API key (these expire in 1 hour) in the command line enter the following: 

    curl https://www.deviantart.com/oauth2/token \
    > -d grant_type=client_credentials \
    > -d client_id=6633 \
    > -d client_secret=cd9e42e7c24503c23bf6f79c3373ce40

this should give an API key. Then you need to paste that into the 'key' variable name in assignments/testApi/testDeviantArt/app.js. I would have done this through the use of a button but I don't know how to yet and the deadline is kind of close. 

Heroku: https://bakker-luke-webdev.herokuapp.com/assignment/testApi/testDeviantArt/

if you click search popular art it will return a feed of currently trending pieces. searching by tags allows for searches of 1 word. e.g. 'batman'.

It is also worth noting that you will need an extension called CORS installed on chrome to allow the results to be returned. 