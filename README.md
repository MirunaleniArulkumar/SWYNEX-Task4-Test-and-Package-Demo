# FieldEase – Task 4: Test and Package Demo

## 1. Project Overview
FieldEase is a simulated field service booking application developed as part of the SWYNEX App Development Internship.

Task 4 focuses on testing booking functionality, validating user inputs, checking duplicate booking prevention, and verifying offline access to locally stored data.

All records used in this project are synthetic practice data.

## 2. Technologies Used
- HTML
- CSS
- JavaScript
- Browser LocalStorage
- JSON
- CSV
- Visual Studio Code
- Live Server

## 3. Input Files
- practice-data.csv – Original 24 synthetic booking records.
- data-dictionary.csv – Field names and descriptions.
- validation-template.csv – Initial testing template.

## 4. Testing Performed

| Test ID | Test Case | Result |
|---|---|---|
| T01 | Normal Booking | PASS |
| T02 | Missing Input | PASS |
| T03 | Duplicate Booking | PASS |
| T04 | Offline Mode | PASS |

## 5. Test Results
- T01: Verified successful booking creation and persistence after refreshing.
- T02: Verified that incomplete booking details are rejected.
- T03: Verified that duplicate technician and time-slot combinations are rejected.
- T04: Verified dashboard loading and access to locally stored bookings during an offline browser session.

## 6. Assumptions
- All booking records are fictional.
- LocalStorage is used for browser-side booking persistence.
- A technician cannot have multiple active bookings for the same time slot.
- Closed bookings are treated as inactive for duplicate validation.

## 7. Limitations
- The application uses browser LocalStorage rather than a production database.
- Offline verification was performed in the existing browser session.
- No real customer information or production systems were used.

## 8. Evidence
Screenshots of all four validation tests are available in the evidence folder.

## 9. How to Run
1. Open the project folder in Visual Studio Code.
2. Launch index.html using Live Server.
3. Test booking creation and validation through the browser.

## 10. Conclusion
The FieldEase application was tested using synthetic booking records. Normal booking creation, missing-input validation, duplicate booking prevention, and offline access were evaluated and documented.