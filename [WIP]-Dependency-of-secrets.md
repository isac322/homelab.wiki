```mermaid
flowchart TB
    subgraph Kubernetes
        appsec(Secret) --> etcd[(etcd)] 

        appsec --> extsec(External-Secrets)
        extsec --> ociApiKey(Global Secret: API key to access OCI)  
    end

    subgraph OCI
        secsvc(Secret store)
    end

    extsec --> secsvc

    subgraph Example Provider
        exsvc(API Server)
    end

    subgraph Cloudflare
        cfsvc(API Server)
    end

    subgraph Terraform Cloud
        tfStorage[(Variables)]
        tf(Terraform)

        tf -- Fetch api key to access providers --> tfStorage
    end

    secsvc --> tf

    tf --> cfsvc
    tf -- Terraform automates generating app specific secrets --> exsvc
    tfStorage --User must provide required secrets--> user((User))
```