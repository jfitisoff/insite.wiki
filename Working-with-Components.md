Your web application will typically have common features that are implemented in a (relatively) uniform manner everywhere that they show up in your application. Components allow you to write portable implementations of those features that you can apply everywhere that the feature occurs. 

Components are wrapper classes around DOM elements. When you define one, insite automatically generates methods that allow you to use it anywhere in the application that you need to. Components are also integrated with the standard DOM elements.

Here's an example of a component that models a toggle widget:

```ruby
# Component must inherit from your site's Component class (this class is
# automatically added to your site when you include Insite.)
class Toggle < MySite::Component
  select_by class: 'Toggle'

  def on
    click unless on?
  end

  # The HTML method returns the component's HTML.
  def on?
    html.match(/-toggle-on/)
  end

  def off
    click unless off?
  end

  def off?
    !off?
  end
end
```

Benefits:

 * Page implementations become more standardized: If you use the same component everywhere that the feature occurs then the way that you interface with the feature is uniform throughout the application.
 * Easier maintenance: When you use components, the implementation is in one place and you don't have to make changes in multiple places.
 * Faster maintenance: Helps to enforce [DRY](https://en.wikipedia.org/wiki/Dont_repeat_yourself). You only need to make fixes or updates in one place.
 * Components behave the same as DOM elements: You can use components within components, elements within components, etc. You can also chain method calls between components and elements. This seamless integration simplifies the process of modeling complex functionality in your test framework.

## Defining a component's selector

Insite has a facility for defining a _selector_ for components. The selector is a baseline set of attributes that can be used to uniquely identify instances of the component wherever you're looking for it. It provides parity with the standard DOM elements.

It's not strictly necessary to define a selector. If you don't define a selector in the component's class definition, it's still possible to provide selector arguments when defining a component accessor within a page, or when using the default instance methods that automatically get defined for your page objects. 

The Toggle component example shown above identifies toggles by class:

```ruby
select_by class: 'Toggle'
``` 

By default, once you create a selector you can't change it. But you can specify additional arguments. For example, let's say that you want to use the Toggle component above in a page. But there's more than one toggle on that page and you want to identify the toggle by its label text:

```ruby
class SomePage < MySite::Page
  set_url "/some_page"

  # The selector for this toggle will combine the base selector that was 
  # originally defined for the component (class attribute must include 
  # 'Toggle') with the selector provided in the method call 
  # (text == "Disable Email"):
  # 
  toggle :disable_email, text: "Disable Email"
end 
```

### Overriding the default selector

You can override the default selector if necessary. If you have one component that inherits from another component, you can use the `select_by!` method to completely replace the original, inherited selector arguments.

The process of identifying components is a little more complicated than identifying DOM elements. Each DOM element has a unique tag. Components are a little more abstract. They're designed to model features that your developers are writing and there may be (hopefully minor) variations in how that feature is implemented in the UI. For example, sometimes a UI card might be implemented in a div and sometimes in a section.

Ideally, you want to find one thing (or a reliable combination of things) that you can use to uniquely identify components on a page. In some cases you can do that by class, or maybe the component uses a non-standard HTML tag. But you can have more complicated cases. For example, maybe you are trying to model cards in your application and the cards are sometimes implemented in a div and sometimes in a section. It may take a little work to figure this out but there's usually a way because your developers are using a framework.

## Using components

When a component is defined you automatically get support for calling it in a variety of ways. Here's how you would use the toggle component in a page object definition:

```ruby
# Accessor methods in page object class definitions:
class FooPage < MySite::Page
  set_url '/foo'

  # Creates a `site_access_toggle` method that returns a Toggle:
  toggle :site_access_toggle, text: "Site Access"

  # Creates an `all_special_toggles` method that returns a Toggle collection:
  toggles :all_special_toggles, class: 'special-toggle'
end

# Usage:
s.my_toggle_page # OR page = s.my_toggle_page
s.site_access_toggle.on

s.all_special_toggles.first.on?
=> false
```

There are also some instance methods that automatically get added to all of your page object classes for the component. You get "generic" methods for the component on your page instances, one for a single instance of the component, another for a collection. The method names are the snake-case version of the component's class name (or the pluralized version of the name in the case of a collection.)

```ruby
s.my_toggle_page

# Any page instance supports these component methods:

# Get first toggle on page
s.toggle

# Get toggle with specific text:
s.toggle text: "Special Toggle"

# Get a toggle collection:
s.ui_toggles
```

To recap, when you define a component you can create named accessor methods for the component when you are defining page objects. If you don't define accessor methods in your page object definitions you'll still get methods for working with your components.