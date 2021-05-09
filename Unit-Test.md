# Unit testing tool - 'pytest'

## Overview

pytest is a testing framework based on python. It is mainly used for API testing even though we can use pytest to write simple to complex tests.

It can run multiple tests in parallel, which reduces the execution time of the test suite and it has its own way to detect the test file and test functions automatically, if not mentioned explicitly. It allows to skip a subset of the tests during execution and allows to run a subset of the entire test suite.


## Test fixture

Software test fixtures initialize test functions. They provide a fixed baseline so that tests execute reliably and produce consistent, repeatable, results. Initialization may setup services, state, or other operating environments.

pytest fixtures have explicit names and are activated by declaring their use from test functions, modules, classes, or whole projects.

Its fixtures are implemented in a modular manner, as each fixture name triggers a fixture function which can itself use other fixtures.


## Test case



A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. It’s meant for leveraging existing unittest-based test suites to use pytest as a test runner and also allow to incrementally adapt the test suite to take full advantage of PYtest’s features.

pytest will automatically collect unittest. TestCase subclasses and their test methods in test_*.py or *_test.py files.

## Test suite

A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

pytest can be used with most existing test suites, but its behavior differs from other test runners such as nose or Python’s default unittest framework.

pytest provides two ways to run the subset of the test suite.

* It selects tests to run based on substring matching of test names
* It selects tests groups to run based on the markers applied.

## Test runner



A test runner is a component which orchestrates the execution of tests and provides the outcome to the user.

py.test defines its own test-framework but only its own runner is capable of running its tests.

Although pytest-runner is typically used to add pytest test runner support to maintained packages, pytest-runner may also be used to create standalone tests.

### Basic Example:
The pytest module provides a rich set of tools for constructing and running tests.

Here is an example of pytest unit test where it shows a wallet application that enables its users to add or spend money in the wallet. It will be modeled as a class with two instance methods: spend_cash and add_cash.



    test_wallet.py

    import pytest
    from wallet import Wallet, InsufficientAmount


    def test_default_initial_amount():
       wallet = Wallet()
       assert wallet.balance == 0

    def test_setting_initial_amount():
       llet = Wallet(100)
       assert wallet.balance == 100

    def test_wallet_add_cash():
       wallet = Wallet(10)
       wallet.add_cash(90)
       assert wallet.balance == 100

    def test_wallet_spend_cash():
       wallet = Wallet(20)
       wallet.spend_cash(10)
       assert wallet.balance == 10

    def test_wallet_spend_cash_raises_exception_on_insufficient_amount():
       wallet = Wallet()
       with pytest.raises(InsufficientAmount):
           wallet.spend_cash(100)


## Usage

* Import pytest
* Test name must start with test_
* From terminal run command: python file_name.py


### Testing these methods:

   
    algo.py

    def max(values):

     _max = values[0]

     for val in values:
         if val > _max:
             _max = val

     return _max


     def min(values):

             _min = values[0]

         for val in values:
             if val < _min:
                 _min = val

     return _min
  

### Test Class


      import algo
      import pytest

      @pytest.mark.skip
      
       def test_min():
           values = (2, 3, 1, 4, 6)

           val = algo.min(values)
           assert val == 1

       def test_max():
           values = (2, 3, 1, 4, 6)

       val = algo.max(values)
            assert val == 6