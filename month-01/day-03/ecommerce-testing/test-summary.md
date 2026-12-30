E-commerce Website – Test Summary Report

1. Project Overview

This project involved manual functional and exploratory testing of an e-commerce website to evaluate its shopping cart functionality, product selection, and search experience.

* Application: https://sauce-demo.myshopify.com
* Device: iPhone 13 Pro Max
* Browser: Safari
* Testing Date: 30 December 2026
* Testing Type: Manual Testing

2. Test Execution Summary

A total of eight test cases were executed.

Test Result	Count
Passed	7
Failed	1
Blocked	0
Not Executed	0
Total	8

Pass Rate: 87.5%

3. Key Findings

The following functionalities worked as expected during testing:

* Adding products to the shopping cart.
* Adding multiple products.
* Updating product quantities.
* Rejecting negative quantities.
* Handling zero quantity.
* Searching for products.
* Updating cart totals after quantity changes.

One test case failed during product colour selection.

4. Defects Identified

Two issues were documented:

BUG-001: No Visible Remove Button

* Severity: Low
* Priority: Low
* Status: Open
* Finding: No clearly visible Remove button was found in the shopping cart.

BUG-002: Incorrect Colour Option for Black Heels

* Severity: Medium
* Priority: Medium
* Status: Open
* Finding: Only Red was available as a colour option for the Black Heels product.

Both issues have supporting screenshot evidence in the screenshots folder.

5. Testing Limitations

Testing was performed on an iPhone using Safari only.

The following areas remain untested:

* Checkout and payment processing.
* User authentication.
* User registration.
* Cross-browser compatibility.
* Desktop compatibility.

6. Recommendations

* Provide a clear option for removing individual products from the cart.
* Verify that product names, images, and available colour variations are consistent.
* Perform regression testing after reported defects are fixed.
* Expand testing to additional devices and browsers.
* Continue testing checkout and authentication functionality.

7. Overall Conclusion

The testing exercise successfully validated several core e-commerce shopping functionalities.

Seven out of eight test cases passed, while one failed. Two issues were documented for further investigation.

Additional testing is required before the application can be considered fully evaluated.

Overall Test Status: Testing in Progress.

8. Project Deliverables

* README
* Test Plan
* Test Cases
* Test Execution Report
* Bug Reports
* Screenshot Evidence
* Test Summary Report

Prepared by: Manual QA Tester

Additional Test Summary – Account and Checkout Testing

Execution Date: 30 December 2026

Additional Testing Results

Metric	Result
Additional test cases executed	13
Passed	13
Failed	0
Blocked	0

Features Tested

* Customer account creation
* Customer login and logout
* Checkout email validation
* Sign-in during checkout
* Guest checkout
* Delivery information entry
* Optional delivery fields
* Navigation to payment
* Credit card input validation

Key Findings

1. Guest checkout was accessible without creating an account.
2. Valid email addresses were accepted, while an invalid email format was rejected.
3. Optional postal code and phone fields could be left empty.
4. Invalid card details triggered validation messages.
5. Accepted card types were not disclosed before payment entry.
6. Visa was rejected with a message indicating that the store does not accept it.

Outstanding Items

* Investigate accepted payment card types and their disclosure.
* Verify password visibility requirements.
* Conduct cross-browser and cross-device testing.
* Test additional checkout scenarios where safe.
* Payment completion was not tested.

Overall Project Status

The initial eight-test execution and the additional thirteen-test execution are documented separately.

Across both rounds:

* Total test cases executed: 21
* Passed: 20
* Failed: 1

The original failure remains TC-008, concerning the Black Heels colour option.

Conclusion: Testing has expanded to include account management and guest checkout. Further testing is required before declaring the storefront fully tested.