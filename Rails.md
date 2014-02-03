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