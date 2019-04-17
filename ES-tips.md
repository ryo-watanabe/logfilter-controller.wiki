### Delete records by query

````
curl -H "Content-type: application/json" http://es.111.111.111.111.nip.io:9200/kubernetes_cluster-2019.04.16/_delete_by_query -d '{"query":{"term":{"hostname":"cluster01m1"}}}'
````
