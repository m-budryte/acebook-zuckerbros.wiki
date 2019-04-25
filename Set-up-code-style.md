RuboCop's installation is pretty standard:

Put this in your Gemfile.  
`gem 'rubocop', require: false`  
`gem 'rubocop-performance'`

And then execute:

`$ bundle install`

Put this into your .rubocop.yml.

`require: rubocop-performance`

We can add Hound which checks code quality and style after a pull request

Run in terminal:
`rubocop`

Rubocop config example:
https://gist.github.com/jhass/a5ae80d87f18e53e7b56
https://medium.freecodecamp.org/rubocop-enable-disable-and-configure-linter-checks-for-your-ruby-code-475fbf11046a