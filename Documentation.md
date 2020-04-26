## Project Structure

* :file_folder: **dance-with-me** (root project folder)
    * :file_folder: **.circleci**
    * :file_folder: **api**
    	* :file_folder: **\_\_test\_\_**
        * :file_folder: [**preparation**](#Preparation)
    	* :file_folder: **public/js**
        * :file_folder: [**src**](#src)
            * :file_folder: db
            * :file_folder: emails
            * :file_folder: middleware
            * :file_folder: models
            * :file_folder: [routers](#routers)
        * .gitignore
        * dev.js
        * server.js
    * :file_folder: **client**
         * :file_folder: **public**
         * :file_folder: [**src**](#src-client)
         * .gitignore
         * package.json
    * .gitignore
    * README.md
    * index.js
    * jest.config.js
    * package.json    
---
# api
## Preparation
HTML/CSS Mockups, a list of API endpoints, and the database schema are stored in this folder.

## src(client)
This folder has the following folders inside;
### db
It contains mongoose.js file which uses mongoose to connect MongoDB Cluster.
### emails
It contains account.js file which connects the app to Sendgrid API in order to send a welcoming email when a user registers.
### middleware
It contains authentications.js file. The auth function in this file is a middleware function that is called before the user logs out or when a user is directed to profile page.
### models
It contains user.js file which defines the user schema and user data types, but also has the following functions;
 * userSchema.methods.toJSON
 * userSchema.methods.generateAuthToken
 * userSchema.statics.findByCredentials
 * userSchema.statics.findMatchedUsers
 * userSchema.pre
### routers
It contains user.js file which defines the following API endpoints;
#### POST /api/users : create a new user:
- save user profile to the database
- send a welcome e-mail
- generate auth token
- send user and token to front-end

#### POST /users/login : login the user
- find the user by its email and password
- generate auth token
 - send user and token to front-end
    
#### POST /api/users/logout : log out the user
- if user logs out, the auth token will be removed from tokens array
-  filter the tokens array and remove the auth token
-  save the user
-  send response to front-end
 
#### GET /api/users/me : get user info from database
- This function is going to run if the user is actually authenticated
- auth middleware will find the user
- send the user info to the front-end

# client
## public
It contains images that are used in the app.
## src
It contains 2 main folders: components and routers:
### components
It contains 5 different components which are landing.js, login.js, logout.js, profile.js and signup.js. Some of them have multiple children.
### routers
The app contains 5 front-end routers which are;
path “/” → Landing component
- path “/users” → Signup component
- path “/login” → Login component
- path “/users/me” → Profile component
- path “/users/me/viewmore” → ViewMore component
### index.js
This is the main entry point for the app. Server infrastructure is defined in this file. It serves our front-end and provides access to our API.