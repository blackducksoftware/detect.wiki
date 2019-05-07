# Overview

The BitBake Detector can discover dependencies of custom Linux distribution projects built using Yocto version 2.3 and higher.

The BitBake Detector will attempt to run on your project if all of the following are true:
1. You provide a BitBake build environment name (via the property)
1. A build environment setup script of that name is found in the source directory
1. You provide at least one recipe name via the BitBake package names property.

The BitBake Detector requires the bitbake command to be on the $PATH.

The BitBake Detector also requires a bash executable, which it looks for on $PATH. You can override this by setting the bash path property.

The BitBake Detector does the following for each provided recipe name: The detector sources the build environment setup script and executes `bitbake -g <recipe name>` to generate a dependency file _recipe-depends.dot_ that it parses for dependency information. 

# Troubleshooting Tips

## Unsupported Yocto version

Symptom: Error in log like: `ERROR: Nothing PROVIDES '<package>'`

Suggested troubleshooting steps:
1. Find the corresponding `bitbake -g` command in the log.
1. In the output of that command in the log, you should see a message like `NOTE: Flattened recipe dependencies saved to 'recipe-depends.dot'`. If instead you see `NOTE: Package dependencies saved to 'package-depends.dot'`, the project uses an older version of the tools than Detect supports. Detect requires Yocto versions 2.3 and higher.