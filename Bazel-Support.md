The Bazel Detector can discover dependencies of Java and Scala Bazel projects.

The Bazel Detector will attempt to run on your project if you provide a Bazel build target via the Bazel target property.

The Bazel Detector also requires a bazel executable on $PATH.

The Bazel Detector runs a bazel query on the given target to get a list of jar dependencies. On each jar dependency, the Bazel Detector runs another bazel query to get its artifact details (group, artifact, version).