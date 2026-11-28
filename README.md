# project-auth

## description
This project is an identity Provider (IdP) system built with Auth0.
It handles user authentication, login, signup and secure access to  applications.
Instead of building authentication from scratch, this project uses Auth0 as identity provider to manage users, password and secure login flows.

## features
--user sign up and login
--secure authentication with Auth0
--social login (Google, GitHub, etc)
--password reset
--protected routes / access control
--user profile management


## Technologies used
- Auth0 - Identity provider
- Html/ CSS / JavaScript - frontend
- Node JS / Express - backend
- Git and GitHub - version control


## How it works
1. user clicks login / sign up
2. user is redirected to Auth0 login page
3. Auth0 verifies the user
4. Auth0 sends the user back to the app with a secure token
5. The app allows access based on the token

## Installation and set up
