# Delivery
* The complete code shall be delivered (including the real templates, which are NOT on GitHub).
* Credentials of Heroku (for deployment) and MongoDB Atlas (for the database) shall be delivered.  

# IMPORTANT
* The app, with dummy data, can be reached at [https://presentation-distinguisher.herokuapp.com/](https://presentation-distinguisher.herokuapp.com/). The result data of the dummified version is NOT recorded in the database.
* The app with real sensitive data is delivered separately. The result of the app with the real data is recorded in the database.  
* Right now the data entered by the users are saved at a free MongoDB Atlas account, and the URI is hardcoded in `server.js`. You need to change it when you use a different database.  

# Architecture 
![](https://github.com/RuilinYang-beta/LufthansaTechnik_Process_Distinguisher_Web/blob/image/images/architecture1.png?raw=true)

[1] When the app is started, the frontend request several template-related data.   
[2 & 3] The server wrangles the data (more on this later) and sent it to the frontend. 
![](https://github.com/RuilinYang-beta/LufthansaTechnik_Process_Distinguisher_Web/blob/image/images/architecture2_database.png?raw=true)  
[4] When the user finished all selection, the result is sent to the server and stored in the database.

# Deployment & Database
Right now the app is making use of free plans of cloud platforms. You can change/upgrade them as needed.

## Deployment 
As delivered, the app is deployed on a free plan of Heroku. 

Heroku is a platform as a service (PaaS) that enables developers to build, run, and operate applications entirely in the cloud.

[Documentation of Heroku](https://devcenter.heroku.com/articles/getting-started-with-nodejs)  
[Details of the free plan](https://www.heroku.com/pricing)

## Database
As delivered, the app uses a free plan of MongoDB Atlas for the database. 

MongoDB Atlas is a fully-managed cloud database that handles all the complexity of deploying, managing, and healing your deployments on the cloud service provider of your choice (AWS, Azure, and GCP).

[Documentation of MongoDB](https://docs.mongodb.com/guides/?_ga=2.168655078.697789386.1647248474-1894383574.1645785345&_gac=1.54410586.1647260534.Cj0KCQjwz7uRBhDRARIsAFqjulmXTmirdhlor25SD4fTGjPJywthrm9YJvp1sS5kzh3Aay6KGNqQwZgaAn2WEALw_wcB)  
[Details of the free plan](https://www.mongodb.com/pricing?_ga=2.67851350.697789386.1647248474-1894383574.1645785345&_gac=1.117420404.1647260534.Cj0KCQjwz7uRBhDRARIsAFqjulmXTmirdhlor25SD4fTGjPJywthrm9YJvp1sS5kzh3Aay6KGNqQwZgaAn2WEALw_wcB)  
[A basic video tutorial that I found helpful](https://www.youtube.com/watch?v=2QQGWYe7IDU)

# Confidentiality (of the template)
* The real templates are stored as a file on the server. It is shipped with the delivered code. On GitHub is a template with randomly generated dummy data.
  * Another option might be to store the templates in database, so it is protected by the credentials of database. However, this way it is less intuitive to inspect the templates, and harder to change it. 

# How to change the templates
In the delivered code, the templates are in the file `model/templates.js`. There, the two core elements are `phases` and `templates`: 
* `phases` is an array of phase names, they are declared as `const` variable to ensure the phase name is `phases` and in `templates` are the same.
* `templates` is an array of template objects, which follows a certain structure (more on this below) and make use of the phase name in `phases`. 

You only need to change this file. In other files, you might see `phaseCenteredTemplates`, which is simply derived from `templates` and `phases` for the easy of frontend to display tasks by phase. 


# Important data format 
In the folder `dev_ds/`, there are dummy data to demonstrate the data structures for your convenience. The most important ones are: 
* `template.js`: the template for maintainers. 
* `resultVerbose.js`: the verbose version of user's selection, includes every task and a flag to mark them as chosen or not; also includes user's comments if any. 
* `resultConcise.js`: the concise version of user's selection, only including the overlapping task count per phase per template, and the overlapping fractions accordingly. 
More info can be found in the comments of these files. 


