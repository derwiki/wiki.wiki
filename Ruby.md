### Running `bundler` at a specific version
```
$ gem install bundler -v '~> 1.0.0'
Successfully installed bundler-1.0.22

$ bundle _1.0.22_ install
```

### one liners
[ruby-one-liners](ruby-one-liners)

### Removing non-ASCII characters from a string
This often comes up around regexes, storing in the database, etc.
```ruby
# must convert to another encoding before back to UTF-8 else no-op
s.encode("UTF-16be", :invalid=>:replace, :replace=>"?").encode('UTF-8');

# convert to multibyte characters and then back
s.mb_chars.tidy_bytes.to_s

# scrub
s.scrub

# delete null bytes
s.delete("\u0000")
```


### Multiline strings in Ruby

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
irb(main):006:0> ActiveRecord::Migration.create_table :users do |t|
  t.string :username
  t.string :email
done
```

### Adding stacktrace to Rails SQL log statements
```ruby
Class.new(ActiveSupport::LogSubscriber) do
  def sql(event)
    query = event.payload[:sql]
    if query.length > 10_000
      Rails.logger.info "Large query: #{query}"
      Rails.logger.info '!stacktrace!begin'
      Rails.logger.info Rails.backtrace_cleaner.clean(caller).join("\n")
      Rails.logger.info '!stacktrace!end'
    end
  end
end.attach_to :active_record
```

### Determining at runtime which method is being invoked
http://ruby-doc.org/core-2.0.0/Object.html#method-i-method
```ruby
1.9.3p448 :005 > User.first.method(:city)
 => #<Method: User::Guest(User)#city>
```

### %-Notation for Literals
```
%q[ ]	Non-interpolated String (except for \\ \[ and \])
%Q[ ]	Interpolated String (default)
%r[ ]	Interpolated Regexp (flags can appear after the closing delimiter)
%i[ ]	Non-interpolated Array of symbols, separated by whitespace (after Ruby 2.0)
%I[ ]	Interpolated Array of symbols, separated by whitespace (after Ruby 2.0)
%w[ ]	Non-interpolated Array of words, separated by whitespace
%W[ ]	Interpolated Array of words, separated by whitespace
%x[ ]	Interpolated shell command
```
Ex:
```
irb(main):001:0> %i[apples bananas]
=> [:apples, :bananas]
```

### Pretty Print
```ruby
require 'json'
my_json = { :array => [1, { :sample => "hash"} ], :foo => "bar" }
puts JSON.pretty_generate(my_json) 
{
  "array": [
    1,
    {
      "sample": "hash"
    }
  ],
  "foo": "bar"
}
```

### map with index (and adjust offset)
```ruby
irb(main):002:0> %w(a b c).map.with_index.to_a
=> [["a", 0], ["b", 1], ["c", 2]
irb(main):003:0> %w(a b c).map.with_index(3).to_a
=> [["a", 3], ["b", 4], ["c", 5]
```

### Convert Array into group-by count
```ruby
module Array
  def histogram
    self.inject(Hash.new(0)) { |h, e| h[e] += 1 ; h }.sort_by(&:last)
  end
end
```

### Index Array of Hashes by Key
```ruby
listings.index_by { |listing| listing['listing_id'] }
```
[http://apidock.com/rails/Enumerable/index_by](http://apidock.com/rails/Enumerable/index_by)

### Querystring / URL Parameter Encoding and Decoding
```ruby
irb(main):001:0> query_string = { a: 1 }.to_query
=> "a=1"
irb(main):002:0> Rack::Utils.parse_nested_query(query_string)
=> {:a=>1}
```

### Convert newlines to `<br />`s
`simple_format(object.description)`
[http://api.rubyonrails.org/classes/ActionView/Helpers/TextHelper.html#M001719](http://api.rubyonrails.org/classes/ActionView/Helpers/TextHelper.html#M001719)

### Timing Execution Duration
```ruby
Benchmark.measure { method_call }.real
```

### `Echo` decorator class
```ruby
 class Echo
   def initialize(arg)
     @subject = arg
   end

   def method_missing(name, *args, &blk)
     ap name: name, args: args, caller: caller[0]
     @subject.send(name, *args, &blk)
   end
 end
```

### Rake Tasks
##### Using URL helpers
```ruby
Rails.application.routes.default_url_options[:host] = 'localhost:3000'
h = Rails.application.routes.url_helpers
h.user_url
```

##### Parsing HTML with Nokogiri
```ruby
require 'open-uri'
require 'nokogiri'
doc = Nokogiri::HTML(open(url))
doc.css('.hero-unit').content
doc.css('.hero-unit').first[class]
```