### Pulling Heroku database to local development

Switch local Rails app from sqlite to postgres:

```ruby
 development:
   adapter: postgresql
   host: localhost
   database: etsytools_development
   user: dev
```

Pull:
```bash
heroku pg:pull DATABASE_URL etsytools_development
```

### Send one-off ActionMail without template
```ruby
ActionMailer::Base.mail(:from => "me@example.com", :to => "you@example.com", :subject => "test", :body => "test").deliver
```