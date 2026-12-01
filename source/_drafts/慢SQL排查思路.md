---
title: 慢SQL排查思路
date: 2026-11-30 17:25:44
tags:
---

慢 SQL 优化不能简单地理解为给 SQL 添加索引，而应该从 **问题定位 → 执行计划分析 → SQL 优化 → 索引优化 → 数据库及业务架构优化 → 效果验证** 这一完整链路入手。

下面以 MySQL 8.x + InnoDB 为例，从中高级 Java 后端开发的实际项目和面试角度进行介绍。

## 慢 SQL 的整体排查思路

发现接口响应慢或数据库异常->慢查询日志 / APM / 监控->定位具体 SQL 和执行参数->EXPLAIN / EXPLAIN ANALYZE->针对性优化->压测、指标对比、上线验证

首先需要明确，SQL 执行慢不一定是索引的问题，也可能是锁等待、磁盘 IO、数据库资源不足、执行计划变化，甚至是应用层数据库连接池的问题。

## 如何定位慢 SQL

### 开启 MySQL 慢查询日志

查看当前慢查询日志配置：

```sql
SHOW VARIABLES LIKE 'slow_query%';
SHOW VARIABLES LIKE 'long_query_time';
SHOW VARIABLES LIKE 'log_queries_not_using_indexes';
```

开启慢查询日志，将慢查询阈值设置为 500ms：

```sql
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 0.5;
```

注意，`long_query_time` 的全局修改主要对后续新建的连接生效，已有连接需要单独修改会话变量或重新建立连接。

慢查询日志中主要关注以下指标：

|指标|	含义|
|---|---|
|Query_time|	SQL 执行耗时|
|Lock_time|	获取锁的耗时|
|Rows_sent|	返回给客户端的行数|
|Rows_examined	|SQL 检查的行数|

例如：
```
Query_time: 3.256
Lock_time: 0.000
Rows_sent: 20
Rows_examined: 2000000
```

这个 SQL 检查了 200 万行数据，却只返回了 20 行数据，且记录的锁等待时间很短，那么应优先排查索引和执行计划。

可以使用以下工具对慢查询日志进行聚合分析：
- mysqldumpslow：MySQL 自带的慢查询分析工具。
- pt-query-digest：可以按照执行次数、总耗时、平均耗时等维度进行分析。

### 通过 Performance Schema 定位 SQL

除了慢查询日志，还可以通过 Performance Schema 统计 SQL 的整体执行情况。

```sql
SELECT
    DIGEST_TEXT,
    COUNT_STAR AS execute_count,
    ROUND(SUM_TIMER_WAIT / 1e12, 2) AS total_seconds,
    ROUND(AVG_TIMER_WAIT / 1e9, 2) AS avg_ms,
    SUM_ROWS_EXAMINED AS rows_examined
FROM performance_schema.events_statements_summary_by_digest
WHERE DIGEST_TEXT IS NOT NULL
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 20;
```

**优化时不仅要关注执行时间最长的 SQL，还要关注累计消耗资源最多的 SQL。**

假设存在以下三个 SQL：

[不同 SQL 的累计执行耗时](慢SQL排查思路/不同SQL的累计执行耗时.png)

虽然 SQL B 单次只需要 100ms，但是执行频率非常高，对数据库造成的累计压力反而可能是最大的。

### 应用层监控

在 Spring Boot 项目中，还可以结合以下工具定位慢 SQL：

|工具|	作用|
|---|---|
|Druid StatFilter|	SQL 执行次数、耗时、慢 SQL 统计|
|SkyWalking|	分布式调用链追踪、SQL 耗时分析|
|Arthas|	排查 Java 方法及 JDBC 调用耗时|
|Prometheus + Grafana	|数据库和连接池指标监控|
|MySQL Performance Schema|	数据库内部 SQL、锁、等待事件分析|

需要区分 SQL 本身执行慢，还是应用层获取数据库连接慢。

## 通过 EXPLAIN 分析执行计划

定位到具体 SQL 后，使用 `EXPLAIN` 查看执行计划。

```sql
EXPLAIN
SELECT *
FROM orders
WHERE user_id = 10001
  AND status = 1
ORDER BY create_time DESC
LIMIT 20;
```

### 重点关注的字段

|字段|	含义|	关注点|
|---|---|---|
|type	|数据访问方式	|是否全表扫描|
|possible_keys|	可能使用的索引|	是否存在合适索引|
|key	|实际使用的索引	|是否选择了预期索引|
|key_len|	使用的索引键长度|	联合索引使用情况|
|rows	|预计检查的行数	|扫描范围是否过大|
|filtered|	预计过滤后保留的百分比|	条件过滤能力|
|Extra|	额外执行信息	|排序、临时表、覆盖索引等|
|ref|	索引查找时使用的比较值|	JOIN 条件及索引匹配情况|

### type 字段

