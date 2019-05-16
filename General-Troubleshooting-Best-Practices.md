Best practices for troubleshooting Detect:
1. Run with `--logging.level.com.synopsys.integration=DEBUG`. The default (INFO) logging level is insufficient for troubleshooting.
1. Better still: Run with `--detect.cleanup=false -d`. This will generate a diagnostic zip that contains useful output files and logs, including signature scanner logs.
1. See if you can reproduce the problem using the latest version of Detect with the latest version of Black Duck. If not, the problem may be either fixed, or due to incompatable Detect / Black Duck versions. 