## What is Noted?
Noted is a streamlined, minimalistic work journal made by and for developers to keep track of their daily progress and accomplishments over time. 

## Motivation
As developers, we often struggle with keeping track of their personal workflow, and find it difficult to recall all their accomplishments when communicating with higher-ups. Therefore, we wanted to create a web app that would help developers log their work every day, while also separately logging big accomplishments. 

## Functional overview

### Functional requirements: 
* User must be able to access to access daily logs where they can update their progress for the day
* User must be able to log accomplishments, which will populate on a separate page for easy access
* User must be able to log information separately from the daily progress logs for further reference

### Non functional requirements:

Accessibility
* Must be functional through keyboard interactions
* Images and Icons must have alternate labels
* Graceful degradation

Usability
* Features must be intuitive for developers
* Any basic feature should be accessible in 3 clicks or fewer
* Any advanced feature (for example, settings) should be accessible in 5 clicks of fewer

Maintainability
* Documentation and code comments: Update Wiki regularly, ensure all code follows code styling requirements
* Unit tests for all simple functions, integration tests for checking compatibility, and E2E tests for user functionality

## Features
* Navigation bar to easily navigate to different pages
* Password protection (user can disable it)
* Daily log with sections for structured reflection
* Calendar with clickable days, clicking on a day takes you to that day's daily log
* Calendar populates with days based on the month
* Markdown editing functionality (user can disable it for accessibility)
* Notes page where users can view, add, delete, and edit notes
* Accomplishments can be logged on the daily logs, and will be populated in the accomplishment page
