# DolphinDB DuckDB 插件

DolphinDB DuckDB 插件实现了 DolphinDB 与 DuckDB 之间的双向高速数据通道。它不仅支持将 DuckDB 的数据集或查询结果高效导入 DolphinDB，还支持将 DolphinDB 表数据高速写入 DuckDB 数据库。该插件具备自动数据类型转换、流式批量加载等特性，能够极大地提升跨系统数据交互的效率。


## 1. 在插件市场安装插件
### 1.1 版本要求
- DolphinDB Server 3.00.5 及更高版本。
- 目前支持 Windows x64、Linux x64。
### 1.2 安装步骤
1. 在 DolphinDB 客户端中使用 `listRemotePlugins` 命令查看插件仓库中的插件信息。
```
login("admin", "123456")
listRemotePlugins()
```

2. 使用 `installPlugin` 完成安装。
```
installPlugin("duckdb")
```
3. 使用 `loadPlugin` 加载插件。
```
loadPlugin("duckdb")
```

## 2. 用户接口

### duckdb::connect

**语法**

```
duckdb::connect(dbpath,[options])
```

**详情**

创建到 DuckDB 数据库的连接。

**参数**

**dbpath** 字符串，表示 DuckDB 数据库文件的路径。如果为空字符串 "" 或 ":memory:"，则创建一个临时的内存数据库。

**options** 字典（可选）。连接配置，例如 {read_only: true}。

**返回值**

返回 DuckDB 连接句柄，用于后续访问 DuckDB 数据库。

**示例**

```
conn = duckdb::connect("/path/to/database.duckdb")
// 或使用内存数据库
conn = duckdb::connect(":memory:")

// 只读模式连接
conn = duckdb::connect("D:/data/stock.db", {read_only: true})

// 限制内存和线程连接
conn = duckdb::connect("", {threads: "4", max_memory: "2GB"})
```
### duckdb::extractSchema

**语法**

```
duckdb::extractSchema(connection, queryOrTable)
```

**详情**

从 DuckDB 表或查询结果提取 schema（列名和类型）。

**参数**

**connection** 由 duckdb::connect 创建的连接句柄。

**queryOrTable** 字符串，表示表名或 SQL 查询语句。

**返回值**

返回包含两列的 DolphinDB 表：'name' 和 'type'。

**示例**

```
conn = duckdb::connect("")
// 场景 1：提取表结构
s1 = duckdb::extractSchema(conn, "my_table")

// 场景 2：提取复杂查询的结构
sql = "SELECT id, avg(price) as avg_p FROM read_parquet('data.parquet') GROUP BY id"
s2 = duckdb::extractSchema(conn, sql)

// 输出查看
print(s2)
/*
name    type
----    ----
id      INT
avg_p   DOUBLE
*/
```

### duckdb::query

**语法**

```
duckdb::query(connection, queryOrTable)
```

**详情**

从 DuckDB 表或查询结果加载数据到 DolphinDB。适用于中小数据量的交互式查询。

**参数**

**connection** 由 duckdb::connect 创建的连接句柄。

**queryOrTable** 字符串，表示表名或 SQL 查询语句。

**返回值**

返回 DolphinDB 表。

**示例**

```
// 用sql查询
t = duckdb::query(conn, "SELECT * FROM my_table")

// 用表名查询整个表
t = duckdb::query(conn, "my_table")
```
### duckdb::load

**语法**

```
duckdb::load(connection, queryOrTable, destTable, [batchSize], [transform])
```

**详情**

将查询结果追加到指定的 DolphinDB 内存表或已存在的分布式表中。
- 流式处理：该函数会自动分批读取数据，因此可以处理大于内存的外部数据集。
- 自动类型对齐：插件会自动识别 destTable 的列类型，并将 DuckDB 的数据在写入前自动转换为目标类型（如将 DuckDB 的 VARCHAR 自动转为 DolphinDB 的 SYMBOL）。
- 分布式支持：如果 destTable 是分布式表句柄，数据将直接写入 DFS，并自动触发分区事务。

**参数**

**connection** 由 duckdb::connect 创建的连接句柄。

**queryOrTable** 字符串，表示表名或 SQL 查询语句。

**destTable** 目标表对象（内存表或分布式表句柄）。

**batchSize** 整数（可选）。流式读取的批次大小，默认 65536。

**transform** 一元函数（可选）。在数据写入目标表前应用该函数进行转换。

**返回值**

返回值为成功写入的总行数（LONG）。

**示例**

```
// 用户根据业务需求，自由定义 TSDB、排序键等复杂参数
db = database("dfs://StockDB", VALUE, 2023.01.01..2023.12.31, engine='TSDB')
schema = table(1:0, `ts`sym`price, [NANOTIMESTAMP, SYMBOL, DOUBLE])
pt = db.createPartitionedTable(schema, "quotes", partitionColumns="ts", sortColumns=`sym`ts)

conn = duckdb::connect("")
// 只需要一行 load，无论是进内存表还是进 DFS 表，接口完全统一
duckdb::load(conn, "SELECT * FROM 'data.parquet'", pt)
```

### duckdb::execute

**语法**

```
duckdb::execute(connection, sql)
```

**详情**

执行不返回结果集的 SQL 语句。

**参数**

**connection** 由 duckdb::connect 创建的连接句柄。

**sql** 字符串。要执行的 SQL 语句。通常为 DDL（如 CREATE, DROP）或 DML（如 INSERT, UPDATE, DELETE）。

**返回值**

如果执行的是数据操作语句（DML），则返回受影响的行数。对于 DDL 语句，通常返回 0。

**示例**

```
conn = duckdb::connect("")
// 执行 DDL
duckdb::execute(conn, "CREATE TABLE test(i INT)") 

