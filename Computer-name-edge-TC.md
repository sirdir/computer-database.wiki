
## 1) Create computer with valid date
### test data
* introduced and discontinued have same date
* "2018-01-01", "2019-01-01"          - minimum day in month
* "2018-10-10", ""                    - only introduced date
* "2018-02-28", "2019-02-28"          - maximum day in 28-day month
* "2020-02-29", "2024-02-29"          - maximum day in 29-day month
* "2018-03-30", "2019-03-30"          - maximum day in 30-day month
* "2019-01-31", "2019-01-31"          - maximum day in 31-day month
* "2020-02-29", "2024-02-29"          - maximum month in year in 31-day month
* "0-01-01", "0-01-01"                - minimum date in era
* "99999999-12-31", "99999999-12-31"  - maximum date in era


### steps
1. open base page of application (e.g. http://computer-database.herokuapp.com/computers)
2. click on button "add a new computer"
3. Fill "Computer name" with any valid name, fill "Introduced date" and "Discontinued date" with provided test date and submit form. 
4. Search computer by name.

### expected results
After creating must redirect to base page and appear alert with text "Done! Computer %comp_name% has been created".
For created computer in columns must appear data that was provided in step-3.

----

## 1) Create computer with vali date
### test data
* "2018-01-01", "2019-01-01"      - minimum day in month

* "2019-02-28"      - maximum day in 28-day month
* "2020-02-29"      - maximum day in 29-day month
* "2019-04-30"      - maximum day in 30-day month
* "2019-01-31"      - maximum day in 31-day month
* "2019-12-01"      - maximum month in year in 31-day month
* "0-01-01"         - minimum date in era
* "99999999-01-01"  - maximum date in era
* introduced and discontinued have same date


### steps
1. open base page of application (e.g. http://computer-database.herokuapp.com/computers)
2. click on button "add a new computer"
3. Fill "Computer name" with any valid name, fill "Introduced date" and "Discontinued date" with provided test date and submit form. 
4. Search computer by name.

### expected results
After creating must redirect to base page and appear alert with text "Done! Computer %comp_name% has been created".
For created computer in columns must appear data that was provided in step-3.