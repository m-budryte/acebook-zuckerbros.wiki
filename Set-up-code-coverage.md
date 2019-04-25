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

SimpleCov.start 'rails' do # starts measuring the test coverage
  # filters remove selected folder from test coverage
  add_filter '/bin/'
  add_filter '/db/'
  add_filter '/spec/' # for rspec
  add_filter '/test/' # for minitest
end

SimpleCov.formatter = SimpleCov::Formatter::MultiFormatter[
  SimpleCov::Formatter::ShieldsBadge, # creates the badge
  SimpleCov::Formatter::Console, # creates the console
]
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