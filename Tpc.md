## <a name="tpc-01">TPC 01</a> ##

Create a private repo in Github for your AVE homework with a distinct folder per workout. 
Add your teacher username as collaborator of your github repo (fmcarvalho or lfalcao-isel).

1. Install last release of .NET SDK from https://dotnet.microsoft.com/download

2. Implement a managed version of `aula02-unmanaged-static-link` with dotnet:
   * `PointLib` folder - contains the equivalent to `Point.kt` in csharp `Point.cs`:
     * run `dotnet new classlib`
     * replace class `Class1.cs` by aforementioned `Point.cs`
     * run `dotnet build`
     * run `dotnet publish`
   * `PointApp` folder - Contains the equivalent to `App.java` in csharp `Program.cs`:
     * run `dotnet new console`
     * run `dotnet run` and check the output
     * modify `Program.cs` to implement the same behavior of `App.java`
     * **NOTICE** you need a reference to `point.dll`: 
       1. copy and paste `point.dll` from publish folder of `PointLib`
       2. Add a reference to `point.dll` in `.csproj` file such as:

```xml
  <ItemGroup>
    <Reference Include="point">
      <HintPath>point.dll</HintPath>
    </Reference>
  </ItemGroup>
```

1. Check the need of `point.dll` in compile and run time of `App`.

## <a name="tpc-02">TPC 02</a> ##

Create a dotnet console application that prints the names of all types and their methods names contained in `RestSharp.dll` of `aula03-reflection`, such as:

```csharp
IAuthenticator
     Authenticate
HttpBasicAuthenticator
     Authenticate
     GetType
     ToString
     Equals
     GetHashCode
NtlmAuthenticator
     Authenticate
     GetType
     ...
```

## TPC 03

Modify the `Logger.Log` from lesson 4 to present only information of members annotated with `ToLog` _custom attribute_.

## TPC 04

Modify the `Logger.Log` from lesson 6 to present the `label` annotated in `ToLog` _custom attribute_ (if exists).