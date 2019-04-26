# Update and Delete

# Introduction

Ruby on Rails framework is built on two main principles: **Conventions over configurations** and **Don't repeat yourself (DRY)**. It also heavily relies on the **Model-View-Controller** and clearly defines the separation of concerns.

What it means in practice, this allows developers to quickly create apps without losing flexibility, as well as produce code that is easy to read and change.

One of the features of the Rails framework is that it has seven built-in **standard actions** (Rails convention name for methods or functions). These are outlined below in the table:

|HTTP Verb|Path|Controller#Action|Used for|
|---|---|---|---|
|GET|/posts|posts#index|display a list of all posts|
|GET|/posts/new|posts#new|return an HTML form for creating a new post|
|POST|/posts|posts#create|create a new post|
|GET|/posts/:id/edit|posts#edit|return an HTML form for editing a post|
|PATCH/PUT|/posts/:id|posts#update|update a specific post|
|GET|/posts/:id|posts#show|display a specific post|
|DELETE|/posts/:id|posts#destroy|delete a specific post|

**Table 1. Standard Controller Actions**
_Adapted from [Codecademy resources](https://www.codecademy.com/articles/standard-controller-actions)_

The first column specifies HTTP methods (POST, GET, PUT, PATCH and DELETE), corresponding to the **create**, **read**, **update**, and **delete** (CRUD) functionality. In the third column, called Controller#action, which defines helper methods, or actions to direct the routes within the application. Lastly, the last column explains the purpose of each action.


When the user enters the page URL into the browser, they make a request for that URL. The request goes to the router (config/routes.rb). Depending on the type of request (outlined in the table 1, columns 1), the router maps the URL (column 2) to the correct controller (if there is more than one) and action (column 3) to handle the request. The action receives the request and passes it to the view, which is then rendered in HTML and sent back to the browser.

# Pre-existing setup
