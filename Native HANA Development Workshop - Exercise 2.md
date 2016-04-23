## Native HANA Development Workshop: Exercise 2

[视频地址](https://www.youtube.com/watch?v=8jbuef7I70s)

Creating Database Objects via the Repository
In the past, database objects could only be created via SQL directly in the database catalog. However this meant they couldn't be transported via delivery units like all other repository objects. As part of HANA Native Development, we now have tools to create database objects via a repository representation which generates the catalog objects upon activation.

### 创建 Schema

1. Project Explorer > Exercises >> data >> New >> File
2. File name: WORKSHOPX_01.hdbschema

```
schema_name="WORKSHOPX_01";
```

3. 提交，Exercises 右键 Team > Commit
4. 激活，Exercises 右键 Team > Activate

### 检查 Schema 创建成功

Navigator >> WORKSHOPX_01

### 创建表结构

1. Project Explorer > Exercises >> data >> New >> File
2. File name: header.hdbtable

```
table.schemaName = "WORKSHOPX_01";
table.tableType = COLUMNSTORE;
table.description = "Workshop Order Header";
table.columns = [
  {name = "OrderId"; sqlType = NVARCHAR; nullable = false; length = 10; comment = "Order ID"; },
  {name = "CreatedBy"; sqlType = NVARCHAR; nullable = false; length = 10; comment = "Created By"; },
  {name = "CreatedAt"; sqlType = DATE; nullable = false; comment = "Created At - Date and Time"; },
  {name = "Currency"; sqlType = NVARCHAR; nullable = false; length = 5; comment = "Currency Code"; },
  {name = "GrossAmount"; sqlType = DECIMAL; nullable = false; precision = 15; scale = 2; defaultValue = "0"; comment = "Total Gross Amount"; }
];
table.primaryKey.pkcolumns = ["OrderId"];
```

3. File name: item.hdbtable

```
table.schemaName = "WORKSHOPX_01";
table.tableType = COLUMNSTORE;
table.description = "Workshop Order Item";
table.columns = [
  {name = "OrderId"; sqlType = NVARCHAR; nullable = false; length = 10; comment = "Order ID"; },
  {name = "OrderItem"; sqlType = NVARCHAR; nullable = false; length = 10; comment = "Order Item"; },
  {name = "ProductId"; sqlType = NVARCHAR; nullable = false; length = 10; comment = "Product ID"; },
  {name = "Quantity"; sqlType = DECIMAL; nullable = false; precision = 13; scale = 3; defaultValue = "0"; comment = "Quantity"; },
  {name = "QuantityUnit"; sqlType = NVARCHAR; nullable = false; length = 3; comment = "Quantity Unit"; },
  {name = "DeliveryDate"; sqlType = DATE; nullable = true; comment = "Scheduled Delivery Date"; }
];
table.primaryKey.pkcolumns = ["OrderId","OrderItem"];
```

4. 提交，Exercises 右键 Team > Commit
5. 激活，Exercises 右键 Team > Activate

### 检查表结构创建成功

Navigator >> WORKSHOPX_01

> 但是预览时, 会报没有权限错误

### 创建 Sequence

1. Project Explorer > Exercises >> data >> New >> File
2. File name: orderId.hdbsequence

```
schema = "WORKSHOPX_01";
start_with = 2000000000;
depends_on_table = "workshop.session<session id>.<group number>.data::header";
```

3. 修改为

```
schema = "WORKSHOPX_01";
start_with = 2000000000;
depends_on_table = "workshop.sessionx.01.data::header";
```

4. 提交，Exercises 右键 Team > Commit
5. 激活，Exercises 右键 Team > Activate
6. Sequence 的用法

```
INSERT INTO "WORKSHOPX_01"."workshop.sessionx_01.data::header"
VALUES "WORKSHOPX_01"."workshop.sessionx_01.data::orderId".NEXTVAL,
  'USER',
  '20121231',
  'USD',
  '12897.19');
```

### 创建 SQL 视图

1. Project Explorer > Exercises >> data >> New >> File
2. File name: ordersExt.hdbview
 
```
schema = "WORKSHOPX_01";
query = "select T0.\"OrderId\",
  T1.\"OrderItem\",
  T0.\"CreatedBy\",
  T0.\"CreatedAt\",
  T1.\"ProductId\",
  T1.\"Quantity\",
  T1.\"QuantityUnit\"
from \"WORKSHOPX_01\".\"workshop.sessionx.01.data::header\" T0
left outer join \"WORKSHOPX_01\".\"workshop.sessionx.01.data::item\" T1
on T0.\"OrderId\" = T1.\"OrderId\"
order by T0.\"OrderId\" ASC";
depends_on_table = ["workshop.sessionx.01.data::header","workshop.sessionx.01.data::item"];
```

3. 图形化创建 SQL 视图
