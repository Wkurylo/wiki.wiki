**Requirements:**
- access to deployment server (kubernetes on premise server)

**Used in this project:**

- deployment server: host-name / xxx.xxx.xxx.xxx
  - user: userX
  - connection: ssh

## **Create Service Account on deployment-server and in Azure DevOps Project settings**

`ssh userX@xxx.xxx.xxx.xxx` <-> login to kubernetes-on-premise server

**1.  Deployment server (host-name / xxx.xxx.xxx.xxx)**

`microk8s kubectl create namespace **ns-name**`

Service Account is been provisioned while namespace creation. If another Service Account is required it can be add manually.

`microk8s kubectl get secret -n **ns-name**`

**Example Output:**
|NAME|TYPE|DATA|AGE|
|--|--|--|--|
| default-token-xxxxx|kubernetes.io/service-account-token  |3| 44s|

Get the secret in JSON

`microk8s kubectl get secret default-token-xxxxx -n **ns-name** -o json`

Get cluster server IP

`microk8s kubectl config view --minify -o 'jsonpath={.clusters[0].cluster.server}'`
**Example Output:**
https://127.0.0.1:11111

**2. Azure DevOps project site**

Navigate to Project settings (bottom left) / Service Connection
- New service connection
  - Type: **Kubernetes**
  - Authentication method: **Service Account**
    - Server **Url: https://127.0.0.1:11111 (result of : `microk8s kubectl config view --minify -o 'jsonpath={.clusters[0].cluster.server}'`**
    - Secret: **(result of `microk8s kubectl get secret default-token-xxxxx -n **ns-name** -o json`)**
    - Service connection name: **Your Name**
    - Security: **Yes for Grant access permission to all pipelines**
- Save

**3. Azure Pipelines / Releases**

- kubectl task:
  - Service connection type: **Kubernetes Service Connection**
  - Kubernetes service connection: **select one created in previous steep**
  - (recommended)Namespace: **ns-name**



