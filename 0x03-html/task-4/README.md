Task 4 – Documentation

1. Test Results

Field| Input Used| Expected Result| Actual Result
Full name| Empty| Required error| Pass/Fail
Email| adilmail.com| Invalid email| Pass/Fail
Full name| A| Name too short| Pass/Fail
Username| ad@1| Pattern error| Pass/Fail
Number| 150| Range error| Pass/Fail
Date| Outside range| Date error| Pass/Fail
Password| abc| Minimum length error| Pass/Fail
Agreement| Unchecked| Required error| Pass/Fail

2. GET vs POST

- GET: Sends data in the URL as a query string.
- POST: Sends data in the request body.

Observed query string: "?search=YOUR_SEARCH"

3. Button Types

- Submit: Sends form data.
- Reset: Clears form fields.
- Button: Performs no default form action.

4. Browser Validation

Browser validation alone is not enough because users can bypass it. A real server must validate all submitted data to ensure security and correctness.
