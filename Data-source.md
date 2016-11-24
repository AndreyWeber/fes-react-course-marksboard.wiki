## Application data source
Google Spreadsheet with multiple tabs is used as an application data source. Assumed that application only aggregates and displays spreadsheet table data. Application can't alter any data in the data source.

## Data source structure
Data source contains next set of tabs:

1. Reviews
2. Division
3. Points
4. Students
5. Mentors
6. Lessons
7. Tasks

### Reviews tab
Contains list of mentor's reviews on homework tasks results.

Columns:

* __Date__ - date when review was performed
* __Mentor__ - mentor's login
* __Student__ - student login
* __Task__ - task Id = homeWorkNumber * 10 + taskNumber
* __Points__ - amount of score point student gained for this task accomplishing
* __PR__ - GiHub Pull Request URL
* __Comment__ - mentor's comment
