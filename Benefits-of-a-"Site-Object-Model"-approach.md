Insite's approach to site navigation is not the same as page object libraries. Most libraries have you do something like this:

```ruby
# Start by creating a browser/driver instance:
driver  = Selenium::WebDriver.for :firefox

# Create a new instance of a page class, feeding it the browser:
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

This process gets repeated as you work your way through a test scenario. Each page is a stepping stone and the stones (typically) don't have much knowledge of each other. And as you walk through the application, you have to declare a new page instance, feeding it a browser. You then assign the newly created page to a variable and start to work with it.

The main difference between Insite and other page object libraries is that it models your web application as a site rather than a collection of pages. You define a class for your _site_ and only after that do you start to create your pages. Then when you're ready to work with your application you create an instance of your site class and it becomes the main interface for all of the pages that you've defined.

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

# Click on a link that changes the page in the browser (Example Page 2):
s.nav_link.click

# Try to set a field, thinking that you're still on Example Page 1:
s.example_page1_text.set "foo"
# Error raised here.
```

## No need to declare a new variable each time you work with a page
The site object caches pages whenever you navigate. It also delegates method calls down to the current page. So it's not actually necessary to explicitly declare page variables: You can just use the site:

```ruby
# Site caches each page as it as accessed.
s.login_page

# the log_in method that was defined for the LoginPage class can be called
# directly from the site object (which will delegate the call down to the
# page):
s.log_in(user: "foo@example.com", password: "Passw0rd1")

# You could assign the page object to a variable if you wanted to but it's
# extra work for no real benefit. 
```