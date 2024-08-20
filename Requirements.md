# Requirements

### Functional Requirements

1. Poll or survey questions have multiple choices where the respondent chooses one. Each poll question can have its own specific start and end date (the polling period). If not specified then a poll remains open indefinitely.
2. Authenticated users can submit a response to any poll question during the polling period.
3. A user can revisit a poll page to view his/her response, and can change it during the polling period.
4. No responses or change to a response are allowed after a poll's end date.
5. Poll questions are not visible before a poll's starting date.
6. Anyone can view the results of a poll question at any time after the starting date, but only authorized users can vote for a poll. 
7. The application will be portable with a simple installation procedure.

### Nonfunctional Requirements
1. Written in Python
2. Uses the Django web framework
3. Portable. Can be installed and run on Windows, Linux, or MacOS.
