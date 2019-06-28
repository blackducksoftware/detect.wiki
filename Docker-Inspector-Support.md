Detect can invoke Docker Inspector to inspect Docker Images. For simple use cases, just add either ```--detect.docker.image=<repo>:<tag>``` or ```--detect.docker.tar=<path to a Docker saved tarfile>``` to the Detect command line.

The documentation for Docker Inspector is available [here](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/622613/Black+Duck+Docker+Inspector).

When passed a value for either detect.docker.image or detect.docker.tar, Detect will run Docker Inspector on the given image, creating one code location. Detect then (by default) runs the signature scanner on the image (actually the file system the image's container would have at time=0 if you were to run the image). This creates a second code location.
 
## Passing Docker Inspector property values to Docker Inspector from Detect

For more complex use cases, you may need to pass Docker Inspector property values to Docker Inspector via Detect. To do this, construct the Detect property name by prefixing the Docker Inspector property name with ```detect.docker.passthrough.```.

For example, suppose you need to set Docker Inspector's service.timeout value (the length of time Docker Inspector will wait for a response from the Image Inspector services that it uses) to 480000. You would add the prefix to the Docker Inspector property name to derive the Detect property name ```detect.docker.passthrough.service.timeout```. Therefore you would add ```--detect.docker.passthrough.service.timeout=480000``` to the Detect command line.

For example:
```
./detect.sh --detect.docker.image=ubuntu:latest --detect.docker.passthrough.service.timeout=480000
```

You can set any Docker Inspector property via this method.