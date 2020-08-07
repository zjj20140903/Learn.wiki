**MYSQL的学习笔记**


**1. 匹配特定字符的用户名**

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

REGEXP 数据库的正则表达式匹配字符串。其中^表示以该符号之后的字符串开头。$表示以该符号之前的字符串结尾。

`SELECT *`
`FROM customers`
`WHERE address REGEXP '%TRAIL'|'AVENUE';`