```bash
select id,status from index.order where status='SUCCESS'

{
  "from" : 0,
  "size" : 100,
  "query" : {
    "bool" : {
      "filter" : {
        "bool" : {
          "must" : {
            "term" : {
              "status" : "SUCCESS"
            }
          }
        }
      }
    }
  }
}
```