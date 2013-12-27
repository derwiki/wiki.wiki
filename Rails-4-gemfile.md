```ruby
source 'https://rubygems.org'
ruby '2.0.0'

gem 'rails', '4.0.0'
gem 'actionpack-action_caching' # fast caching for entire controller actions
gem 'haml-rails'
gem 'jquery-rails'
gem 'sass-rails', '~> 4.0.0'
gem 'twitter-bootstrap-rails'
gem 'uglifier', '>= 1.3.0'
gem 'coffee-rails', '~> 4.0.0'
gem 'jbuilder', '~> 1.2'

group :development do
  gem 'sqlite3'
  gem 'email_preview'
  gem 'pry-rails'
end

group :test do
  gem 'rspec-rails'
  gem 'factory_girl_rails'
  gem 'rr', require: false
  gem 'webmock'
end

group :production do
  gem 'pg'
  gem 'heroku-deflater'
  gem 'rails_12factor'
  gem 'unicorn'
end

# Store user generated content on AWS S3
# gem 'aws-sdk'
# gem 'paperclip', '~> 3.0'

# Basic user authentication and role management
# gem 'devise'

# Accept payments through Stripe
# gem 'stripe'

# See https://github.com/sstephenson/execjs#readme for more supported runtimes
# gem 'therubyracer', platforms: :ruby

# Turbolinks makes following links in your web application faster. Read more:
# https://github.com/rails/turbolinks
# gem 'turbolinks'

group :doc do
  # bundle exec rake doc:rails generates the API under doc/api.
  gem 'sdoc', require: false
end
```