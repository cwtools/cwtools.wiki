## Dependencies
* [.NET Core SDK](https://dotnet.microsoft.com/download), currently version 3.
## Recommended
* [VS Code](https://code.visualstudio.com/Download)
* [Ionide FSharp extension](https://marketplace.visualstudio.com/items?itemName=Ionide.Ionide-fsharp) for FSharp IDE support
* [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp) for the debugger

## Setup
It is very simple to build CWTools from the command line, either standalone, or using a "Terminal" window in VS Code. Once you've cloned the repository (and optionally opened it in VS Code), create a terminal and:
1. `./build.cmd` or `./build.sh` which will run the following automatically:
    1. `dotnet tool restore`
    2. `dotnet paket restore`
    3. `dotnet build`

Then to run tests either:
- `./build.cmd test`
- or `cd CWToolsTests`, `dotnet run`

In general, all projects are built by simply running `dotnet build` and all executable projects run with `dotnet run`.

## Projects
- **CWTools**: The main library
- **CWToolsTests**: The test suite
- **CWToolsCLI**: A CLI frontend for the CWTools library, intended for use in continuous integration