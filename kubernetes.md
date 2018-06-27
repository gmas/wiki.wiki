## Kubernetes
* Deployments
  get deployment status:  
    `kubectl get deployment api-dnas-geometry-stage -o json | jq '.status.availableReplicas'`
    
* Port forwarding pods
  forward localhost:9000 to pod:80  
  `kubectl --namespace kube-system get pods -l k8s-app=influxGrafana -o template --template="{{range.items}}{{.metadata.name}}{{end}}"  | xargs -I{} kubectl --namespace kube-system port-forward {} 9000:80`
  
    
### Get node info, output specific fields as custom object
```
 kubectl get no -o json | jq -r '.items[] | {name: .metadata.name, nodeInfo: .status.nodeInfo}'
{
  "name": "rock64",
  "nodeInfo": {
    "architecture": "arm64",
    "bootID": "a1167e5c-be34-415e-beb8-4399efb01279",
    "containerRuntimeVersion": "docker://17.12.1-ce",
    "kernelVersion": "4.4.114-rockchip-ayufan-193",
    "kubeProxyVersion": "v1.9.3",
    "kubeletVersion": "v1.9.3",
    "machineID": "578403da35fd4cdfa447333e7a04b58c",
    "operatingSystem": "linux",
    "osImage": "Ubuntu 16.04.3 LTS",
    "systemUUID": "578403da35fd4cdfa447333e7a04b58c"
  }
}
{
  "name": "rock64-node1",
  "nodeInfo": {
    "architecture": "arm64",
    "bootID": "9d6dc862-5b8a-4d67-81c5-406114272718",
    "containerRuntimeVersion": "docker://17.12.1-ce",
    "kernelVersion": "4.4.114-rockchip-ayufan-193",
    "kubeProxyVersion": "v1.9.3",
    "kubeletVersion": "v1.9.3",
    "machineID": "abc29225d5e64e07bd4b850f2c2564cf",
    "operatingSystem": "linux",
    "osImage": "Ubuntu 16.04.3 LTS",
    "systemUUID": "abc29225d5e64e07bd4b850f2c2564cf"
  }
}
```