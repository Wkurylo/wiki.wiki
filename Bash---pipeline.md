## Check if what was modified and if modified version exist on ACR

`- bash: |`<br>
          `set -e`<br>
          `chartDirs=(charts/*/)`<br>
          `repository="helm-hosted"`<br>
          `# take changedFiles   "charts/sln/values.yml"`<br>
          `# in the loop by charts folder, e.g. "charts/sln/"`<br>
          `#   check if folder existst in changes`<br>
          `# changedFiles=$(docker run --rm -v $(pwd):/root -v $(pwd):/xxx/alpine/git:1.0.33 -c http.extraheader="AUTHORIZATION: bearer <br>$(System.AccessToken)"  diff --diff-filter=ACMR remotes/origin/master...$(Build.SourceVersion) --name-only)`<br>
          `commitId="$(Build.SourceVersion)"`<br>
          `changedFiles=$(git diff --diff-filter=ACMR remotes/origin/master...$commitId --name-only)`<br>
          `for dir in "${chartDirs[@]}"`<br>
          `do`<br>
            `if echo $changedFiles | grep -q $dir; then `<br>
              `# take the line with the "name:""`<br>
              `nameline=$(cat "${dir}Chart.yaml" | grep 'name:')`<br>
              `# remove "name: " prefix to leave only pure name`<br>
              `name=$(echo "${nameline/name: /}")`<br>
              `# get version line and take only version by regex`<br>
              `version=$(cat "${dir}Chart.yaml" | grep 'version:' | grep -oE '[0-9]+\.[0-9]+\.[0-9]+')`<br>
              `url="https://xxx/service/rest/v1/search?repository=$repository&name=$name&version=$version"`<br>
              `# query the result and if there are any items in the result - fail`<br>
              `if (($(curl -s -X GET $url | jq '.items | length') > 0 ))`<br>
              `then`<br>
                `echo "##vso[task.logissue type=error] Package $name with the version $version already exists! Remember to increase the package version  number before creating a PR."; `<br>
                `echo "##vso[task.complete result=Failed;]DONE"`<br>
              `else`<br>
                `echo "OK: version does not exist in nexus."`<br>
              `fi`<br>
            `else `<br>
              `echo "No changes in $dir"`<br>
            `fi`<br>
          `done`<br>
        `condition: and(eq(variables['Build.Reason'], 'PullRequest'), eq(variables['System.PullRequest.TargetBranch'], 'refs/heads/master'))`<br>
        `displayName: 'Check if charts exist on nexus'`<br>


## version parser 
## nuget-template

`  - bash: |`<br>
      `export PACKAGES=$(find . -name \*.nupkg)`<br>
      `declare -a PACKAGEARR=($PACKAGES)`<br>
      `for pack in "${PACKAGEARR[@]}"`<br>
      `do`<br>
        `echo "Found nupkg file: $pack"`<br>
        `if [[ $pack == *"symbols"* ]]; then`<br>
          `echo "Symbols nuget, continue..."`<br>
        `else`<br>
          `# $pack example: ./src/Isb.Messaging.RabbitMQ/bin/Release/Isb.Messaging.RabbitMQ.1.6.3.nupkg`<br>
          `version=$(echo $pack |egrep -o '[0-9].*[0-9].*[0-9]')`<br>
          `# name="$(Build.Repository.Name)"`<br>
          `name="${{ parameters.packageName }}"`<br>
          `echo "Parse name: $name, version: $version"`<br>
          `echo "##vso[task.setvariable variable=PackageName]$name"`<br>
          `echo "##vso[task.setvariable variable=PackageVersion]$version"`<br>
          `# there should be only one nupkg file`<br>
          `break`<br>
        `fi`<br>
      `done`<br>
      `echo "Package name: $(PackageName), version: $(PackageVersion)."`<br>
    `displayName: 'Get package name and version'`<br>

## version parser 
## python-package-template

`  - bash: |`<br>
      `nameLine=$(cat setup.cfg | grep "^name = ")`<br>
      `# remove 'name = '`<br>
      `packageName="${nameLine/name = /}"`<br>
      `versionLine=$(cat setup.cfg | grep "^version = ")`<br>
      `packageVersion="${versionLine/version = /}"`<br>
      `echo "Package name: $packageName, version: $packageVersion."`<br>
      `echo "##vso[task.setvariable variable=PackageName]$packageName"`<br>
      `echo "##vso[task.setvariable variable=PackageVersion]$packageVersion"`<br>
    `displayName: 'Get package name and version'`<br>

## Cleanup with extra debug

`  - bash: |`<br>
      `set -ex`<br>
      `docker run --rm -v $(pwd):/opt/build -w /opt/build $(INTERMEDIATE_IMAGE) sh -c "rm -rf /opt/build/*"`<br>
      `pwd`<br>
      `ls -la`<br>
      `find . -user root`<br>
      `cat > cleanup.sh << EOF`<br>
      `set -x`<br>
      `ls -la`<br>
      `find . -user root`<br>
      `find . -user root | grep -v '^.$' | grep -v '^..$'`<br>
      `find . -user root | grep -v '^.$' | grep -v '^..$' | xargs rm -rf`<br>
      `ls -la`<br>
      `EOF`<br>
      `chmod +x cleanup.sh`<br>
      `docker run --rm -v $(pwd):/opt/build -w /opt/build $(INTERMEDIATE_IMAGE) sh cleanup.sh`<br>
      `# docker run --rm -v $(pwd):/opt/build -w /opt/build $(INTERMEDIATE_IMAGE) sh -c "ls -la"`<br>
      `# docker run --rm -v $(pwd):/opt/build -w /opt/build $(INTERMEDIATE_IMAGE) sh -c "find . -user root | grep -v '^.$' | grep -v '^..$'"`<br>
      `# docker run --rm -v $(pwd):/opt/build -w /opt/build $(INTERMEDIATE_IMAGE) sh -c "find . -user root | grep -v '^.$' | grep -v '^..$' | xargs rm -rf"`<br>
      `echo "runIntermediateBuild: $(runIntermediateBuild)"`<br>
      `if $runIntermediateBuild; then docker rmi $(INTERMEDIATE_IMAGE) -f ;else echo "No INTERMEDIATE_IMAGE" ;fi`<br>
    `displayName: 'Cleanup'`<br>
    `condition: always()`<br>