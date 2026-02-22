Q1List all distinct jobs in Employee

SQL> SELECT DISTINCT JOB FROM EMPLOYEE;

|JOB|
|---|
|CLERK|
|SALESMAN|
|MANAGER|
|ANALYST|
|PRESIDENT|
5 rows selected.

---

Q2List all information about employees in Department 30

SQL> SELECT * FROM EMPLOYEE WHERE DEPTNO = 30;

| EMPNO | ENAME  | JOB      | MGR  | HIREDATE  | SAL  | COMM | DEPTNO |
| ----- | ------ | -------- | ---- | --------- | ---- | ---- | ------ |
| 7499  | ALLEN  | SALESMAN | 7698 | 20-FEB-81 | 1600 | 300  | 30     |
| 7521  | WARD   | SALESMAN | 7698 | 22-FEB-81 | 1250 | 300  | 30     |
| 7654  | MARTIN | SALESMAN | 7698 | 28-SEP-81 | 1250 | 1400 | 30     |
| 7698  | BLAKE  | MANAGER  | 7839 | 01-MAY-81 | 2850 | NULL | 30     |
| 7844  | TURNER | SALESMAN | 7698 | 08-SEP-81 | 1500 | 0    | 30     |
| 7900  | JAMES  | CLERK    | 7698 | 03-DEC-81 | 950  | NULL | 30     |
6 rows selected.

---

Q3Find all department numbers with department names greater than 20

SQL> SELECT D.Deptno, D.Dname FROM DEPARTMENT D WHERE D.Deptno > 20;

| DEPTNO | DNAME      |
| ------ | ---------- |
| 30     | SALES      |
| 40     | OPERATIONS |
2 rows selected.

---

Q4Find all Managers as well as Clerks in Department 30

SQL> SELECT * FROM EMPLOYEE WHERE DEPTNO = 30 AND JOB IN ('MANAGER', 'CLERK');

| EMPNO | ENAME | JOB     | MGR  | HIREDATE  | SAL  | COMM | DEPTNO |
| ----- | ----- | ------- | ---- | --------- | ---- | ---- | ------ |
| 7698  | BLAKE | MANAGER | 7839 | 01-MAY-81 | 2850 | NULL | 30     |
| 7900  | JAMES | CLERK   | 7698 | 03-DEC-81 | 950  | NULL | 30     |
2 rows selected.

---

Q5Employee name, number and department of all Clerks

SQL> SELECT ENAME, EMPNO, DEPTNO FROM EMPLOYEE WHERE JOB = 'CLERK';

| ENAME  | EMPNO | DEPTNO |
| ------ | ----- | ------ |
| SMITH  | 7369  | 20     |
| ADAMS  | 7876  | 20     |
| JAMES  | 7900  | 30     |
| MILLER | 7934  | 10     |
4 rows selected.

---

Q6Find all Managers NOT in Department 30

SQL> SELECT * FROM EMPLOYEE WHERE JOB = 'MANAGER' AND DEPTNO <> 30;

|EMPNO|ENAME|JOB|MGR|HIREDATE|SAL|COMM|DEPTNO|
|---|---|---|---|---|---|---|---|
|7566|JONES|MANAGER|7839|02-APR-81|2975|NULL|20|
|7782|CLARK|MANAGER|7839|09-JUN-81|2450|NULL|20|
2 rows selected.

---

Q7Employees in Department 10 who are NOT Manager or Clerk

SQL> SELECT * FROM EMPLOYEE WHERE DEPTNO = 10 AND JOB NOT IN ('MANAGER', 'CLERK');

no rows selected.

---

Q8Find Employees and Jobs earning between 1200 and 1400

SQL> SELECT ENAME, JOB, SAL FROM EMPLOYEE WHERE SAL BETWEEN 1200 AND 1400;

|ENAME|JOB|SAL|
|---|---|---|
|WARD|SALESMAN|1250|
|MARTIN|SALESMAN|1250|
|MILLER|CLERK|1300|
3 rows selected.

---

Q9Name and Department of employees who are Clerks, Analysts or Salesmen

SQL> SELECT ENAME, DEPTNO FROM EMPLOYEE WHERE JOB IN ('CLERK', 'ANALYST', 'SALESMAN');

|ENAME|DEPTNO|
|---|---|
|SMITH|20|
|ALLEN|30|
|WARD|30|
|MARTIN|30|
|SCOTT|40|
|TURNER|30|
|ADAMS|20|
|JAMES|30|
|FORD|20|
|MILLER|10|
10 rows selected.

---

Q10List Name and Salary of all Employees (sorted by Salary DESC)

SQL> SELECT ENAME, SAL FROM EMPLOYEE ORDER BY SAL DESC;

|ENAME|SAL|
|---|---|
|KING|5000|
|SCOTT|3000|
|FORD|3000|
|JONES|2975|
|BLAKE|2850|
|CLARK|2450|
|ALLEN|1600|
|TURNER|1500|
|MILLER|1300|
|WARD|1250|
|MARTIN|1250|
|ADAMS|1100|
|JAMES|950|
|SMITH|800|
14 rows selected.