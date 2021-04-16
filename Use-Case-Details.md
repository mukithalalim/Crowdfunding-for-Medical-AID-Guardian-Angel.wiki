### Title: Sign Up 
**Actor:** User

**Scenario:**
1. The User (Donor or Seeker) signs up by inputting their full name, email id, username, password, mobile number, age, gender and location.
2. The User can also sign up via google, Facebook or phone number, after which verification is required.
3. The User will have to input a unique user id and password generating for every users.
4. After signing up the user will get a confirmation mail to their given email id.
5. The User can link their bank account to their account.

**Exception:**
1. Too many users signing up at the same time, causing the server to slow down.
2. User input error.
3. No database connection.
4. The required page is not found.

**Precondition:**
1. The user must have a valid email id and a phone number.
2. User having devices that supports good internet connection.
3. The users are familiar with the web app and knows how to sign-up. 

**Post- Condition:**
1. Successful: The User has successfully signed up and created their own account on the web app.
2. Unsuccessful: The User inputs the wrong details and experiences sign-up error and therefore stays in the same page showing an error message.
3. Exception: Stay in the same page if possible or redirect the user to the sign-up page.  

### Title: Login
**Actor:** User

**Scenario:** 
1. Seeker logs into their account by entering their username and password.
2. Donor logs into their account by entering their username and password.
3. The User can click on “Forgot your Password” option in case they forget their password.
4. The User can reset their password through email or their phone number.

**Exception:**
1. Required page not found
2. No database connection
3. If the user has no account, it redirects them to the sign up page.
4. If incorrect login details are entered, an error message appears.

**Precondition:**
1. The User has a valid email ID to login.
2. The User owning any form of device that allows the use of internet connection. 

**Post condition:**
1. Successful: Donor and Seeker user successfully logged into their account.
2. Unsuccessful: Donor and Seeker experiences unsuccessful login attempt and therefore stays in the same page showing an error message.
3. Exception: Stay in the same page if possible or redirect them to the login page.  



