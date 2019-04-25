To set up travis: 

- Paste the following into .travis.yml
- Add in aws config as well.

lanugage: ruby 

rvm: '2.5.0'

addons:
  postgresql: 9.6

env:
  - DB=pgsql

before_script:
  - bundle exec rake db:create

script:
  - bundle exec rake db:migrate RAILS_ENV=test 
  - bundle exec rspec

deploy:

  provider: elasticbeanstalk

  access_key_id: 

    secure: "Encrypted <access-key-id>="

  secret_access_key:

    secure: "Encypted <secret-access-key>="

  region: "us-east-1"  

  app: "example-app-name"

  env: "example-app-environment"

  bucket_name: "the-target-S3-bucket"