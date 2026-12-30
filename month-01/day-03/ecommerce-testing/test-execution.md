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