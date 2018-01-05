Suggestors:
  http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-suggesters-completion.html

http://www.elasticsearch.org/blog/elasticsearch-1-2-adding-context-suggestions/

## Debugging Unassigned shards
Get details about storage stage
```
curl -s  'https://elasticsearch.url/_cluster/allocation/explain'
```
Get details about individual shards
```
 curl -s 'https://elasticsearch.url/_cat/shards?h=index,shard,prirep,state,unassigned.reason' 
```
