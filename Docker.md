## Running Docker container within Windows - from Ubuntu bash.

Error:<br>
`Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?`<br>
`docker: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?.`

1. Shut down Windows Docker<br>
2. Run in Bash `ps -ef | grep docker`<br>
Shall be:<br>
`root        49     9  0 10:36 pts/0    00:00:00 sudo dockerd`<br>
`root        55    49  0 10:36 pts/0    00:00:00 dockerd`<br>
`root        67    55  0 10:36 ?        00:00:01 containerd --config /var/run/docker/containerd/containerd.toml --log-level info`<br>
`wojtek    1699  1010  0 10:49 pts/5    00:00:00 grep --color=auto docker`<br>
3. logs: `cat ~/.dockerd.log`<br>
4. Most likely u r running WSL version 1 on Windows Update to version 2 <br>
* Open Powershell <br>
* `wsl.exe --shutdown` <br>
* `wsl.exe --list --all` <br>
* `wsl.exe --set-version Ubuntu-20.04 2` <br>
5. Open WSL and run VSCode in WSL <br>
* `gcl `- choose Repo <br>
* `gch `- choose Branch <br>
* If u need to COPY file from Host into WSL: `cp /mnt/c/Repos/......filename.sh .` <br>
* `code .` - Run VS Code within WSL <br>

## Run Docker and parse logs:

    # docker run --name systemContainer -e ENV_NAME="$ENVIRONMENT" -e RUN_TAGS="${ENVIRONMENT^^}" -e BASE_URL="https://$FQDN" $IMAGENAME
    # docker logs -f systemContainer | awk -e '/[✖]/ {system("echo "-1" > CypressFailed.txt")}'

    # if [ -f CypressFailed.txt ]; then
    #   ERROR=$(<CypressFailed.txt)
    #   echo "ERROR:"$ERROR
    #   if [ "$ERROR" = "-1" ]; then
    #     rm CypressFailed.txt
    #     echo "##vso[task.logissue type=warning]Cypress tests in docker failed"
    #     echo "##vso[task.complete result=SucceededWithIssues;]DONE"
    #   fi
    # fi

    # docker rm  --force systemContainer