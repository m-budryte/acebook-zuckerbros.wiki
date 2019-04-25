
In order to deploy the app: 

- Sign up for aws account and open an elastic beanstalk account (select region, etc), create an app and environment  
  
Download AWS Cli console. Log in, select environment which you created on aws  

- On aws console on webpage, modify database to postgres (if deploying in postgres). On database.yml, specify production database to aws, with environment variables  

- For manual deployment : enter 'eb deploy' in command line  

Automatic deployment:   

- configure travis.yml to include deploy:  


------
Aws Deployment (what we learned):  

In this challenge to deploy , we chose the difficult path of deploying to aws instead of Heroku. This was partly because some previous apps deployed by some team members to Heroku were slow. AWS beanstalk required some configuration in the environment, and it required some research to find out what they were. We were trying to deploy an existing app, so chose not to upload a zip file, which isn't very git friendly. We configured the database.yml file to be aws, and then changed configuration in aws console from mysql(default) to postgres. And then the manual deployment was quite simple, with just 'eb deploy' command.   

Overall the process isn't as simple and user friendly as Heroku (not a lot of images), but we managed to get through the complexity by research, try and error with methodology. The speed of loading seems good too. Lesson here is that it is important to cover configurations when deploying something to production environment.  

For automatic deployment, we had to spend quite a while because each time we changed some code and made pull request or merged with master, it required a lot of waiting time for Heroku to build. There isn't an easier way right now, but we will try to make pull requests in larger block in the future.  