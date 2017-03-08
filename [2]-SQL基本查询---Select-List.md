在SQL查询中可以在关键字`SELECT`后指定查询需要返回字段，这里和SQL用法大同小异。

Root Doc里的字段
```bash
select id, status from index.order
```


Inner Doc/Nested Doc 里的字段
```bash
select products.name from index.order
```