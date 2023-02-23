## 1. Check for npm configuration / where is looking for packages

`npm config list`<br>
`npm config ls -l | grep registry`

## 2. Setup npm registry to point any private registry (if required)

`npm cache clean –force`
`npm config set registry https://something.something.pl/repository/npm/`
`npm config set strict-ssl true`

## 3. Align package with package-lock.json

remove **node_modules** and **package-lock.json** and run `npm install --force` <br>
`npm show @sth/ur-client versions`

## Errors

Check for npm packages cached [cache](https://docs.npmjs.com/cli/v8/commands/npm-cache)<br>
Clean cache and re-run step in point 3

## 4. How to update repo to new Angular version:

* keep node_modules
* remove package-lock.json
* chcek for command on https://update.angular.io/ 
** (update 14 to 15) : ng update @angular/core@15 @angular/cli@15
** npm install
** ng build

## 5. Update of Node and NPM on Windows Azure agent 

Apparently Agent is agnostic to version on host it self. That is why updating npm or node on host will not force Agent to use nevest version.
Agent will use version it has in directory:

E:\BuildAgents\NameOfAgent\_work\_tool\node
-> here we have all versions possible to use

### How to install:
best is to install with pipeline. In this situation Agent will install in proper folder.
1. Classic Pipeline : add task "Node.js tool installer" and specify version to use -> this task will change Env Patch for user pipeline is running.
2. Add folder to location: E:\BuildAgents\NameOfAgent\ _work\ _tool\node\XX.Y.Z\x64\....

![image](https://user-images.githubusercontent.com/24981564/220874999-b48ae656-4bd4-4ee6-8804-cdaf9ea2679f.png)

![image](https://user-images.githubusercontent.com/24981564/220874888-89708983-6ffa-46ba-9c5b-807d0bfbc397.png)

**To verify version of npm. Run command "npm.cmd --version" in that location.**

### To use specific u can:
1. Remove folder with old one.**.. OR**
2. in Bash task within pipeline change Environment PATCH to E:\BuildAgents\NameOfAgent\ _work\ _tool\node\18.9.0\x64 **... OR**
3. If Classic Pipelines: add task "Node.js tool installer" and specify version to use -> this task will change Env Patch for user pipeline is running.