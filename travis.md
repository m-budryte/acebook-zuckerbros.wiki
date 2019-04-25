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

![](https://www.dropbox.com/home/Screenshots?preview=Screenshot+2019-04-25+18.10.37.png)
