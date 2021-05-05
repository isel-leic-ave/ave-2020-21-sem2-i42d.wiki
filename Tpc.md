- [TPC 01](#tpc-01)
- [TPC 02](#tpc-02)
- [TPC 03](#tpc-03)
- [TPC 04](#tpc-04)
- [TPC 05](#tpc-05)
- [TPC 06 - task 0 of 2nd Workout _FireMapper_](#tpc-06---task-0-of-2nd-workout-firemapper)
- [TPC 07 - Translate IL to C](#tpc-07---translate-il-to-c)
- [TPC 08 - Generate a `int MyMethod(MyDynamicType other)` on `MyDynamicType`](#tpc-08---generate-a-int-mymethodmydynamictype-other-on-mydynamictype)
- [TPC 09 - Generate dynamic `IGetter` implementation for methods](#tpc-09---generate-dynamic-igetter-implementation-for-methods)

***

## TPC 01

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

## TPC 02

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

## TPC 05

Implement a simple naïf `Program.cs` that read all documents from a Collection in a Firestore database following the steps described in [isel-AVE-2021-FireStore-get-started.md](https://github.com/isel-leic-ave/FireMapper/blob/master/isel-AVE-2021-FireStore-get-started.md).

## TPC 06 - task 0 of 2nd Workout _FireMapper_

Refactor project to include a new interface that specifies the way of dealing
with properties, regardless their kind. 
This interface must have distinct implementations depending on whether it deals with 
complex properties (other domain types) or primitive (and string) properties.

## TPC 07 - Translate IL to C#

Write in C# the equivalent program to the IL definition of methods `Foo` and `gcd` of files `App1.il` and `App2.il` of folder [aula11-il-exercises](https://github.com/isel-leic-ave/ave-2020-21-sem2-i42d/tree/main/aula11-il-exercises).

## TPC 08 - Generate a `int MyMethod(MyDynamicType other)` on `MyDynamicType`

Generate a new method `int MyMethod(MyDynamicType other)` on `MyDynamicType` of lesson 16
that multiplies the values of fields `m_number` between `this` and `other`.
The following sample should produce the result 63 on output.

```csharp
object obj = Activator.CreateInstance(dynType, new object[]{7});
object other = Activator.CreateInstance(dynType, new object[]{9});
object res2 = dynType
    .GetMethod("MyMethod", new Type[]{ dynType }) // Get the MethodInfo of MyMethod
    .Invoke(obj, new object[]{other});            // Invoke that MethodInfo
Console.WriteLine("new MyDynamicType(7).MyMethod(new MyDynamicType(9)) --> " + res2);
```

## TPC 09 - Generate dynamic `IGetter` implementation for methods 

Generate a dynamic implementation of `IGetter` to get the return value from a no arguments method annotated with `LogAttribute`.

See and understand the [TPC09 commit changes](https://github.com/isel-leic-ave/ave-2020-21-sem2-i42d/commit/5fdd7dfbc88232220f1c2f4c252d86ab9ad19848) and implement the `public IGetter CreateIGetterFor(MethodInfo methodInfo)` on `DynamicIGetterBuilder`.
