DNS server stores record in its database and answers domain name query using the database.

CoreDNS became the default DNS service for Kubernetes 1.13+ onwards.

`microk8s enable dns:1.1.1.1`

`microk8s kubectl -n kube-system edit configmap/coredns`
**Example output**

apiVersion: v1\
data:\
  Corefile: 
    ".:53 
        { \n    errors
          \n    health 
            {
              \n      lameduck 5s\n    
            }
          \n    ready
          \n
          \   log . 
            {
              \n      class error\n    
            }
          \n    kubernetes cluster.local in-addr.arpa ip6.arpa 
            {
              \n      pods insecure
              \n      fallthrough in-addr.arpa ip6.arpa
              \n    
            }
          \n
          \   prometheus :9153\n    forward . 1.1.1.1 \n    cache 30\n    loop\n
          \   reload
          \n    loadbalance
          \n
          }
          \n
     "
kind: ConfigMap
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {
        "apiVersion":"v1","data":
            {
              "Corefile":".:53 
                {
                  \n    errors
                  \n    health 
                      {
                        \n      lameduck 5s\n    
                      }
                  \n    ready
                  \n    log . 
                      {
                        \n      class error
                        \n    
                      }
                  \n    kubernetes cluster.local in-addr.arpa ip6.arpa 
                      {
                        \n      pods insecure
                        \n      fallthrough in-addr.arpa ip6.arpa
                        \n    
                      }
                  \n    prometheus :9153
                  \n    forward . 1.1.1.1 
                  \n    cache 30\n    loop
                  \n    reload
                  \n    loadbalance
                  \n
                }
                \n"
             },
            "kind":"ConfigMap",
            "metadata":
                {
                  "annotations":
                  {},
                  "labels":
                  {"addonmanager.kubernetes.io/mode":"EnsureExists","k8s-app":"kube-dns"},
                  "name":"coredns","namespace":"kube-system"}
                }
  creationTimestamp: "2022-04-08T07:52:45Z"
  labels:
    addonmanager.kubernetes.io/mode: EnsureExists
    k8s-app: kube-dns
  name: coredns
  namespace: kube-system
  resourceVersion: "5028310"
  selfLink: /api/v1/namespaces/kube-system/configmaps/coredns
  uid: d37a0062-002a-477c-9e80-d4ebf98a6ab5

`microk8s disable dns`