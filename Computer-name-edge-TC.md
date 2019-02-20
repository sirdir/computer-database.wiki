
## 1) Create computer with single character name
### test data
* single number
* single specific character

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
* bellow lowest day boundary ("2018-01-00", "2019-01-00")
* above highest boundary in 28-day month ("2018-02-29", "2019-02-29")
* above highest boundary in 29-day month ("2016-02-30", "2020-02-30")
* above highest boundary in 30-day month ("2018-04-31", "2019-04-31")
* above highest boundary in 31-day month ("2018-01-32", "2019-01-32")
* bellow lowest month boundary ("2018-00-01", "2019-00-01")
* above highest month boundary ("2018-13-01", "2019-13-01")
* bellow lowest boundary date in era (-0001-01-01", "-0001-01-01)
* above highest boundary date in era ("1000000000-01-01", "1000000000-01-01")
* invalid date, e.g. some string value


### steps
1. open form of creating new computer base page of application (e.g. http://computer-database.herokuapp.com/computers/new)
2. Fill "Computer name" with any valid name, fill "Introduced date" and "Discontinued date" with provided test date and submit form. 

### expected results
Validation of submitting test data must fail and highlight date fields.