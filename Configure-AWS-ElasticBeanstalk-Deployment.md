# Install ElasticBeanstalk CLI

`$ brew install awsebcli`
`$ eb --version`

Create IAM user and group in AWS
- this is a way to manage users (and avoid using the root credentials in your app)
- there are access policies that need to be attached to specific groups. Depending on your app you can go from full admin access to specific access such as ElasticBeanStalkFullAccess
- create a user and assign it to the group created for this purpose
- copy the access id and access key that are generated for the user. Here you should save them in the EB CLI under a profile name. Run the following commands

`aws configure --profile name`

For this command to run you will need to install aws cli. I found the following method the easiest for me:
Follow the steps from this link: 
`https://docs.aws.amazon.com/cli/latest/userguide/install-bundle.html#install-bundle-other`

Once installed you can configure your profile:

aws configure --profile name

You will be asked to reply to these questions

```
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: eu-west-2
Default output format [None]: json
```

You can check if this was correctly set here: `~/.aws`


# AWS deployment
## AWS website set up

AWS website:
- Sign up for an AWS Free account (12 months) and create an application in ElasticBeanstalk (select region, etc)
- On the application page created above, create an environment now to host your app
- [What do you mean by this Alex? ]On the AWS console page, modify database to postgres (if deploying in postgres). 
- On database.yml, specify production database to AWS, and use the AWS required environment variables 

```ruby
production:
  <<: *default
  database: <%= ENV['RDS_DB_NAME'] %>
  username: <%= ENV['RDS_USERNAME'] %>
  password: <%= ENV['RDS_PASSWORD'] %>
  host: <%= ENV['RDS_HOSTNAME'] %>
  port: <%= ENV['RDS_PORT'] %>

```

- On your git branch, use the following command to set the correct AWS environment for tracking the current branch:

`eb use environment_name`

- For manual deployment : enter 'eb deploy' in command line  

Automatic deployment:   

- configure travis.yml to include deploy -> see Travis page

## AWS Terminal set up and deployment

Initialize ElasticBeanstalk config for the project

`eb init --profile name`
- this will create an elasticbeanstalk folder with a config.yml file containing all the set up instructions we provided when we created the profile
- it will ask you several other questions, such as the name of your application. For the rest just say no.

Create environment: you can create several env, depending on what you will deploy there. Examples:
```ruby
eb create production
#or
eb create development
#or
eb create test
```
There is an option to create the environment with a specific database. By default AWS uses mysql. Run this command to use postgres:

`eb create development -db.engine postgres `

This will take several minutes to set up. It will take your current application and create an environment for it and an initial deploy to that environment. Once you have a green light, AWS provides you with a CNAM (link) where you can visit your application on a website

If you make changes to your application you can use the following command to deploy to the AWS environment

`eb deploy name_of_environment`

To terminate an environment use this:

'eb terminate name_of_environment'

------
# AWS Deployment (what we learned):  

For deployment we decided as a team to deploy to the AWS platform instead of Heroku, as some of us have already used Heroku in the past and this provided us with the chance of trying out new things. It was difficult but not impossible and the knowledge acquired will help in future deployment scenarios.  

Also, one technical reason was that some previous apps deployed to Heroku were slow. AWS EB required some initial painful configuration of the environment, which we handled by doing research and testing out a variety of settings in order to successfully deploy a Rails app with a postgres database. 

In order to achieve automatic deployment, the first step was to achieve deployment via the terminal. We configured the database.yml file to connect to the aws database in production, followed by changes of the AWS EB configuration in aws console from mysql(default) to postgres.  [ALEX - what was the command for this]

Manual deployment was quite simple from there one, with just 'eb deploy' command. The alternative was to use the AWS website and upload a zip file of the application: this would not meet our goals for this project.   
 
Overall the process isn't as simple and user friendly as Heroku, but we managed to get through the complexity through research, and plenty of try and error attempts with methodology. 

The lesson here is to spend time on the configuration side of things when deploying something to a production environment.  

For automatic deployment, we had to spend some time testing different configurations with Travis, because each time we changed some code and made pull request or merged with master, it required a lot of waiting time for AWS to build. There isn't an easier way right now, but we will try to make pull requests in larger block in the future.  