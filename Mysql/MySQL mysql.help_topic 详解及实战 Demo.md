# **MySQL mysql.help_topic 详解及实战 Demo**

## **一、mysql.help_topic 简介**

`mysql.help_topic` 是 MySQL 自带的一张系统表，位于 `mysql` 系统数据库中，主要用于存储 MySQL 内置帮助文档。

其中包含 SQL 语法、内置函数、数据类型、操作符等相关帮助信息，例如：

- `SELECT`、`INSERT`、`UPDATE`、`DELETE`
- `CREATE TABLE`、`ALTER TABLE`
- `CONCAT`、`SUBSTRING`、`REPLACE`
- `DATE_ADD`、`DATE_FORMAT`
- `JSON_EXTRACT`、`JSON_ARRAY`
- `JOIN`、`GROUP BY`、`ORDER BY`

除了查询帮助文档，开发人员经常利用 `mysql.help_topic` 实现一些特殊的 SQL 操作，例如生成连续数字、字符串拆分、生成日期序列、行转列或列转行等。

不过，**生成序列并不是这张表的设计用途，而是利用其现有数据实现的技巧。**

## **二、MySQL 帮助系统组成**

MySQL 内置帮助系统主要由以下四张系统表组成：

| 系统表                | 作用                           |
| --------------------- | ------------------------------ |
| `mysql.help_topic`    | 存储具体帮助主题及文档         |
| `mysql.help_category` | 存储帮助主题分类               |
| `mysql.help_keyword`  | 存储帮助关键词                 |
| `mysql.help_relation` | 存储关键词与帮助主题的关联关系 |

MySQL 帮助系统逻辑关系图

## **三、mysql.help_topic 表结构**

### **3.1 查看表结构**

```
DESC mysql.help_topic;
```

或者：

```
SHOW CREATE TABLE mysql.help_topic;
```

主要字段如下：

| 字段               | 数据类型          | 说明              |
| ------------------ | ----------------- | ----------------- |
| `help_topic_id`    | INT UNSIGNED      | 帮助主题 ID，主键 |
| `name`             | CHAR(64)          | 帮助主题名称      |
| `help_category_id` | SMALLINT UNSIGNED | 所属帮助分类 ID   |
| `description`      | TEXT              | 详细帮助说明      |
| `example`          | TEXT              | 使用示例          |
| `url`              | TEXT              | 相关文档地址      |

具体表结构、存储引擎及数据内容可能因 MySQL 版本而异。

### **3.2 查看表中的数据**

```
SELECT *
FROM mysql.help_topic
LIMIT 10;
```

只查看主题 ID 和名称：

```
SELECT
    help_topic_id,
    name
FROM mysql.help_topic
ORDER BY help_topic_id
LIMIT 10;
```

## **四、mysql.help_topic 的基本使用**

### **4.1 查询指定函数的帮助文档**

例如，查询 `SUBSTRING_INDEX` 函数的使用说明：

```
SELECT
    name,
    description,
    example,
    url
FROM mysql.help_topic
WHERE name = 'SUBSTRING_INDEX';
```

### **4.2 模糊查询帮助主题**

查询与 JSON 相关的函数：

```
SELECT
    help_topic_id,
    name,
    url
FROM mysql.help_topic
WHERE name LIKE 'JSON%'
ORDER BY name;
```

查询与日期相关的函数：

```
SELECT name, description
FROM mysql.help_topic
WHERE name LIKE 'DATE%';
```

### **4.3 查询帮助主题及所属分类**

```
SELECT
    t.help_topic_id,
    t.name AS topic_name,
    c.name AS category_name,
    t.description
FROM mysql.help_topic t
INNER JOIN mysql.help_category c
    ON t.help_category_id = c.help_category_id
WHERE t.name = 'CONCAT';
```

### **4.4 统计每个分类的帮助主题数量**

```
SELECT
    c.name AS category_name,
    COUNT(t.help_topic_id) AS topic_count
FROM mysql.help_category c
LEFT JOIN mysql.help_topic t
    ON c.help_category_id = t.help_category_id
GROUP BY c.help_category_id, c.name
ORDER BY topic_count DESC;
```

