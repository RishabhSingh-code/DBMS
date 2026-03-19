## ── Query 1: Display empno, ename, deptno — show department name instead of number (CASE instead of DECODE) ──────────────────────────────

```sql
SELECT EMPNO, ENAME,
CASE DEPTNO
    WHEN 10 THEN 'RESEARCH'
    WHEN 20 THEN 'ACCOUNTING'
    WHEN 30 THEN 'SALES'
    WHEN 40 THEN 'OPERATIONS'
END AS DNAME
FROM EMPLOYEE;
```

|EMPNO|ENAME|DNAME|
|---|---|---|
|7369|SMITH|ACCOUNTING|
|7499|ALLEN|SALES|
|7521|WARD|SALES|
|7566|JONES|ACCOUNTING|
|7654|MARTIN|SALES|
|7698|BLAKE|SALES|
|7782|CLARK|ACCOUNTING|
|7788|SCOTT|OPERATIONS|
|7839|KING|ACCOUNTING|
|7844|TURNER|SALES|
|7876|ADAMS|ACCOUNTING|
|7900|JAMES|SALES|
|7902|FORD|ACCOUNTING|
|7934|MILLER|RESEARCH|

> 14 rows in set

---

## ── Query 2: Display your age in days ──────────────────────────────

```sql
SELECT DATEDIFF(CURDATE(), '2001-07-05') AS AGE_IN_DAYS;
```

|AGE_IN_DAYS|
|---|
|8999|

> 1 row in set

---

## ── Query 3: Display your age in months ──────────────────────────────

```sql
SELECT TIMESTAMPDIFF(MONTH, '2001-07-05', CURDATE()) AS AGE_IN_MONTHS;
```

|AGE_IN_MONTHS|
|---|
|295|

> 1 row in set

---

## ── Query 4: Display the current date in format: Day Month Weekday Year ──────────────────────────────

```sql
SELECT DATE_FORMAT(CURDATE(), '%D, %M, %W, %Y') AS TODAYS_DATE;
```

|TODAYS_DATE|
|---|
|23rd, February, Monday, 2026|

> 1 row in set

---

## ── Query 5: Display employee joining info as a sentence ──────────────────────────────

```sql
SELECT CONCAT(ENAME, ' HAS JOINED THE COMPANY ON ',
DATE_FORMAT(HIREDATE, '%D, %M, %W, %Y')) AS EMP_INFO
FROM EMPLOYEE;
```

|EMP_INFO|
|---|
|SMITH HAS JOINED THE COMPANY ON 17th, December, Wednesday, 1980|
|ALLEN HAS JOINED THE COMPANY ON 20th, February, Friday, 1981|
|WARD HAS JOINED THE COMPANY ON 22nd, February, Sunday, 1981|
|JONES HAS JOINED THE COMPANY ON 2nd, April, Thursday, 1981|
|MARTIN HAS JOINED THE COMPANY ON 28th, September, Monday, 1981|
|BLAKE HAS JOINED THE COMPANY ON 1st, May, Friday, 1981|
|CLARK HAS JOINED THE COMPANY ON 9th, July, Thursday, 1981|
|SCOTT HAS JOINED THE COMPANY ON 9th, December, Thursday, 1982|
|KING HAS JOINED THE COMPANY ON 17th, November, Tuesday, 1981|
|TURNER HAS JOINED THE COMPANY ON 8th, September, Tuesday, 1981|
|ADAMS HAS JOINED THE COMPANY ON 12th, January, Wednesday, 1983|
|JAMES HAS JOINED THE COMPANY ON 3rd, December, Thursday, 1981|
|FORD HAS JOINED THE COMPANY ON 3rd, December, Thursday, 1981|
|MILLER HAS JOINED THE COMPANY ON 23rd, January, Saturday, 1982|

> 14 rows in set

---

## ── Query 6: Display Scott's joining date in full format ──────────────────────────────

