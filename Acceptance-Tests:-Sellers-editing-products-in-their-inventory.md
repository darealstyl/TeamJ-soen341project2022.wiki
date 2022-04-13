# **8. Acceptance Tests: Sellers editing products in their inventory**

## Successful cases:
**Option 1**
1. In the website header, the seller who is logged in to their account selects "Product List" in the website header.
   - Expected output: The seller user is redirected to the Product List page, where all products listed by that specific seller are displayed in a table.

2. The seller clicks on a product's edit button in the admin Product List.
     - Expected output: The seller is redirected to that product's Edit Product page, and the product information is loaded.

3. The seller modifies that product's information (name, brand, category, etc.), and clicks "Save Changes".
   - Expected output: The product's information has been updated in the website database and the seller is redirected to the previous page they were on in the Product List.

4. The seller visits the product's front-store Product Page.
   - Expected output: The product's modified information correctly loads.

**Option 2**
1. In the website header, the seller who is logged in to their account selects "Product List" in the website header.
   - Expected output: The seller user is redirected to the Product List page, where all products listed by that specific seller are displayed in a table.

2. The seller clicks on a product's edit button in the admin Product List.
     - Expected output: The seller is redirected to that product's Edit Product page, and the product information is loaded.

3. The seller modifies that product's information (name, brand, category, etc.), but clicks "Go Back".
   - Expected output: The product's information is not updated in the website database and the seller is redirected to the previous page they were on in the Product List.

# **Risks/Countermeasures**

[Next](https://github.com/darealstyl/TeamJ-soen341project2022/wiki/Acceptance-Tests:-Sellers-deleting-products-from-their-inventory)