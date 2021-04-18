# Unit Test

Django comes with a test suite of its own, in the tests directory of the code base. It’s our policy to make sure all tests pass at all times. We appreciate any and all contributions to the test suite! The Django tests all use the testing infrastructure that ships with Django for testing applications. See Writing and running tests for an explanation of how to write new tests. Testing a website can be a complex task to undertake because it is made up of several layers of logic like handling HTTP requests, form validation, and rendering templates. However, Django provides a set of tools that makes testing your web application seamless. In Django, the preferred way to write tests is to use the Python unit test module, although it is possible to use other testing frameworks. 

# Overview

The Crowdfunding app currently has pages to display the post created by users. Detailed views for Aid request, a page to register for a new user, a page for donation, checking donation history, payment etc. Even with this relatively small site, manually navigating to each page and superficially checking that everything works as expected can take several minutes. As we make changes and grow the site, the time required to manually check that everything works "properly" will only grow. If we were to continue as we are, eventually we'd be spending most of our time testing, and very little time improving our code.

# Prerequisites

Before beginning this tutorial, we will need the following:

* Django installed on the server with a programming environment set up.
* A Django project created with models and views.

# How to run the tests

The easiest way to run all the tests is to use the command:

`python3 manage.py test`

This will discover all files named with the pattern test*.py under the current directory and run all tests defined using appropriate base classes (here we have a number of test files, but only /catalog/tests/test_models.py currently contains any tests.) By default the tests will individually report only on test failures, followed by a test summary.

## Step 1 — Adding a Test Suite to our Django Application

A test suite in Django is a collection of all the test cases in all the apps in our project. To make it possible for the Django testing utility to discover the test cases we have, we will have to write the test cases in scripts whose names begin with the test. In this step, we will create the directory structure and files for our test suite, and create an empty test case in it.

Let’s create a folder to hold all our testing scripts. First, activate the virtual environment: `cd ~/my_blog_app` `.env/bin/activate`

Then navigate to the blog site app directory, the folder that contains the models.py and views.py files, and then create a new folder called tests:

`cd ~/my_blog_app/blog/blogsite` `mkdir tests`

Next, we will turn this folder into a Python package, so add an init.py file:

`cd ~/my_blog_app/blog/blogsite/tests` `touch __init__.py`

We will now add a file for testing your models and another for testing your views:

`touch test_models.py` `touch test_views.py`

Finally, we will create an empty test case in

`test_models.py.`


## Step 2 — Testing Code

In this step, we will test the logic of the code written in the `models.py` file. In particular, we will be testing the save method of the Post model to ensure it creates the correct slug of a post’s title when called.

Let’s begin by looking at the code you already have in your `models.py` file for the save method of the Post model:

`cd ~/my_blog_app/blog/blogsite` `nano models.py`

To test this, go back to `test_models.py`:

`nano test_models.py`

Then update it to the following, adding in the highlighted portions:

Save and exit` test_models.py`.

If we add more logic to the save method or create new methods for the Post model, you would want to add more tests here. We can add them to the `test_post_has_slug method` or create new test methods, but their names must begin with the test.

## Step 3 — Using Django’s Test Client

In this step, we will have to write a test case that tests a view using the Django test client. The test client is a Python class that acts as a proxy web browser, allowing us to test our views and interact with your Django application the same way a user would. We can access the test client by referring to self.client in our test methods. We have to create a test case in `test_views.py`.

First, we have to open the `test_views.py` file:

`nano test_views.py`

Then we add the following:

from django.test import TestCase

The ViewsTestCase will then appear which contains a test_index_loads_properly method that uses the Django test client to visit the index page of the website's IP address of the server we are using. Then the test method checks whether the response has a status code, which means the page responded without any errors. As a result, we can be sure that when the user visits, it will respond without errors too.

In this step, we created a test case for testing that the view rendering the index page works without errors. There are now two test cases in our test suite. In the next step, we will run them to see their results.

## Step 4 — Running Tests

Now that we have finished building a suite of tests for the project, it is time to execute these tests and see their results. To run the tests, navigate to the blog folder (containing the application’s manage.py file):

`cd ~/my_blog_app/blog`

Then run them with:

`python manage.py test`

after that, we will see the output along with the time taken to run the function. if there is no error then it means the function has passed the testing. But if there is any error then that will also show in the output. then we can edit and fix the error and repeat the mentioned process to test again.

# Conclusion

These the simplest way to test the function on Django so that we can fix them beforehand. Also testing the functions separately it is easier to figure out which function has any problem and we can get that fix which might be difficult to look for when we are running the total code at a time. So this is also time-saving for many cases.

