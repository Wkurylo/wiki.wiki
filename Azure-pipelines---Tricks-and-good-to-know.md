# Publish Artifact and Download in same pipeline but within other stages ?

### 1. Very useful to print all env variables in on of tasks to understand the difference

`- task: PowerShell@2`<br>
  `displayName: "Print env"`<br>
  `inputs:`<br>
   `targetType: inline`<br>
   `script: 'Get-ChildItem Env: | Sort Name'`<br>

Output:
`...`
`BUILD_ARTIFACTSTAGINGDIRECTORY C:\Agents\ProjectName\Web\_work\41\a`
`...`

### 2. Publish Artifact to variable `Build.ArtifactStagingDirectory`

> artifact parameter is essential if u wish to download it later. Otherwise the file is being stored in random-name file.

`      - task: PublishPipelineArtifact@1`<br>
        `displayName: 'Publish Artifact'`<br>
        `inputs:`<br>
          `targetPath:  '$(Build.ArtifactStagingDirectory)\${{ parameters.SolutionName }}.zip'`<br>
          `artifact: exported`<br>

The file is going to be save in : C:\Agents\ProjectName\Web\_work\41\a\exported\SolutionName.zip

### 3. Download all files in another stage to work directory

Download from variable: `Build.SourcesDirectory C:\Agents\ProjectName\Web\_work\41\s`

`      - task: DownloadPipelineArtifact@2 `<br>
        `displayName: "Download artifact to current working directory"`<br>
        `inputs:`<br>
          `path: '$(Build.SourcesDirectory)'`<br>
          `artifactName: exported`<br>

### Check if file is available. If yes than process it as u wish.

`      - powershell: `<br>
          `ls -R`<br>
        `displayName: 'Show files and folders / sanity check'`<br>

### Docker images

#### Download image to local
`
docker run --rm -it -v ${pwd}:/opt/build -w /opt/build pathToImage/sub/python-sdk:3.10.5 bash
`
<br> **Now u can run commands locally for testing, example:**


`root@xxx:/opt/build# pip install flake8`
`root@xxx:/opt/build# flake8 . --verbose`

`flake8.checker            MainProcess    194 INFO     Checking 2 files`
`flake8.main.application   MainProcess    218 INFO     Finished running`
`flake8.main.application   MainProcess    218 INFO     Reporting errors`
`flake8.main.application   MainProcess    218 INFO     Found a total of 0 violations and reported 0`



