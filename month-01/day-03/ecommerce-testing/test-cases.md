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

Additional Test Cases – Account and Checkout

Test Case ID	Test Scenario	Expected Result	Actual Result	Status
TC-009	Create a new customer account	Account should be created successfully with valid details	Account was created successfully	Pass
TC-010	Log in with valid credentials	Customer should log in successfully	Login was successful	Pass
TC-011	Log out of customer account	Customer should be logged out and account details should no longer be displayed	Logout was successful; Login/Create Account options appeared	Pass
TC-012	Enter an invalid email during checkout	Invalid email should be rejected	Email format test@ was rejected	Pass
TC-013	Enter a valid email during checkout	Valid email should be accepted	qa.test@example.com was accepted	Pass
TC-014	Select Sign In during checkout	Customer should be redirected to login and returned to checkout after signing in	Redirected to login and returned to checkout successfully	Pass
TC-015	Continue checkout as a guest	Guest should be able to continue without creating an account	Guest option returned customer to checkout	Pass
TC-016	Continue guest checkout with valid email	Valid email should be accepted	Email was accepted and checkout continued	Pass
TC-017	Continue guest checkout to delivery	Customer should be able to access delivery section	Delivery section was accessible	Pass
TC-018	Leave optional delivery fields empty	Checkout should allow optional fields to remain empty	Checkout accepted empty postal code and phone fields	Pass
TC-019	Proceed from delivery to payment	Customer should be able to proceed to payment after entering delivery details	Checkout allowed progression to payment	Pass
TC-020	Enter invalid card details	Invalid payment details should be rejected	Validation messages were displayed	Pass
TC-021	Attempt payment with Visa	Unsupported card should be rejected with a clear message	Message displayed: “This store doesn’t accept Visa. Use a different card to pay.”	Pass

Additional QA Observations

* The password field during account creation did not display a password visibility toggle.
* The delivery form did not visibly mark required fields with asterisks.
* The checkout displayed only a Credit Card payment section.
* No accepted card logos or card-type information were displayed before entering card details.
* Visa was rejected during payment validation.
* The delivery form accepted the entered address, city and state. Address authenticity was not verified.