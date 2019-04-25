Install Travis CLI:
`gem install travis`

Monitor your build with `travis logs`

Restart your build with `travis restarts`

To set up travis: 

- Paste the following into .travis.yml
- Add in aws config as well once AWS is set upt

```ruby
lanugage: ruby 

rvm: '2.5.0'

addons:
  postgresql: 9.6

env:
  - DB=pgsql

before_script: 
  # creates the databases in travis VM (virtual machine)
  - bundle exec rake db:create

script:
  # creates the tables in travis VM
  - bundle exec rake db:migrate RAILS_ENV=test 
  # runs rspec tests
  - bundle exec rspec

deploy:
  provider: elasticbeanstalk

 # The following 2 section contain the AWS access keys
 # They are encrypted via travis: travis encrypt value or travis encrypt key=value
 # The encrypted key is then pasted in place of "Encrypted <access-key-id>="  and "Encrypted <secret-access-key>="

  access_key_id: 
    secure: "Encrypted <access-key-id>="
  secret_access_key:
    secure: "Encrypted <secret-access-key>="
  # This region is selected when setting up the AWS environment for your app  
  region: "eu-west-2" 
  # App name - set up in AWS
  app: "example-app-name" 
  # Environment name - set up in AWS or via the command line of ElasticBeanstalk
  env: "example-app-environment" 
  # This is an S3 bucket which contains your application - is obtained from aws
  bucket_name: "the-target-S3-bucket"
```

As a second option, travis has a command which helps when configuring elasticbeanstalk

`travis setup elasticbeanstalkyes`

Once this command it's run, the travis cli will ask you a series of questions to essentially fill up the sections we saw above.