### **4.5 使用 HELP 命令**

实际上，MySQL 提供了 `HELP` 命令，其服务端数据来源就是这些帮助系统表。

```
-- 查看帮助文档目录
HELP 'contents';

-- 查看数据类型
HELP 'data types';

-- 查看字符串函数
HELP 'String Functions';

-- 查看指定函数
HELP 'CONCAT';

-- 查看建表语法
HELP 'CREATE TABLE';

-- 模糊匹配
HELP 'JSON%';
```

在服务器无法访问互联网时，可以通过这种方式查询 MySQL 内置帮助文档。

## **五、实战 Demo 1：生成连续数字序列**

这是 `mysql.help_topic` 在实际开发中比较常见的用法。

### **5.1 生成 0～9**

```
SELECT help_topic_id AS num
FROM mysql.help_topic
WHERE help_topic_id < 10
ORDER BY help_topic_id;
```

假设系统表中的 ID 从 0 开始且连续，执行结果如下：

```
+-----+
| num |
+-----+
|   0 |
|   1 |
|   2 |
|   3 |
|   4 |
|   5 |
|   6 |
|   7 |
|   8 |
|   9 |
+-----+
```

### **5.2 生成 1～100**

```
SELECT help_topic_id + 1 AS num
FROM mysql.help_topic
WHERE help_topic_id < 100
ORDER BY help_topic_id;
```

### **5.3 生成指定范围的数字**

生成 100～109：

```
SELECT help_topic_id + 100 AS num
FROM mysql.help_topic
WHERE help_topic_id < 10
ORDER BY help_topic_id;
```

### **5.4 使用 CROSS JOIN 扩大数字范围**

如果需要生成 0～9999：

```
SELECT
    a.help_topic_id * 100
    + b.help_topic_id AS num
FROM mysql.help_topic a
CROSS JOIN mysql.help_topic b
WHERE a.help_topic_id < 100
  AND b.help_topic_id < 100
ORDER BY num;
```

原理：

| a.help_topic_id | b.help_topic_id | num  |
| --------------- | --------------- | ---- |
| 0               | 0               | 0    |
| 0               | 1               | 1    |
| 0               | 99              | 99   |
| 1               | 0               | 100  |
| 1               | 1               | 101  |
| 99              | 99              | 9999 |

前提仍然是系统表中存在完整的 0～99 ID。

### **5.5 MySQL 8.0 使用 ROW_NUMBER 避免 ID 不连续**

```
SELECT
    ROW_NUMBER() OVER (
        ORDER BY help_topic_id
    ) - 1 AS num
FROM mysql.help_topic
LIMIT 100;
```

这样生成的行号不依赖原始 ID 是否连续，但仍然受系统表总行数限制。

## **六、实战 Demo 2：字符串拆分（单行转多行）**

这是 `mysql.help_topic` 非常经典的一种应用场景，尤其是在 MySQL 5.6、5.7 中。

假设有一个字符串：

```
Java,C#,Go,Python,Rust
```

希望将其拆分为：

| language |
| -------- |
| Java     |
| C#       |
| Go       |
| Python   |
| Rust     |

### **6.1 完整 SQL**

```
SET @str = 'Java,C#,Go,Python,Rust';

SELECT
    SUBSTRING_INDEX(
        SUBSTRING_INDEX(
            @str,
            ',',
            help_topic_id + 1
        ),
        ',',
        -1
    ) AS language
FROM mysql.help_topic
WHERE help_topic_id <
      LENGTH(@str)
      - LENGTH(REPLACE(@str, ',', ''))
      + 1
ORDER BY help_topic_id;
```

### **6.2 原理分析**

第一步：计算字符串元素数量。

```
SELECT
    LENGTH(@str)
    - LENGTH(REPLACE(@str, ',', ''))
    + 1 AS total;
```

计算逻辑：

