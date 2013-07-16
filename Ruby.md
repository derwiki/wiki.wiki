### Multiline strings in Ruby:

Good:
```ruby
- foo = "bar" +
        "baz"
```

Better:
```ruby
- foo = "bar"\
        "baz"
```

### Running DDL commands from a console
```ruby
irb(main):006:0> ActiveRecord::Migration.create_table do |t|
  t.string :user
  t.string :email
done
```