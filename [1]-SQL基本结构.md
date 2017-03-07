比起我们熟悉的SQL结构在sql2dsl中有所改变，我们先大概浏览下下面的几种SQL查询结构，
有些查询语法读者可能还不是很明白，先暂时不用在意，后面的章节会一一解释。

-----------------------

### Bool查询结构
```bash
SELECT * FROM index.order 
WHERE price > 100 AND status='SUCCESS'
```

### Query查询结构
```bash
SELECT * FROM index.order 
QUERY match(productName, '鞋', 'boost:2.0f') AND prefix(productCode, '9527')
```

### Bool和Query查询组合
```bash
SELECT * FROM index.order 
QUERY wildcard(productName, '*鞋')
WHERE price > 100 AND prefix(productCode, '9527')
```