E-commerce Website – Bug Reports

BUG-001: No Visible Remove Button in Shopping Cart

* Bug ID: BUG-001
* Title: No visible Remove button for items in the shopping cart
* Application: https://sauce-demo.myshopify.com
* Environment: iPhone 13 Pro Max / Safari
* Severity: Low
* Priority: Low
* Status: Open
* Test Type: Functional / Exploratory Testing

Preconditions

* The website is accessible.
* At least one product has been added to the shopping cart.

Steps to Reproduce

1. Open the e-commerce website.
2. Select a product.
3. Add the product to the shopping cart.
4. Open the shopping cart.
5. Look for a Remove option beside the product.

Expected Result

A clearly visible Remove option should be available to allow users to remove individual products from the cart.

Actual Result

No visible Remove button was found. Setting the product quantity to zero emptied the cart.

Impact

Users may struggle to identify how to remove unwanted products from their shopping cart.

Evidence

screenshots/BUG-001-remove-button.jpeg



BUG-002: Incorrect Colour Option for Black Heels

* Bug ID: BUG-002
* Title: Black Heels product only displays Red as an available colour
* Application: https://sauce-demo.myshopify.com
* Environment: iPhone 13 Pro Max / Safari
* Severity: Medium
* Priority: Medium
* Status: Open
* Test Type: Functional Testing

Preconditions

* The website is accessible.
* The Black Heels product is available.

Steps to Reproduce

1. Open the e-commerce website.
2. Navigate to the Black Heels product.
3. Review the available colour options.
4. Add the product to the cart.
5. Review the selected product variation.

Expected Result

The available colour option should accurately represent the Black Heels product description and image.

Actual Result

Only Red was available. The shopping cart displayed Black Heels - S / Red.

Impact

Customers may receive a product variation that does not match their expectations based on the product name and image.

Evidence

screenshots/BUG-002-colour-option.jpeg



Bug Report Summary

Bug ID	Issue	Severity	Priority	Status
BUG-001	No visible Remove button	Low	Low	Open
BUG-002	Incorrect colour option	Medium	Medium	Open

Note: Both issues require further investigation and retesting after the developer implements a fix.

BUG-003: Accepted Card Types Not Disclosed During Checkout

Bug ID: BUG-003
Title: Accepted card types are not disclosed before payment entry
Feature: Checkout – Payment
Environment: iPhone 13 Pro Max / Safari
Severity: Medium (Provisional)
Priority: Medium (Provisional)
Status: Open – Pending Investigation

Preconditions

* Customer has added a product to the cart.
* Customer has proceeded to checkout.
* Customer has reached the Payment section.

Steps to Reproduce

1. Add a product to the shopping cart.
2. Proceed to checkout.
3. Continue to the Payment section.
4. Observe the available payment options.
5. Check whether accepted card types are disclosed.
6. Enter Visa card details using test data.

Expected Result

The checkout should clearly identify the accepted card types before customers enter their payment details.

Actual Result

* Only the Credit Card payment section was displayed.
* No Visa, Mastercard or other accepted-card logos were displayed.
* After entering Visa details, the website displayed:

“This store doesn’t accept Visa. Use a different card to pay.”

Impact

Customers may enter their card details before discovering that their card type is unsupported, potentially causing confusion and frustration.

Evidence

* Screenshot of the Payment section showing no accepted-card information.
* Screenshot of the Visa rejection message, if available.

QA Notes

This is a potential payment usability issue. Further investigation is required to establish which card types the store supports and whether the disclosure behaviour is intentional.

No actual payment was submitted.