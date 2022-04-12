# **Acceptance tests for core feature number 4, managing your profile.**

## Success cases:
1. In the website header, the user selects "View Your Profile" in the website header.
   - Expected output: The user is redirected to their Profile Page.

2. The user navigates to the Profile Page.
   - Expected output: The user's profile information is correctly displayed.

3. From the Profile Page, the user modifies their account information (name, email, etc.), and clicks "Save Changes". After navigating away to another page, they return to their Profile Page.
   - Expected output: The user's account information has been updated in the website database, and the correct profile information is loaded.

## Failure cases:
1. In the website header, the user selects "View Your Profile" in the website header.
   - Output: The user is not redirected to their Profile Page.

2. The user navigates to the Profile Page.
   - Output: The wrong user's profile information (or no profile information) is correctly displayed.

3. From the Profile Page, the user modifies their account information (name, email, etc.), and clicks "Save Changes". After navigating away to another page, they return to their Profile Page.
   - Output: The changes were not saved, and their old profile information is loaded.