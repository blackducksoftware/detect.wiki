Detect has two detectors for Nuget:
* [NuGet Project Detector](#nugetprojectdetector)
* [NuGet Solution Detector](#nugetsolutiondetector)

<a name="nugetprojectdetector"></a>
# NuGet Project Detector 

TBD

<a name="nugetsolutiondetector"></a>
# NuGet Solution Detector

The NuGet Solution Detector can discover dependencies of NuGet projects.

The NuGet Solution Detector will attempt to run on your project if it finds a .sln file.

On non-Windows systems, the NuGet Solution Detector also requires a dotnet executable: Detect looks for dotnet on $PATH. You can override this by setting the dotnet path property to point to your dotnet executable. The NuGet Solution Detector does not work with mono.

The NuGet Solution Detector runs BlackduckNugetInspector.dll (which it normally downloads automatically). BlackduckNugetInspector uses NuGet client libraries to collect dependency information for your project and write it to a JSON file (`<projectname>_inspection.json`). Detect then parses that file for the dependency information.