```
原始字符串长度 - 删除逗号后的长度 = 逗号数量

逗号数量 + 1 = 元素数量
```

第二步：生成对应的数字序列。

```
SELECT help_topic_id
FROM mysql.help_topic
WHERE help_topic_id < 5;
```

得到：

```
0
1
2
3
4
```

第三步：通过两次 `SUBSTRING_INDEX` 提取指定位置的元素。

## **七、实战 Demo 3：拆分数据库表中的多个字段值**

### **7.1 创建测试数据库和数据表**

```
CREATE DATABASE IF NOT EXISTS help_topic_demo;

USE help_topic_demo;

CREATE TABLE sys_user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL,
    roles VARCHAR(255)
);
```

插入测试数据：

```
INSERT INTO sys_user (username, roles)
VALUES
    ('张三', 'admin,user,editor'),
    ('李四', 'user,editor'),
    ('王五', 'admin'),
    ('赵六', NULL),
    ('孙七', '');
```

原始数据：

| id  | username | roles             |
| --- | -------- | ----------------- |
| 1   | 张三     | admin,user,editor |
| 2   | 李四     | user,editor       |
| 3   | 王五     | admin             |
| 4   | 赵六     | NULL              |
| 5   | 孙七     | 空字符串          |

### **7.2 将 roles 字段拆分为多行**

```
SELECT
    u.id,
    u.username,
    SUBSTRING_INDEX(
        SUBSTRING_INDEX(
            u.roles,
            ',',
            h.help_topic_id + 1
        ),
        ',',
        -1
    ) AS role_name
FROM sys_user u
INNER JOIN mysql.help_topic h
    ON h.help_topic_id <
       CHAR_LENGTH(u.roles)
       - CHAR_LENGTH(REPLACE(u.roles, ',', ''))
       + 1
WHERE u.roles IS NOT NULL
  AND u.roles <> ''
ORDER BY u.id, h.help_topic_id;
```

执行结果：

| id  | username | role_name |
| --- | -------- | --------- |
| 1   | 张三     | admin     |
| 1   | 张三     | user      |
| 1   | 张三     | editor    |
| 2   | 李四     | user      |
| 2   | 李四     | editor    |
| 3   | 王五     | admin     |

### **7.3 JOIN 的执行原理**

每条用户记录分别与数字序列匹配：

- 张三：匹配 ID 为 0、1、2 的记录。
- 李四：匹配 ID 为 0、1 的记录。
- 王五：匹配 ID 为 0 的记录。

然后通过 `SUBSTRING_INDEX` 提取对应位置的角色。

### **7.4 将拆分后的数据保存到关联表**

在实际 RBAC 权限管理系统中，用户和角色通常应该使用多对多关联表，而不是通过逗号拼接存储。

可以利用前面的 SQL 完成历史数据迁移。

```
CREATE TABLE sys_user_role (
    user_id INT NOT NULL,
    role_name VARCHAR(50) NOT NULL,
    PRIMARY KEY (user_id, role_name)
);
```

执行迁移：

```
INSERT INTO sys_user_role (user_id, role_name)
SELECT DISTINCT
    u.id,
    TRIM(
        SUBSTRING_INDEX(
            SUBSTRING_INDEX(
                u.roles,
                ',',
                h.help_topic_id + 1
            ),
            ',',
            -1
        )
    )
FROM sys_user u
INNER JOIN mysql.help_topic h
    ON h.help_topic_id <
       CHAR_LENGTH(u.roles)
       - CHAR_LENGTH(REPLACE(u.roles, ',', ''))
       + 1
WHERE u.roles IS NOT NULL
  AND u.roles <> '';
```

查看迁移结果：

```
SELECT *
FROM sys_user_role
ORDER BY user_id, role_name;
```

这里为了方便演示使用 `role_name`，正式 RBAC 系统通常应使用 `user_id` 和 `role_id` 建立关联，并提前验证空角色、角色名称长度及非法角色等数据。

## **八、实战 Demo 4：生成连续日期**

在统计报表、考勤管理、工资计算、ERP 订单统计等业务中，经常需要生成一段连续的日期。

