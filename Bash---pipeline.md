## Check if what was modified and if modified version exist on ACR

- bash: |
          set -e
          chartDirs=(charts/*/)
          repository="helm-hosted"
          # take changedFiles   "charts/sln/values.yml"
          # in the loop by charts folder, e.g. "charts/sln/"
          #   check if folder existst in changes
          # changedFiles=$(docker run --rm -v $(pwd):/root -v $(pwd):/xxx/alpine/git:1.0.33 -c http.extraheader="AUTHORIZATION: bearer $(System.AccessToken)"  diff --diff-filter=ACMR remotes/origin/master...$(Build.SourceVersion) --name-only)
          commitId="$(Build.SourceVersion)"
          changedFiles=$(git diff --diff-filter=ACMR remotes/origin/master...$commitId --name-only)
          for dir in "${chartDirs[@]}"
          do
            if echo $changedFiles | grep -q $dir; then 
              # take the line with the "name:""
              nameline=$(cat "${dir}Chart.yaml" | grep 'name:')
              # remove "name: " prefix to leave only pure name
              name=$(echo "${nameline/name: /}")
              # get version line and take only version by regex
              version=$(cat "${dir}Chart.yaml" | grep 'version:' | grep -oE '[0-9]+\.[0-9]+\.[0-9]+')
              url="https://xxx/service/rest/v1/search?repository=$repository&name=$name&version=$version"
              # query the result and if there are any items in the result - fail
              if (($(curl -s -X GET $url | jq '.items | length') > 0 ))
              then
                echo "##vso[task.logissue type=error] Package $name with the version $version already exists! Remember to increase the package version number before creating a PR."; 
                echo "##vso[task.complete result=Failed;]DONE"
              else
                echo "OK: version does not exist in nexus."
              fi
            else 
              echo "No changes in $dir"
            fi
          done
        condition: and(eq(variables['Build.Reason'], 'PullRequest'), eq(variables['System.PullRequest.TargetBranch'], 'refs/heads/master'))
        displayName: 'Check if charts exist on nexus'