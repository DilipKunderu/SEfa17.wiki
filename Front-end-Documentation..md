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

![Account Creation]()


### 2) Login to your account

After Creating an account, the user can log in to his account anytime by entering the following credentials in the login page.

* E-mail: The email which is entered by the user during the registration step.

* Password: The password chosen by the user during the registration step. 


After entering these credentials, the user needs to click on the <kbd>Login</kbd> at the bottom. If the login is successful, the user is redirected to the homepage. If the details he/she entered is incorrect, he will be notified by an appropriate alert. 

![Login]()

### Expected Outputs:

**1. Redirection to Home Page:** This implies that the user has successfully logged in. 

**2. Email can't be empty.:** This implies that the user tried to log into the account without entering an E-mail.
 
**3. Password can't be empty.:** This implies that the user tried to log into the account without entering a password.

**4. Wrong Credentials:** Email or password is not correct.