### **8.1 生成指定月份的所有日期**

```
SET @start_date = '2026-12-01';
SET @end_date = '2026-12-31';

SELECT
    DATE_ADD(
        CAST(@start_date AS DATE),
        INTERVAL help_topic_id DAY
    ) AS date_value
FROM mysql.help_topic
WHERE help_topic_id <=
      DATEDIFF(@end_date, @start_date)
ORDER BY help_topic_id;
```

执行结果：

```
2026-12-01
2026-12-02
2026-12-03
2026-12-04
...
2026-12-30
2026-12-31
```

### **8.2 自动生成当前月份的所有日期**

```
SELECT
    DATE_ADD(
        CAST(
            DATE_FORMAT(CURDATE(), '%Y-%m-01')
            AS DATE
        ),
        INTERVAL help_topic_id DAY
    ) AS date_value
FROM mysql.help_topic
WHERE help_topic_id < DAY(LAST_DAY(CURDATE()))
ORDER BY help_topic_id;
```

### **8.3 生成指定年份的所有日期**

```
SET @start_date = '2026-01-01';
SET @end_date = '2026-12-31';

SELECT
    DATE_ADD(
        CAST(@start_date AS DATE),
        INTERVAL help_topic_id DAY
    ) AS date_value
FROM mysql.help_topic
WHERE help_topic_id <=
      DATEDIFF(@end_date, @start_date)
ORDER BY help_topic_id;
```

前提是 `help_topic_id` 包含所需的完整数字范围。

### **8.4 生成连续月份**

```
SELECT
    DATE_FORMAT(
        DATE_ADD(
            '2026-01-01',
            INTERVAL help_topic_id MONTH
        ),
        '%Y-%m'
    ) AS month_value
FROM mysql.help_topic
WHERE help_topic_id < 12
ORDER BY help_topic_id;
```

执行结果：

```
2026-01
2026-02
2026-03
...
2026-12
```

### **8.5 生成一天内的24个小时**

```
SELECT
    DATE_ADD(
        '2026-12-01 00:00:00',
        INTERVAL help_topic_id HOUR
    ) AS hour_value
FROM mysql.help_topic
WHERE help_topic_id < 24
ORDER BY help_topic_id;
```

类似地，还可以使用 `MINUTE`、`SECOND`、`WEEK`、`YEAR` 等时间单位。

## **九、实战 Demo 5：订单统计报表补全缺失日期**

这是一个非常有实用价值的业务场景。

例如，ERP 系统需要展示最近7天的订单销售金额，但是其中某几天没有订单。如果直接对订单表进行 `GROUP BY`，没有订单的日期就不会出现在统计结果中。

### **9.1 创建测试表**

```
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_no VARCHAR(50) NOT NULL,
    amount DECIMAL(12, 2) NOT NULL,
    created_at DATETIME NOT NULL,
    INDEX idx_created_at (created_at)
);
```

插入测试数据：

```
INSERT INTO orders
    (order_no, amount, created_at)
VALUES
    ('ORD001', 100, '2026-12-01 10:00:00'),
    ('ORD002', 200, '2026-12-01 11:00:00'),
    ('ORD003', 500, '2026-12-03 14:00:00'),
    ('ORD004', 300, '2026-12-05 09:00:00'),
    ('ORD005', 400, '2026-12-05 11:00:00'),
    ('ORD006', 800, '2026-12-07 10:00:00');
```

### **9.2 普通统计方式**

```
SELECT
    DATE(created_at) AS order_date,
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount
FROM orders
GROUP BY DATE(created_at)
ORDER BY order_date;
```

结果：

| order_date | order_count | total_amount |
| ---------- | ----------- | ------------ |
| 2026-12-01 | 2           | 300          |
| 2026-12-03 | 1           | 500          |
| 2026-12-05 | 2           | 700          |
| 2026-12-07 | 1           | 800          |

缺少了 12月2日、4日、6日的数据。

### **9.3 使用 mysql.help_topic 补全日期**

