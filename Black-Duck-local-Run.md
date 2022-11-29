## Local with jar

### Build project - `npm install` in package.json loc , `mvn clean install`
### run BlackDuck scan localy base on downloaded version of `synopsys-detect-7.14.0.jar`

* Download : `bash <(curl -s -L https://detect.synopsys.com/detect7.sh)`
* find location of downloaded `.jar` file
* run: </br>
</br>
`java  -jar "/download/synopsys-detect/download/synopsys-detect-7.XX.0.jar --blackduck.url=https://SERVER.URL.blackduck.com --blackduck.api.token=XxX --detect.project.name="Project.Name" --detect.project.version.name="PR (11111)" --detect.project.version.phase="DEVELOPMENT" --detect.project.version.distribution="INTERNAL" --detect.detector.search.depth=8 --detect.policy.check.fail.on.severities=BLOCKER --detect.npm.include.dev.dependencies=false --detect.detector.search.continue=true`