```sql
SELECT ENAME,
DATE_FORMAT(HIREDATE, '%W, %D, %M, %Y') AS SCOTT_HIREDATE
FROM EMPLOYEE
WHERE ENAME = 'SCOTT';
```

|ENAME|SCOTT_HIREDATE|
|---|---|
|SCOTT|Thursday, 9th, December, 1982|

> 1 row in set

---

## ── Query 7: Find the date of the nearest Saturday after current date ──────────────────────────────

```sql
SELECT DATE_ADD(
    CURDATE(),
    INTERVAL (7 - DAYOFWEEK(CURDATE()) + 7) % 7 DAY
) AS NEXT_SATURDAY;
```

|NEXT_SATURDAY|
|---|
|2026-02-23|

> 1 row in set

---

## ── Query 8: Display current time ──────────────────────────────

```sql
SELECT CURTIME() AS ABHI_KA_SAMAY;
```

|ABHI_KA_SAMAY|
|---|
|23:57:44|

> 1 row in set

---

## ── Query 9: Display the date three months before the current date ──────────────────────────────

```sql
SELECT DATE_SUB(CURDATE(), INTERVAL 3 MONTH) AS DATE_BEFORE_3_MONTHS;
```

|DATE_BEFORE_3_MONTHS|
|---|
|2025-11-23|

> 1 row in set

---

## ── Query 10: Display employees who joined in the month of December ──────────────────────────────

```sql
SELECT *
FROM EMPLOYEE
WHERE MONTH(HIREDATE) = 12;
```

|EMPNO|ENAME|JOB|MGR|HIREDATE|SAL|COMM|DEPTNO|
|---|---|---|---|---|---|---|---|
|7369|SMITH|CLERK|7902|1980-12-17|968|NULL|20|
|7788|SCOTT|ANALYST|7566|1982-12-09|3630|NULL|40|
|7900|JAMES|CLERK|7698|1981-12-03|1150|NULL|30|
|7902|FORD|ANALYST|7566|1981-12-03|3630|NULL|20|

> 4 rows in set

---

## ── Query 11: Display employees whose first 2 characters of hire year = last 2 characters of salary ──────────────────────────────

```sql
SELECT *
FROM EMPLOYEE
WHERE LEFT(YEAR(HIREDATE), 2) = RIGHT(SAL, 2);
```

> Empty set

---

## ── Query 12: Display employees whose 10% of salary equals the year of joining ──────────────────────────────

```sql
SELECT *
FROM EMPLOYEE
WHERE (SAL * 0.10) = YEAR(HIREDATE);
```

> Empty set

---

## ── Query 13: Display employees who joined before the 15th of any month ──────────────────────────────

```sql
SELECT *
FROM EMPLOYEE
WHERE DAY(HIREDATE) < 15;
```

|EMPNO|ENAME|JOB|MGR|HIREDATE|SAL|COMM|DEPTNO|
|---|---|---|---|---|---|---|---|
|7566|JONES|MANAGER|7839|1981-04-02|3600|NULL|20|
|7698|BLAKE|MANAGER|7839|1981-05-01|3449|NULL|30|
|7782|CLARK|MANAGER|7839|1981-07-09|2965|NULL|20|
|7788|SCOTT|ANALYST|7566|1982-12-09|3630|NULL|40|
|7844|TURNER|SALESMAN|7698|1981-09-08|1500|0|30|
|7876|ADAMS|CLERK|7788|1983-01-12|1331|NULL|20|
|7900|JAMES|CLERK|7698|1981-12-03|1150|NULL|30|
|7902|FORD|ANALYST|7566|1981-12-03|3630|NULL|20|

> 8 rows in set

---

## ── Query 14: Display employees whose joining day matches their department number ──────────────────────────────

```sql
SELECT *
FROM EMPLOYEE
WHERE DAY(HIREDATE) = DEPTNO;
```

> Empty set