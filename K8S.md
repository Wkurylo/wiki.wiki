## Updates strategy

replicas: 2

Update Strategies:

### Recreate
terminates all the pods and replaces them with the new version.

### Rolling deployment (default)
replaces pods running the old version of the application with the new version, one by one, without downtime to the cluster.
-> MaxSurge: 25% (default)
-> MaxUnavailable: 25% (default) 

### Ramped slow rollout
rolls out replicas of the new version, while in parallel, shutting down old replicas.
-> MaxSurge: 1
-> MaxUnavailable: 0 

### Best-effort controlled rollout
specifies a “max unavailable” parameter which indicates what percentage of existing pods can be unavailable during the upgrade, enabling the rollout to happen much more quickly.
-> MaxSurge: 0
-> MaxUnavailable: 1


### Definition:
MaxSurge [% or numer] specifies the maximum number of pods the Deployment is allowed to create at one time. 
MaxUnavailable [% or numer] specifies the maximum number of pods that are allowed to be unavailable during the rollout
 
`spec:`<br>
  `replicas: {{ .Values.replicaCount }}` <br>
  `strategy:`<br>
    `type: RollingUpdate`<br>
      `rollingUpdate:`<br>
      `maxSurge: 0`<br>
      `maxUnavailable: 1 `<br>
  `selector: `<br>
  