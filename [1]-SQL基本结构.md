比起我们熟悉的SQL结构，在sql2dsl中新增和修改了一些结构。

```bash
SELECT * FROM index.order QUERY match(productName, '鞋', 'boost:2.0f') WHERE price > 100
```