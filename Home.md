1)
create table student(
  id int primary key,
  name varchar(30),
  gpa decimal(3,2));
![1000086171](https://github.com/user-attachments/assets/8765bfc5-27cc-4f37-ab20-f44b279e55f4)

2)ALTER table student add department varchar(10);
![1000086173](https://github.com/user-attachments/assets/4c89d363-4c01-419c-bae0-be6ee4839137)

3)ALTER table student drop department;
![1000086175](https://github.com/user-attachments/assets/106317c8-177a-4b43-a0a8-efc8f7d6615f)

4)insert into student values(1,"Riya",8.5);
 insert into student values(2,"Menaga",8.9);
 insert into student values(3,"Sneka",7.5);
![1000086177](https://github.com/user-attachments/assets/734a61eb-9c40-4324-a4d8-31d13b09a588)

5)insert into student values(4,"Mathi",9.0),(5,"Preethi",7.1),(6,"Meera",8.2);
![1000086179](https://github.com/user-attachments/assets/3286a0e6-c8ac-4f52-a331-e2c503d4eb76)

6)insert into student(id,name) values(7,"Shree");
![1000086181](https://github.com/user-attachments/assets/ceea8e23-e021-4355-9f3b-3cf237ac0f84)

7)select *from student;select id,name from student;
![1000086183](https://github.com/user-attachments/assets/956f5b0e-1302-47e9-b958-1a6e1e3043f2)

8)create table employee(
emp_id int,
ename varchar(20),
job varchar(30),
salary int);
insert into employee values(1,'Priya','Teacher',55000);
insert into employee values(2,'Deva','Engineer',80000);
insert into employee values(3,'Mathi','HR',90000);
insert into employee values(4,'Pooja','CEO',95000);
insert into employee values(5,'Preethi','Manager',58000);
insert into employee values(6,'Dharshini','Dentist',60000);
insert into employee values(7,'Sneha','HR',85000);
insert into employee values(8,'Rithani','Professor',92000);
insert into employee values(9,'Shree','Manager',57000);
insert into employee values(10,'Swetha','CEO',95000);
![1000086185](https://github.com/user-attachments/assets/4568374c-2540-4aca-af6b-340c484c63c5)

9)select * from employee
where ename="Shree";
![1000086185](https://github.com/user-attachments/assets/0f37b571-9c85-4282-b99f-d964fc7fa273)

10)select * from employee
where ename<>"Shree";
![1000086188](https://github.com/user-attachments/assets/393a4527-686c-417e-a967-659cdabef319)


11)select emp_id,ename from employee
where ename<>"Shree";
![1000086190](https://github.com/user-attachments/assets/6d00f9fc-77f9-49a0-8c37-167dbbf5f312)

12)select * from employee
where salary>80000;
![1000086192](https://github.com/user-attachments/assets/e33585d1-b00c-46b4-874a-37de6b0a224a)

13)select * from employee
where salary<60000 and job="Manager";
![1000086194](https://github.com/user-attachments/assets/43863dfb-d775-4684-af7b-46045d1733c4)
 
14)select * from employee
where salary<60000 and job="Manager";
![1000086196](https://github.com/user-attachments/assets/7f8dfb7b-96af-4725-9536-9e5a4d43fc1f)

15)select * from employee
where job in ("HR","CEO");
![1000086198](https://github.com/user-attachments/assets/9c3c8059-908d-4a53-94f6-89066015dd19)

16)select * from employee
where job NOT IN ("CEO","Manager");
![1000086200](https://github.com/user-attachments/assets/8d2b4b84-c978-4f74-a825-e2e6db37a5de)

17)select * from employee
where salary between 60000 and 90000;
![1000086201](https://github.com/user-attachments/assets/ae65a88b-73a7-47a7-814b-924c0bbcb0db)

18)select * from employee
![1000086203](https://github.com/user-attachments/assets/f24e1be2-0783-4b41-a0b5-9c33a39516b0)

19)select * from employee
where ename like 'D%';
![1000086231](https://github.com/user-attachments/assets/a4e24bd1-02aa-4efa-8e2b-ad5b380844f5)




20)select * from employee
where ename not like 'D%';
![1000086233](https://github.com/user-attachments/assets/a28ec685-acfa-4d5d-8cb0-ca8d095c4db2)



21)select * from employee
where ename  like 'S%A';
![1000086235](https://github.com/user-attachments/assets/65c6e32c-0bd0-46e4-9264-04d28fb96a0e)



22)select * from employee
where ename  like '%i%';
![1000086237](https://github.com/user-attachments/assets/66182999-43dc-41c8-9377-50c3046ade87)


23)select * from employee
where ename  like '__i%';
![1000086239](https://github.com/user-attachments/assets/61860363-38f9-4eb4-8cc6-244ce50f573b)

24)update employee set job="scientist";
![1000086241](https://github.com/user-attachments/assets/c4d23336-c05e-47a8-ae74-2f9088538e86)

25)update employee set job="Scientist" where job="Dentist";
![1000086243](https://github.com/user-attachments/assets/925b4548-62b9-4425-9b95-de27795740b1)
  
26)delete from employee where emp_id=10;
![1000086243](https://github.com/user-attachments/assets/57368c56-f2da-49ce-b13b-ca631826db77)


27)select distinct job from employee;
![1000086245](https://github.com/user-attachments/assets/85550f3e-20e0-4e16-a56a-3051c955dd36)


28)select * from employee
order by ename;
![1000086248](https://github.com/user-attachments/assets/9b6c35e7-ad28-4286-b49a-ef9246573819)


29)select * from employee
order by salary desc;
![1000086250](https://github.com/user-attachments/assets/7a829f8e-e30e-48fb-b889-fe18b964b9e2)



30)select * from employee
order by salary ,job;
![1000086252](https://github.com/user-attachments/assets/2537db14-f911-4222-9ab8-f10001b10bb0)
 
31)select * from employee
where job="Manager"
order by salary;
![1000086257](https://github.com/user-attachments/assets/701cbdda-71dc-4681-8b79-fc4af8d5e518)


32)select * from employee
order by job;
![1000086259](https://github.com/user-attachments/assets/1d41567e-b28f-4769-aa6b-1ebfcabfd496)



33)select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END);
![1000086261](https://github.com/user-attachments/assets/34d6b031-acb2-4522-90d1-b9678dd71126)



34)select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END),ename;
![1000086263](https://github.com/user-attachments/assets/82a77a0e-abf5-4cf5-a1a8-47a9e7abb88b)



35)select count(*) from employee;
![1000086265](https://github.com/user-attachments/assets/d146ac79-a67d-41ac-8b92-5e47ab117995)


36)select count(*)total_employees from employee;
![1000086267](https://github.com/user-attachments/assets/a6e5ae1f-2218-42e6-886f-2ed1ada2617f)


37)select COUNT(*)TOTAL_HR from employee
where job="HR";
![1000086271](https://github.com/user-attachments/assets/a1572dda-2d9b-42ea-b73f-b76052bbcefb)



38)select avg(salary) from employee 
where job="HR";
![1000086272](https://github.com/user-attachments/assets/b3e9764a-bb09-44a4-9163-68cc2dac0da0)



39)select sum(salary) from employee 
where job="Manager";
![1000086274](https://github.com/user-attachments/assets/49c24818-9b50-4078-a8d5-70430bc6cef0)


40)select max(salary) from employee;
![1000086276](https://github.com/user-attachments/assets/82b31439-9a37-4a36-b83c-f2b1b04c80c9)



41)select min(salary) from employee;
![1000086278](https://github.com/user-attachments/assets/1c688662-b196-4e46-890b-1c6ad9b23b68)


42)select ename,format(salary,0) salary from employee;
![1000086280](https://github.com/user-attachments/assets/0a7e42f0-41b6-4fbd-b894-0413aaa3b80f)


43)select ucase(ename) name,salary from employee;
![1000086282](https://github.com/user-attachments/assets/db4b60b5-55b0-4898-aec2-371a6e7874f5)


44)select ename,char_length(ename) char_count from employee;
![1000086282](https://github.com/user-attachments/assets/aea29f46-a32e-4986-9547-8e09349b1d74)


45)select ename,concat("Rs",salary) from employee;
![1000086282](https://github.com/user-attachments/assets/ad0d84ff-5ab0-4502-b478-6493b6323e37)


46)select ename,left(job,3) from employee;
![1000086282](https://github.com/user-attachments/assets/5d903e5b-4d79-45ec-a47b-0e65c424a247)


47)alter table employee add column hire_date date;
![1000086284](https://github.com/user-attachments/assets/9f1c81bc-be2e-4fcf-8f59-26a39872bbcf)


48)update employee set hire_date="2005-08-18";
![1000086284](https://github.com/user-attachments/assets/a752d462-0028-4741-9d42-d900067e1c74)


49)update employee set hire_date="2017-01-11"
where job="Manager";
![1000086284](https://github.com/user-attachments/assets/734dbc3a-cbbe-47f6-8053-14225ecc8742)


50)select now();
![1000086286](https://github.com/user-attachments/assets/1f8e61dd-68c1-4fe6-8d8c-b9c1cd45133f)

51)select date();select date_format(date(),"%d/%m/%y");
to format the date as date/month/year
![1000086288](https://github.com/user-attachments/assets/7f6e9a14-e812-448e-8786-0073d8bab9fc)



52)
select datediff(curdate(),"2017-01-11");
![1000086290](https://github.com/user-attachments/assets/f500e85e-9191-4f47-b3de-a1d4c0358ae0)


53)select date_add(curdate(),interval 1 day)as"After one day";
![1000086292](https://github.com/user-attachments/assets/13bbd5ba-6b6e-4a68-afac-45faf351fe15)



54)select date_add(curdate(),interval 1 week)as"After one week";
![1000086294](https://github.com/user-attachments/assets/a72db53e-4061-4efb-94ce-be8eee64a3a2)



55)select job,avg(salary) from employee group by job;
![1000086298](https://github.com/user-attachments/assets/af59e562-be87-48f0-b985-f8ce1d560053)


56)select job,count(emp_id) from employee group by job;
![1000086300](https://github.com/user-attachments/assets/b2de1b31-97df-43f6-9bd6-b538c4d91b27)


57)select job,salary from employee group by job;
![1000086302](https://github.com/user-attachments/assets/40322486-dbb1-4264-b695-1cf311891b66)


58)select job,ename from employee group by job;
![1000086302](https://github.com/user-attachments/assets/1add41da-c660-4230-b371-7bcdc3009e92)


59)select job,count(emp_id) from employee group by job
having count(emp_id)>1;
![1000086304](https://github.com/user-attachments/assets/10db4817-e698-4e63-bf86-e72dba30163b)


60)select job,count(emp_id) from employee group by job
having count(emp_id)>1
order by job;
![1000086306](https://github.com/user-attachments/assets/c5e2b578-1a85-490f-a810-0e501ef8e1d8)


61)select job,count(emp_id) from employee where salary>80000 group by job
having count(emp_id)>1
order by job;
![1000086308](https://github.com/user-attachments/assets/20f57ffe-749a-4333-ae09-64842b1018c5)



62)create table employee(
emp_id int AUTO_INCREMENT,
ename varchar(20) not null,
job varchar(30) default 'unassigned',
salary int,
pan varchar(30) unique,
check (salary>50000)
);
![1000086310](https://github.com/user-attachments/assets/a7ac82da-b119-43df-a97d-7205517cd46c)



63)alter table employee
alter job set default 'unassigned';
alter table employee
modify ename varchar(30) not null;
![1000086312](https://github.com/user-attachments/assets/1e37ce59-54d8-4281-9d64-63434dd47512)


64)alter table employee
alter job drop default;
![1000086320](https://github.com/user-attachments/assets/9a5e5242-22d0-4150-be7e-be3cfcd4a3aa)

65)alter table employee
add constraint check_salary check (salary>50000);
![1000086320](https://github.com/user-attachments/assets/aa4a8d48-1d0f-467d-ad92-856ae1eadde7)


66)alter table employee
add constraint check_salary check (salary>50000);
![1000086322](https://github.com/user-attachments/assets/23929edd-2576-4861-9246-a54dade50cec)


67)CREATE table branch(
  branch_id int primary key,
  br_name varchar(30) not null,
  addr varchar(150));
