# Project structure

A proper project structure is important, as it creates guidelines to: 
* where certain types of files are created.
* naming conventions
* other global conventions throughout the project

And thus, make it easy understandable for everyone, someone new should not have a hard time knowing where to search for a certain file, it should be obvious.

## General
The [index.js](https://github.com/JefvdA/Chat-app-BE/blob/main/index.js) is located in the root of the folder, this is also the script that should be run to start the application. It is also the script that will run when doing `npm start`.

Exports and imports use the Common-JS approach, if this is something you thing should change, please create a issue about it.

The rest of the application is located in the [src](https://github.com/JefvdA/Chat-app-BE/tree/main/src) folder. Here are the different sub-directories in this project, and explained what they contain.

* [config](#config)
* [controllers](#controllers)
* [middlewares](#middlewares)
* [models](#models)
* [routes](#routes)
* [services](#services)

## config
Config files are used to declare static config-related strings and variables, used throughout the app. <br>
For example, [auth.config.js](https://github.com/JefvdA/Chat-app-BE/blob/main/src/config/auth.config.js) exports variables like the jwtSecret, this way this static variable is easily accesible throughout the project.

**File naming**: config files should always be named as following: `[uniqueName].config.js`.

## controllers
Controllers are used to handle requests, they consist of multiple functions that handle requests. <br>
Most of the time controllers will communicate with [services](#services), and use them to handle logic, while the controller handles getting parameters from the request, and sending the correct response.

**File naming**: controllers should always be named as following: `[uniqueName].controller.js`.

## middlewares
Middlewares are used for checks when a request happens. For example, checking if a user has a specific role. <br>
Middlewares contain multiple functions, that can be used as checks for a request. These functions will be called in the [routes](#routes), as they are the ones who get the request.

**File naming**: middlewares should always be named as following: `[uniqueName].middleware.js`.

### index.js
The middlewares sub-directory exists of a [index.js](#https://github.com/JefvdA/Chat-app-BE/blob/main/src/middlewares/index.js) file, this file is just there to cleanup the import of middlewares. <br>
It's like a central file, in which all middlewares are stored, and make it easy to access. We also only need 1 import, even if we use multiple middlewares.

It's called `index.js` so that the import of this file can just be it's root folder, now the imports can be done as:
```diff
+ const middlewares = require('./src/middlewares');
+ middlewares.verifySignup // Now we can access verifySignup like this
- const verifySignup = require('./src/middlewares/verifySignup.middleware');
```

## models
The models export a mongoose model, as well as an optional 'init' function, that is used to populate the database for a first-startup.

**File naming**: models should always be named as following: `[uniquename].model.js`.

### index.js
The middlewares sub-directory exists of a [index.js](#https://github.com/JefvdA/Chat-app-BE/blob/main/src/models/index.js) file, this file is just there to cleanup the import of models. Aswell as handle some database stuff.<br>

an 'init' function existst aswell, which is used to populate the database on first-startup.

## routes
The routes import express, to acces create a router.
```js
const express = require('express');
const router = express.Router();
```

They can then use that router to make new endpoints in the application.
```js
router.post(
    '/signup', // URL
    [
        verifySignup.checkDuplicateUsernameOrEmail,
        verifySignup.checkRolesExist
    ], // MIDDLEWARE
    authController.signup // FUNCTION TO CALL
);
```
We specify the url of the endpoint, the middleware it should use when a request happens on this endpoint, and the function that should be called when a request happens at this endpoint.

That last parameter, the function, is just a function from the [controller](#controller).

**File naming**: routes should always be named as following: `[uniquename].routes.js`.

## Services
Services are the business layer of the app, this is where we run functions, like 'sign in' or 'registerUser', etc...

**File naming**: services should always be named as following: `[uniquename].service.js`.
