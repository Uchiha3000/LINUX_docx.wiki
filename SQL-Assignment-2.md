# SQL ASSIGNMENT PART-2

## Display the first name and last name of all employees in uppercase.
code: Select upper(first_name), upper(last_name) from employees;

<img width="790" height="947" alt="image" src="https://github.com/user-attachments/assets/6a586b90-788e-48ac-be66-29718a963aca" />


## Display the first name of all employees in lowercase. 
code: Select lower(first_name) from employees;

<img width="599" height="592" alt="image" src="https://github.com/user-attachments/assets/3ddd40a4-a495-4a72-973f-8886c08b5f93" />


## Display the first name and last name using INITCAP (capitalize first letter only).
code: Select initcap(first_name), initcap(last_name) from employees;

<img width="815" height="880" alt="image" src="https://github.com/user-attachments/assets/2efa4e89-e751-4f86-8d55-95ac7d486c19" />

## Display the first name and its length.
code: Select first_name, length(first_name) from employees;

<img width="709" height="599" alt="image" src="https://github.com/user-attachments/assets/f257387e-e2b4-4294-8f05-23099686547a" />


## 5. Display the first name and show only the first three characters
code: Select first_name, substr(first_name, 1, 4) from employees;

<img width="755" height="907" alt="image" src="https://github.com/user-attachments/assets/0e2286ee-601f-406e-a8b9-ad2c911c5fa5" />


##  Display the first name and the position of the letter ‘a’ in it
code: 

## 7. Display the first name and replace all occurrences of ‘a’ with ‘@’
code: Select first_name, replace(first_name, 'a','@') from employees;

<img width="837" height="884" alt="image" src="https://github.com/user-attachments/assets/4e9c91c7-9deb-4e71-80ca-dd84ab6a0fbb" />


## 8. Display the first name right-padded with * up to 15 characters.
code: Select first_name, rpad(first_name, 15, '*') from employees;

<img width="938" height="663" alt="image" src="https://github.com/user-attachments/assets/598cf9e4-9426-4bc6-bd61-161f3b492855" />



## 11. Display the first name left-padded with # up to 20 characters.
code: Select first_name, lpad(first_name, 20, '#') from employees;

<img width="1065" height="592" alt="image" src="https://github.com/user-attachments/assets/409a6894-335a-453d-a05c-cfb51a6d1046" />


##  Display the first name and last name concatenated as Full_Name.
code: Select first_name, last_name, first_name || ' ' || last_name as Full_Name from employees;

<img width="1236" height="881" alt="image" src="https://github.com/user-attachments/assets/e59263a0-9c12-43be-aa13-ecfd11abf254" />


## 13. Display the employee name, salary, and the rounded salary to the nearest thousand
code: Select first_name, salary, round(salary) from employees;

<img width="737" height="606" alt="image" src="https://github.com/user-attachments/assets/d926c188-c4fd-4d0d-b299-c0088d402723" />


## 14. Display the employee name, salary, and the truncated salary to the nearest hundred.
code: Select first_name, salary, trunc(salary, -2P from employees;

<img width="789" height="604" alt="image" src="https://github.com/user-attachments/assets/31ba8de0-95a6-4026-9905-86c8482cbbbc" />


## 15. Display the employee name and salary raised to power 2.
code: Select first_name, salary, power(salary,2) from employees;

<img width="781" height="888" alt="image" src="https://github.com/user-attachments/assets/68e7610f-52e5-4c4f-ab94-9fbc314aaa5a" />


## 16. Display the employee name and salary after adding 500 bonus.
code: Select first_name, salary, sum(salary,500) as New_Salary from employees;

## 17. Display the employee name, commission_pct, and the total pay
code: Select first_name, commission_pct, salary, (salary +(salary * commission_pct)) as "Total Pay" from employees; 

<img width="1270" height="608" alt="image" src="https://github.com/user-attachments/assets/6a25cb3a-84cc-4c56-9d23-2493d1f7009b" />


## 16. Display the employee name and their hire date in the format DD-MON-YYYY
code: Select first_name, to_char(hire_date, 'DD-MON-YYYY') from employees;

<img width="1135" height="1018" alt="image" src="https://github.com/user-attachments/assets/f3c0aab7-4de2-44e3-a889-16141b47328c" />


## 17. Display the employee name, hire_date, and next Monday after hire_date
code: select first_name, hire_date, next_day(hire_date, 'Monday') from employees;

<img width="919" height="594" alt="image" src="https://github.com/user-attachments/assets/4b72ceaa-de18-4df9-9e31-37b3bdbf5f49" />


## 18. Display the employee name, hire_date, and last day of the hire month.
code: select first_name, hire_date, last_day(hire_date) from employees;

<img width="840" height="598" alt="image" src="https://github.com/user-attachments/assets/dbda5ea5-a22b-4e09-96b5-08e580393a85" />


## 19. Display the employee name and the number of months worked till today
code: select first_ name, months_between(sysdate, hire_date) as "months worked" from employees;

<img width="973" height="616" alt="image" src="https://github.com/user-attachments/assets/695e4c71-3091-4de6-8084-abf9efbbe668" />


## 20. Display the employee name and the hire year
code: select first_ name, to_char(hire_date, 'YYYY') as "hire year" from employees;

<img width="948" height="640" alt="image" src="https://github.com/user-attachments/assets/55f28b0d-4e56-44d0-ade6-be404b442265" />


## 21. Display the employee name and hire_date + 30 days using date arithmetic.
code: select first_ name, hire_date, hire_date+30 from employees;

<img width="822" height="603" alt="image" src="https://github.com/user-attachments/assets/7e7fb4fa-5f3c-4575-8285-159570bd8fb8" />


## 22. Display the employee name, hire_date, and add 6 months to hire_date using ADD_MONTHS.
code: select first_ name, hire_date, add_months(hire_date, 6) from employees;

<img width="908" height="608" alt="image" src="https://github.com/user-attachments/assets/507f2dc6-8349-429e-8833-229067e17d80" />


## 23. Display the employee name and the day name (e.g., Monday, Tuesday) of their hire_date
code: select first_ name, to_char(hire_date, 'DAY') from employees;

<img width="849" height="598" alt="image" src="https://github.com/user-attachments/assets/dfc0051d-8b1f-4f3c-b5c6-9a1b8d8340af" />


