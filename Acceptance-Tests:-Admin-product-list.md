# **10. Acceptance Tests: Admin product list**

## Successful case:
1. The admin user who is successfully signed in clicks on the Product List link in the header.
   - Expected output: The admin user is redirected to the Product List page, where all products listed by all sellers on the website are displayed in a table.

2. The admin user clicks on one of the page buttons to navigate to a certain page of the product table.
   - Expected output: The admin user is taken to the chosen page of the admin Product List.

3. The admin user clicks on a product's delete button in the admin Product List.
     - Expected output: The admin is prompted with a confirm message: "Are you sure you want to delete this product?"

4. The admin user clicks on "Yes" to delete the selected product.
   - Expected output: The selected product is deleted from the database.

## Unsuccessful case:
**Option 1** 
1. A user who is not an admin attempts to access the admin product list.
   - Expected output: The user is redirected to the Sign In page.

# **Risks/Countermeasures**

[Next](https://github.com/darealstyl/TeamJ-soen341project2022/wiki/Acceptance-Tests:-Selecting-payment-method)