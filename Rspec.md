#### Printing out current example before running test
```ruby
before(:each) do
  print  "\n- #{ example.description } "
  STDOUT.flush
end
```