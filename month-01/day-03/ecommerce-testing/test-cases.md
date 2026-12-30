E-commerce Website – Test Cases

Test Case 1: Add Product to Cart

* Test Case ID: TC-001
* Test Scenario: Verify that a user can add a product to the shopping cart.
* Precondition: The website is accessible and the product is available.
* Test Steps:
    1. Open the e-commerce website.
    2. Select a jacket.
    3. Click Add to Cart.
    4. Open the shopping cart.
* Expected Result: The selected jacket should appear in the shopping cart.
* Actual Result: The jacket appeared in the shopping cart.
* Status: Pass

Test Case 2: Add Another Product to Cart

* Test Case ID: TC-002
* Test Scenario: Verify that another product can be added to the cart.
* Precondition: A product has already been added to the cart.
* Test Steps:
    1. Return to the product catalogue.
    2. Select another jacket.
    3. Add it to the cart.
    4. Open the shopping cart.
* Expected Result: The additional product should be added successfully.
* Actual Result: The additional product was added.
* Status: Pass

Test Case 3: Update Product Quantity

* Test Case ID: TC-003
* Test Scenario: Verify that a user can change the quantity of a product.
* Precondition: A product is already in the cart.
* Test Steps:
    1. Open the shopping cart.
    2. Locate the product quantity field.
    3. Change the quantity.
* Expected Result: The cart should reflect the updated quantity.
* Actual Result: The quantity changed successfully.
* Status: Pass

Test Case 4: Enter Negative Product Quantity

* Test Case ID: TC-004
* Test Scenario: Verify that negative product quantities are rejected.
* Precondition: A product is already in the cart.
* Test Steps:
    1. Open the shopping cart.
    2. Enter -1 in the quantity field.
* Expected Result: The application should reject the negative quantity.
* Actual Result: The negative quantity was not accepted.
* Status: Pass

Test Case 5: Set Product Quantity to Zero

* Test Case ID: TC-005
* Test Scenario: Verify the application behaviour when product quantity is set to zero.
* Precondition: A product is already in the cart.
* Test Steps:
    1. Open the shopping cart.
    2. Change the product quantity to 0.
* Expected Result: The product should be removed from the cart or the application should handle zero quantity appropriately.
* Actual Result: The cart became empty.
* Status: Pass

Test Case 6: Search for a Product

* Test Case ID: TC-006
* Test Scenario: Verify that users can search for products.
* Precondition: The website is accessible.
* Test Steps:
    1. Locate the search field.
    2. Enter “jacket”.
    3. Submit the search.
* Expected Result: Relevant jacket products should be displayed.
* Actual Result: The search worked successfully.
* Status: Pass

Test Case 7: Verify Cart Total After Quantity Update

* Test Case ID: TC-007
* Test Scenario: Verify that the cart total updates when product quantity changes.
* Precondition: A product is already in the cart.
* Test Steps:
    1. Open the shopping cart.
    2. Change the product quantity to 2.
    3. Observe the displayed total.
* Expected Result: The cart total should reflect the updated quantity.
* Actual Result: The total doubled.
* Status: Pass

Test Case 8: Verify Product Colour Selection

* Test Case ID: TC-008
* Test Scenario: Verify that the available colour option matches the selected product.
* Precondition: The Black Heels product is available.
* Test Steps:
    1. Open the Black Heels product.
    2. Review the available colour options.
    3. Select the available colour.
    4. Add the product to the cart and review the selected variation.
* Expected Result: The available colour should match the Black Heels product description and image.
* Actual Result: Only Red was available, and the cart displayed Black Heels - S / Red.
* Status: Fail