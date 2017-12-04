##  SignUp Page

### 1) Account Registration

In order to create an account for posting or searching for a new lease, the user needs to signup in the signup page:

* Name: User inputs his/her name.

* Email: The user needs to enter his email id to register for this service.

* Password: The user can enter a password of his choice, but stronger the password, better the security is.

* Confirm Password: The user needs to re-enter the password again and the values in password and confirm password fields should match.

 
After entering these details, the user needs to click on <kbd>Register</kbd> and if the account creation is successful, the user is taken to his Login page. If the account creation is unsuccessful, an appropriate alert is popped up to inform the user about the error. 

### Expected Outputs:

**1. Redirection to Login Page:** This implies that the user has successfully created an account and his credentials are successfully stored in the database. 

**2. Name can't be empty for registration:** This implies that the user tried to register for an account without entering a Name.
 
**3. Password can't be empty for registration:** This implies that the user tried to register for an account without entering a password.

**4. Email can't be empty for registration:** This implies that the user tried to register for an account without entering an e-mail id.

**5. Password and Confirm password does not match:** The values entered by user for password and confirm password fields do not match.

![Account Creation](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/signup.gif)


### 2) Login to your account

After Creating an account, the user can log in to his account anytime by entering the following credentials in the login page.

* E-mail: The email which is entered by the user during the registration step.

* Password: The password chosen by the user during the registration step. 


After entering these credentials, the user needs to click on the <kbd>Login</kbd> at the bottom. If the login is successful, the user is redirected to the homepage. If the details he/she entered is incorrect, he will be notified by an appropriate alert. 

![Login](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/login.gif)

### Expected Outputs:

**1. Redirection to Home Page:** This implies that the user has successfully logged in. 

**2. Email can't be empty.:** This implies that the user tried to log into the account without entering an E-mail.
 
**3. Password can't be empty.:** This implies that the user tried to log into the account without entering a password.

**4. Wrong Credentials:** Email or password is not correct.

## Home Page

### 1) Home page of the application specific to the user logged in with the logged in user information displayed.

After logging in, the application takes the user location and shows listings surrounding the user location.
The user is provided with multiple filters such as the Type of home, Rent range and start and end date to filter the sublease listings.

![Home page](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/Home.png)

### 2) Price range filter

The user can filter the listings based on the range of the rent selected.

![Rent filter](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/pricefilter.gif)

### 3) Date Range filter

The user can filter the listings available between the chosen start date and end date.

![Date filter](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/datefilter.gif)

### 4) Show Map

Locations of the listings are shown in Google maps by selecting the Show Map checkbox.

![Show Map](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/Show%20map.png)

### 5) Requesting a lease

The user can request a lease by selecting one of the listing tiles displayed on the home page and after entering the check in and check out date and 
the number of guests, he/she can request the owner for more details by sending an email with user information put in the body of the email.

![Lease Request](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/requestlease.gif)

![Mail sent to owner](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/mail.png)

### 6)Discover hosting

The user can post a new sublease listing with details regarding the location, description , amenities and rent of the unit. The user can also submit images of the listing.

![Discover Hosting](https://github.com/DilipKunderu/SEfa17/blob/master/documentation/GIFs/postlease.gif)

***

***

***
