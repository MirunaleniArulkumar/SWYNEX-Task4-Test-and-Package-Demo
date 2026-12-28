# FieldEase — SWYNEX Internship Task 4

FieldEase is a browser-based service booking demo prepared for the SWYNEX App Development Internship. This task packages the existing application, synthetic booking data, validation results, and screenshots in a clear project structure. The records are fictional practice data and are not customer information.

## Technologies

- HTML, CSS, and vanilla JavaScript
- JSON for the application's initial booking data
- CSV for sample data, field documentation, and validation records
- Browser LocalStorage for bookings created in the application

## Project structure

```text
.
├── index.html
├── style.css
├── script.js
├── README.md
├── input/
│   ├── practice-data.csv
│   ├── data-dictionary.csv
│   └── validation-template.csv
├── output/
│   ├── booking-data.json
│   └── validation-results.csv
└── evidence/
    ├── booking-created.png
    ├── booking-details.png
    ├── dashboard.png
    └── validation-tests/
        ├── test-01-normal.png
        ├── test-02-missing-input.png
        ├── test-03-duplicate-booking.png
        └── test-04-offline-mode.png
```

## Input and output files

| File | Description |
|---|---|
| `input/practice-data.csv` | 24 synthetic booking records for practice and reference. |
| `input/data-dictionary.csv` | Names, examples, and meanings of the booking fields. |
| `input/validation-template.csv` | Header-only template for recording validation tests; no extra test results have been added. |
| `output/booking-data.json` | Initial booking records loaded by `script.js` from `./output/booking-data.json`. |
| `output/validation-results.csv` | The four completed validation results and links to their screenshots in `evidence/validation-tests/`. |

Bookings created while using the app are stored separately in browser LocalStorage under `fieldEaseBookings`; they do not modify the JSON file.

## Completed validation tests

| Test | Scenario | Result |
|---|---|---|
| T01 | Normal booking creation and persistence after refresh | PASS |
| T02 | Required input missing | PASS |
| T03 | Duplicate active technician and time-slot booking | PASS |
| T04 | Existing browser session used in offline mode | PASS |

The recorded observations and associated screenshots are in `output/validation-results.csv` and `evidence/validation-tests/`. Offline testing was performed in an existing browser session; fresh uncached offline access was not verified.

## Assumptions

- All booking data and identifiers are fictional.
- Browser LocalStorage retains bookings created by the user in that browser.
- Active `pending` or `open` bookings occupy a technician's time slot; `closed` bookings do not.
- The JSON file provides the initial booking list, while the CSV files are project inputs and documentation.

## Limitations

- This is a front-end demonstration with no server-side API, authentication, or production database.
- Locally created bookings are browser-specific and are not synchronized between devices.
- Offline behavior was only checked in the existing browser session. Fresh uncached offline access was not verified.
- The app loads its JSON with `fetch`, so it should be served locally rather than opened directly from the filesystem.

## Run the application

1. Open the project folder in an editor such as Visual Studio Code.
2. Start a local web server for the project (for example, the Live Server extension).
3. Open the server URL for `index.html` in a browser.

## Conclusion

The existing FieldEase application and its supporting data and evidence are organized for review. The project includes the four recorded validation outcomes without adding new test results, and documents the scope and limits of the offline check.
