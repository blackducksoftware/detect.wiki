# Troubleshooting Tips

## Unsupported Yocto version

Symptom: Error in log like: `ERROR: Nothing PROVIDES '<package>'`

Suggested troubleshooting steps:
1. Find the corresponding `“bitbake -g”` command in the log.
1. In the output of that command in the log, you should see a message like `“NOTE: Flattened recipe dependencies saved to 'recipe-depends.dot'”`. If instead you see `“NOTE: Package dependencies saved to 'package-depends.dot'”`, the project uses an older version of the tools than Detect supports. Detect requires Yocto versions 2.3 and higher.