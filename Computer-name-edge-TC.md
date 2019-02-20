
## 1) Create computer with valid date
### test data
* introduced and discontinued have same date
* only introduced date ("2018-10-10")
* minimum day in month ("2018-01-01", "2019-01-01")
* highest boundary in 28-day month ("2018-02-28", "2019-02-28")
* highest boundary in 29-day month ("2020-02-29", "2024-02-29")
* highest boundary in 30-day month ("2018-03-30", "2019-03-30")
* highest boundary in 31-day month ("2019-01-31", "2019-01-31")
* highest month boundary ("2018-12-01", "2019-12-01")
* lowest boundary date in era ("0-01-01", "0-01-01")
* highest boundary date in era ("99999999-12-31", "99999999-12-31")


### steps
1. open base page of application (e.g. http://computer-database.herokuapp.com/computers)
2. Fill "Computer name" with any valid name, fill "Introduced date" and "Discontinued date" with provided test date and submit form. 
3. Search computer by name.

### expected results
For created computer in columns must appear data that was provided in step-2.

----

## 2) Try to create computer with invalid date
### test data
* discontinued is earlier than introduced ("2020-01-01", "2018-01-01")
* lower than lowest day boundary ("2018-01-00", "2019-01-00")
* above highest boundary in 28-day month ("2018-02-29", "2019-02-29")
* above highest boundary in 29-day month ("2016-02-30", "2020-02-30")
* above highest boundary in 30-day month ("2018-04-31", "2019-04-31")
* above highest boundary in 31-day month ("2018-01-32", "2019-01-32")
* "2019-12-01"      - maximum month in year in 31-day month
* "0-01-01"         - minimum date in era
* "99999999-01-01"  - maximum date in era
* introduced and discontinued have same date


### steps
1. open form of creating new computer base page of application (e.g. http://computer-database.herokuapp.com/computers/new)
2. Fill "Computer name" with any valid name, fill "Introduced date" and "Discontinued date" with provided test date and submit form. 
3. Search computer by name.

### expected results
After creating must redirect to base page and appear alert with text "Done! Computer %comp_name% has been created".
For created computer in columns must appear data that was provided in step-2.