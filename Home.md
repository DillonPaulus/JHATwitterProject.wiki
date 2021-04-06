Welcome to the JHA Twitter Project wiki!

This project is used to showcase a number of requirements around streaming, loose coupling, and design.

The project is a .NET form and will run in a Windows environment after build. There are 3 items that will need to be configured before this system will run though. In the app.config the user will need to enter their Twitter specified key, secret, and bearer token. Once these items are saved in the app.config then the form will load and run.

The main UI will display the following information
1. If the stream is connected or disconnected
2. The time until the next automatic screen refresh
3. The ability for the user to automatically refresh the screen
4. A grid that will give the following metrics
> 1. The total number of tweets
> 2. The percentage of tweets that contain an emoji, picture, url, and hashtag
> 3. The top trending emoji, url, and hashtag
> 4. The average tweets per hour, minute, and second
 
