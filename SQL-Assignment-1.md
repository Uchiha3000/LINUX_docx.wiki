# SQL ASSIGNMENT Part 1

## Display all columns from the employees table.

code: desc employees;

<img width="820" height="464" alt="image" src="https://github.com/user-attachments/assets/7921fffb-4f22-42e4-af02-1dd41edee862" />

## Display the first_name and last_name of all employees.

code: select first_name, last_name from employees;

<img width="660" height="748" alt="image" src="https://github.com/user-attachments/assets/914cdfae-176b-4ea9-952d-7769fd9946f4" />

## Display the employee_id, job_id, and salary of all employees.

code: select employee_id, job_id, salary from employees;

<img width="698" height="713" alt="image" src="https://github.com/user-attachments/assets/19f55863-a522-44ba-895d-5f396ca4902c" />

## Display employees whose salary is greater than 10000.

code: select employee_id, first_name, last_name, job_id, salary from employees where salary>=10000;

<img width="947" height="652" alt="image" src="https://github.com/user-attachments/assets/1d7ef192-017d-4274-93bc-e5fac7e19ee1" />

## Display employees whose salary is less than 5000.

code: select employee_id, first_name, last_name, job_id, salary from employees where salary<=5000;

<img width="936" height="609" alt="image" src="https://github.com/user-attachments/assets/aa879296-af04-48ff-a36f-9435d4c7d476" />

## Display employees who belong to department_id = 90.

code: select employee_id, first_name, last_name, job_id, salary from employees where department_id=90;

<img width="1312" height="244" alt="image" src="https://github.com/user-attachments/assets/88309b0b-9d83-41ec-8b93-bc2e6c4966e3" />

## Display employees who work as 'IT_PROG'.
code: select employee_id, first_name, last_name, job_id, salary from employees where job_id='IT_PROG';

<img width="1292" height="259" alt="image" src="https://github.com/user-attachments/assets/69ca68c1-bb0b-4166-9f68-b20557dd68b1" />

## Display employees whose salary is between 8000 and 12000.
code: select employee_id, first_name, last_name, job_id, salary from employees where salary between 8000 and 12000;

<img width="1278" height="695" alt="image" src="https://github.com/user-attachments/assets/4cbd80e0-dc5c-4278-88fc-824119f92614" />

## Display employees whose department_id is 10, 20, 30.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id in (10, 20, 30);

<img width="1412" height="368" alt="image" src="https://github.com/user-attachments/assets/862f64ad-5f89-47d6-b016-52a568180777" />

## Display employees whose department_id is not 50.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id!=50;

<img width="1308" height="1039" alt="image" src="https://github.com/user-attachments/assets/663d95af-38e0-4226-b724-cbb81cf5f659" />

## Display employees whose job_id is not 'SA_REP'.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where job_id!='SA_REP';

<img width="1303" height="1086" alt="image" src="https://github.com/user-attachments/assets/d072a7aa-c191-4479-bdfe-7ff6c9df7bdb" />

## Display employees whose first_name starts with ‘A’.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where first_name like 'A%';

<img width="1344" height="343" alt="image" src="https://github.com/user-attachments/assets/3168d303-5d3f-4004-b60f-0e2f641d3035" />

## Display employees whose last_name ends with ‘n’.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where last_name like '%n';

<img width="1326" height="576" alt="image" src="https://github.com/user-attachments/assets/c51880cd-5d14-4bf9-850e-7e1d7a5c70d6" />


## Display employees whose first_name contains the letter ‘e’.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where first_name like '%e%';

<img width="1360" height="1060" alt="image" src="https://github.com/user-attachments/assets/9e801ba3-09d1-4fe2-9df4-2df7f78993e1" />


## Display employees whose manager_id is null.
code: select employee_id, first_name, last_name, job_id, salary, department_id, manger_id from employees where manager_id is null;

<img width="1451" height="118" alt="image" src="https://github.com/user-attachments/assets/426ebb05-8c5a-4280-a136-208fa3fe2363" />

## Display employees whose commission_pct is not null.
code: select employee_id, first_name, last_name, job_id, salary, department_id, manger_id, comission_pct from employees commission_pct is not null;

<img width="1735" height="1020" alt="image" src="https://github.com/user-attachments/assets/d96bde34-d9c7-4395-bb1f-38d2567dfbd5" />

## Display employees who have job_id = 'SA_MAN' and salary greater then 10000.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where job_id like 'SA_MAN';

<img width="1338" height="194" alt="image" src="https://github.com/user-attachments/assets/489f058c-9b35-4dab-a8ff-b34b323eb3af" />


## Display employees who have department_id is 60 or job_id is 'IT_PROG'.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id=60 or job_id like 'IT_PROG';

<img width="1553" height="205" alt="image" src="https://github.com/user-attachments/assets/4ccba8c7-2eab-4375-9fbd-d9825038629f" />


## Display employees whose department_id is between 40 and 100.
code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id between 40 and 100.

<img width="1455" height="1100" alt="image" src="https://github.com/user-attachments/assets/e16aa825-4efc-4b13-97ab-b779193a8b7e" />


## Display employees who do not have any commission_pct assigned.
code: select employee_id, first_name, last_name, job_id, salary, department_id, comission_pct from employees where commission_pct is null.

<img width="1402" height="894" alt="image" src="https://github.com/user-attachments/assets/dfb80a90-1508-4b59-91bf-63f5ed20d310" />
