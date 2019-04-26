# Update and Delete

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

_Reproduced from [Codecademy resources](https://www.codecademy.com/articles/standard-controller-actions)_
