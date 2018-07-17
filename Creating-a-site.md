
Before creating any page objects you need to define a site object class:

```ruby
require 'insite'

class MySite
  include Insite
end
```

When included, the Insite module adds a Page class that you can use to create page objects.

## Define Custom Tags in Site Definition (Optional)

If your application uses non-standard HTML tags, you can specify those tags when creating your site using the set_custom_tags method:

```ruby
class MySite
  include Insite
  set_custom_tags "custom-tag1", "custom-tag2"
end
```

This creates empty component classes for each tag you pass in, which are basically custom DOM elements that you can use to define page element accessors when working with page objects.

You don't actually have to define your custom tags in the site definition. It's also possible to define component classes to wrap additional functionality around an HTML element. This is just a quick and dirty bulk create option that you can use to register your custom tags, some of which likely won't need any custom functionality.
