前言与基础概念 (Inleiding)


SQL (Structured Query Language): 结构化查询语言，用于存取和操作数据库数据。

RDBMS (关系型数据库): 数据存储在“表”中，表由“行”和“列”组成。

ANSI 标准: SQL 的国际标准（如 ANSI-92）。

主键 (Primary Key): 唯一标识表中每一行的列（如 employee_id）。

外键 (Foreign Key): 指向另一个表中主键的列，用于建立表之间的关联（如 department_id）。

第 1 节：基础查询 (SELECT)


这一节是 SQL 的基石，主要关于如何“拿”数据。

SELECT

解释： 指定你要从数据库中查看哪些列。

示例： SELECT first_name FROM employees;

FROM

解释： 指定数据来源的表。

示例： FROM employees;

* (星号)

解释： 代表“所有列”。

示例： SELECT * FROM countries;

列别名 (Aliassen / AS)

解释： 给列起一个临时的新名字，通常用于让结果更易读。如果别名包含空格，需要用双引号或方括号包裹。

示例： SELECT last_name AS achternaam, salary AS "Maand Salaris" FROM employees;

算术运算符 (+, -, *, /)

解释： 在查询结果中直接进行数学计算。优先级：先乘除，后加减。

示例： SELECT salary, salary * 12 + 1000 AS new_yearly_salary FROM employees;

TOP

解释： (MSSQL 特有) 限制返回结果的前 N 行。常用于查看样本数据或配合排序使用。

示例： SELECT TOP(5) * FROM employees; (只看前5个员工)

第 2 节：过滤与元数据 (Filtering & Metadata)


这一节关注如何查看表结构以及如何精确筛选数据。

查看表结构 (sp_columns / sp_help)

解释： 系统存储过程，用于查看表的列名、数据类型、长度等元数据。

示例： sp_help employees;

CONCAT (拼接)

解释： 将两个或多个字符串连接成一个字符串。

示例： SELECT CONCAT(first_name, ' ', last_name) AS FullName FROM employees;

DISTINCT (去重)

解释： 去除查询结果中重复的行，只保留唯一值。

示例： SELECT DISTINCT department_id FROM employees; (查看有哪些部门编号，不重复显示)

WHERE (条件过滤)

解释： 对行进行筛选，只有满足条件的行才会被返回。

示例： SELECT * FROM employees WHERE department_id = 90;

比较运算符

解释：

= (等于)

> (大于), < (小于)

>= (大于等于), <= (小于等于)

<> 或 != (不等于)

示例： SELECT * FROM employees WHERE salary >= 10000;

BETWEEN ... AND

解释： 筛选某列的值在两个值之间（包含边界值）。

示例： SELECT * FROM employees WHERE salary BETWEEN 9000 AND 11000;

IN

解释： 检查某列的值是否在指定的列表里。相当于多个 OR 的简写。

示例： SELECT * FROM employees WHERE job_id IN ('IT_PROG', 'AD_VP');

LIKE (模糊匹配)

解释： 配合通配符搜索特定的文本模式。

%：代表任意数量的字符（包括0个）。

_：代表仅 1 个任意字符。

示例：

WHERE last_name LIKE 'K%' (以 K 开头)

WHERE last_name LIKE '_o%' (第二个字母是 o)

ESCAPE

解释： 当你需要搜索 % 或 _ 这些符号本身时，用来定义转义字符。

示例： WHERE job_id LIKE '%SA\_%' ESCAPE '\' (搜索包含 'SA_' 的职位)

IS NULL / IS NOT NULL

解释： 专门用于检查空值（NULL）。注意：在 SQL 中不能写 = NULL。

示例： SELECT * FROM employees WHERE manager_id IS NULL; (查找没有老板的员工)

第 3 节：逻辑与排序 (Logic & Sorting)


这一节关于如何组合多个条件以及控制结果的顺序。

AND (与)

解释： 左右两个条件必须同时满足。

示例： WHERE department_id = 90 AND salary > 20000;

OR (或)

解释： 左右两个条件只要满足其中一个即可。

示例： WHERE job_id = 'AD_VP' OR job_id = 'AD_PRES';

NOT (非)

解释： 反转条件的真假。

示例： WHERE department_id NOT IN (50, 80);

