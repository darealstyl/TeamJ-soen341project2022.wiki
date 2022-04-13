# **Acceptance tests for feature: Signing up for an account.**

## Successful case:
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, and password confirmation.

3. The user clicks the Sign Up button, and the entered information that they entered is valid.
     - Expected output: The user's registration request is received and their chosen account information is stored in the database of users.

## Unsuccessful cases:
**Option 1** 
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, and password confirmation.

3. The user clicks the Sign Up button, and but their passwords don't match.
     - Expected output: The user is notified that the passwords don't match, and is prompted to try again. 

**Option 2** 
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, and password confirmation.

3. The user clicks the Sign Up button, and their password does not meet the security criteria.
     - Expected output: The user is notified that their password is not strong enough, and is prompted to try again. 

**Option 3** 
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, and password confirmation.

3. The user clicks the Sign Up button, but an account with this email address already exists.
     - Expected output: The user is notified that an account with this email address already exists, and is prompted to try again.