```
SET @start_date = '2026-12-01';
SET @end_date = '2026-12-07';

SELECT
    d.date_value AS order_date,
    COALESCE(o.order_count, 0) AS order_count,
    COALESCE(o.total_amount, 0) AS total_amount
FROM (
    SELECT
        DATE_ADD(
            CAST(@start_date AS DATE),
            INTERVAL help_topic_id DAY
        ) AS date_value
    FROM mysql.help_topic
    WHERE help_topic_id <=
          DATEDIFF(@end_date, @start_date)
) d
LEFT JOIN (
    SELECT
        DATE(created_at) AS order_date,
        COUNT(*) AS order_count,
        SUM(amount) AS total_amount
    FROM orders
    WHERE created_at >= @start_date
      AND created_at <
          DATE_ADD(@end_date, INTERVAL 1 DAY)
    GROUP BY DATE(created_at)
) o ON d.date_value = o.order_date
ORDER BY d.date_value;
```

最终结果：

| order_date | order_count | total_amount |
| ---------- | ----------- | ------------ |
| 2026-12-01 | 2           | 300          |
| 2026-12-02 | 0           | 0            |
| 2026-12-03 | 1           | 500          |
| 2026-12-04 | 0           | 0            |
| 2026-12-05 | 2           | 700          |
| 2026-12-06 | 0           | 0            |
| 2026-12-07 | 1           | 800          |

## **十、实战 Demo 6：拆分 JSON 数组**

在 MySQL 5.7 中，可以结合 `mysql.help_topic` 和 JSON 函数，将 JSON 数组拆分成多行。

```
SET @json = '[
    {"id": 1, "name": "Java"},
    {"id": 2, "name": "C#"},
    {"id": 3, "name": "Go"}
]';
```

### **10.1 提取 JSON 数组元素**

```
SELECT
    help_topic_id AS array_index,
    JSON_EXTRACT(
        @json,
        CONCAT('$[', help_topic_id, ']')
    ) AS json_object
FROM mysql.help_topic
WHERE help_topic_id < JSON_LENGTH(@json)
ORDER BY help_topic_id;
```

执行结果：

| array_index | json_object              |
| ----------- | ------------------------ |
| 0           | `{"id":1,"name":"Java"}` |
| 1           | `{"id":2,"name":"C#"}`   |
| 2           | `{"id":3,"name":"Go"}`   |

### **10.2 提取 JSON 对象属性**

```
SELECT
    JSON_EXTRACT(
        @json,
        CONCAT('$[', help_topic_id, '].id')
    ) AS id,
    JSON_UNQUOTE(
        JSON_EXTRACT(
            @json,
            CONCAT('$[', help_topic_id, '].name')
        )
    ) AS name
FROM mysql.help_topic
WHERE help_topic_id < JSON_LENGTH(@json)
ORDER BY help_topic_id;
```

执行结果：

| id  | name |
| --- | ---- |
| 1   | Java |
| 2   | C#   |
| 3   | Go   |

### **10.3 使用 MySQL 8.0 的 JSON_TABLE 替代**

MySQL 8.0 可以直接使用 `JSON_TABLE`，不再需要依赖系统表。

```
SELECT j.id, j.name
FROM JSON_TABLE(
    @json,
    '$[*]' COLUMNS (
        id INT PATH '$.id',
        name VARCHAR(50) PATH '$.name'
    )
) AS j;
```

这种写法更加直观，也更适合在新项目中使用。

## **十一、实战 Demo 7：批量生成测试数据**

在开发过程中，可以利用 `mysql.help_topic` 快速生成测试数据。

### **11.1 创建测试表**

```
CREATE TABLE test_user (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50),
    age INT,
    created_at DATETIME
);
```

### **11.2 批量生成100条测试数据**

```
INSERT INTO test_user
    (username, age, created_at)
SELECT
    CONCAT('user_', help_topic_id + 1),
    FLOOR(18 + RAND() * 43),
    NOW()
FROM mysql.help_topic
WHERE help_topic_id < 100;
```

