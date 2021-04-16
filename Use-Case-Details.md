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

### Title: User Profile

**Actor:** User

**Scenario:**
1. The User can add, edit and update all their information to their profile.
2. The User can link their bank account to their profile.
3. The Donor can view their donation history from their user profile.
4. The Seeker can keep an eye on their donation history from their user profile.
5. The Users can set their profile pictures by uploading images to their user profile.

**Exception:**
1. The required page is not found.
2. Too many users using the server at the same time causing server traffic.
3. User input error.

**Precondition:**
1. The user must have a valid email id.
2. The User has to be logged into their accounts in order to edit or update their user profile.
3. The Users having devices that support good internet connectivity.
4. The Users must be able to interact with the web app well.

**Post- Condition:**
1. Successful: The user has successfully updated and added information to their user profiles. 
2. Unsuccessful: The user experiences errors while updating their information and hence cannot therefore update their user profiles.
3. Exception: Stay in the same page if possible.

### Title: Aid Request 

**Actor:** User --> Seeker

**Scenario:** 
1. The Seeker enters their full name, age, phone number and house address.
2. The seeker describes the medical help they are seeking for. 
3. The Seeker provides a description of their medical history.
4. The Seeker will attach their following medical records and reports.
5. The Seeker may upload videos and images.
6. The Donors are able to view all the aid request posts of the seekers.

**Exception:**
1. The required page is not found.
2. User input error.
3. Too many users uploading request aid posts at the same time, might cause server traffic and the server to slow down.

**Precondition:**
1. The user has to be logged into the system for requesting medical aid.
2. The user has devices which support good internet connectivity.
3. The user should be able to interact and navigate their way through the web app.

**Post Condition:**
1. Successful: The user has successfully made an aid request post and shared it on the app.
2. Unsuccessful: The user is unable to post their medical aid information on the web app due to server issues or poor internet connection.
3. Exception: Stay in the same page if possible.  

### Title: Post and Share

**Actor:** User --> Seeker

**Scenario:** 
1. The seeker can upload photos and videos.
2. The seeker can upload their various medical documents.
3. The seeker then shares their post.
4. The post will be visible to everyone using the app.

**Exception:**
1. The required page is not found.
2. User input error.
3. Too many users are posting their medical aid information at the same time, might cause server traffic and the server to slow down.

**Precondition:**
1. The user has to be logged into the system when they want to share their medical aid information posts.
2. The user has devices which provides good internet connection.
3. The user should be able to interact and navigate their way through the web app.

**Post-Condition:**
1. Successful: The seeker has successfully shared their medical aid information post on the web app and is visible to everyone.
2. Unsuccessful: The user is unable to post their information on the web app due to poor internet connection.
3. Exception: Stay in the same page if possible.

### Title: Donate

**Actor:** User --> Donor

**Scenario:** 
1. Donor signs up by entering their name, email id, username, mobile number, password and location on the sign up page.
2. Donor logs into their account by entering their username and password.
3. Donor selects their convenient donation options for donating online. 
4. Donor inputs their payment information for the payment option they have chosen.
5. The system validates the donation details.
6. The donor selects an organization they would like to donate to.
7. The donor inputs the amount of money they want to donate.
8. The system sends a CVV/CVC code to the user donating with credit or debit card.
9. The system sends an OTP number to the user donating with Bkash or Nogod.
10. The User then clicks on “Donate Now” option to donate to the organization they chose to donate to.
11. The System displays a confirmation screen to the User.
12. An email is sent to the User with the donation details.
13. The System saves the donation information to the donor history.

**Exception:**
1. The required page is not found.
2. User input error.
3. Too many users using the server at the same time causing server traffic.

**Precondition:**
1. The User has to be logged into their account in order to donate.
2. The User having devices that support good internet connectivity. 
3. Users must have good internet connection.
4. The User must be able to interact with the web app.
5. The User must have a bank account in order to donate.

**Post- Condition:**
1. Successful: The user successfully entered all the valid information required and has successfully donated.
2. Unsuccessful: The user experiences errors while inputting information and hence cannot donate.
3. Exception: Stay on the same page if possible.  

### Title: Donation Insight

**Actor:** User --> Donor

**Scenario:** 
1. The user can view the amount of money raised of any medical aid posts.
2. The user can view the donation goals (total money needed to raise) of any medical aid posts.
3. The user can choose to donate by viewing any medical aid posts of their choice. 

