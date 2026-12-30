Day 3 – Learning Observations

What I Worked On

* Started a practical manual QA testing project using a Shopify demo e-commerce website.
* Created a dedicated project folder to organise my testing documents and evidence.
* Prepared the project README, test plan, test cases, test execution report, bug reports and test summary.
* Executed eight test cases: seven passed and one failed.
* Identified and documented two potential defects.
* Captured screenshots as supporting evidence and stored them in the project’s screenshots folder.

Tools and Commands I Practised

* mkdir – creating folders.
* touch – creating files.
* open -a TextEdit – opening files in TextEdit.
* ls and ls -l – listing files and checking file details.
* pwd – checking my current directory.
* cat – displaying file contents in Terminal.
* find – viewing the project folder structure.

Challenges and Troubleshooting

* Encountered issues when entering commands and referencing filenames in Terminal.
* Learned that quotation marks can help when entering file paths.
* Encountered Terminal’s continuation prompt when an incomplete command was entered.
* Learned to use Control + C to cancel an unfinished command and return to the normal prompt.
* Verified that screenshot filenames and file extensions matched the references in my bug reports.

Key Lessons

* A test plan defines the scope and approach of testing.
* Test cases provide structured steps and expected results.
* Test execution records actual outcomes.
* Bug reports communicate defects clearly and include supporting evidence.
* A test summary communicates the overall testing results.
* Good folder organisation makes QA documentation easier to maintain.

Reflection

Today, I gained practical experience organising and documenting a manual testing project. I also became more comfortable using Terminal to create, locate, inspect and organise files. I learned that troubleshooting is part of the technical learning process and that clear evidence is important when reporting defects.

Day 3 – Additional Checkout Testing and Learning Notes

Date: 30 December 2026

What I Tested and Learned

* Extended my testing beyond product browsing and shopping cart functionality to include account creation, login, logout and checkout.
* Tested both registered-customer and guest checkout.
* Confirmed that a guest could continue checkout without creating an account.
* Tested email validation and observed that an invalid email format was rejected while a valid test email was accepted.
* Explored delivery information fields and confirmed that Postal Code and Phone were optional.
* Learned that accepting an address value does not automatically mean the application has a defect. I need to understand the field requirements before reporting an issue.
* Observed that accepted payment card types were not disclosed before entering payment details. Visa was rejected with a message explaining that the store does not accept it.
* Recorded this as a potential usability issue for further investigation.
* Did not submit an actual payment.
* Practised updating existing QA documents while preserving my original test results.
* Continued practising Terminal navigation and editing project documentation with TextEdit.

Reflection

This testing round helped me understand the importance of distinguishing expected behaviour, usability observations and confirmed defects. I also learned to document exact error messages and avoid reporting issues without sufficient evidence.