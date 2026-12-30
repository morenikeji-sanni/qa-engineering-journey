E-commerce Website – Test Execution Report

1. Execution Summary

* Application: https://sauce-demo.myshopify.com
* Testing Type: Manual Functional and Exploratory Testing
* Device: iPhone 13 Pro Max
* Browser: Safari
* Execution Date: 30 December 2026
* Total Test Cases Executed: 8
* Passed: 7
* Failed: 1
* Blocked: 0
* Not Executed: 0

2. Test Execution Results

Test Case ID	Test Scenario	Actual Result	Status
TC-001	Add product to cart	Product added successfully	Pass
TC-002	Add another product	Additional product added successfully	Pass
TC-003	Update product quantity	Quantity changed successfully	Pass
TC-004	Enter negative quantity	Negative quantity was not accepted	Pass
TC-005	Set quantity to zero	Cart became empty	Pass
TC-006	Search for a product	Search worked successfully	Pass
TC-007	Verify cart total	Total doubled after quantity update	Pass
TC-008	Verify product colour	Only Red was available for Black Heels	Fail

3. Defects Identified

Two issues were documented during exploratory testing:

BUG-001: No Visible Remove Button in Shopping Cart

* Severity: Low
* Priority: Low
* Status: Open
* Observation: No clearly visible Remove button was available beside the cart item. Setting the quantity to zero emptied the cart.

BUG-002: Incorrect Colour Option for Black Heels

* Severity: Medium
* Priority: Medium
* Status: Open
* Observation: Only Red was available for a product named Black Heels. The cart displayed Black Heels - S / Red.

4. Testing Limitations

The testing was limited to an iPhone using Safari.

The following areas have not yet been tested:

* Checkout and payment processing
* User login
* User registration
* Other browsers and devices

5. Conclusion

Eight test cases were executed. Seven passed and one failed.

Two issues were identified and documented for further investigation.

Further testing is required to evaluate additional e-commerce functionalities and verify the reported issues after fixes are implemented.

Overall Status: Testing in progress.

Additional Test Execution – Account and Checkout

Execution Date: 30 December 2026
Device: iPhone 13 Pro Max
Browser: Safari
Testing Type: Manual Functional and Exploratory Testing

Execution Results

Test Case ID	Test Scenario	Actual Result	Status
TC-009	Create customer account	Account created successfully	Pass
TC-010	Customer login	Login successful	Pass
TC-011	Customer logout	Logged out successfully; login options displayed	Pass
TC-012	Invalid checkout email	Invalid email rejected	Pass
TC-013	Valid checkout email	Valid email accepted	Pass
TC-014	Sign in during checkout	Redirected to login and returned to checkout	Pass
TC-015	Explore as guest	Returned to checkout without signing in	Pass
TC-016	Guest checkout email	Valid email accepted	Pass
TC-017	Access delivery section	Delivery section accessible	Pass
TC-018	Leave optional delivery fields empty	Empty postal code and phone fields accepted	Pass
TC-019	Proceed to payment	Checkout allowed progression to payment	Pass
TC-020	Invalid card details	Validation messages displayed	Pass
TC-021	Unsupported Visa card	Visa rejection message displayed	Pass

Additional Observations

1. Password visibility toggle was not displayed during account creation.
2. Delivery fields did not visibly indicate required fields with asterisks.
3. The delivery form accepted the entered address, city and state. Actual address validity was not verified.
4. Only the Credit Card payment section was displayed.
5. No accepted card logos or card-type information were displayed.
6. Visa was rejected with the message: “This store doesn’t accept Visa. Use a different card to pay.”

Execution Notes

* Guest checkout was successfully explored through the Contact, Delivery and Payment sections.
* No actual payment was submitted.
* Payment testing was limited to validation behaviour.
* The absence of card-type information is recorded for further investigation as a usability concern.