运算优先级

解释： 算术 > 连接 > 比较 > IS/LIKE/IN > BETWEEN > NOT > AND > OR。使用括号 () 可以强制改变优先级。

示例： WHERE (dept=50 OR dept=80) AND salary > 5000;

ORDER BY (排序)

解释： 对查询结果进行排序。默认是升序。

示例： SELECT * FROM employees ORDER BY salary;

DESC / ASC

解释：

ASC: 升序（默认，从小到大，A-Z）。

DESC: 降序（从大到小，Z-A）。

示例： ORDER BY salary DESC, last_name ASC; (先按工资降序，工资相同按名字升序)

第 4 节：单行函数与聚合函数 (Functions)


这一节介绍如何处理数据（转换大小写、计算日期）和汇总数据（求和、平均）。

文本函数 (String Functions): 23. LOWER * 解释： 将文本转换为小写。 * 示例： SELECT LOWER(last_name) FROM employees; 
24. UPPER * 解释： 将文本转换为大写。 * 示例： SELECT UPPER(last_name) FROM employees; 
25. REPLACE * 解释： 替换字符串中的指定内容。 * 示例： SELECT REPLACE(job_id, 'PROG', 'PROGRAMMER') FROM employees; 
26. SUBSTRING * 解释： 截取字符串。参数：(列名, 开始位置, 长度)。 * 示例： SELECT SUBSTRING(first_name, 1, 3) FROM employees; (取前3个字母) 
27. LEFT / RIGHT * 解释： 从左边或右边截取指定数量的字符。 * 示例： SELECT LEFT(last_name, 2) FROM employees;

数学函数 (Numeric Functions): 
28. ROUND * 解释： 四舍五入到指定的小数位数。 * 示例： SELECT ROUND(45.926, 2); -> 45.93 
29. CEILING * 解释： 向上取整（取比当前数大的最小整数）。 * 示例： SELECT CEILING(45.2); -> 46 
30. FLOOR * 解释： 向下取整（取比当前数小的最大整数）。 * 示例： SELECT FLOOR(45.9); -> 45

日期函数 (Date Functions): 
31. GETDATE() * 解释： 获取当前的系统日期和时间。 * 示例： SELECT GETDATE(); 
32. DAY / MONTH / YEAR * 解释： 从日期中提取“日”、“月”或“年”。 * 示例： SELECT YEAR(hire_date) FROM employees; 
33. DATENAME * 解释： 获取日期部分的名称（如 'Friday', 'June'）。 * 示例： SELECT DATENAME(weekday, GETDATE()); 
34. DATEADD * 解释： 给日期加上一段时间。 * 示例： SELECT DATEADD(day, 7, hire_date); (加7天) 
35. DATEDIFF * 解释： 计算两个日期之间的差值。 * 示例： SELECT DATEDIFF(year, hire_date, GETDATE()); (计算工龄) 
36. FORMAT * 解释： 格式化日期显示（通常用于特定区域格式）。 * 示例： SELECT FORMAT(hire_date, 'd', 'nl-NL');

聚合函数 (Group Functions): 注意：这些函数通常忽略 NULL 值。 
37. MIN / MAX * 解释： 返回最小值 / 最大值（可用于数字、文本、日期）。 * 示例： SELECT MAX(salary) FROM employees; 
38. SUM * 解释： 计算数值列的总和。 * 示例： SELECT SUM(salary) FROM employees; 
39. AVG * 解释： 计算数值列的平均值。 * 示例： SELECT AVG(salary) FROM employees; 
40. COUNT * 解释： 计数。 * COUNT(*): 统计所有行，包括 NULL。 * COUNT(列名): 统计该列非 NULL 的行数。 * 示例： SELECT COUNT(*) FROM employees;

第 5 节：数据类型、转换与逻辑 (Advanced Logic)


这一节涉及更高级的数据处理，特别是如何处理 NULL 和条件逻辑。

数据类型 (Data Types)

解释：

Numeric: INT (整数), DECIMAL/FLOAT (小数).

String: CHAR (定长), VARCHAR (变长).

Date: DATE, DATETIME.

CAST

解释： 显式转换数据类型（ANSI 标准）。

示例： SELECT CAST(salary AS INTEGER) FROM employees;

