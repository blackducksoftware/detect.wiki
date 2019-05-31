### Run: 
```
bash <(curl -s -L detect.synopsys.com/detect.sh)
```
```
powershell "[Net.ServicePointManager]::SecurityProtocol = 'tls12'; irm detect.synopsys.com/detect.ps1?$(Get-Random) | iex; detect"
```

### Help
```
bash <(curl -s -L detect.synopsys.com/detect.sh) -h
```
```
powershell "[Net.ServicePointManager]::SecurityProtocol = 'tls12'; irm detect.synopsys.com/detect.ps1?$(Get-Random) | iex; detect" -h
```

### In Jenkins
Add a build step of 'Execute shell' with this content:
```
#!/bin/bash
bash <(curl -s -L detect.synopsys.com/detect.sh)
```
Add a build step of 'Execute Windows Command' with this content:
```
powershell "[Net.ServicePointManager]::SecurityProtocol = 'tls12'; irm detect.synopsys.com/detect.ps1?$(Get-Random) | iex; detect"
```

### Using Spaces
Spaces need to be escaped when using `bash` or `powershell`.
For example: 

```
bash <(curl -s -L detect.synopsys.com/detect.sh) --detect.project.name=\"Project Test\"
```
```
powershell "[Net.ServicePointManager]::SecurityProtocol = 'tls12'; irm detect.synopsys.com/detect.ps1?$(Get-Random) | iex; detect" --detect.project.name=\"Project Test\"
```

### Using Snapshots
To use the latest snapshot, set the following environment variable
```
DETECT_USE_SNAPSHOT=1
```

### Using pass-through properties
There are currently two supported passthrough property prefixes:
```
detect.docker.passthrough.
detect.phone.home.passthrough.
```
And their environment variable alternatives:
```
DETECT_DOCKER_PASSTHROUGH_
DETECT_PHONE_HOME_PASSTHROUGH_
```
Properties that use these prefixes will be passed to their underlying tools. For example, `--detect.docker.passthrough.cleanup.inspector.image=true` will pass the property `--cleanup.inspector.image=true` through to the docker inspector.

### Direct file download (jar and air-gap zip)
Grab the files from our public Artifactory:
https://repo.blackducksoftware.com/artifactory/webapp/#/artifacts/browse/tree/General/bds-integrations-release/com/synopsys/integration/synopsys-detect

### Spring
For extra details about Spring's configuration:
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html

## Building Synopsys-Detect for Eclipse
Please run the following command before working in Eclipse after checking out the source:
```
    gradlew cleanEclipse eclipse
```