常见访问方式大致按照访问效率从高到低排列：

![访问效率从高到低排列](慢SQL排查思路/访问效率从高到低排列.png)

对于大表中的高频查询，一般希望达到 range、ref 或更合适的访问方式，但不能仅凭 type 判断 SQL 的性能。

### Extra 字段

|Extra|	含义|	优化方向|
|---|---|---|
|Using index|	使用覆盖索引|	通常不需要额外回表|
|Using index condition	|使用索引下推 ICP|	减少不必要的回表|
|Using where|	需要进一步进行条件过滤|	检查过滤条件和索引|
|Using filesort	|需要额外排序	|考虑使用索引提供有序数据|
|Using temporary|	使用内部临时表|	检查 GROUP BY、DISTINCT 等|
|Using join buffer	|使用连接缓冲相关策略	|检查 JOIN 条件和执行计划|

注意，`Using filesort` 不一定发生磁盘排序，`Using temporary` 也不一定使用磁盘临时表，它们都不代表 SQL 必然存在性能问题。

### 使用 EXPLAIN ANALYZE
MySQL 8.0.18 开始支持：

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE user_id = 10001
  AND status = 1;
```

与普通 EXPLAIN 的区别：

|对比项|	EXPLAIN	|EXPLAIN ANALYZE|
|---|---|---|
|是否实际执行 SQL	|通常不执行完整查询|	是|
|行数|	预估行数|	实际行数及预估行数|
|耗时|	主要是成本估算|	实际执行耗时|
|循环次数|	不提供实际次数|	提供|
|适用场景	|初步分析	|深入定位瓶颈|

通过它可以定位到底是索引扫描慢、JOIN 慢，还是排序、聚合慢。如果预估行数和实际行数相差很大，还需要考虑统计信息不准确的问题。生产环境执行 EXPLAIN ANALYZE 需要谨慎，因为它会实际执行查询。

## 索引层面的优化

索引优化是慢 SQL 优化中最常见、通常也是收益比较明显的手段。

### 为查询条件建立合适的索引

优化前：

```sql
SELECT *
FROM orders
WHERE user_id = 10001;
```

如果 `user_id` 没有索引，那么可能需要进行全表扫描。

```sql
CREATE INDEX idx_user_id ON orders(user_id);
```

建立索引后，通过 B+ 树快速定位满足条件的数据。

### 使用联合索引

假设电商系统中存在以下高频查询：

```sql
SELECT *
FROM orders
WHERE user_id = 10001
  AND status = 1
ORDER BY create_time DESC
LIMIT 20;
```

可以建立联合索引：

```sql
CREATE INDEX idx_user_status_time
ON orders(user_id, status, create_time);
```

这样可以同时实现条件过滤和排序优化。联合索引的字段顺序需要综合考虑：
- 最左前缀原则。
- 等值查询和范围查询。
- ORDER BY、GROUP BY 的需求。
- 字段的区分度和数据分布。
- 索引能否被多个高频 SQL 复用。

并不是区分度最高的字段就一定要放在联合索引的第一位。

### 使用覆盖索引，减少回表

假设已经建立索引：
```sql
CREATE INDEX idx_user_status_time
ON orders(user_id, status, create_time);
```

优化前：
```sql
SELECT *
FROM orders
WHERE user_id = 10001
  AND status = 1;
```

优化后：
```sql
SELECT id, user_id, status, create_time
FROM orders
WHERE user_id = 10001
  AND status = 1;
