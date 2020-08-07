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
