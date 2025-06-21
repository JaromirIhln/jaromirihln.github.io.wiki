Testing the BlazorWebAssembly app deployment on GitHub pages.
Create a new Github project pages:
New repository [UserName or Organization].github.io
And add new BlazorWebAssembly project by CLI:
dotnet new blazorwasm -o [SolutionName] -f net9.0
cd  [SolutionName]
dotnet new sln -n WasmApp
dotnet sln WasmApp.sln add WasmApp.csproj

This is the basis for BlazorWasm (WebAssembly)

