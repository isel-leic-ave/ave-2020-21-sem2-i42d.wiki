**Aulas**:

- [15-03-2021: Lesson 00 - Introduction and planning.](#15-03-2021-lesson-00---introduction-and-planning)
- [15-03-2021: Lesson 01 - Modern VMs, e.g. JVM, CLR](#15-03-2021-lesson-01---modern-vms-eg-jvm-clr)
- [15-03-2021: Lesson 02 - Components and Metadata](#15-03-2021-lesson-02---components-and-metadata)
- [17-03-2021: Lesson 03 -  Programming with Metadata (Cap 4.2 Essential .Net)](#17-03-2021-lesson-03----programming-with-metadata-cap-42-essential-net)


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