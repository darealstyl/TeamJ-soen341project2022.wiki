# **7. Acceptance Tests: Reviewing a product**

## Successful case:
1. From a product page (for which they have not yet left a review), a user who is logged in to their account gives the product a rating and a comment, then presses submit. 
   - Expected output: The rating is submitted, the product's Rating and Number of reviews values update automatically.


## Unsuccessful cases:
**Option 1**
1. The user wants to leave a review on a product, but they are not logged in.
   - Expected output: The user is shown a message that they must log in to leave a review, with a link to the Sign In page.

**Option 2**
1. The user attempts to leave a review on a product, but they have already left a review.
   - Expected output: The user is shown a message that they have already reviewed the product and are prevented from leaving another review.

# **Risks/Countermeasures**
1. **Risk**: A user leaving multiple reviews on a product could skew the rating to make it seem better/worse than it actually is.
   - **Countermeasure**: The system will prevent unregistered users from leaving a review, and prevent an account from leaving more than 1 review.

[Next](https://github.com/darealstyl/TeamJ-soen341project2022/wiki/Acceptance-Tests:-Sellers-editing-products-in-their-inventory)