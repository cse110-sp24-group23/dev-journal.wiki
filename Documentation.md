## Basic Usage
The implementation can be found in the [src folder](https://github.com/cse110-sp24-group23/dev-journal/tree/dev/src), which holds the HTML, CSS, and JS files for each of the pages, assets and icons, as well as the implementation of the backend storage.

## How it Works


## Code Map

[Documentation for method definitions](https://docs-dev-journal.pages.dev/)

### Calendar
When you open Noted, you land on `calendar.html`. The `calendar.html` has a table with 6 rows and 7 columns. The first row has the days of the week. The rest of the rows are populated based on the current month. 

When the calendar page is loaded, `calendar.js` makes a new instance `Calendar` of the Calendar class, located in `calendar-class.js`. The days of the current month is populated using the `calendar.populateMonthView()` function. `populateMonthView()` gets the rollover dates from the previous month, the dates from the current month and the rollover dates for the next month, and makes it into a list of dates: `datesList`. The dates of the current month from `dateList` are populated as is. If the date is part of the previous or the next month, a class name `rollover-date` is added to the HTML element so that they can be grayed out. 

If a date matches the current day, we add the class name `current-date` to the HTML element so that it can be highlighted in a darker blue from the rest of the calendar. When the previous month button is clicked, `prevMonthView()` updates the current month and year variables and populates the months based on that. Similarly when the next month button is clicked, `nextMonthView()` updates the current month and year variables and populates the months based on that. 

### Daily Log
When you click on a date in the calendar, it takes you to that date's daily log. If a record object for the daily log already exists, the record object is pulled out of the local storage and it is stored in the session storage as the `current-record`. Otherwise, a new record object is created using the Record class and is stored in the session storage as the `current-record`.

When the dates are being populated in `populateMonthView()`, we also check if a record and accomplishments exist for that date in the local storage. If a record exists in the local storage for that date, we add a checkmark icon indicating that the daily log was filled out. If an accomplishments object exists in the local storage for that date, we add an accomplishments icon indicating that there are accomplishments logged for that day. 

When the daily log page is loaded, we pull the `current-record` object from the session storage. If the record object is not found in the session storage, then local storage is checked. If the record object exists in local storage, then it is pulled from local storage. If the record object doesn't exist there either, then a new instance of the Record class is created. Using the `populateDefaultLog` function, the record is populated into the daily log page. 

The text areas in the daily log HTML have SimpleMDE objects applied to them to create functional Markdown editors. These objects are defined in `simpleMDE.js`, and are customized for the purposes of Noted. 

When the save log button is clicked, we check if the record object exists in the local storage. If it does not, we save the record object in the Records list in local storage in the function `createRecord` located in `record-api.js`. All the information from the textareas and the inputs are pulled and the record object is updated. After that, the record is updated in the local storage using `updateRecord` from `record-api.js`. When the delete log button is clicked, we check if the record object exists in the local storage. If it does, a message is displayed to ask for confirmation. If accepted, the daily log is deleted from the local storage using the function `deleteRecord` from `record-api.js`.

To add an accomplishment, you first need to type in the accomplishment into the input box and then click on add accomplishment button. When the button is clicked, a new element is created and the entered text is populated into it. The element also has edit, done and delete buttons attached to it to give accomplishments CRUD functionality. When the save log button is clicked, we check if any accomplishments exist. If they do the record object's `has-accomplishment` variable is set to true. We check to see if any accomplishments for the date exist in the local storage, if they do we update the accomplishments. Otherwise, we create a new `AccomplishmentsObj`, and add the accomplishments to the local storage. 

### Navigation Bar
For the navigation bar, we created a component that could be displayed on each page. We have links for the calendar page, today's daily log, notes page and accomplishments page. We iterate over all the links in the navigation bar to find the active link.

When the link to the daily log is clicked on the nav bar, the link should be highlighted to show that today's log is being displayed. However, when any other log is being displayed, the link on the nav bar should not be highlighted. To implement this, when a link on the navigation bar is clicked, we check to see if the session storage is empty. This is done because the session storage is not null when a date is clicked through the calendar page. So, the today's page is only highlighted when the date of the session storage record is the same as today's date.
