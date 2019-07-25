#### Many-to-many operations
Many-to-one and one-to-many matchings refer to the case where each vector element on the "one"-side can match with multiple elements on the "many"-side. This has to be explicitly requested using the group_left or group_right modifier, where left/right determines which vector has the higher cardinality.

```
<vector expr> <bin-op> ignoring(<label list>) group_left(<label list>) <vector expr>
<vector expr> <bin-op> ignoring(<label list>) group_right(<label list>) <vector expr>
<vector expr> <bin-op> on(<label list>) group_left(<label list>) <vector expr>
<vector expr> <bin-op> on(<label list>) group_right(<label list>) <vector expr>

api_status_counter{action="status",code="200",exported_job="kong-flight-v2",instance="localhost:9102",job="kong",processor="request"}	

api_counter{action="count",exported_job="kong-flight-v2",instance="localhost:9102",job="kong",processor="request"}	

api_status_counter{processor="request",exported_job="$api_name"} / on(exported_job) group_left api_counter{processor="request",exported_job="$api_name"}
```

#### Quantiles from histogram in Grafana
`histogram_quantile()` is based on the `le` label in the time-series. Here's how to add it based on a different label (dimension in this case)
```
histogram_quantile(
  0.95, 
  sum(
    label_join(
      rate(
        netdata_web_log_response_time_hist_total{instance=~".*bank.*", instance=~".*($bank).*", instance=~"$instance"}[$__interval]
      ), 
      "le", "", "dimension")) 
  by (le, instance) 
)
```