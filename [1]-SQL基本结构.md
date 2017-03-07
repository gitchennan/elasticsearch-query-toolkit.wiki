比起我们熟悉的SQL结构在`sql2dsl`中有所改变，我们先大概浏览下下面的几种SQL查询结构，
有些查询语法读者可能还不是很明白，先暂时不用在意，后面的章节会一一解释。

-----------------------

### Bool查询结构
在ES中我们可以通过`BoolQuery`在`filter`中设置查询条件来达到`bool`过滤的效果，所谓`bool`过滤是指
查询条件执行的结果只能是`true`或者`false`，不存在中间状态，对应于SQL中`WHERE`条件一样，如下面的
SQL查询：

```bash
SELECT * FROM index.order 
WHERE price > 100 AND status='SUCCESS'

{
  "from" : 0,
  "size" : 15,
  "query" : {
    "bool" : {
      "filter" : {
        "bool" : {
          "must" : [ {
            "range" : {
              "price" : {
                "from" : 100,
                "to" : null,
                "include_lower" : false,
                "include_upper" : true
              }
            }
          }, {
            "term" : {
              "status" : "SUCCESS"
            }
          } ]
        }
      }
    }
  }
}

```
**如你所看见的，通过WHERE指定的查询条件会被放到`BoolQuery`的`filter`部分**。

在ES中我们可以通过一些全文检索的API来实现模糊匹配，在SQL里新增了一个关键字`QUERY`
专门来支持这种全文检索查询。这里的`QUERY`是和`WHERE`是同级的，不同的点是`QUERY`中
指定的查询条件会被放到`BoolQuery`的`must clause`中，而`WHERE`中指定的条件则放到
filter中。如下面的SQL查询

### Query查询结构
```bash
SELECT * FROM index.order 
QUERY match(productName, '鞋', 'boost:2.0f') AND prefix(productCode, '9527')

{
  "from" : 0,
  "size" : 15,
  "query" : {
    "bool" : {
      "must" : [ {
        "match" : {
          "productName" : {
            "query" : "Ь",
            "type" : "boolean",
            "boost" : 2.0
          }
        }
      }, {
        "prefix" : {
          "productCode" : "9527"
        }
      } ]
    }
  }
}
```
**当然，也可以把一些全文检索的条件放到`WHERE`条件中，这样的话该条件将仅作为过滤条件，不会参与文档打分**
**注意：`QUERY`关键字的用法需要放到`WHERE`的前面**

下面是`QUERY`和`WHERE`的组合查询，注意生成的DSL中,`QUERY`指定的条件都放到`BoolQuery`的`must clause`中
而`WHERE`指定的条件都放到`filter`中。

### Bool和Query查询组合
```bash
SELECT * FROM index.order 
QUERY wildcard(productName, '*鞋')
WHERE price > 100 AND prefix(productCode, '9527')

{
  "from" : 0,
  "size" : 15,
  "query" : {
    "bool" : {
      "must" : {
        "wildcard" : {
          "productName" : "*Ь"
        }
      },
      "filter" : {
        "bool" : {
          "must" : [ {
            "range" : {
              "price" : {
                "from" : 100,
                "to" : null,
                "include_lower" : false,
                "include_upper" : true
              }
            }
          }, {
            "prefix" : {
              "productCode" : "9527"
            }
          } ]
        }
      }
    }
  }
}
```

### Routing值指定
在ES中对于按照Routing值存储的文档，也需要在查询的时候指定Routing值，在SQL中可以通过下面的方式指定
```bash
SELECT * FROM index.order WHERE price > 1000 ROUTING BY 'CQ','SH'
```
**上面的查询，如果订单按照城市简拼作为Routing值存储的话，这个查询将会被路由到包含 重庆(CQ)和上海(SH)的索引分片上**