### **11.3 批量生成10000条测试数据**

```
INSERT INTO test_user
    (username, age, created_at)
SELECT
    CONCAT(
        'test_',
        a.help_topic_id * 100
        + b.help_topic_id + 1
    ),
    FLOOR(18 + RAND() * 43),
    DATE_SUB(
        NOW(),
        INTERVAL FLOOR(RAND() * 365) DAY
    )
FROM mysql.help_topic a
CROSS JOIN mysql.help_topic b
WHERE a.help_topic_id < 100
  AND b.help_topic_id < 100;
```

在 ID 完整的情况下，可以一次插入10000条测试数据，用于测试：

- 分页查询性能。
- 数据库索引性能。
- EF Core、Dapper、LinqToDB 等 ORM 的查询性能。
- 批量更新、批量删除性能。
- 数据库并发查询性能。

## **十二、实战 Demo 8：将时间区间拆分成每天的数据**

例如，员工请假系统中存储的是开始日期和结束日期，但统计时需要拆分成每天的请假记录。

### **12.1 创建测试表**

```
CREATE TABLE employee_leave (
    id INT PRIMARY KEY AUTO_INCREMENT,
    employee_name VARCHAR(50),
    start_date DATE NOT NULL,
    end_date DATE NOT NULL
);
```

```
INSERT INTO employee_leave
    (employee_name, start_date, end_date)
VALUES
    ('张三', '2026-12-01', '2026-12-03'),
    ('李四', '2026-12-05', '2026-12-07'),
    ('王五', '2026-12-08', '2026-12-08');
```

### **12.2 拆分日期区间**

```
SELECT
    e.id,
    e.employee_name,
    DATE_ADD(
        e.start_date,
        INTERVAL h.help_topic_id DAY
    ) AS leave_date
FROM employee_leave e
INNER JOIN mysql.help_topic h
    ON h.help_topic_id <=
       DATEDIFF(e.end_date, e.start_date)
ORDER BY e.id, leave_date;
```

执行结果：

| id  | employee_name | leave_date |
| --- | ------------- | ---------- |
| 1   | 张三          | 2026-12-01 |
| 1   | 张三          | 2026-12-02 |
| 1   | 张三          | 2026-12-03 |
| 2   | 李四          | 2026-12-05 |
| 2   | 李四          | 2026-12-06 |
| 2   | 李四          | 2026-12-07 |
| 3   | 王五          | 2026-12-08 |

这种方式也可以用于合同有效期、项目工期、设备使用周期、工资计算周期、员工考勤等场景。如果涉及工作日，还需要结合节假日和调休配置表进行筛选。

## **十三、mysql.help_topic 的缺点和注意事项**

虽然这种方式非常方便，但并不建议在生产环境中大量依赖它。

### **13.1 数据量有限**

例如：

```
SELECT COUNT(*)
FROM mysql.help_topic;
```

假设当前数据库只有700条记录，那么直接利用该表最多只能生成700行，而不能任意生成数字序列。

### **13.2 ID 不保证连续**

如果 ID 为：

```
0, 1, 2, 4, 5, 6
```

那么字符串拆分时可能丢失第4个元素，生成日期时可能缺少某一天。

这类问题不会一定产生 SQL 异常，却可能造成业务数据错误。

### **13.3 数据库账号权限问题**

业务数据库账号可能没有访问 `mysql` 系统数据库的权限。

尤其是在云数据库 RDS、权限隔离严格的生产环境中，可能出现：

```
ERROR 1142 (42000):
SELECT command denied to user
for table 'help_topic'
```

不建议仅仅为了生成数字序列，就给业务账号开放整个 `mysql` 系统数据库的查询权限。

### **13.5 性能问题**

如果业务表有100万条数据，而每条数据都需要拆分成10条数据，那么结果集可能达到1000万条。

再加上：

- `SUBSTRING_INDEX`
- `REPLACE`
- `CHAR_LENGTH`
- `JSON_EXTRACT`

等函数调用，可能产生较大的 CPU 和内存开销。

