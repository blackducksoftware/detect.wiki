# Synopsys Detect Instructions

**This document is now obsolete.** Please refer to our public [Confluence](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/62423113/Hub+Detect) for the most up to date documentation.

## Table of Contents

1. [What is Detect?](#whatisdetect)
1. [Running your first scan](#firstscan)
	* [Windows](#windows)
	* [Linux/Unix](#linux)
1. [Common Properties](#common)
1. [Package Manager Examples](#examples)


## What is Detect? 
<a name="whatisdetect"></a>

Detect is a utility (developed by Black Duck Software) to identify all open source contained within an application. It utilizes two primary methods of detection:

* **Package Manager Identification**

	If the project Detect is inspecting uses a package manager, it will be invoked to reconcile all the parent and transitive dependencies. 

* **Signature Scanning**

	Open source dependencies that are not declared in the build script, but present in the file system, will be identified by our signature scanning mechanism.

_Please note, if the project being evaluated does not utilize a package manager, only the signature scanning process will be executed._


## Running your first scan
<a name="firstscan"></a>


**Prerequisites**

* Run any commands used to gather open source dependencies prior to conducting a scan (if applicable).
* Typically, scans are run in the root directory of an application/project you would like scanned.
* Choose OS you will be running this scan on.

    * [Windows](#windows)
    * [Linux/Unix](#linux)




## Windows

<a name="windows"></a>

**Powershell**

This is meant to be run from inside a command window. See the detect.ps1 file for complete list of environment variables that can be utilized to modify the execution script.

Send results to Black Duck:

```
powershell "[Net.ServicePointManager]::SecurityProtocol = 'tls12'; irm https://blackducksoftware.github.io/hub-detect/hub-detect.ps1?$(Get-Random) | iex; detect" --blackduck.url=http://my.url --blackduck.username=myusername --blackduck.password=mypassword
```


Offline scan to create JSON:

```
powershell "[Net.ServicePointManager]::SecurityProtocol = 'tls12'; irm https://blackducksoftware.github.io/hub-detect/hub-detect.ps1?$(Get-Random) | iex; detect" --detect.signature.scanner.host.url=https://sales.blackducksoftware.com --detect.signature.scanner.dry.run=true --blackduck.offline.mode=true
```

Note that if you run the powershell script from within a powershell window itself, by default it will exit the window. To disable that behavior see Detect Script Parameters wiki page.

## Linux/Unix

<a name="linux"></a>

**Shell**

Send results to the Hub:

```
#!/bin/bash
bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --blackduck.url=http://my.url --blackduck.username=myusername --blackduck.password=mypassword
```

Offline scan to create JSON:

```
#!/bin/bash
bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --detect.signature.scanner.host.url=https://sales.blackducksoftware.com --detect.signature.scanner.dry.run=true --blackduck.offline.mode=true
```

## Common Detect properties

<a name="common"></a>

**Display full list of Hub Detect properties**

```
#!/bin/bash
bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) -hv
```

**Automatically import certificates**

You can automatically import certificates from your instance of the Black Duck. This is a convenience feature, and your certificates should be imported by your administrator. However, if the certificate is not imported, Detect imports the certificate for you using the following property set to true.


Property: 

```
--blackduck.trust.cert=true
```

Example:

```
#!/bin/bash
bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --blackduck.url=http://my.url --blackduck.username=myusername --blackduck.password=mypassword --blackduck.trust.cert=true
```

## Detect Examples

<a name="examples"></a>

**Running Detect with Maven**

When running Detect with Maven, make sure to run the appropriate maven command prior to executing Detect command.

Maven build command:

```
mvn clean package
```

If you need to specify of the Maven executable add the following property to your Detect command:

```
--detect.maven.path=/path/to/maven
``` 

Example:

```
#!/bin/bash
bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --blackduck.url=http://my.url --blackduck.username=myusername --blackduck.trust.cert=true --detect.maven.path=/path/to/maven
```


Additional documentation can be found here: https://blackducksoftware.atlassian.net/wiki/spaces/INTDOCS/pages/49131875/Hub+Detect