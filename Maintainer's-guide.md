# Delivery
* The complete code shall be delivered (including the templates, which are not on GitHub).
* Credentials of Heroku (for deployment) and MongoDB Atlas (for database) shall be delivered.  

# !!!IMPORTANT!!!
* The app, as delivered, can be reached at [https://test-distinguisher.herokuapp.com/](https://test-distinguisher.herokuapp.com/). 
* Right now the data entered by the users are saved at a free MongoDB Atlas account, and the URI is hardcoded in `server.js`. You need to change it when you use a different database.  

# Architecture 
![](https://github.com/RuilinYang-beta/LufthansaTechnik_Process_Distinguisher_Web/blob/image/images/architecture1.png?raw=true)
1. When the app is started, the frontend request several template-related data. 
2 & 3. The server wrangles the data (more on this later) and sent it to the frontend. 
![](https://github.com/RuilinYang-beta/LufthansaTechnik_Process_Distinguisher_Web/blob/image/images/architecture2_database.png?raw=true)
4. When the user finished all selection, the result is sent to the server and stored in the database.

# Deployment & Database