**Exception:**
1. Required page not found.
2. The user cannot view the accurate amount of money (in real time) raised of a medical aid post due to server issues.
3. Too many users are checking their donation insights at the same time causing server traffic.

**Precondition:** 
1. The user has to be logged in in order to view a medical aid post.
2. The user has devices that support good internet connectivity to view the accurate money raised for a medical aid post.

**Post-condition:**
1. Successful: The user can check and view the donation insights of any medical aid posts.
2. Unsuccessful: The user cannot view the current amount of money raised due to internet problems.
3. Exception: Stay in the same page as possible.

### Title: Email notification for every login 

**Actor:** System

**Scenario:**
1. The user signs in to their account by entering their username and password.
2. When the user signs into their account, the system sends an email notification for every login to the user to ensure it is the user who logged into their own account.

**Exception:**
1. The required page is not found.
2. User input error.
3. Too many users are logging in at the same time causing server traffic and the server to slow down.

**Precondition:**
1. The user needs to have their accounts registered in the system in order to sign into the app.
2. The user must have a valid email id.

**Post-Condition:**
1. Successful: The System successfully sent email notification to the user every time they log into their accounts.
2. Unsuccessful: 
* The System faces an error while sending an email notification to the user when they log into their accounts. 
* The actual true user is not using the account and hence cannot verify the email id when the system sends an email notification after logging in.
3. Exception: Stay in the same page if possible.  

### Title: Banned Profile

**Actor:** System 

**Scenario:** 
1. The system searches the entire app to in search for fake and fraudulent profiles.
2. Some users share invalid false aid posts.
3. When the system finds such fraudulent profiles, the system bans the user for violating rules.
4. The system then bans the profiles, prohibiting them to post anything further.

**Exception:**
1. The system searching for too many user accounts in search of fraudulent profiles at the same time, causing the server to slow down.
2. No database connection.
3. The required page is not found.

**Precondition:**
1. There are already many of the fake profiles registered in the system.
2. The User has committed fraud by sharing fake medical aid posts in order to raise money.
3. The User has violated community guideline rules.

**Post-Condition:**
1. Successful: The system has found fraudulent profiles and has successfully banned those profiles, prohibiting the user to use or post anything again.
2. Unsuccessful: The system has failed to find any such fraudulent profiles, in order to ban them.
3. Exception: Stay in the same page if possible.

### Title: Filter option for every post

**Actor:** System

**Scenario:**
1. Few Users (Seeker) may share fake posts on the web app and if so there will be a filter option for every post, where the fake posts will be taken down.
2. The System will ban the user from sharing such false posts. 
3. The User cannot post anymore of the medical aid help post.
4. The System will then remove the user’s account.

**Exception:**
1. Too many users are posting medical aid posts at the same time, causing the server to slow down.
2. The required page is not found.

**Precondition:**
1. The user must be logged in, in order to share a medical aid post.
2. User having devices that supports internet connectivity.
3. The users are familiar with the web app and knows how to browse web.
4. The users already have their accounts registered in the system.
 
**Post-Condition:**
1. Successful: The fake posts are successfully filtered or taken down.
2. Unsuccessful: Due to network issues, the system cannot filter or take down the user’s account.
3. Exception: Stay in the same page if possible.

### Title: Log Out 

**Actor:** User

**Scenario:** 
1. The seeker shares their medical aid posts.
2. The donor donates money to a certain organization of their choice.
3. After using their account, the user may choose to log out of their accounts by clicking on the log out button.
4. After the user logs out, it directs them to the sign in page.

**Exception:** 
1. Required page not found
2. No database connection
3. If the user has trouble logging out of their accounts, an error message appears.
4. Too many users are using the app and are trying to log out of the system at the same time, causing server traffic and hence the server slows down.

**Precondition:**
1. The users have devices which provides internet connectivity.
2. The Users are registered and have their profiles in the system.
3. The users are already logged into their accounts.

**Post-Condition:**
1. Successful: The User has successfully logged out of their accounts without encountering any error.
2. Unsuccessful: The User experiences network error due to poor internet connection while logging out of their accounts and hence are unable to log out of their accounts.
3. Exception: Stay in the same page if possible or redirect them to the log in page.
