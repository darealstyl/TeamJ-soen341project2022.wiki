# **5. Acceptance tests for feature: Signing up for an account.**

## Successful case:
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, password confirmation, and whether they are signing up for a Seller or Buyer account.

3. The user clicks the Sign Up button, and the entered information that they entered is valid.
     - Expected output: The user's registration request is received and their chosen account information is stored in the database of users.

## Unsuccessful cases:
**Option 1** 
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, password confirmation, and whether they are signing up for a Seller or Buyer account.

3. The user clicks the Sign Up button, and but their passwords don't match.
     - Expected output: The user is notified that the passwords don't match, and is prompted to try again. 

**Option 2** 
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, password confirmation, and whether they are signing up for a Seller or Buyer account.

3. The user clicks the Sign Up button, and their password does not meet the security criteria.
     - Expected output: The user is notified that their password is not strong enough, and is prompted to try again. 

**Option 3** 
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user provides the required information: first name, last name, email address, password, password confirmation, and whether they are signing up for a Seller or Buyer account.

3. The user clicks the Sign Up button, but an account with this email address already exists.
     - Expected output: The user is notified that an account with this email address already exists, and is prompted to try again.

**Option 4** 
1. The user enters the website and clicks the Sign Up page button.
   - Expected output: The user is redirected to the Sign Up page.

2. The user does not fill out all of the required information (first name, last name, email address, password, password confirmation, and whether they are signing up for a Seller or Buyer account).

3. The user clicks the Sign Up button.
     - Expected output: The user is notified that they must fill out all details in the form, and is prompted to try again.

# **Risks/Countermeasures**
1. **Risk**: Users using passwords that are too simple and easily guessed is a security risk. 
   - **Countermeasure**: The system will prompt the user to write a password until they write a strong password. The strong password will need to be composed of at least 1 capital letter, 1 number and should have a minimum length of 8.

2. **Risk**: Users trying to create multiple accounts with the same email address would cause inconsistencies with the website functionality.
   - **Countermeasure**: The system prompt will not allow the user to register with an email that is attached to an existing account.

[Next](https://github.com/darealstyl/TeamJ-soen341project2022/wiki/Acceptance-tests:-Signing-in-to-an-account)
