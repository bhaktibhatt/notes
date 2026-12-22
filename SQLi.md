
a vuln where attacker tricks a web app by accessing/changing database info without permission

SQLi can occur in `WHERE` clause of the `SELECT` query

WHERE clause actually kaise execute hota hai?

> SELECT column1, column2 
> FROM table_name 
> WHERE condition;

INSERT, UPDATE, DELETE, ORDER BY clause bhi aa sakta hai 
thoda bhut SQL malum hua toh easy padega SQLi krna and, understanding what query is application is firing for a particular action 
for example when main kuch search bar pe dalti hu toh select fire  hoga  where condition -> mera search 

Aisa zaroori nahi hai ki yahi cheez har jagha ho  

abh there are many ways to execute an SQLi 
1. check krne ka error are ki nahi use the comment sequence  `--`
2. basic 1=1 wala payload dalke deko yeh WHERE clause ke condition ko force krega to return true and hence return the data 

now this lab has a vuln in its search bar filter 
it executes something like 
SELECT * FROM products WHERE category = 'Accessories' AND released = 1
for below  search 

![[L1_01.png]]filter category 

and if  i try to add a palyoad such as `'--` 
the query that is executed is 
```jsx
SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```

so something like this below is what we get 
![[L1_02.png]]
we can confirm that there is potential sqli present


now we want to fire a query as below where AND released = 1 can be commented out to display unreleased products as well 
```jsx
SELECT * FROM products WHERE category = '' OR 1=1--' AND released = 1
```

![[L1_03.png]]



this was very easy and real world main intni insecure web application koi nahi banata 




SELECT * FROM products WHERE category = 'Accessories'
abhi mujhe iske sath 


also cheeze step by step krni hoti directly jump nahi krna hota things go difficult for me when i directly jump to the solution and i dont understand it because i have not yeh understood how the application is actually working


SQL map -> try levergeing studd