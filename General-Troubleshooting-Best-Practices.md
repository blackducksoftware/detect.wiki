Best practices for troubleshooting Detect:
1. Run Detect with `--logging.level.com.synopsys.integration=DEBUG` (the default logging level, INFO, is insufficient for troubleshooting) and read through the entire log for clues.
1. Better still: Run Detect with `--detect.cleanup=false -d`. This will generate a diagnostic zip that contains many useful intermediate files and logs, including signature scanner logs.
1. See if you can reproduce the problem using the latest version of Detect with the latest version of Black Duck. If not, the problem may be either fixed, or due to incompatible Detect / Black Duck versions. 
1. Remember to consider the possibility that the Black Duck user lacks the necessary permissions in Black Duck.