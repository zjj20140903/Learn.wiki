**# MYSQL的学习笔记**


**## 匹配特定字符的用户名**

`SELECT *`
`FROM customers`
`WHERE last_name LIKE 'B%';`

%匹配0或任意数量的字符
_下划线代表一个字符，例如'_____y'表示第六个字符为y的用户名

**Exercise:**

地址包含'TRIAL' or 'AVENUE'

`SELECT *`
`FROM customers`
`WHERE address LIKE '%TRAIL' OR 'AVENUE';`

REGEXP 数据库的正则表达式匹配字符串。
^表示以该符号之后的字符串开头;
$表示以该符号之前的字符串结尾;
|表示逻辑或；
[a-z]表示匹配括号内的任意单一字符；

`SELECT *`
`FROM customers`
`WHERE address REGEXP '%TRAIL'|'AVENUE';`

**## ORDER BY**

按照指定的字段进行排序（默认为升序，DESC为降序）
`SELECT *`
`FROM customers`
`ORDER BY customer_id DESC;`

按照多个字段进行排序时，首先对一个字段排序，当第一个字段相同时再根据第二个字段排序
SELECT *
FROM customers
ORDER BY state,first_name;

使用表达式构造别名字段进行排序
SELECT *, quantity * unit_price AS total_price
FROM order_items
ORDER BY total_price DESC;

**## LIMIT**

使用ORDER BY 和 LIMIT 可以找出一个列中最高或者最低的值
SELECT *
FROM customers
ORDER BY customer_id DESC LIMIT 1;

利用LIMIT选取前N项检索结果，或者通过LIMIT M,N获取 M开始的N个检索结果
SELECT *
FROM order_items
LIMIT 3,3;

**## 连接JOIN**

将两个表的数据依据键值连接，优势在于当一个表中的信息更改时，只需更改当前表的信息即可。
并且当两个表含有相同列的时候，需要加上限定进行获取指定数据
当表进行多次重复使用，可以用别名进行简化 AS可以省略
SELECT o.customer_id,c.customer_id,first_name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id

**自连接** 

两张表通过从属关系id找到对应的关系总表（员工和经理都属于雇佣关系，在一张表中，通过自连接得到员工对应经理的详细信息）

`SELECT e.employee_id,e.first_name,e.last_name,e.salary,m.employee_id`
`FROM sql_hr.employees e`
`JOIN sql_hr.employees m`
	`ON e.reports_to = m.employee_id`
注意：自连接同一个表进行不同的别名，并且搜索的结果需要前缀限定

**连接多个表**

`SELECT o.order_id, o.order_date, c.first_name, c.last_name, os.name`
`FROM orders o`
`JOIN customers c`
	`ON o.customer_id = c.customer_id`
`JOIN order_statuses os`
	`ON o.status = os.order_status_id`