CONVERT

解释： 显式转换数据类型（MSSQL 特有，功能更强，常用于日期格式化）。

示例： SELECT CONVERT(DATE, hire_date) FROM employees;

ISNULL

解释： 如果值为 NULL，则用指定的值替换它。

示例： SELECT ISNULL(commission_pct, 0) FROM employees; (把没提成的 NULL 变成 0)

COALESCE

解释： 返回参数列表中的第一个非 NULL 值。比 ISNULL 更灵活。

示例： SELECT COALESCE(commission_pct, manager_id, 0) FROM employees;

CASE

解释： SQL 中的 IF-THEN-ELSE 逻辑。

示例：

SQL

SELECT last_name,
CASE
    WHEN salary > 20000 THEN '高薪'
    WHEN salary > 10000 THEN '中等'
    ELSE '普通'
END AS salary_level
FROM employees;
数据库设计 (Database Design)


这一节关于 DDL (数据定义语言) 和 DML (数据操作语言)。

CREATE DATABASE

解释： 创建一个新的数据库容器。

示例： CREATE DATABASE Myschool;

CREATE TABLE

解释： 创建新表，定义列、数据类型和约束（如 PRIMARY KEY）。

示例：

SQL

CREATE TABLE Docent (
    Code CHAR(5) PRIMARY KEY,
    Achternaam NVARCHAR(50) NOT NULL
);
INSERT INTO

解释： 向表中插入新数据行。

示例： INSERT INTO Docent (Code, Achternaam) VALUES ('RSK01', 'Roesink');

第 6 节：连接 (Joins)


这一节是 SQL 的核心难点：如何同时查询多张表。

CROSS JOIN (交叉连接)

解释： 生成笛卡尔积（左表每一行配对右表每一行）。

示例： SELECT * FROM employees CROSS JOIN departments;

INNER JOIN (内连接)

解释： 最常用的连接。只返回两个表中匹配的行。

示例：

SQL

SELECT e.last_name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;
LEFT (OUTER) JOIN (左连接)

解释： 返回左表的所有行。如果右表没有匹配，右边的列显示 NULL。

示例： FROM employees e LEFT JOIN departments d ... (即使员工没有部门也显示员工)

RIGHT (OUTER) JOIN (右连接)

解释： 返回右表的所有行。如果左表没有匹配，左边的列显示 NULL。

示例： FROM employees e RIGHT JOIN departments d ... (即使部门没有员工也显示部门)

FULL (OUTER) JOIN (全连接)

解释： 结合左连接和右连接，只要任意一边有数据就显示。

示例： FROM employees e FULL JOIN departments d ...

SELF JOIN (自连接)

解释： 表与自己连接。常用于处理层级关系（如员工和他的经理都在同一张表）。需使用不同的别名。

示例：

SQL

SELECT w.last_name AS 员工, m.last_name AS 经理
FROM employees w
JOIN employees m ON w.manager_id = m.employee_id;
第 7 节：子查询 (Subqueries)


这一节关于“查询中的查询”。

单行子查询

解释： 子查询只返回一个值。配合 =, >, < 使用。

示例： WHERE salary > (SELECT AVG(salary) FROM employees); (工资高于平均值)

多行子查询 (IN)

解释： 子查询返回一个列表。配合 IN 使用。

示例： WHERE department_id IN (SELECT department_id FROM departments WHERE location_id = 1700);

EXISTS / NOT EXISTS

解释： 检查子查询是否返回至少一行数据。通常用于性能优化或复杂逻辑。

示例：

SQL

SELECT * FROM departments d
WHERE EXISTS (SELECT * FROM employees e WHERE e.department_id = d.department_id);
第 8 节：分组与筛选 (Grouping)


这一节关于如何生成报表式的数据汇总。

GROUP BY

解释： 将结果集按一列或多列进行分组。通常配合聚合函数（SUM, COUNT等）使用。

规则： SELECT 中未包含在聚合函数里的列，必须出现在 GROUP BY 中。

示例：

SQL

SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id;
HAVING

解释： 用于过滤分组后的数据（聚合结果）。

区别： WHERE 过滤原始行（分组前），HAVING 过滤组（分组后）。

示例：

SQL

SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 8000; -- 过滤平均工资大于8000的部门
