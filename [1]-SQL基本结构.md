比起我们熟悉的SQL结构，在sql2dsl中新增和修改了一些结构。

Bool查询结构
```bash
SELECT * FROM index.order 
WHERE price > 100 AND status='SUCCESS'
```

Query查询结构
```bash
SELECT * FROM index.order 
QUERY match(productName, '鞋', 'boost:2.0f') AND prefix(productCode, '9527')
```

Bool和Query查询组合
```bash
SELECT * FROM index.order 
QUERY wildcard(productName, '*鞋')
WHERE price > 100 AND prefix(productCode, '9527')
```