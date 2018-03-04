# MySQL first and last day of the last month
This is a common needs to run reports.   
**Needs:** run a report over the data of the last month.     
**How:** use MySQL builtin function `LAST_DAY`   
### Last day of the last month:
```sql
SELECT LAST_DAY(CURDATE() - INTERVAL 1 MONTH) last_day;
```
### First day of the last month:
MySQL does not have a builtin function to return first day like it has for last day.    
So, lets use `LAST_DAY` with `DATE_ADD` help for that.    
```sql
SELECT 
  DATE_ADD(
    DATE_ADD(LAST_DAY(CURDATE() - INTERVAL 1 MONTH), INTERVAL 1 DAY), 
    INTERVAL - 1 MONTH
  ) first_day;
```
All at once:   
```sql
SELECT
  LAST_DAY(CURDATE() - INTERVAL 1 MONTH) last_day, 
  DATE_ADD(
    DATE_ADD(LAST_DAY(CURDATE() - INTERVAL 1 MONTH), INTERVAL 1 DAY),
    INTERVAL - 1 MONTH
  ) first_day;
```

### Algorithm to get the first day of the last month:
- Get the last day of the current date: `LAST_DAY(CURDATE())`;
- Subtract 1 month to get the last day of the last month: `LAST_DAY(CURDATE() - INTERVAL 1 MONTH)`;
- Using `DATE_ADD()` builtin function add 1 day to get the first day of the next month: `DA TE_ADD(LAST_DAY(CURDATE() - INTERVAL 1 MONTH), INTERVAL 1 DAY)`;   
- Again using `DATE_ADD()` builtin function subtract 1 month to get the first day of the last month: `DATE_ADD(
    DATE_ADD(LAST_DAY(CURDATE() - INTERVAL 1 MONTH), INTERVAL 1 DAY),
    INTERVAL - 1 MONTH
  )`.

Thats all!

### References:
1. http://www.mysqltutorial.org/mysql-functions/mysql-last_day/