需要结合实际数据量，通过 `EXPLAIN` 或 MySQL 8.0.18+ 的 `EXPLAIN ANALYZE` 分析执行计划。

## **十四、更好的替代方案**

考虑到 MySQL 5.6、5.7 和 8.0 的版本差异，可以采用不同方案。

### **14.1 方案一：自定义数字序列表（Numbers Table）**

**推荐用于需要兼容 MySQL 5.6、5.7、8.0 的生产项目。**

创建数字辅助表：

```
CREATE TABLE sys_numbers (
    n INT UNSIGNED NOT NULL,
    PRIMARY KEY (n)
) ENGINE = InnoDB;
```

创建一个0～9的临时辅助表：

```
CREATE TEMPORARY TABLE tmp_digits (
    n INT PRIMARY KEY
);

INSERT INTO tmp_digits (n)
VALUES
    (0), (1), (2), (3), (4),
    (5), (6), (7), (8), (9);
```

注意：旧版本 MySQL 中同一临时表在一条查询内多次引用可能出现 `Can't reopen table` 错误，因此这里改用派生表与逐步扩展的方式。

```
INSERT INTO sys_numbers (n)
SELECT n FROM tmp_digits;
```

扩展到0～99：

```
INSERT INTO sys_numbers (n)
SELECT a.n + b.n * 10
FROM sys_numbers a
CROSS JOIN tmp_digits b
WHERE a.n < 10
  AND b.n > 0;
```

扩展到0～999：

```
INSERT INTO sys_numbers (n)
SELECT a.n + b.n * 100
FROM sys_numbers a
CROSS JOIN tmp_digits b
WHERE a.n < 100
  AND b.n > 0;
```

扩展到0～9999：

```
INSERT INTO sys_numbers (n)
SELECT a.n + b.n * 1000
FROM sys_numbers a
CROSS JOIN tmp_digits b
WHERE a.n < 1000
  AND b.n > 0;
```

```
DROP TEMPORARY TABLE tmp_digits;
```

验证数据：

```
SELECT
    COUNT(*) AS total,
    MIN(n) AS min_num,
    MAX(n) AS max_num
FROM sys_numbers;
```

预期结果：

| total | min_num | max_num |
| ----- | ------- | ------- |
| 10000 | 0       | 9999    |

之后就可以将原来的：

```
SELECT help_topic_id
FROM mysql.help_topic
WHERE help_topic_id < 100;
```

替换成：

```
SELECT n
FROM sys_numbers
WHERE n < 100
ORDER BY n;
```

生成日期：

```
SELECT
    DATE_ADD('2026-01-01', INTERVAL n DAY)
        AS date_value
FROM sys_numbers
WHERE n < 365
ORDER BY n;
```

这种方式具有数据可控、主键索引明确、不依赖系统表、跨版本兼容等优势。

### **14.2 方案二：递归 CTE（MySQL 8.0+）**

MySQL 8.0 支持 `WITH RECURSIVE`。

生成1～100：

```
WITH RECURSIVE numbers AS (
    SELECT 1 AS n

    UNION ALL

    SELECT n + 1
    FROM numbers
    WHERE n < 100
)
SELECT n
FROM numbers
ORDER BY n;
```

执行原理：

生成连续日期：

```
WITH RECURSIVE dates AS (
    SELECT CAST('2026-12-01' AS DATE) AS d

    UNION ALL

    SELECT DATE_ADD(d, INTERVAL 1 DAY)
    FROM dates
    WHERE d < '2026-12-31'
)
SELECT d
FROM dates
ORDER BY d;
```

MySQL 默认递归深度限制通常为1000，可以查看：

```
SHOW VARIABLES LIKE 'cte_max_recursion_depth';
```

根据需要调整当前会话：

```
SET SESSION cte_max_recursion_depth = 10000;
```

大量数字序列的生成不一定适合递归 CTE，应结合性能测试选择方案。

### **14.3 方案三：JSON_TABLE（MySQL 8.0.4+）**

