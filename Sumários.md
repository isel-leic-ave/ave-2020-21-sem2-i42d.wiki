**Aulas**:

- [15-03-2021: Lesson 00 - Introduction and planning.](#15-03-2021-lesson-00---introduction-and-planning)
- [15-03-2021: Lesson 01 - Modern VMs, e.g. JVM, CLR](#15-03-2021-lesson-01---modern-vms-eg-jvm-clr)
- [15-03-2021: Lesson 02 - Components and Metadata](#15-03-2021-lesson-02---components-and-metadata)
- [17-03-2021: Lesson 03 -  Programming with Metadata (Cap 4.2 Essential .Net)](#17-03-2021-lesson-03----programming-with-metadata-cap-42-essential-net)
- [22-03-2021: Lesson 04 -  Programming with Metadata (Cap 4.2 Essential .Net). _Custom Attributes_ (Cap 4.4 Essential .Net)](#22-03-2021-lesson-04----programming-with-metadata-cap-42-essential-net-custom-attributes-cap-44-essential-net)
- [24-03-2021: Lesson 05 -  _Custom Attributes_ (Cap 4.4 Essential .Net)](#24-03-2021-lesson-05----custom-attributes-cap-44-essential-net)
- [07-04-2021: Lesson 06 -  Types at Runtime (Cap 4.1 Essential .Net)](#07-04-2021-lesson-06----types-at-runtime-cap-41-essential-net)
- [12-04-2021: Lesson 07 - Laboratory](#12-04-2021-lesson-07---laboratory)
- [14-04-2021: Lesson 08 - Laboratory](#14-04-2021-lesson-08---laboratory)
- [19-04-2021: Lesson 09 - Laboratory](#19-04-2021-lesson-09---laboratory)
- [21-04-2021: Lesson 10 - Laboratory and exercises](#21-04-2021-lesson-10---laboratory-and-exercises)
- [26-04-2021: Lesson 11 - Logger refactor. Intermediate Language](#26-04-2021-lesson-11---logger-refactor-intermediate-language)
- [28-04-2021: Lesson 12 - Meta-programming and `System.Reflection.Emit`](#28-04-2021-lesson-12---meta-programming-and-systemreflectionemit)
- [03-05-2021: Lesson 13 - Meta-programming Logger](#03-05-2021-lesson-13---meta-programming-logger)
- [05-05-2021: Lesson 14 - Meta-programming Logger](#05-05-2021-lesson-14---meta-programming-logger)
- [12-05-2021: Lesson 15 - Instances (Chap 5 Instances - Essential .Net)](#12-05-2021-lesson-15---instances-chap-5-instances---essential-net)
- [17-05-2021: Lesson 16 - Laboratory](#17-05-2021-lesson-16---laboratory)
- [19-05-2021: Lesson 17 - Instances and Methods (Chap 5 Instances and Chap 6 Methods- Essential .Net)</a>](#19-05-2021-lesson-17---instances-and-methods-chap-5-instances-and-chap-6-methods--essential-neta)
- [24-05-2021: Lesson 18 - Laboratory](#24-05-2021-lesson-18---laboratory)
- [26-05-2021: Lesson 19 - Benchmark performance evaluation](#26-05-2021-lesson-19---benchmark-performance-evaluation)
- [31-05-2021: Lesson 20 - Laboratory](#31-05-2021-lesson-20---laboratory)
- [02-06-2021: Lesson 21 - Logger exercise](#02-06-2021-lesson-21---logger-exercise)
- [07-06-2021: Lesson 22 - Sequences](#07-06-2021-lesson-22---sequences)
- [09-06-2021: Lesson 23 - Delegates and Lambda Expressions](#09-06-2021-lesson-23---delegates-and-lambda-expressions)
- [14-06-2021: Lesson 24 - Sequences  _Eager versus Lazy_](#14-06-2021-lesson-24---sequences--eager-versus-lazy)
- [16-06-2021: Lesson 25 - Generic methods (Chapter 12 CLR via C#)](#16-06-2021-lesson-25---generic-methods-chapter-12-clr-via-c)
- [21-06-2021: Lesson 26 - Exercise: reflection, interfaces and delegates](#21-06-2021-lesson-26---exercise-reflection-interfaces-and-delegates)


**Reference**: [Essential .NET, Volume 1: The Common Language
Runtime](https://www.oreilly.com/library/view/essential-net-volume/0201734117/),

---

## 15-03-2021: Lesson 00 - Introduction and planning. 

_(09:30/11h00 - Zoom)_

* Assessments
* Bibliography
* Lecturing methodology: zoom, git and slack
* Tools: .Net SDK https://dotnet.microsoft.com/download
***
* SLIDES: [isel-AVE-2021-week0-plan.pdf](slides/isel-AVE-2021-week0-plan.pdf)

## 15-03-2021: Lesson 01 - Modern VMs, e.g. JVM, CLR

_(09:30/11h00 - Zoom)_

* Virtual Execution Environment
* Informally _virtual machine_ or _runtime_
* C# is NOT a goal
* Historic evolution since Java to .Net nowadays
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure
* Examples of languages targeting .Net: C#, F#, VB,
* C# essentials is equal to Java, E.g. `class A { static void foo() { }}`
***
* SLIDES: [isel-AVE-2021-week1-components-and-metadata.pdf](slides/isel-AVE-2021-week1-components-and-metadata.pdf)

## 15-03-2021: Lesson 02 - Components and Metadata

_(09:30/11h00 - Zoom)_

* **Component** - Reusable software unit, with:
  * IR - code in intermediate representation (e.g. bytecodes, IL, other)
  * Metadata - auto description
  * Ready to use `=>` does not require static compilation.
  * API `=>` conforms to a public interface.
  * Indivisible `=>` 1 module (file)
* **Software development by Components**:
  * Reduce Complexity;
  * Promote Reuse.
* Developer roles:
  * Provider - provides a component with a well-known API (e.g. `Point`)
  * Client - uses the component from a provider to build an Application, or another component.
* **Unmanaged** `<versus>` **Managed**
* Static `<versus>` Dynamic link
***
* Building **unmanaged** components with static link:
    * NOT a unit, but two parts instead: _header_ + _obj_
    * Need of a header file that describes the component content
    * Different _builds_ for different architectures
    * **Structural** modifications (new _header_) `=>` compilation + link
    * **Behavioral** modifications `=>` link
* Demo with an **unmanaged** `App` using a `Point`.
* VS tools for C unmanaged:
  * `cl /c` -- compile and produces an obj
  * `link comp1.obj comp2.lib etc` -- static link
* Demo with a **managed** `App` using a `Point`.
  * **Jitter** (just-in-time compiler) - compiles IR to native code (e.g. x86, amd64, ppc) at runtime
  * **Dynamic link** - `Point.class` on `App` compilation + link at runtime.
  * **Lazy Load** - `Point.class` is loaded only when needed 
***
* SLIDES: [isel-AVE-2021-week1-components-and-metadata.pdf](slides/isel-AVE-2021-week1-components-and-metadata.pdf)

## 17-03-2021: Lesson 03 -  Programming with Metadata (Cap 4.2 Essential .Net)

_(17:00/18h30 - Zoom)_

* Solving [TPC01](https://github.com/isel-leic-ave/ave-2020-21-sem2-i41d/wiki/Tpc#tpc-01)
* Comparing Java components with Dotnet componentes: `.class` versus `.dll`
  * `.class` with a single type
  * `.dll` with zero or more types
* Using Java disassemble tool: `javap -c ...`
* Using Dotnet disassemble tool: `ildasm`
* Highlight **metadata** and intermediate representation (bytecode or IL)
* Implicit definitions:
  * default constructor: `<init>` (Java) and `.ctor` (dotnet)
  * call base constructir: `invokespecial Object."<init>"` and `call Object::.ctor`
* **dependences**
  * Java classpath
  * dotnet `.csproj` and reference to library
***
* Dotnet Type System -- CTS (Common Type System) ECMA 335
* **Reflection** -- `System.Reflection` in dotnet and `java.lang.reflect` in Java.
* **Reflection**  _object oriented_ API for _metadata_
* Dotnet Reflection API (`System.Reflection` Namespace): `Type`, `FieldInfo`, `MethodInfo`, `ConstructorInfo`,  `PropertyInfo`, `EventInfo` and abstract class `MemberInfo`, which is the base type for aforementioned types.
* Java Reflection API (`java.lang.reflect`): `Class`, `Member`, `Method` e `Field`.
***
* `Type` is representing a type in Dotnet, whereas `Class` is representing a type in Java.
* `Assembly` is representing a component in Dotnet (`.dll`)
* `Assembly::LoadFrom(String path)` -- Static method returns an `Assembly` instance for the component in given `path`
* `Assembly::GetTypes()` -- returns an array of `Type` instances for all types in that `Assembly` instance (i.e. component).
***
* SLIDES: [isel-AVE-2021-week1-components-and-metadata.pdf](slides/isel-AVE-2021-week1-components-and-metadata.pdf)
* SLIDES: [isel-AVE-2021-week1-reflection.pdf](slides/isel-AVE-2021-week1-reflection.pdf)


## 22-03-2021: Lesson 04 -  Programming with Metadata (Cap 4.2 Essential .Net). _Custom Attributes_ (Cap 4.4 Essential .Net)

_(09:30/12h30 - Zoom)_

* Homework:
  * `Load(name)` versus `LoadFrom(path)`
  * _fully qualified assembly name_ e.g. `"SampleAssembly, Version=1.0.2004.0, Culture=neutral, PublicKeyToken=8744b20f8da049e3"`
  * `GetTypes()`, `GetMethods()`, `MemberInfo.Name`
* Dotnet solution and _dependencies_:

```
dotnet new sln
dotnet new classlib -o Logger
dotnet sln add Logger\Logger.csproj
dotnet new console -o App
dotnet sln add App\App.csproj
cd App
dotnet add reference ..\Logger\Logger.csproj

```

* Distinguishing the role of `App` `--->` `Logger`.
* Version 1: `LogFields` and `LogMethods`:
  * `FieldInfo::GetValue(object target)`;
  * `MethodInfo::Invoke(object, object[])`
  * `MethodInfo::GetParameters()` and `ParameterInfo`
* Version 2: `LogMembers`

***

* Java runtime type information – `Class`;
* Dotnet runtime type information – `Type`;
* `GetType()` returns the same object (same identity) for objects of the same class.
* VM maintains a single info `Type` instance for each loaded type.
* `getClass()` `<=>` `GetType()`
* `p is Point` `<=>` `p instanceof Point`
* C# operator `as` returns `null` on unsuccess;
* Cast throws exception on unsuccess;
  
***

* Unit tests frameworks, E.g. JUnit, TestNG, NUnit, XUnit, and others
* `dotnet new xunit`
* How Unit tests franeworks distinguish test methods from others?
  * By name prefix;
  * By annotation, e.g. `@Test`, `[Test]`, `Fact`
* AAA idiom: Arrange, Act and Assert
* How to test a void method like `Info()`?
* Replace dependency `Log` `---->` `Console` with a new `IPrinter`. 
* `Log` uses by default an instance of `ConsolePrinter`, whereas unit tests use a `BufferPrinter` to collect the output.
* Augment `Logger` API to include a `ToLog` annotation that let clients select which members should be logged.

<img src="assets/logger.log.svg" width="600px">

***

* SLIDES: [isel-AVE-2021-week1-reflection.pdf](slides/isel-AVE-2021-week1-reflection.pdf)

## 24-03-2021: Lesson 05 -  _Custom Attributes_ (Cap 4.4 Essential .Net)

_(17:00/18h30 - Zoom)_


* .net `typeof(...)` `<=>` Java `.class`
* `GetType()` vs `typeof` -- run time `<versus>` compile time
* **Custom attributes** usage:
  * let developers annotate code, e.g. `[ToLog] string name; ...`
  * stored in metadata
* Defining new custom attribute: a class that extends `Attribute`
* Inspecting  _custom attributes_ at runtime through the Reflection API:
  * `Attribute::IsDefined(MemberInfo, Type) --> boolean`
  * `Attribute::GetCustomAttribute(MemberInfo, Type) --> object`
  * `MemberInfo::GetCustomAttributes(MemberInfo, Type) ---> object[]`
* **Custom attributes** with parameters. E.g:
  * `class ToLogAttribute : Attribute { public ToLogAttribute(String label) { ...`
  * Usage: `[ToLog("Blue and White")] string name; ...`
* `AttributeUsageAttribute` => constraints on `target` and `AllowMultiple`, E.g:
```csharp
[AttributeUsage(AttributeTargets.Field | AttributeTargets.Method, AllowMultiple=true)]
public class ToLogAttribute : Attribute {
    public ToLogAttribute(String label)
    {
      ...
```

* SLIDES: [isel-AVE-2021-week1-reflection.pdf](slides/isel-AVE-2021-week1-reflection.pdf)

***

## 07-04-2021: Lesson 06 -  Types at Runtime (Cap 4.1 Essential .Net)

_(17:00/18h30 - Zoom)_


* `Logger` supporting _Arrays_
* _Arrays_ are compatible with `IEnumerable`
* Compatibility check alternatives:
  1. `typeof(IEnumerable).IsAssignableFrom(o.GetType())`
  2. `o is IEnumerable ? Inspect((IEnumerable) o) : ...`
  3. `IEnumerable seq = o as IEnumerable; ... seq != null ? Inspect(seq) : ...`
* Details about IL operators `isinst` and `castclass`
* Reflection API `IsSubclassOf` and `IsAssignableFrom`
* Overhead of `ShouldLog` with 4 verifications and an `isinst` conversion:
  
```csharp
if(!Attribute.IsDefined(m,typeof(ToLogAttribute))) return false;
if(m.MemberType == MemberTypes.Field) return true;
return m.MemberType == MemberTypes.Method  && (m as MethodInfo).GetParameters().Length == 0;
```

* Refactor `Logger` to minimize the use of Reflection checks:
  * Keep `Dictionary<Type, List<MemberInfo>>();`

***

* SLIDES: [isel-AVE-2021-week1-reflection.pdf](slides/isel-AVE-2021-week3-types-at-runtime.pdf)

***

## 12-04-2021: Lesson 07 - Laboratory

Laboratory support class for [1st Workout - FireMapper](https://github.com/isel-leic-ave/FireMapper/)

***

## 14-04-2021: Lesson 08 - Laboratory

Laboratory support class for [1st Workout - FireMapper](https://github.com/isel-leic-ave/FireMapper/)eMapper/)

***

## 19-04-2021: Lesson 09 - Laboratory

Laboratory class to review the [1st Workout - FireMapper](https://github.com/isel-leic-ave/FireMapper/)

***

## 21-04-2021: Lesson 10 - Laboratory and exercises

* Laboratory class to review the [1st Workout - FireMapper](https://github.com/isel-leic-ave/FireMapper/)
* [Reflection and Type System Exercises](https://github.com/isel-leic-ave/ave-2020-21-sem2-i42d/wiki/Exercicios#exerc%C3%ADcio-1---reflection)

***

## 26-04-2021: Lesson 11 - Logger refactor. Intermediate Language

* Refactor _Logger_ to avoid `if`/`else` validation on `LogMembers()` execution.
  * Drop ~~`Dictionary<Type, IEnumerable<MemberInfo>>()`~~
  * Use `Dictionary<Type, IEnumerable<IGetter>>()`
  * `interface IGetter { string GetName(); object GetValue(object target);}`
  * Distinct implementations: `GetterField`, `GetterMethod`, ...
  * **Must use the same approach on FireMapper Workout with an interface specifying the way of dealing with properties**

* SLIDES: [isel-AVE-2021-week3-types-at-runtime](slides/isel-AVE-2021-week3-types-at-runtime.pdf)

***

* Intermediate Language
  * Stack based execution model
  * Execution State
    * Activation record: Numbered collections for arguments and local variables
    * Evaluation Stack (managed stack)
  * Instructions that push into the evaluation stack `ld`:
    * `ldloc` – local variable
    * `ldarg` – function argument
    * `ldfld` - instance field
  * Instructions that pop from the evaluation stack `st`:
    * `stloc` – local variable
    * `starg` – function argument
    * `stfld` - instance field
  * `call` operator.

* Compile with optimizations: `dotnet build -c release`

* SLIDES: [isel-AVE-2021-week5-IL](slides/isel-AVE-2021-week5-IL.pdf)

***

## 28-04-2021: Lesson 12 - Meta-programming and `System.Reflection.Emit`

* `System.Reflection.Emit`:
  * `AssemblyBuilder`, `ModuleBuilder`, `TypeBuilder`, `MethodBuidler` and `ILGenerator`
  
* Following the example of defining a dynamic assembly with one module
  [AssemblyBuilder](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.assemblybuilder?view=net-5.0)

***

* SLIDES: [isel-AVE-2021-week6-meta-programming](slides/isel-AVE-2021-week6-meta-programming.pdf)

***

## 03-05-2021: Lesson 13 - Meta-programming Logger

* Goal: Avoid Reflection on `IGetter` implementation:
  * Both `GetName()` and `GetValue()` should not use the Reflection API.
* Define a new abstract class `GetterBase` with the implementation of `GetName()` from a literal:
  * The `GetValue()` remains abstract, for now.
* Follow a use case of a  derived class of `GetterBase`:
  * e.g. hard-coded `StudentNameGetter` to access the field `name`
  * e.g. hard-coded `StudentNrGetter` to access the field `nr`
* **Notice** the difference between conversions: 
  * `string` `--->` `object`: implicit
  * `int` `--->` `object`: boxing corresponding to `box Int32`

* `CreateIGetterFor(Type domain, String field)` that generates a dynamic
  implementation of `BaseGetter` for a given field in domain type.
* Development approach:
  1. **Use Reflection to emit IL** and **Do NOT emit IL that use Reflection**
  2. First make a dummy hard-coded implementation that exemplifies the
     dynamically generated class. E.g. `StudentNameGetter`, `StudentNumberGetter`.
     **Notice: these classes do not use Reflection**
  3. Compile those classes from 2. and check the resulting IL.
  4. Develop a dynamic builder that produces similar implementations to the IL from 3, i.e. `CreateIGetterFor`
  5. Save the resulting `dll` and check its correctness through `PEVerify.exe`

***

* SLIDES: [isel-AVE-2021-week6-meta-programming](slides/isel-AVE-2021-week6-meta-programming.pdf)

## 05-05-2021: Lesson 14 - Meta-programming Logger

* `AbstractLog` with two implementations: `LogReflection` and `LogDynamic`;
* `AbstractLog` has 2 abstract methods implemented on derived classes:

```csharp
protected abstract IGetter CreateGetterField(FieldInfo field);
protected abstract IGetter CreateGetterMethod(MethodInfo method);
```

* Refactor `CreateIGetterFor` to `CreateIGetterFor(Type domain, MemberInfo member)`;

***

## 12-05-2021: Lesson 15 - Instances (Chap 5 Instances - Essential .Net)

* Categories of Types: **Value Types** and **Reference Types**;
* Values versus Objects;
* Object **layout**;
* Object _header_: `sync#` and `htype` (_Type Handle_)
* Runtime type information -- `COREINFO_CLASS_STRUCT`
* Value types extend from `System.ValueType`;
* User-defined value types cannot be further extended.
***
* SLIDES: [isel-AVE-2021-week7-instances](slides/isel-AVE-2021-week7-instances.pdf)

***

## 17-05-2021: Lesson 16 - Laboratory

Laboratory class to review the [2st Workout - FireMapper](https://github.com/isel-leic-ave/FireMapper/)

*** 
## 19-05-2021: Lesson 17 - Instances and Methods (Chap 5 Instances and Chap 6 Methods- Essential .Net)</a>

* **Reference Types** are instantiated in C# through `new` => IL `newobj`
  1. Allocates storage on Heap
  2. Initializes space with zeros + Header (htype pointing to RTTI)
  3. Calls the constructor
  * Returns the reference of newbie instance
* **Value tyoes** are **NOT instantiated** but only **initialized**:
   * Calling the parameterless constructor in C# results in `initobj` (initializes fields with `0`/`null`)
* Details about IL `ldloca`
* Example with `ldloca` and `initobj`
* e.g. Given `Point` as  _struct_ then calling `new Point(8, 9)` is NOT `initobj` but `call Point::ctor(...)` instead.
* Structs cannot contain explicit parameterless constructors!

* Conversion Ref Type `<=>` Value Type -- **boxing** and **unboxing**.
* **primitive** types can be either **Value Types** or **Reference Types**, e.g. `int`, `string`, etc.
* !!! .Net: `int` `<=>` `System.Int32` -- there is NO conversion
* !!! In Java: `int` `!=` `java.lang.Integer` -- there is **boxing** or **unboxing**.

***

* Remember _instance_ methods and _virtual_ methods (`virtual` in C#).
* Overriding methods require `override` keyword in C#.
* `callvirt` not only for _virtual_ methods, but also to call any _instance_ methods on references.
* `callvirt` performs an additional verification to check target (i.e. `this`) is not `null`.
* Value types does not require that verification because they are non-null.
* Instance methods on Value Types are called with `call` because they are non-virtual and their target cannot be `null`.
  
***

* SLIDES: [isel-AVE-2021-week7-instances](slides/isel-AVE-2021-week7-instances.pdf)

***

## 24-05-2021: Lesson 18 - Laboratory

Laboratory class to review the [2st Workout - FireMapper](https://github.com/isel-leic-ave/FireMapper/)

***

## 26-05-2021: Lesson 19 - Benchmark performance evaluation

* Performance Evaluation and Benchmarking
* Benchmarking checks Performance **!=** Unit tests checks correction
* E.g. Compare `Log` (Reflection) with `LogDynamic`
* Performance evaluation requirements:
  * Focus on CPU bound operations
  * Eliminate overheads, such as, initializing instances, setup, bootstrap, etc.
  * Avoid IO operations, such as standard output, networking, etc...
  * Reduce the VM side-effects `=>` execute many iterations
* Results approaches: Average, Standard deviation or the best result.
* Results units: Durations in milliseconds, seconds, whatever... or Throughput - number of operations in a time slot, e.g. ops/ms, ops/sec
* NBench - implementing a performance measure tool.
  
***
* SLIDES: [isel-AVE-2021-week8-performance-evaluation](slides/isel-AVE-2021-week8-performance-evaluation.pdf)

***

## 31-05-2021: Lesson 20 - Laboratory

Laboratory class to evaluate the [2st Workout - FireMapper](https://github.com/isel-leic-ave/FireMapper/)

***

## 02-06-2021: Lesson 21 - Logger exercise

* Given `interface IFormatter { object Format(object val);}` add support to `IFormatter` feature at `Log` (reflect), such as:

```csharp
class LogFormatterFirstName : IFormatter {
  public object Format(object val) => ((string) val).Split(' ')[0];
}
public class Student {
  [ToLog] public readonly int nr;
  [ToLog(typeof(LogFormatterFirstName))] public readonly string name;
  ...
}
...
class LogFormatterTruncate : IFormatter {
  private readonly int decimals;
  public LogFormatterTruncate(int decimals) { this.decimals = decimals; }
  public object Format(object val) => return Math.Round((double) val, decimals);
}
public class Point{
  [ToLog] public readonly int x;
  [ToLog] public readonly int y;
  [ToLog(typeof(LogFormatterTruncate), "1")] public double GetModule() {
      return System.Math.Sqrt(x*x + y*y);
  }
  ...
}
```
* **Do not change AbstractLog**.
* 
* You may:
  * override the `ShouldLog` method.
  * Implement new classes.
  * change the `ToLogAtribute`
* Step 1: Implement the formatter feature admitting that `IFormatter` class has a parameter less constructor.
  * e.g. `[ToLog(typeof(LogFormatterFirstName))` or `[ToLog(typeof(LogFormatterTruncate))]`
* Step 2: Enable the use of `IFormatter` through a constructor  with parameters:
  * e.g. `[ToLog(typeof(LogFormatterTruncate), "1")]`
***
* SLIDES: [isel-AVE-2021-week9-exercise](slides/isel-AVE-2021-week9-exercise.pdf)

***

## 07-06-2021: Lesson 22 - Sequences

* **Sequences** or Streams, e.g. `[]`, `IList`, `IEnumerable`, ..
* Implementing utility functions for sequences: _convert_ and _filter_ 
* Stream pipelines composition

***

* **Workout**: Given an `IEnumerable` get a new sequence with the first name of all students beginning with a "D" and number greater than 47000.
* **Version 1**: `ConvertToStudents`, `ConvertToName`, `FilterNameStartsWith` e `FilterWithNumberGreaterThan`.
* **Version 2**: Remove the dependency of the domain with a single `Convert` and `Filter`:
  * `IEnumerable Convert(IEnumerable src, Function mapper)`
  * `IEnumerable Filter(IEnumerable src, Predicate conv)`
* Interfaces `Function` and `Predicate`: 
  * `interface Predicate { bool Invoke(object item); }`
  * `interface Function { object Invoke(object item); }`

* **Version 3**: Use  **delegate** rather than _interface_ for `Function` and `Predicate`.
  * A _delegate_ instance contains a _method handle_ (i.e. method reference) and an object reference (that may be null for static methods)
  * _Delegate_ is a _type safe_ wrapper for a _method handle_
  * That method can be invoked through the delegate E.g. for `Function f` then we may `f.Invoke(n)`. 
  * `f.Invoke(n)` `<=>` `f(n)`

***

* SLIDES: [isel-AVE-2021-week10-sequences](slides/isel-AVE-2021-week10-sequences.pdf)

***

## 09-06-2021: Lesson 23 - Delegates and Lambda Expressions

* Fields `_methodPtr` and `_target` of `Delegate`
* `Delegate` property `Method` to get the `MethodInfo` corresponding to that method.
* `Delegate` property `Target` to get the `_target`
* The _delegate_ constructor receives 2 arguments to initialize the 2 fields `_methodPtr` and `_target`.
* `new FunctionDelegate(AppQueries3.ToStudent)` `<=>` `AppQueries3.ToStudent`
* IL instruction`ldftn` to get the _method handle_

***

* Lambda expressions define anonymous methods.
* Anonymous methods have a name generated by the compiler.
* E.g. `o => Student.Parse((string) o)` `--->` `'<Main>b__3_0'(object)`
  
***

* SLIDES: [isel-AVE-2021-week10-sequences](slides/isel-AVE-2021-week10-sequences.pdf)

***

## 14-06-2021: Lesson 24 - Sequences  _Eager versus Lazy_

* Differences between _Eager_ versus _Lazy_ processing.
* Details about `IEnumerable` and `IEnumerator`.
* **Version 5**: _Lazy_ implementation of `Converter` and `Filter`.
* _Horizontal_ versus _Vertical_ processing.

* Sequence generators

  * _Lazy_ iterators with `yield`
  * [_Generator_](https://en.wikipedia.org/wiki/Generator_(computer_programming))
  
***

* SLIDES: [isel-AVE-2021-week10-sequences](slides/isel-AVE-2021-week10-sequences.pdf)

***

## 16-06-2021: Lesson 25 - Generic methods (Chapter 12 CLR via C#)

* Generics:
  * Generic classes - classes with _type parameters_
  * Generic methods – methods with _type parameters_ ( `!=` _formal parameters_)
* Using a generic class or methos requires a _type argument_ for every _type parameter_
* Type inference of **type arguments**
* Sequences with generic methods, e.g. `Convert<T, R>()` and `Filter<T>()`
* `System` _Delegates_: `Func<T,R>` e `Predicate<T>`
  
***

* SLIDES: [isel-AVE-2021-week11-generics](slides/isel-AVE-2021-week11-generics.pdf)


***

## 21-06-2021: Lesson 26 - Exercise: reflection, interfaces and delegates

Pretende-se desenvolver uma biblioteca para definição e validação de regras
sobre **propriedades** de objectos. Uma regra é representada pela interface
`IValidation { bool Validate(object obj); }` (exemplos de implementações desta
interface: `Above18`, `NotNull`).

Uma instância de `Validator<T>` representa validadores para uma
**entidade de domínio** de tipo `T` (e.g. `Student`, `Artist`, `Track`, etc),
sobre a qual é possível acrescentar regras de validação para determinadas
**propriedades** (identificada pelo seu nome),  tal como apresentado no exemplo
seguinte:

<table>
<tr>
<td>

```csharp
Student s = new Student(); s.Age = 20; s.Name = "Anacleto";
Validator<Student> validator = new Validator<Student>()
                .AddValidation("Age", new Above18())
                .AddValidation("Name", new NotNull());
validator.Validate(s);
```

</td>
<td>

```csharp
class Student {
  public int Age {get; set; }
  public String Name{get; set; }
}
```

</tr>
</td>
<table>

Requisitos: 
* Não use qualquer tipo de colecção como `List`, `Dictionary` ou outra.
* Podem ser adicionados diferentes validações sobre a mesma propriedade.
* Uma instância de `Validator<T>` deve ser imutável. Ou seja,
`validator1` e `validator2` representam validadores diferentes no exemplo seguinte: 

```csharp
Validator<Student> validator1 = new Validator<Student>().AddValidation("Age", new Above18())
Validator<Student> validator2 = validator1.AddValidation("Name", new NotNull());
Student s = new Student(); s.Age = 20; s.Name = null;
validator1.Validate(s); // => succesful 
validator2.Validate(s); // => ValidationException
```

Exercício 1:

1. [1] (_warmup_) Implemente a classe `Above18`, que retorna `true` se o valor recebido por
parâmetro for superior a 18, ou `false` caso contrário.
1. [2] Implemente a classe `Validator<T>` tendo em conta que o método `Validate`
lança a exceção `ValidationException`, se falhar alguma das regras.

Exercício 2:

1. [2] **Sem alterar o código escrito anteriormente**, acrescente o necessário para
que seja suportada a adição de regras na forma de delegates do tipo `Func<W, bool>`,
conforme demonstra o exemplo seguinte. Se a propriedade indicada não for
do tipo W, então é lançada a exceção `TypeMismatchException`.
```csharp
Validator<Student> validator = new Validator<Student>().AddValidation<String>("Name", UtilMethods.Max50Chars);
/* ... */ 
class UtilMethods { 
    public static bool Max50Chars(String s) {     /* ... */ }
}
```
