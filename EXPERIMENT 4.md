## ── Query 1: Display employees who joined before 30th June 1980 or after 31st Dec 1981 ──

```sql
SELECT * FROM EMPLOYEE
WHERE HIREDATE < '1980-06-30'
   OR HIREDATE > '1981-12-31';
```

|EMPNO|ENAME|JOB|MGR|HIREDATE|SAL|COMM|DEPTNO|
|---|---|---|---|---|---|---|---|
|7788|SCOTT|ANALYST|7566|1982-12-09|3300|NULL|40|
|7876|ADAMS|CLERK|7788|1983-01-12|1210|NULL|20|
|7934|MILLER|CLERK|7782|1982-01-23|1430|NULL|10|

> 3 rows in set

---

## ── Query 2: Display employees whose second letter is 'A' ──

```sql
SELECT ENAME FROM EMPLOYEE
WHERE ENAME LIKE '_A%';
```

|ENAME|
|---|
|WARD|
|MARTIN|
|JAMES|

> 3 rows in set

---

## ── Query 3: Display employees whose name is exactly 5 characters long ──

```sql
SELECT ENAME FROM EMPLOYEE WHERE ENAME LIKE '_____';
```

```
OR
```

```sql
SELECT ENAME FROM EMPLOYEE WHERE LENGTH(ENAME) = 5;
```

|ENAME|
|---|
|SMITH|
|ALLEN|
|JONES|
|BLAKE|
|CLARK|
|SCOTT|
|ADAMS|
|JAMES|

> 8 rows in set

---

## ── Query 4: Display employees NOT working as Salesman, Clerk or Analyst ──

```sql
SELECT ENAME, JOB FROM EMPLOYEE
WHERE JOB NOT IN ('SALESMAN', 'CLERK', 'ANALYST');
```

|ENAME|JOB|
|---|---|
|JONES|MANAGER|
|BLAKE|MANAGER|
|CLARK|MANAGER|
|KING|PRESIDENT|

> 4 rows in set

---

## ── Query 5: Display employee name and annual salary, highest earner first ──

```sql
SELECT ENAME, SAL * 12 AS ANNUAL_SALARY
FROM EMPLOYEE
ORDER BY ANNUAL_SALARY DESC;
```

|ENAME|ANNUAL_SALARY|
|---|---|
|KING|66000|
|SCOTT|39600|
|FORD|39600|
|JONES|39276|
|BLAKE|37620|
|CLARK|32340|
|ALLEN|19200|
|WARD|19200|
|TURNER|18000|
|MILLER|17160|
|MARTIN|15000|
|ADAMS|14520|
|JAMES|12540|
|SMITH|10560|

> 14 rows in set

---

## ── Query 6: Display Name, SAL, HRA, DA, PF and Total Salary for each employee ──

> HRA = 15% of SAL | DA = 10% of SAL | PF = 5% of SAL | Total = SAL + HRA + DA - PF

```sql
SELECT ENAME, SAL,
  SAL * 0.15 AS HRA,
  SAL * 0.10 AS DA,
  SAL * 0.05 AS PF,
  (SAL + (SAL * 0.15) + (SAL * 0.10) - (SAL * 0.05)) AS TOTAL_SALARY
FROM EMPLOYEE
ORDER BY TOTAL_SALARY DESC;
```

|ENAME|SAL|HRA|DA|PF|TOTAL_SALARY|
|---|---|---|---|---|---|
|KING|5500|825.00|550.00|275.00|6600.00|
|SCOTT|3300|495.00|330.00|165.00|3960.00|
|FORD|3300|495.00|330.00|165.00|3960.00|
|JONES|3273|490.95|327.30|163.65|3927.60|
|BLAKE|3135|470.25|313.50|156.75|3762.00|
|CLARK|2695|404.25|269.50|134.75|3234.00|
|ALLEN|1600|240.00|160.00|80.00|1920.00|
|WARD|1600|240.00|160.00|80.00|1920.00|
|TURNER|1500|225.00|150.00|75.00|1800.00|
|MILLER|1430|214.50|143.00|71.50|1716.00|
|MARTIN|1250|187.50|125.00|62.50|1500.00|
|ADAMS|1210|181.50|121.00|60.50|1452.00|
|JAMES|1045|156.75|104.50|52.25|1254.00|
|SMITH|880|132.00|88.00|44.00|1056.00|

> 14 rows in set

---

## ── Query 7: Update salary by 10% for employees not eligible for commission ──

```sql
UPDATE EMPLOYEE
SET SAL = SAL * 1.10
WHERE COMM IS NULL;
```

```
Query OK, 10 rows affected
```

---

## ── Query 8: Display employees whose salary exceeds 3000 after a 20% increment ──

```sql
SELECT ENAME, SAL, SAL * 1.20 AS INCREMENTED_SALARY
FROM EMPLOYEE
WHERE SAL * 1.20 > 3000;
```

|ENAME|SAL|INCREMENTED_SALARY|
|---|---|---|
|JONES|3600|4320.00|
|BLAKE|3449|4138.80|
|CLARK|2965|3558.00|
|SCOTT|3630|4356.00|
|KING|6050|7260.00|
|FORD|3630|4356.00|

> 6 rows in set

---

## ── Query 9: Display employees whose salary contains at least 3 digits ──

```sql
SELECT ENAME, SAL FROM EMPLOYEE WHERE SAL >= 100;
```

```
OR
```

```sql
SELECT ENAME, SAL FROM EMPLOYEE WHERE LENGTH(SAL) >= 3;
```

|ENAME|SAL|
|---|---|
|SMITH|968|
|ALLEN|1600|
|WARD|1600|
|JONES|3600|
|MARTIN|1250|
|BLAKE|3449|
|CLARK|2965|
|SCOTT|3630|
|KING|6050|
|TURNER|1500|
|ADAMS|1331|
|JAMES|1150|
|FORD|3630|
|MILLER|1573|

> 14 rows in set