对于字符串拆分，可以先构造合法的 JSON 数组，再通过 `JSON_TABLE` 拆分。

```
SET @str = 'Java,C#,Go,Python,Rust';

SELECT j.language
FROM JSON_TABLE(
    CONCAT(
        '[',
        REPLACE(JSON_QUOTE(@str), ',', '","'),
        ']'
    ),
    '$[*]' COLUMNS (
        language VARCHAR(100) PATH '$'
    )
) AS j;
```

执行结果：

```
Java
C#
Go
Python
Rust
```

这里使用 `JSON_QUOTE` 处理原始字符串中的引号、反斜杠等字符。

该示例适用于简单的逗号分隔字符串，不适用于包含带引号字段、转义分隔符等复杂规则的标准 CSV 数据。

### **14.4 方案四：日期维度表（Calendar Table）**

对于 ERP、BI、财务、考勤、数据仓库等系统，建议创建专门的日期维度表。

```
CREATE TABLE dim_date (
    date_value DATE PRIMARY KEY,
    year_num INT,
    quarter_num INT,
    month_num INT,
    day_num INT,
    weekday_num INT,
    is_weekend TINYINT,
    is_holiday TINYINT DEFAULT 0,
    is_workday TINYINT
);
```

结合前面创建的 `sys_numbers` 表：

```
INSERT INTO dim_date (
    date_value,
    year_num,
    quarter_num,
    month_num,
    day_num,
    weekday_num,
    is_weekend,
    is_workday
)
SELECT
    d,
    YEAR(d),
    QUARTER(d),
    MONTH(d),
    DAY(d),
    WEEKDAY(d) + 1,
    IF(WEEKDAY(d) >= 5, 1, 0),
    IF(WEEKDAY(d) < 5, 1, 0)
FROM (
    SELECT
        DATE_ADD('2020-01-01', INTERVAL n DAY) AS d
    FROM sys_numbers
    WHERE n <= DATEDIFF('2030-12-31', '2020-01-01')
) t;
```

查询指定月份的工作日：

```
SELECT date_value
FROM dim_date
WHERE date_value BETWEEN '2026-12-01'
                     AND '2026-12-31'
  AND is_workday = 1;
```

这里仅初始化普通周末工作日规则，中国法定节假日及调休需要额外维护。

## **十六、不同业务场景的技术选型**

| 业务场景               | 推荐方案                        |
| ---------------------- | ------------------------------- |
| 临时生成少量数字       | `mysql.help_topic`              |
| MySQL 5.6 字符串拆分   | Numbers Table + SUBSTRING_INDEX |
| MySQL 5.7 字符串拆分   | Numbers Table + SUBSTRING_INDEX |
| MySQL 8.0 字符串拆分   | JSON_TABLE                      |
| JSON 数组拆分          | JSON_TABLE                      |
| 批量生成测试数据       | Numbers Table + CROSS JOIN      |
| 生成少量连续日期       | 递归 CTE                        |
| ERP 订单统计           | Calendar Table                  |
| 工资、考勤、节假日计算 | Calendar Table                  |
| 历史数据清洗及迁移     | Numbers Table / JSON_TABLE      |
| 跨 MySQL 版本兼容      | Numbers Table                   |

## **十七、官方参考资料**

- [MySQL System Schema](https://dev.mysql.com/doc/refman/8.0/en/system-schema.html?utm_source=chatgpt.com)
- [MySQL Server-Side Help Support](https://dev.mysql.com/doc/refman/8.0/en/server-side-help-support.html?utm_source=chatgpt.com)
- [MySQL HELP Statement](https://dev.mysql.com/doc/refman/8.0/en/help.html?utm_source=chatgpt.com)
- [MySQL String Functions](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html?utm_source=chatgpt.com)
- [MySQL WITH / CTE](https://dev.mysql.com/doc/refman/8.0/en/with.html?utm_source=chatgpt.com)
- [MySQL JSON_TABLE](https://dev.mysql.com/doc/refman/8.0/en/json-table-functions.html?utm_source=chatgpt.com)