// 执行 DML 并获取写入行数
rows = duckdb::execute(conn, "INSERT INTO test VALUES (1), (2), (3)")
print("Rows inserted: " + rows) // 输出: Rows inserted: 3
```
### duckdb::showTables

**语法**

```
duckdb::showTables(connection)
```

**详情**

列出 DuckDB 数据库中的所有表。

**参数**

**connection** 由 duckdb::connect 创建的连接句柄。

**返回值**

返回包含表名的 DolphinDB 表。

**示例**

```
// 自动化同步所有 DuckDB 中的表到 DFS
conn = duckdb::connect("D:/data/source.db")
tables = duckdb::showTables(conn).name
for (table in tables) {
    print("Exporting table: " + table)
    dest = loadTable("dfs://myDB", table)
    duckdb::load(conn, table, dest) 
}
```

### duckdb::append

**语法**

```
duckdb::append(connection, tableData, tablename, [createTableIfNotExist])
```

**详情**

将 DolphinDB 表数据高速写入 DuckDB 数据库。
- 向量化写入：使用 DuckDB 专有的 Appender 接口，绕过了 SQL 解析层，在大数据量导入时性能极高。
- 自动建表：如果 createTableIfNotExist=true，插件会根据 DolphinDB 的列名和类型自动在 DuckDB 中执行建表语句。

**参数**

**connection** 连接句柄。

**tableData** DolphinDB 表。

**tablename** DuckDB 中的表名。

**createTableIfNotExist** 布尔值。若表不存在是否自动在 DuckDB 中创建。默认值为 true。

**返回值**

返回值为成功写入的行数（LONG）。

**示例**

```
conn = duckdb::connect("my_data.db")
// 准备测试表
t = table(1..1000 as id, take(`AAPL`MSFT`GOOG, 1000) as sym, rand(150.0, 1000) as price)
// 写入 DuckDB
rows = duckdb::append(conn, t, "trades", true)
print("Rows written: " + rows)
```

### duckdb::close

**语法**

```
duckdb::close(connection)
```

**详情**

手动关闭 DuckDB 数据库连接并释放相关内存。

注意 ：如果不手动调用此函数，当连接句柄变量在 DolphinDB 中超出作用域或被重新赋值时，插件会自动触发析构逻辑关闭连接。

**参数**

**connection** 由 duckdb::connect 创建的连接句柄。

**返回值**

无返回值。

**示例**

```
duckdb::close(conn)
```

## 3. 数据类型映射

| DuckDB 类型 | DolphinDB 类型 |
|------------|----------------|
| BOOLEAN | BOOL |
| TINYINT | CHAR |
| SMALLINT | SHORT |
| INTEGER | INT |
| BIGINT | LONG |
| UTINYINT | UCHAR |
| USMALLINT | USHORT |
| UINTEGER | UINT |
| UBIGINT | ULONG |
| FLOAT | FLOAT |
| DOUBLE | DOUBLE |
| VARCHAR | STRING / SYMBOL |
| DATE | DATE |
| TIME | TIME |
| TIMESTAMP | TIMESTAMP |
| TIMESTAMP_NS | NANOTIMESTAMP |
| INTERVAL | 不支持 |
| DECIMAL | DOUBLE（暂转为 Double，进阶可支持 Decimal） |
| BLOB / HUGEINT | 不支持 |

注意：从DuckDB的TIMESTAMP_NS转换到DolphinDB的NANOTIMESTAMP时，由于DuckDB 1.5.0版本的缺陷，会将纳秒部分截断到微秒精度。若要纳秒精度，建议转换成varchar，例如：
```
 duckdb::query(conn, "SELECT nts::VARCHAR FROM all_types")
```

## 4. 使用示例

### 4.1 高效导入 Parquet 到 DolphinDB 分布式表
```
// 1. 加载插件
loadPlugin("PluginDuckDB.txt")
conn = duckdb::connect("")

// 2. 准备 SQL
sql = "SELECT * FROM read_parquet('D:/data/stock_2023.parquet')"

// 3. 获取并微调 Schema
schema = duckdb::extractSchema(conn, sql)
update schema set type="SYMBOL" where name="Symbol" // 强制转换类型以优化存储


// 4. 创建分布式库并建表
db = database("dfs://StockDB", VALUE, 2023.01.01..2023.12.31)
pt = db.createPartitionedTable(schema, "quotes", partitionColumns="Date", sortColumns=`Symbol`Date)

// 自动类型对齐加载
duckdb::load(conn, sql, pt)
```
### 4.2 使用 Transform 进行预处理入库
```
// 定义转换函数：将 UTC 时间转为北京时间并过滤
def processData(t) {
    return select *, (Timestamp + 8*3600000) as BeijingTime from t where Volume > 0
}

dest = loadTable("dfs://StockDB", "quotes")
duckdb::load(conn, "SELECT * FROM read_csv('data.csv')", dest, 100000, processData)
```