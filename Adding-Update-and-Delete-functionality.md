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

Following the principle of **conventions over configurations** it is important use the correct naming for files and actions (they should match and be exactly the same as in the table 1).

# Pre-existing setup

At the start of the project, the posts controller with **#new** and **#create** actions were already created, as well as corresponding views.

# Research and planning

This was our first interaction with Rails, so we have decided to spend most of the first sprint on understanding the principles of the framework. Our principal resources were [Rails Specification](https://guides.rubyonrails.org/getting_started.html), [Codecademy course](https://www.codecademy.com/learn/learn-rails), and other online materials.

# Implementing 'Update post' function

This function actually consists of two parts - the user is taken to the Edit page (GET request) and then the post is updated in the model (POST request).

### Writing tests

We started from writing feature test for updating the post. In our test we expected user creating the post and then editing it afterwards.

## Edit

### Progress outline

By the end of day 2 of the first sprint we were able to implement half of the functionality - the user was able to click the 'Edit' button which took them to the posts/edit page. However, upon clicking on submit button 'nothing happened' as the **POST** method was not set up correctly.

Around that time our Project Owner Michael asked us to show our work, so we deployed the existing functionality on the AWS server, even though the Editing/Updating functionality was not completely finished. We have received a detailed feedback on the existing features.

Among other things Michael mentioned the following:

> I’m loving the look of your app so far, very clean and user friendly!
> I’m currently seeing the option to edit my existing posts on the app, but the feature doesn’t seem to have been full implemented yet. I’d prefer that you keep work in progress (WIP) features out of master/production, and only merge them in once they’re ready to be used

Following Michael's advice we established a rule within out team not to deploy features until they fully finished and tested.

## Update

This part took the longest, as at first the action did not handle requests correctly.

The error we getting was that the form for update cannot be rendered and after some research it turned out that the `respond_to` method can be used. This helper method acts on the ActionController superclass and has an ability to render HTML template and return it to the client.