```

覆盖索引可以减少额外的 B+ 树访问和随机 IO，但也不能为了覆盖查询而盲目将大量字段添加到索引中。

### 避免索引失效或利用不充分

|常见问题|	不推荐的写法|	优化后的写法|
|---|---|---|
|对索引字段使用函数|	DATE(create_time) = '2026-11-27'|	使用时间范围查询|
|对索引字段进行运算|	amount + 10 = 100|	amount = 90|
|隐式类型转换|	字符串字段 phone = 13800138000|	phone = '13800138000'|
|前导模糊查询|	name LIKE '%abc'	|业务允许时使用 LIKE 'abc%'|
|违反最左前缀原则|	索引 (a,b,c)，只查询 b	|根据查询场景调整索引|
|OR 部分字段缺少索引	|a = 1 OR b = 2	|完善索引或考虑等价改写|
|查询范围过大|	查询大部分表数据|	缩小查询范围|

### 索引存在，但是优化器没有选择

常见原因包括：索引区分度低、查询返回的数据量过大、回表成本过高、统计信息不准确，以及存在成本更低的其他执行计划。

可以通过强制索引进行对比测试：
```sql
SELECT *
FROM orders FORCE INDEX (idx_user_id)
WHERE user_id = 10001;
```
## SQL 写法层面的优化

### 深度分页优化

这是实际项目中非常常见的慢 SQL 问题。

优化前：

```sql
SELECT *
FROM orders
ORDER BY id
LIMIT 1000000, 20;
```

数据库需要读取前面大量数据并丢弃，最终只返回 20 条记录。

![普通深度分页](慢SQL排查思路/普通深度分页.png)

#### 方案一：游标分页
```sql
SELECT *
FROM orders
WHERE id > #{lastId}
ORDER BY id
LIMIT 20;
```

适用于移动端下拉加载、订单列表、设备列表等不需要随机跳页的场景。

#### 方案二：延迟关联

如果业务必须支持随机跳页，可以先通过覆盖索引获取主键，再查询完整数据。

```sql
SELECT o.*
FROM orders o
INNER JOIN (
    SELECT id
    FROM orders
    WHERE status = 1
    ORDER BY id
    LIMIT 1000000, 20
) t ON o.id = t.id
ORDER BY o.id;
```
配合联合索引：

```sql
CREATE INDEX idx_status_id
ON orders(status, id);
```

延迟关联可以减少大量无效回表，但无法消除大 OFFSET 带来的索引扫描开销。

### JOIN 查询优化
例如：
```sql
SELECT o.id, u.username
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.status = 1;
```

优化重点：

|优化方向|	说明|
|---|---|
|JOIN 字段建立合适索引|	降低关联查找成本|
|JOIN 字段类型保持一致	|避免隐式类型转换|
|尽早过滤数据|	减少参与 JOIN 的记录数量|
|减少不必要的 JOIN	|避免无意义的关联|
|检查连接顺序|	避免产生过大的中间结果|
|检查实际执行次数|	使用 EXPLAIN ANALYZE 查看 loops|

### 优化 ORDER BY

```sql
SELECT *
FROM orders
WHERE user_id = 10001
ORDER BY create_time DESC
LIMIT 20;
```

建立联合索引：

```sql
CREATE INDEX idx_user_time
ON orders(user_id, create_time);
```

利用索引的有序性，尽可能避免额外排序。

### 优化 GROUP BY 和 COUNT

例如统计某个用户不同状态的订单数量：

```sql
SELECT status, COUNT(*)
FROM orders
WHERE user_id = 10001
GROUP BY status;
```

可以建立：

```sql
CREATE INDEX idx_user_status
ON orders(user_id, status);
```

如果是千万级数据量，并且业务需要频繁进行全量统计，即使使用索引也可能比较慢。

此时可以考虑预聚合统计表、Redis 计数、增量统计、离线统计或者 ClickHouse 等 OLAP 数据库。

### 解决 N+1 查询问题

Java 业务代码中经常出现这种问题。

优化前：
```java
List<Order> orders = orderMapper.selectList();

for (Order order : orders) {
    User user = userMapper.selectById(order.getUserId());
    order.setUsername(user.getUsername());
}
```

如果有 1000 条订单，就需要执行 1001 次 SQL。

优化后：
```java
List<Order> orders = orderMapper.selectList();

Set<Long> userIds = orders.stream()
        .map(Order::getUserId)
        .collect(Collectors.toSet());

if (!userIds.isEmpty()) {
    Map<Long, User> userMap = userMapper.selectBatchIds(userIds)
            .stream()
            .collect(Collectors.toMap(User::getId, u -> u));

    for (Order order : orders) {
        User user = userMap.get(order.getUserId());
        if (user != null) {
            order.setUsername(user.getUsername());
        }
    }
}
```

将 1001 次 SQL 减少为 2 次 SQL（不考虑超大集合分批）。当数据量较大时，应进行分批查询，避免产生过长的 IN 条件。

## 锁和事务层面的优化

有些 SQL 的执行计划非常好，甚至通过主键查询只需要访问一行数据，但实际执行仍然非常慢。

此时就需要考虑锁等待问题。

### 排查锁等待

```sql
SHOW FULL PROCESSLIST;
```

```sql
SELECT * FROM sys.innodb_lock_waits;
```

```sql
SELECT * FROM information_schema.innodb_trx;
```

```sql
SHOW ENGINE INNODB STATUS;
```

### 缩短事务执行时间

例如以下 Java 代码：

```java
@Transactional
public void createOrder(Order order) {
    orderMapper.insert(order);

    inventoryMapper.deduct(order.getSkuId());

    // 远程接口调用，可能耗时数秒
    remoteService.notify(order);

    logMapper.insertLog(order);
}
```

在远程接口执行期间，数据库事务没有提交，相关锁可能一直被持有。

![事务持锁时间对比](慢SQL排查思路/事务持锁时间对比.png)

对于允许最终一致性的业务，可以通过本地消息表、Outbox、事务消息等方式，将耗时操作移出数据库事务。

其他优化措施包括减小批量更新的事务规模、按照固定顺序获取锁、为 UPDATE 和 DELETE 的条件建立索引、避免长事务，以及在满足业务一致性的前提下选择合适的事务隔离级别。

## 数据库资源层面的优化

