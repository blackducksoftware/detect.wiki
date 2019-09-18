The Bazel Detector can discover dependencies of Java and Scala Bazel projects.

The Bazel Detector will attempt to run on your project if you provide a Bazel build target via the Bazel target property.

The Bazel Detector also requires a bazel executable on $PATH.

The Bazel Detector runs a bazel query on the given target to get a list of jar dependencies. On each jar dependency, the Bazel Detector runs another bazel query to get its artifact details (group, artifact, version).

Here’s an example (using the equivalent commands that Detect runs, but from the command line) of how Detect’s bazel detector currently identifies components:
First, it gets a list of dependencies:
```
$ bazel query 'filter("@.*:jar", deps(//:ProjectRunner))'
INFO: Invocation ID: dfe8718d-b4db-4bd9-b9b9-57842cca3fb4
@org_apache_commons_commons_io//jar:jar
@com_google_guava_guava//jar:jar
Loading: 0 packages loaded
```
Then, it gets details for each dependency (it prepends //external: to the dependency name for this command):
```
$ bazel query 'kind(maven_jar, //external:org_apache_commons_commons_io)' --output xml
INFO: Invocation ID: 0a320967-b2a8-4b36-ab47-e183bc4d4781
<?xml version="1.1" encoding="UTF-8" standalone="no"?>
<query version="2">
    <rule class="maven_jar" location="/root/home/steve/examples/java-tutorial/WORKSPACE:6:1" name="//external:org_apache_commons_commons_io">
        <string name="name" value="org_apache_commons_commons_io"/>
        <string name="artifact" value="org.apache.commons:commons-io:1.3.2"/>
    </rule>
</query>
Loading: 0 packages loaded
```
Finally, it parses the group/artifact/version details from the value of the string element with name "artifact".