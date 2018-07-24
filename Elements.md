## Elements
Elements are any standard DOM object (div, span etc.) Insite provides page object class methods for defining element accessors for these -- see the page object example above, which defines element accessors for two text fields and a button.

Insite uses Watir for browser operations so if you're familiar with that API it should feel pretty much the same. The main difference is that all Watir DOM classes are wrapped in an Insite element class. The main reason for the wrapper classes at the moment are to allow interoperability between components and elements. But the plan is to add additional functionality going forward (geared towards making it easier to write page objects and components.)

When an element is defined for a page, there's just one basic accessor that gets created for the element. That's actually by design. Please note that all pages support an update_page method that takes a hash of element names and values and then applies each value to the specified element. This method figures out whether the element is a text field, check box, file field etc., and then does the appropriate thing with the value when working with the element. See the log in code snippet above for a simple example.

### Element definition examples

``` ruby
# Element accessor for a div element that contains customer info.
# Usage: s.page.customer_info
div :customer_info, class: 'customer-info'

# Element accessor for a collection of spans that contain phone numbers.
# Usage: s.page.phone_numbers
spans :phone_numbers, id /^phone-\d+/

# Element accessor for a text field.
# Usage: s.page.first_name
element :first_name, tag_name: "input", id: "fname"
```

### Element definitions with a block argument

```ruby
# More complex element definition (A div element containing multiple
# sub-elements.)
div :allow_purchase_code, class: "multi-currency", do
  button :enable, id: "pc-enable"
  radio  :initial_purchase, id: "pc-initial-only"
  radio  :all_purchases, id: "pc-all"
  button :submit, id: "pc-confirm"
end
```
