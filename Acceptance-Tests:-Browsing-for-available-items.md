# **Acceptance tests for core feature number 1, browsing for available items.**

## Success cases:
1. From the Browsing Page, the user clicks on a product card.
   - Expected output: The user is redirected to that product's Product Page.

2. From the Browsing Page, the user clicks on a page number button at the bottom of the screen.
   - Expected output: The user is taken to the page that they clicked on.

3. From the Browsing Page, the user enters a query into the search bar and presses the 'Search' button.
   - Expected output: The user will be shown products whose Name, Category or Brand matches the search query (if any exist).

## Failure cases:
1. From the Browsing Page, the user clicks on a product card.
   - Output: The user is taken to the wrong product's Product Page.

2. From the Browsing Page, the user clicks on a page number button at the bottom of the screen.
   - Output: The user is taken to the wrong page, or stays on the same page.

3. From the Browsing Page, the user enters a query into the search bar and presses the 'Search' button.
   - Output: No products are shown to the user, even though there are products whose Name, Category or Brand matches the search query.