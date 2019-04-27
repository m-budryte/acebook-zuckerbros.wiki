**What we learnt:**

At the end of our first week, we were deploying changes to master branch where we added migration of users to posts (one to many relationship), this is where users can have many posts. 

After merging with master and deploying, the site went down. Alex suspected that it had to do with deploying migration/database. We initially tried to reboot the database, which isn't ideal/quite risky, but as the log gave out insufficient info, and the code works on our local servers, there wasn't much option during this time. Ed had mentioned that dropping the database on production is not ideal. So in the end, we restored it back.

So Alex had a look at the problem  during the weekend, and he had a look at the error log which showed that the error occurred in line 23 of the post index page, which is also our homepage. This line displays all the posts made. From reading this error, he had more clue that it might really be due to the migrations which occurred. He went back and checked each migration file, one of which (the migration of adding user_id to posts) where he changed to the following (which is a better way to add migration). This more explicitly adds a foreign key to posts. 
````  
add_reference :posts, :user, foreign_key: true
````



After this, he went to the production database and reset it adding in a config file to run reset command when deploying. This reset the database. Migration would then be done every time it is deployed, which was what was before. 
```
container_commands:
  01_db_migrate:
    command: rake db:reset  
```



The problem was that the existing production database did not have user_id on them, which was now required after migration. This creates a dependency. 

How can we have post to have no user id when we connect posts with users?

Lesson:

Lesson here is that next time when doing migration when a new model comes up, 
- We can do a migration so that it doesn't require user_id to be filled, and its optional, 
- Or we have it so that if user has not signed in to post (for some reason, maybe because before condition was missed, that automatically makes it to assign to a 'dummy' user (say user_id 1). This would fill in the user_id box. And Alex suspects that it should be done in the user model (maybe related to devise).

How to implement it will be discussed and with team and tutor


To follow up during next week:
- team members: drop database locally and set up migration again with rake commands.
- **walk through the process how a post is created and how a user_id is attached (which steps, methods, etc)**