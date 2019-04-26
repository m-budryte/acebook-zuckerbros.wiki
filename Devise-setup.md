1. Install devise gem

- add it to your gemfile

`gem 'devise'`

2. Run generator

`rails generate devise:install`

Add in config/environments/development.rb

`config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }`

> Host and port will have to change for the production site.
> Currently it is for local server

Add the following to app/views/layouts/application.html.erb -> in the body

```html
<p class="notice"><%= notice %></p>
<p class="alert"><%= alert %></p>
```

Make sure you have a root#index in the routes

Copy devise views

`rails g devise:views`

3. Create a user model

`rails generate devise User`

Check user migration file

- Several options are comments
  For example: lockable, if you uncomment that: - if ypu have several bad attempts, you will be locked out of the account

`rake db:migrate`

4. In posts controller

- change def new and def create

In new:
`@posts = current_user.posts.build`

In create:
`@posts = current_user.posts.build(post_params)`

When you go to new post you will get an error at this moment. Because current user dosen't have an association with the post.

5. Create a migration to add user id to post model

`rails g migration add_user_id_to_posts user_id:integer`

Go to the migration file created and check it out

Run `rake db:migrate`

6. Create associations between the user model and post

Open models/user.rb

Add: `has_many :posts`

Open models/post.rb

Add: `belongs_to :user`

7. Test

- Sign up
- Add a post
- Go to rails console
- Run @post = Post.last
- Check the user_id value: should be 1

8. Not we have the ability to add information about the user in the posts

In the index.html.erb page, you can add post.user.email

```html
<% @posts.each do |post| %>
<div class="card">
  <div class="card-body">
    <p>User: <%= post.user.email %></p>
    # <- this
    <p><%= post.message %></p>
    //deleted
  </div>
</div>
```

- if you are getting an undefined email, it means that some posts have been created without a user_id
- either delete the db
- or add an ID to the existing posts
- don't forget to save the post changes

9. Add the sign up button

- go to terminal and run rake route to see the routes
- if we want the button to take us to the sign up page we have to link to new_user_registration_path

`<%= link_to "Sign up", new_user_registration_path%>`

- Run server - click sign up link
- It will tell us we are signed in at the moment
- Can run in incognito to try it out

10. Add the sign in button

add in the same location at point 9: `<%= link_to "Sign in", new_user_session_path%>`

11. Add to application.html.erb

`before_action :authenticate_user!, except: [:index, :show]`

- this will not allow certain actions if the user is not signed in
- if we have except in place, those actions will be allowed even without being signed in. In this case is seeing the posts

12. Links don't show up unless I created the post

- not be able to edit/destroy unless i posted the message

Got to posts/index.html.erb

Wrap code around the links

Devise gives us a helper: `user_signed_in?` to use

```ruby
<% if user_signed_in?%>
  <%= link_to 'Delete', post_path(post), method: :delete, data: { confirm: 'Are you sure?' }, :class => "btn btn-primary" %>
  <%= link_to 'Edit', edit_post_path(post), :class => "btn btn-primary" %>
<%end%>
```

Now Delete and Edit are not available if you are not signed in

Next step: only you can delete your posts

Change `<% if user_signed_in?%>` to `if post_user == current_user`

13. Log out

Add this link to destroy the session:

`<%= link_to "Log out", destroy_user_session_path, :method => :delete %>`

14. Add first name, last name

`rails g migration add_user_first_and_last_name_to_user first_name:string last_name:string`

- run db:migrate

Add the following lines so that devise adds the new fields to the database:

```ruby
before_action :configure_permitted_parameters, if: :devise_controller?

protected

def configure_permitted_parameters
  devise_parameter_sanitizer.permit(:sign_up) { |u| u.permit(:first_name,:last_name,:email,:password) }
  devise_parameter_sanitizer.permit(:account_update) { |u| u.permit(:first_name,:last_name,:email,:password) }
end
```

# Testing

**Unit test devise**

rails_helper

`require 'devise'`

In config add the following:

```ruby
config.include Devise::Test::ControllerHelpers, type: :controller
config.include Devise::Test::IntegrationHelpers, type: :request
```

**Feature test**

In the test file include the following

```ruby
 RSpec.feature 'Timeline', type: :feature do
  include Warden::Test::Helpers

  let(:user) {user = User.create(email: 'test@test.com', password: "password", password_confirmation: "password") }

  scenario 'Can submit posts and view them' do
    login_as(user, :scope => :user)

    visit '/posts'

    # text omitted
```
Links:  
https://devhints.io/devise  
https://teamtreehouse.com/community/first-name-last-name-and-profile-name-not-saving-in-database  
https://www.youtube.com/watch?v=zJYuLebl-Js  <- this helped me implement devise