Each Detect run consists of running any applicable Detect Tools.

The available Detect Tools (in order of execution, with the corresponding --detect.tools value specified in parentheses) are:
* [Polaris](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/62423113/Synopsys+Detect#SynopsysDetect-#get-start-coverityGettingStartedwithSynopsysDetectforSASTusingCoverity(onPolaris)) (--detect.tools=POLARIS)
* [Docker Inspector](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/62423113/Synopsys+Detect#SynopsysDetect-config-docker-scan) (--detect.tools=DOCKER)
* [Bazel](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/108331118/Synopsys+Detect+Additional+Features#SynopsysDetectAdditionalFeatures-Bazelsupport) (--detect.tools=BAZEL)
* Detector (--detect.tools=DETECTOR): See Detector list below.
* [Black Duck Signature Scanner](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/62423113/Synopsys+Detect#SynopsysDetect-SignaturescannerinvocationforSCA) (--detect.tools=SIGNATURE_SCAN)
* [Black Duck Binary Scanner](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/62423113/Synopsys+Detect#SynopsysDetect-get-start-BAGettingStartedwithSynopsysDetectforSCAofbinaryfilesusingBlackDuckBinaryAnalysis) (--detect.tools=BINARY_SCAN)

The Detector Tool runs any applicable [Detectors](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/113344516/Synopsys+Detect+Supported+Package+Managers+and+Languages):
* BitBake
* CLang
* CocoaPods
* Conda
* Cpan
* Cran
* Git
* Go
* Gradle
* Hex
* Maven
* NPM
* NuGet
* Packagist
* Pear
* Pip / Pipenv
* RubyGems
* SBT
* Yarn