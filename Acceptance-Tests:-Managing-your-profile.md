# **4. Acceptance tests for core feature number 4, managing your profile.**

## Successful case:
1. In the website header, the user who is logged in to their account selects "View Your Profile" in the website header.
   - Expected output: The user is redirected to their Profile Page and their information is loaded.
 
2. From the Profile Page, the user modifies their account information (name, email, etc.), and clicks "Save Changes". After navigating away to another page, they return to their Profile Page.
   - Expected output: The user's account information has been updated in the website database, and the correct profile information is loaded.

3. From the Profile Page, the user modifies their account information (name, email, etc.), and clicks "Go Back". They are redirected to their Profile Page and their information is not modified.

## Unsuccessful case:
1. A user who is not logged in attempts to access the Profile Page.
   - Output: The user is redirected to the Sign In page.

# **Risks/Countermeasures**

[Next](https://github.com/darealstyl/TeamJ-soen341project2022/wiki/Acceptance-Tests:-Signing-up-for-an-account)
