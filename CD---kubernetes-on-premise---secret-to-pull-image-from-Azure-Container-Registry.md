**Prerequisite**
- CI pipeline connected to Azure Repos and deployed docker container to ACR
- specify secret name in K8s Pod definition

```
ImagePullSecrets:
        - name: example-name-wojtek
```
- namespace created on kubernetes-on-premises


**Requirements:**
- access to deployment server (kubernetes on premise server)
- Azure CLI(recommended)
- access to Azure Container Registry

**Used in this project:**

- deployment server: server-name / xxx.xxx.xxx.xxx
  - user: user-name
  - connection: ssh
- Azure Container Registry:
  - container registry: **acr-name**
  - repository: **repo-name-in-acr**
    - image to pull: **acr-name**.azurecr.io/**repo-name-in-acr**:**tag**


## **Login to ACR and check the credentials on PC**

`az acr login --name **acr-name**`
`az acr credential show --n **acr-name**`

**Example Output:**
<pre>
{
  "passwords": [
    {
      "name": "password",
      "value": "xxx"
    },
    {
      "name": "password2",
      "value": "xxx"
    }
  ],
  "username": "usrname-ACR"
}
</pre>
### **Login to kubernetes-on-premise server**
`ssh user-name@xxx.xxx.xxx.xxx`

Run following commands:


```
microk8s kubectl create secret docker-registry example-name-wojtek \
    --namespace ns-name \
    --docker-server=**acr-name**.azurecr.io \
    --docker-username=usrname-ACR\
    --docker-password=xxx

secret/example-name-wojtek created
```

Check if secret and Service Account exist in namespace:

`microk8s kubectl get secret -n ns-name`

**Example Output:**
|NAME|TYPE|DATA|AGE|
|--|--|--|--|
| default-token-xxxxx|kubernetes.io/service-account-token  |3| 44s|
| example-name-wojtek|kubernetes.io/dockerconfigjson  |1| 5s|


**3. Azure Pipelines / Releases**

- kubectl apply task:
 - Secrets tab
   - Type of secret: **dockerRegistry**
   - Docker registry service connection: **choose proper ACR**
   - Secret name: **example-name-wojtek**
   - Force update secret : **Yes**

