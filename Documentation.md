## Basic Usage
The implementation can be found in the src folder, which holds the HTML, CSS, and JS files for each of the pages, assets and icons, as well as the implementation of the backend storage.

## How it Works


## Code Map

[Documentation for method definitions](https://docs-dev-journal.pages.dev/)

- When you open Noted, you land on `calendar.html`. The `calendar.html` has a table with 7 rows and columns. The first row has the days of the week. The rest of the rows are populated based on the current month. When the calendar page is loaded, `calendar.js` makes a new instance `calendar` of the Calendar Class, which is in `calendar-class.js`. The days of the current month is populated using the `calendar.populateMonthView()`. `calendar.populateMonthView()` get the rollover dates from the previous month, the dates from the current month and the rollover dates for the next month, and makes it into a list of dates, `datesList`. The dates of the current month from `dateList` are populated as is. If the date is part of the previous or the next month, a class name `rollover-date` is added to the html element so that they can be grayed out. If the date matches the current day, we add the class name `current-date` to the html element so that it can be highlighted. When the previous month button is clicked, `prevMonthView()` updates the current month and year variables and populates the months based on that. Similarly when the next month button is clicked, `nextMonthView()` updates the current month and year variables and populates the months based on that. When you click on a date in the calendar, it takes you to the daily log. 
   - If a record for the daily log already exists, the record is pulled out of the local storage and it is stored in the session storage as the `current-record`.
   - Otherwise, a new log record is created using the Record class and is stored in the session storage as the `current-record`.
- 
 

