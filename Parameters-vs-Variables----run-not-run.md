## Variable defined on REPO level -> developer control

### REPO -> azure_pipelines.yaml

`trigger:`<br>
  `- master`<br>
  `- develop`<br>
  `- feature/*`<br>

`resources:`<br>
  `repositories:`<br>
    `- repository: "templates"`<br>
      `type: "git"`<br>
      `name: "Templates"`<br>
      `ref: refs/heads/feature/temp-code-coverage-dis`<br>

`extends:`<br>
  `template: "stages_template_1.yml@templates"`<br>
  `parameters:`<br>
    `parameter_1: 3.1`<br>
    **`runLineCoverageStep: false`**<br>

### stages_template_1.yml
`parameters:`<br>
`- name: runLineCoverageStep`<br>
  `type: boolean`<br>
  `default: true`<br>
`- name: buildJob`<br>
  `type: object`<br>
  `default: null`<br>
`stages:`<br>
  `- stage: Build`<br>
    `displayName: 'Build, apply quality gates, and run tests'`<br>
    `jobs:`<br>
    `- ${{ if not(parameters.buildJob) }}:`<br>
      `- template: stages_template_1-build.yml`<br>
        `parameters:`<br>
          `pool: ${{ parameters.pool }}`<br>
          `**runLineCoverageStep: ${{ parameters.runLineCoverageStep }}**`<br>
    `- ${{ if parameters.buildJob }}:`<br>
      `- ${{ parameters.buildJob }}`<br>
  `- stage: Dev`<br>
`...`<br>
  `- stage: Test`<br>
`...`<br>

### stages_template_1-build
`parameters:`<br>
**`- name: runLineCoverageStep`**<br>
  `type: boolean`<br>
  `default: true`<br>
`jobs:`<br>
  `- job: Build`<br>
    `pool: ${{ parameters.pool }}`<br>
    `variables:`<br>
      `- group: Nexus`<br>
      `- group: sonarqube`<br>
      `- group: BlackDuck`<br>
      `- name: sdkImageName`<br>
        `value: cr.isbank.is/dotnet-isb-sdk:${{ parameters.sdkImageVersion }}`<br>
    `steps:`<br>
      `- bash: |`<br>
          `echo ...`<br>
        `displayName: 'Name'`<br>
        **`condition: eq(${{ parameters.runLineCoverageStep }}, 'true')`**<br>
