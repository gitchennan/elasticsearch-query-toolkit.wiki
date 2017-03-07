Welcome to the elasticsearch-sql2dsl wiki!
====================================

elasticsearch-sql2dsl版本
-------------

sql2dsl version | ES version
-----------|-----------
master | 2.4.4
2.x    | 2.4.4
1.x    | 1.4.5

sql2dsl介绍
-------------

> `elasticsearch-sql2dsl`是一款能将SQL转换为ES的查询语言DSL的工具包，支持大部分ES查询语法，支持可变参数，提供编程接口。使我们更加方便的查询ES。

## Api使用示例

常规sql查询，不带参数
```java
String sql = "select * from index.order where status='SUCCESS' order by nvl(pride, 0) asc limit 0, 20";

ElasticSql2DslParser sql2DslParser = new ElasticSql2DslParser();
//解析SQL
ElasticSqlParseResult parseResult = sql2DslParser.parse(sql);

//生成DSL,可用于rest api调用
String dsl = parseResult.toDsl();

//toRequest方法接收一个clinet对象参数，用于生成SearchRequestBuilder
SearchRequestBuilder searchReq = parseResult.toRequest(esClient);

//执行查询
SearchResponse response = searchReq.execute().actionGet();
```
指定可变参数查询
```java
String sql = "select * from index.order where status=? order by nvl(pride, 0) asc limit ?, ?";

ElasticSql2DslParser sql2DslParser = new ElasticSql2DslParser();
//指定参数，解析SQL
ElasticSqlParseResult parseResult = sql2DslParser.parse(sql, new Object[]{"SUCCESS", 0, 20});

//生成DSL,可用于rest api调用
String dsl = parseResult.toDsl();

//toRequest方法接收一个clinet对象参数，用于生成SearchRequestBuilder
SearchRequestBuilder searchReq = parseResult.toRequest(esClient);

//执行查询
SearchResponse response = searchReq.execute().actionGet();
```

向WHERE条件解析时注册监听
```java
String sql = "select * from index.order where status='SUCCESS' and lastUpdateTime > '2017-01-02' order by nvl(pride, 0) asc limit 0, 20";

ElasticSql2DslParser sql2DslParser = new ElasticSql2DslParser();

//指定SQL解析监听器,解析SQL
ElasticSqlParseResult parseResult = sql2DslParser.parse(sql, new ParseActionListenerAdapter() {
    @Override
    public void onAtomConditionParse(ElasticSqlQueryField paramName, Object[] paramValues, SQLConditionOperator operator) {
        if(paramName.getQueryFieldType() == QueryFieldType.RootDocField && "lastUpdateTime".equals(paramName.getQueryFieldFullName())) {
            //这里是解析SQL中原子条件时的回调方法
            //某些按时间划分的索引,可在此解析出SQL中指定的时间范围,并重新设置需要查询的索引
        }
    }
});

//生成DSL,可用于rest api调用
String dsl = parseResult.toDsl();

//toRequest方法接收一个clinet对象参数，用于生成SearchRequestBuilder
SearchRequestBuilder searchReq = parseResult.toRequest(esClient);

//执行查询
SearchResponse response = searchReq.execute().actionGet();

```
使用routing by指定routing参数
```bash
String sql = "select * from index.order where status='SUCCESS' order by nvl(pride, 0) asc routing by 'A','B' limit 0, 20";

ElasticSql2DslParser sql2DslParser = new ElasticSql2DslParser();
//解析SQL，
ElasticSqlParseResult parseResult = sql2DslParser.parse(sql);

//toRequest方法会把指定的routing参数放到SearchRequest中
SearchRequestBuilder searchReq = parseResult.toRequest(esClient);
```


作者:  [@陈楠][1]
Email: 465360798@qq.com