insert into Branch values(1,'Salem','17,AST COMPLEX'),(2,'Namakkal','7,Nehru stree'),(3,'Theni','28,Rajaji colony');
![1000086324](https://github.com/user-attachments/assets/945519e0-d874-413e-89df-3d0795dee623)


68)create table employee(
emp_id int ,
ename varchar(20),
job varchar(30),
salary int,
branch_id int,
constraint fr_branchid foreign key(branch_id) references branch(branch_id)
);
insert into employee values(1,'Priya','Teacher',55000,2);
insert into employee values(2,'Deva','Engineer',80000,3);
insert into employee values(3,'Mathi','HR',90000,1);
insert into employee values(4,'Pooja','CEO',95000,2);
insert into employee values(5,'Preethi','Manager',58000,3);
insert into employee values(6,'Dharshini','Dentist',60000,1);
insert into employee values(7,'Sneha','HR',85000,2);
insert into employee values(8,'Rithani','Professor',92000,3);
insert into employee values(9,'Shree','Manager',57000,2);
insert into employee values(10,'Swetha','CEO',95000,3);
![1000086326](https://github.com/user-attachments/assets/0d6bf32b-7a08-4c00-b0da-73c6db8af843)


69)create index name_index on employee(ename);
creating index

![1000086328](https://github.com/user-attachments/assets/3044aa24-e4ed-44c4-bf2b-8776afea1836)


70)alter table 
drop index name_index;
![1000086330](https://github.com/user-attachments/assets/42e00b5b-95eb-452e-b85c-17419f971290)


71)delete from Branch where branch_id=2;
![1000086332](https://github.com/user-attachments/assets/61fc3f60-98d4-4efb-a663-235fd3ec97d7)


72)SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
![1000086334](https://github.com/user-attachments/assets/75798a8f-ed9a-4f2e-8b3e-4f89f5aae12d)


73)SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee inner join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000086334](https://github.com/user-attachments/assets/b4b98499-041a-45d7-8cec-3cf7adb14e50)


74)SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee left join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000086334](https://github.com/user-attachments/assets/578eac96-74a2-4565-8a7b-e9965c282e84)



75)SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee cross join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000086343](https://github.com/user-attachments/assets/bdb0f74b-cde7-4e0f-ba03-bfd83cb011a1)




76)select b.br_name,count(e.emp_id)
from branch as b join employee as e
on b.branch_id =e.branch_id 
group by e.branch_id;
![1000086340](https://github.com/user-attachments/assets/79694248-660d-4fdd-be99-5ce2cd958264)




77)select * from employee
where branch_id=(select branch_id from branch where br_name='Salem');
![1000086338](https://github.com/user-attachments/assets/476177cd-d4ea-4490-bcdd-64588d30320d)




78)select * from employee
where salary=(select min(salary) from employee);
![1000086336](https://github.com/user-attachments/assets/cbcd180c-488c-48e6-b482-df6a80584d05)



79)select branch_id,br_name from branch
where exists (select * from employee where job = "Manager" and branch.branch_id=employee.branch_id);
![1000086345](https://github.com/user-attachments/assets/7cbcb028-166a-47cf-993e-094ae3f74a89)




80)select * from branch 
where branch_id= any(
select branch_id from employee  where salary >60000);
![1000086347](https://github.com/user-attachments/assets/a78701a0-0751-4192-8cca-197ae0c971ea)



81)select * from employee
where branch_id<>all(
select * from branch 
where br_name="salem");
![1000086347](https://github.com/user-attachments/assets/547f8b62-f0e6-4cc6-968b-ed83fa635524)



82)
CREATE VIEW emp_br as 
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
![1000086347](https://github.com/user-attachments/assets/5aad2865-e21e-4b12-b41e-5a1aefd82c64)



83)select * from emp_br;select * from emp_br
where job ="Manager";
![1000086347](https://github.com/user-attachments/assets/ae729455-4ec3-41f5-8fc7-e0d23353bb6b)




84)drop view emp_br;
![1000086349](https://github.com/user-attachments/assets/379824f8-29e5-409f-bf24-7dd86233bda4)





