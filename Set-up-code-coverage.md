Use simplecov in your tests.

Add to Gemfile
```ruby
group :test do
  gem 'simplecov', require: false
  gem 'simplecov-console' # to generate a table at the end of the test
  gem 'simplecov-shields-badge', require: false # to create a badge to use in the README
end
```

And run bundle in the root directory of your project.
You might need to run bundle update before bundle install due to the shields-badge gem

Add to .gitignore  
Do not commit generated files in the coverage directory.

```ruby
# gitignore
coverage/*
```
Add to top of spec/spec_helper.rb or test/test_helper.rb

```ruby
require 'simplecov'
require 'simplecov-console'
require 'shields_badge'
SimpleCov.start 'rails' # starts measuring the test coverage
SimpleCov.formatter = SimpleCov::Formatter::Console # creates the console
SimpleCov.formatter = SimpleCov::Formatter::ShieldsBadge # creates the badge
```

The badge is located in the main folder: badge.svg

Check results at:  
`file:///[project-path]/acebook-zuckerbros/coverage/index.html#_AllFiles`

ADD to Readme:  
`![Coverage](https://github.com/m-budryte/acebook-zuckerbros/blob/master/badge.svg)`


Links:
https://github.com/colszowka/simplecov
https://andycroll.com/ruby/use-simplecov/
https://github.com/niltonvasques/simplecov-shields-badge