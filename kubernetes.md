## Kubernetes
* Deployments
  get deployment status:  
    `kubectl get deployment api-dnas-geometry-stage -o json | jq '.status.availableReplicas'`
    
* Port forwarding pods
  forward localhost:9000 to pod:80  
  `kubectl --namespace kube-system get pods -l k8s-app=influxGrafana -o template --template="{{range.items}}{{.metadata.name}}{{end}}"  | xargs -I{} kubectl --namespace kube-system port-forward {} 9000:80`
  
    
