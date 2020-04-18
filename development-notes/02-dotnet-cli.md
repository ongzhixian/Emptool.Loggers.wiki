# dotnet CLI

## Solution

dotnet new sln -o Emptool.Loggers

## Projects

1.  Emptool.Loggers     (class library)
2.  Csi.Loggers.Tests   (Nunit tests)


dotnet new classlib -o Emptool.Loggers
dotnet sln Emptool.Loggers.sln add Emptool.Loggers/Emptool.Loggers.csproj
dotnet add Emptool.Loggers/Emptool.Loggers.csproj package Microsoft.Extensions.Logging --version 2.2.0


dotnet new nunit -o Emptool.Loggers.Tests
dotnet sln Emptool.Loggers.sln add Emptool.Loggers.Tests/Emptool.Loggers.Tests.csproj
dotnet add Emptool.Loggers.Tests/Emptool.Loggers.Tests.csproj reference Emptool.Loggers/Emptool.Loggers.csproj


## Pack

dotnet pack Emptool.Loggers

dotnet nuget push Emptool.Loggers/bin/Debug/Emptool.Loggers.1.0.0.nupkg -k <Nuget-ApiKey> -s https://api.nuget.org/v3/index.json
