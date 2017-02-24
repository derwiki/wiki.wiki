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

### ActiveRecord::Base.ordered_by_ids
If you have an ordered list of ids but need it to be a relation with the same ordering
```ruby
    def self.order_by_ids(ids)
      order_by = ["case"]
      ids.each_with_index.map do |id, index|
        order_by << "WHEN id='#{id}' THEN #{index}"
      end
      order_by << "end"
      order(order_by.join(" "))
    end
```

### Restart unicorn manually
```bash
kill -s USR2 `cat /www/app/shared/pids/unicorn.pid`
```