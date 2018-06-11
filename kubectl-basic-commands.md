`kubectl get`
  * basic information
  * `k get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'`
    * **protip**: use `jq`

`kubectl describe`
  * detailed information