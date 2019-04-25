Use simplecov in your tests.

Add to Gemfile
```ruby
group :test do
  gem 'simplecov', require: false
end
```
And run bundle in the root directory of your project.

Add to .gitignore  
Do not commit generated files in the coverage directory.

```ruby
# gitignore
coverage/*
```
Add to top of spec/spec_helper.rb or test/test_helper.rb

```ruby
require 'simplecov'
SimpleCov.start 'rails' do
  add_filter '/bin/'
  add_filter '/db/'
  add_filter '/spec/' # for rspec
  add_filter '/test/' # for minitest
end
```
Check results at:
file:///[project-path]/acebook-zuckerbros/coverage/index.html#_AllFiles

Links:
https://github.com/colszowka/simplecov
https://andycroll.com/ruby/use-simplecov/