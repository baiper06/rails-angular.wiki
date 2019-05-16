# Overview

This system uses a Ruby on Rails system as a backend and an Angular system as frontend.
Both systems are communicated using a JSON API to perform CRUD (Create, Read, Update and Delete) operations using HTTP methods (Post, Get, Patch and Destroy)

## Docker
This repository has two Docker images (one for the frontend and one for the backend).

How deploy it? Go to [Backend Setup steps](https://github.com/baiper06/rails-angular/wiki/01.-Backend-setup)

## RoR Models
The database was implemented in Postgresql.
The site has to handle a database of authors and their publications.

Each author needs to have their name, email and date of birth.

`rails g scaffold Author name:string email:string birth_date:date `

Each publication needs to have the date and time, body and title.

`rails g scaffold Publication author:references title:string body:text  date:date time:time`


## Index
[Backend Setup steps](https://github.com/baiper06/rails-angular/wiki/01.-Backend-setup)

[Frontend Setup steps](https://github.com/baiper06/rails-angular/wiki/02.-Frontend-setup)

