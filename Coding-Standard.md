# Naming Convention
* 	Use meaningful names.
* 	Function and variable names in camelCase.
* 	Classname in PascalCase.
* 	Constants capitalized.
* 	Use single quotes for strings, or a double quote if the string contains a single quote. Don’t waste time doing unrelated refactoring of existing code to conform to this style.
* 	Use camelCase for a variable, not underscore. PascalCase for function and method names (i.e. trustFund not trust_fund) .

# Indentation/Space
* 	Use 4 spaces for indentation (Python 3 disallows mixing the use of tabs and spaces for indentation)
* 	Use four space hanging indentation rather than vertical alignment:
* 	raise AttributeError(
* 	  'Here is a multiline error message '	
	  'shortened for clarity.'
	
* 	Separate top-level function and classes with two blank lines.
* 	Separate method definition inside the class by one line.
* 	Maximum length of a line should be less than 80 characters.
* 	There should be no trailing white spaces.
* 	Break long lines using parentheses and indent continuation lines by 4 spaces. Include a trailing comma after the last import and put the closing parenthesis on its own line.
* 	Use a single blank line between the last import and any module-level code, and use two blank lines above the first function or class.


# Test
* 	In tests, use assertRaisesMessage() and assertWarnsMessage() instead of assertRaises() and assertWarns(), so you can check the exception or warning message. Use assertRaisesRegex() and assertWarnsRegex() only if you need regular expression matching.
* 	Use assertIs(…, True/False) for testing boolean values, rather than assertTrue() and assertFalse(), so you can check the actual boolean value, not the truthiness of the expression.

# Template Style
* 	In Django template code, put one (and only one) space between the curly brackets and the tag contents. Example : {{ foo }}

# View style
* 	In Django views, the first parameter in a view function should be called request.

# Model style
* 	Field names should be done using camelCase, method name PascalCase.
* 	Example : class Person(models.Model): firstName = models.CharField(maxLength=20) lastName = models.CharField(maxLength=40)

The order of model inner classes and standard methods should be as follows (noting that these are not all required):
* 	All database fields
* 	Custom manager attributes
* 	class Meta
* 	def str() def save()
* 	def getAbsoluteUrl()
* 	Any custom methods

# Imports
* 	Import from Python standard library(1st)
* 	Import from core Django(2nd)
* 	Import from 3rd party vendor(3rd)
* 	Avoid import *

# Migrations
* 	Do not modify the files created by makemigration command(do not add custom SQL command)
* 	Place custom SQL command if needed in a separate file and do not mix it with the auto-generated files from makemigration command.
* 	Forward and backward migration work only on auto-generated files by makemigration command.
* 	Not all migration can be reversed.
* 	Add — database= always in your migration.

### 1.   Forward Migration
* 	python manage.py migrate appname 0002 — settings=project.settings. — database=
* 	python manage.py migrate appname 0003 — settings=project.settings. — database=
* 	Suppose it added all the migration 0001.py , 0002.py , 0003.py , 0004.py

### 2.   Backward Migration
(Remove New migrations -0002.py , 0003.py , 0004.py)
* 	python manage.py migrate appname 0001 — settings=project.settings. — database=

# Response Status
* 	Response message with status codes {‘status’:’success|error’, ‘data’: {‘result’: {} || [], '‘}, #one level ‘meta’: {} #any meta information that you want to pass}
* 	200 OK — Success — GET/PUT — return resource/status message
* 	201 Created — Success — POST — provide status message or return newly created object
* 	204 No Content — Success — DELETE
* 	304 Unchanged — Redirect — ALL — Indicates no changes since last request
* 	400 Bad Request — Failure — GET/PUT/POST — invalid request, return error messages
* 	401 Unauthorized — Failure — ALL — missing credentials/Authentication required
* 	403 Forbidden — Failure — ALL — restricted content
* 	404 Not Found — Failure — Resource not found
* 	405 Method Not Allowed Failure — Failure — ALL — An invalid HTTP method was attempted

# Tools/Extra
* 	Code Quality — flake8
* 	Environment Manager — venv
* 	Testing — pytest
* 	IDE — VS code, Pycharm
* 	Debug — pdb

### References
* 	https://www.python.org/dev/peps/pep-0008/
* 	https://google.github.io/styleguide/pyguide.html
* 	https://www.chromium.org/chromium-os/python-style-guidelines
* 	http://doc.pytest.org/en/latest/

