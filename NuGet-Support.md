Detect has two detectors for Nuget:
* [Nuget Project Detector](#nugetprojectdetector)
* [Nuget Solution Detector](#nugetsolutiondetector)

<a name="nugetprojectdetector"></a>
# The Nuget Project Detector 

TBD

<a name="nugetsolutiondetector"></a>
# Nuget Solution Detector

The Nuget Solution Detector can discover dependencies of Nuget projects.

The Nuget Solution Detector will attempt to run on your project if it finds a .sln file.

On non-Windows systems, the Nuget Solution Detector also requires a dotnet executable: Detect looks for dotnet on $PATH. You can override this by setting the dotnet path property. The Nuget Solution Detector does not work with mono.

The Nuget Solution Detector runs BlackduckNugetInspector.dll (which it normally downloads automatically). BlackduckNugetInspector uses NuGet client libraries to collect dependency information for your project and write it to a JSON file (`<projectname>_inspection.json`). Detect then parses that file for the dependency information.
