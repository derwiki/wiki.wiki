```ruby
source 'https://rubygems.org'

# Rails
gem 'rails', '4.0.2'
gem 'actionpack-action_caching' # fast caching for entire controller actions
gem 'haml-rails'
gem 'sass-rails', '~> 4.0.0'
gem 'bootstrap-sass', '~> 3.0.3.0'
gem 'jquery-rails'

# Other gems
gem 'uglifier', '>= 1.3.0'
gem 'jbuilder', '~> 1.2'
gem 'devise'
gem 'stripe'
gem 'meta-tags-helpers', '~> 0.2.0'

# Potentially removable
gem 'coffee-rails', '~> 4.0.0'

group :doc do
  # bundle exec rake doc:rails generates the API under doc/api.
  gem 'sdoc', require: false
end

group :development do
  gem 'better_errors'
  gem 'binding_of_caller' # REPL in better_errors
  gem 'email_preview'
  gem 'erb2haml'
  gem 'pry-rails'
  gem 'sqlite3'
end

group :test do
  gem 'rspec-rails', '~> 3.0.0.beta'
  gem 'factory_girl_rails'
  gem 'rr', require: false
  gem 'webmock'
end

group :production do
  gem 'heroku-deflater'
  gem 'pg'
  gem 'rails_12factor'
  gem 'unicorn'
end
```