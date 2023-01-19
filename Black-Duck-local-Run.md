## Local with jar

### Build project - `npm install` in package.json loc , `mvn clean install`
### run BlackDuck scan localy base on downloaded version of `synopsys-detect-7.14.0.jar`

## Run in bash:

* Download : `bash <(curl -s -L https://detect.synopsys.com/detect7.sh)`
* find location of downloaded `.jar` file
* run: </br>
</br>
`java -jar /c/Users/wojciechpk/synopsys-detect/download/synopsys-detect-7.14.0.jar --blackduck.url=https://Server.app.blackduck.com --blackduck.api.token=XxX== --detect.project.name="Some.Name" --detect.project.version.name="LocalWojtek (1)" --detect.project.version.phase="DEVELOPMENT" --detect.project.version.distribution="INTERNAL" --detect.detector.search.depth=8 --detect.policy.check.fail.on.severities=BLOCKER --detect.excluded.detector.types=dart,xcode --detect.gradle.path=./android/build.gradle`


