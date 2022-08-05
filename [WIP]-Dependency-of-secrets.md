```mermaid
flowchart RL
    subgraph Kubernetes
        appsec(Secret) --> etcd[(etcd)] 

        direction LR
        appsec --> extsec(External-Secrets)
        extsec --> ociApiKey(Global Secret: API key to access OCI)  
    end

    subgraph OCI
        secsvc(Secret store)
    end

    extsec --> secsvc
```