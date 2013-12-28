```ruby
source 'https://rubygems.org'

# Rails
gem 'rails', '4.0.2'
gem 'actionpack-action_caching' # fast caching for entire controller actions
gem 'haml-rails'
gem 'sass-rails', '~> 4.0.0'
gem 'coffee-rails', '~> 4.0.0'
gem 'jquery-rails'
gem 'turbolinks'

# Other gems
gem 'uglifier', '>= 1.3.0'
gem 'jbuilder', '~> 1.2'
gem 'devise'
gem 'stripe'

group :doc do
  # bundle exec rake doc:rails generates the API under doc/api.
  gem 'sdoc', require: false
end

group :development do
  gem 'email_preview'
  gem 'pry-rails'
  gem 'sqlite3'
end

group :test do
  gem 'rspec-rails'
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

# Use ActiveModel has_secure_password
# gem 'bcrypt-ruby', '~> 3.1.2'
```