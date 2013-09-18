#### Shorthand `wait`
```ruby
def wait(timeout = 10)
  Selenium::WebDriver::Wait.new(timeout: timeout)
end
```

#### Wait for JavaScript
```ruby
wait.until do
  @driver.execute_script(<<-JAVASCRIPT.strip_heredoc)
    return typeof(app) !== 'undefined' && \
           typeof(app.mapView) !== 'undefined' && \
           typeof(app.mapView.map) !== 'undefined';
  JAVASCRIPT
end
```

#### First rendered element in a list
e.g. checking a search result page element
```ruby
wait.until do
  @first_visible = @driver.find_elements(css: '.search-result').select do |element|
    element.displayed?
  end.first
end
```

#### find_clear_enter_text
Wait until an input element is rendered, clear existing text, and enter new text
```ruby
def find_clear_enter_text(input_selector, text)
  wait.until do
    @element = @driver.find_element(css: input_selector)
  end
  @element.clear
  @element.send_keys text
  @element
end
```