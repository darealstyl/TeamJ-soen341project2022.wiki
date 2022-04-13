# **9. Acceptance Tests: Sellers deleting products from their inventory**

## Successful case:
1. The seller user who is successfully signed in clicks on the Product List link in the header.
   - Expected output: The seller user is redirected to their Product List page, where all products listed by that specific seller are displayed in a table.

3. The seller user clicks on a product's delete button in their Product List.
     - Expected output: The seller is prompted with a confirm message: "Are you sure you want to delete this product?"

4. The seller user clicks on "Yes" to delete the selected product.
   - Expected output: The selected product is deleted from the database, and removed from all users' carts.

# **Risks/Countermeasures**

[Next](https://github.com/darealstyl/TeamJ-soen341project2022/wiki/Acceptance-Tests:-Admin-product-list)