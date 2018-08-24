Page object workflows often look something like this:

```ruby
# Start by creating a browser/driver instance:
driver  = Selenium::WebDriver.for :firefox

# Create a new instance of a page class, possibly feeding it a browser object:
login_page = LoginPage.new(driver)

# Visit the page:
login_page.visit

# Log in.
login_page.log_in(user: 'foo@example.com', password: 'Passw0rd1')

# Create a new page object for the resulting page:
home_page = HomePage.new(driver)

# Do something to confirm that the home page is loaded:
home_page.is_loaded?
```

This process gets repeated when working through a test scenario. Each page gets initialized separately. Each page object encapsulates the functionality of an individual page. 

The main difference between Insite and other page object libraries is that it models your web application as a _site_ rather than a _collection of pages_. You define a class for your site and only after that do you start to create your pages. Then when you're ready to work with your application you create an instance of your site class and use it as the interface for all of the pages that you've defined.


## No need to pass in a browser when creating pages
Once you declare a new instance of your site it manages the browser:
```ruby
# New site
s = MySite.new("https://baseurlforsite.org")

# Site opens a browser. The initialized browser gets passed down to pages for
# you automatically
s.open

# Accessor method for a page. Your site will automatically have a page accessor
# method for every page that you define. When you call a page method a it
# initializes a new instance of the page, browser included:  
page = s.login_page
```

## Smart navigation
Insite pays attention to the browser's URL. It also knows about all of its pages and each of those pages have a URL template defined for it. It uses this information in a variety of ways.

### Page navigation is automatic
When a page accessor method is called, insite checks the current browser URL. If the desired page isn't currently being displayed, it _automatically_ navigates to the correct URL for you:

```ruby
# New browser instance, blank page.
s.open

# The login_page isn't being displayed so this triggers navigation to the correct page:
s.login_page
=><#LoginPage>

# At this point, the browser is now on the login_page. Calling the same method again
# **won't** trigger navigation (since you are already there):
s.login_page
=><#LoginPage> 
# Nothing happened here. The site just returns the page without navigating. 
```

### Better visibility into failures triggered by navigation errors  
One thing that often happens with UI automation is that there's some unanticipated condition that results in the wrong page being displayed. Then a method call fails because the page is wrong and an element can't be found. The problem with these sorts of failures is that you often need to spend time triaging them (Was it a problem with the test or was it a valid failure?)

Because the site object is aware of all of its pages it can do some extra work when navigating and return better information when these sorts of errors pop up. You'll get an error when navigation fails. When that happens, insite will raise an error and the error will include the name of the page that you actually got (or if the page doesn't have a definition it'll explain that in the error and include the URL of the undefined page.) 

```ruby
# User is on the Home Page:
s.page
=><#HomePage>

# User tries to get to an admin page but doesn't have access rights and is 
# redirected back to the Home Page.
s.administrator_page
# Error occurs here (explaining that you ended up on the wrong page.)
```

Something similar happens if there's an error when updating a page element. The error will be temporarily rescued and there's a check to see if the page has changed. If the page _hasn't_ changed then the original error will be raised. If the page _has_ changed, the new page will be cached and the site will attempt to re-apply the method call. If _that_ attempt fails then an error will be raised (and that error will tell you what page it is and that the method isn't supported for the page.) Here's an example:

```ruby
# Test incorrectly clicks on a link that navigates to another page.

# Go to page 1:
s.example_page1
=> <#ExamplePage1>

# Now MANUALLY click on some link that leads to another page
# Insite doesn't know about this change. It still thinks it's
# On the original page (Example Page 1.) But you're now on a 
# DIFFERENT page (Let's call it Example Page 2.)

# Now try PROGRAMMATICALLY accessing some feature that was on 
# the ORIGINAL page (Example Page 1.) Let's assume that Example 
# Page 1 has a link called "Nav Link" and that the page has a 
# nav_link method that you can use to access it. 
#
# Click on the link (This fails because wrong page is displayed):
s.nav_link.click

# Insite still raises an error. But before doing that it checks
# to see if the page is being displayed, sees that it's not, and
# includes that information in the error output. So when you see
# the error it's a little clearer what happened. It's not that
# the link was missing, the page was completely wrong.
```

## No need to declare a new variable each time you work with a page
The site object caches pages whenever you navigate. It also delegates method calls down to the current page. So it's not actually necessary to explicitly declare page variables: You can just use the site:

```ruby
# Site caches each page as it as accessed.
s.login_page

# To see the cached page:
s.most_recent_page
=> #<LoginPage:70291309637660 @url_template=#<Addressable::Template:0x3fedf886c3a8 PATTERN:https://some_site.com/login>>

# The site delegates method calls down to the cached page. The LoginPage
# is currently being displayed and that page supports a log_in method.
# This next line works because the site sees that the current page supports
# the method and just passes it down.
s.log_in(user: "foo@example.com", password: "Passw0rd1")

# You could assign the page object to a variable if you wanted to but it's
# extra work for no real benefit. 
```

As mentioned above, the site object does some context checking when there's a problem accessing an element. It also checks page context when the cached page doesn't support a method call. These checks result in another benefit above and beyond the error handling benefits: You can navigate your site in much the same way you do in real life. The site object handles all of the context for you as you move through the site, clicking on links and buttons — the pages start to fade into the background. And multi-page workflows are much easier.
