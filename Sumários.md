**Aulas**:
* _15-03-2021_ - [Lesson 00 - Introduction and planning](#aula-00)
* _15-03-2021_ - [Lesson 01 - Modern VMs, e.g. JVM, CLR](#aula-01)
* _15-03-2021_ - [Lesson 02 - Components and Metadata](#aula-02)

**Reference**: [Essential .NET, Volume 1: The Common Language
Runtime](https://www.oreilly.com/library/view/essential-net-volume/0201734117/),

---

## <a name="aula-00">Lesson 00 - Introduction and planning</a>

* Assessments
* Bibliography
* Lecturing methodology: zoom, git and slack
* Tools: .Net SDK https://dotnet.microsoft.com/download
***
* SLIDES: [isel-AVE-2021-week0-plan.pdf](slides/isel-AVE-2021-week0-plan.pdf)

## <a name="aula-01">Lesson 01 - Modern VMs, e.g. JVM, CLR</a>

* Virtual Execution Environment
* Informally _virtual machine_ or _runtime_
* C# is NOT a goal
* Historic evolution since Java to .Net nowadays
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure
* Examples of languages targeting .Net: C#, F#, VB,
* C# essentials is equal to Java, E.g. `class A { static void foo() { }}`
***
* SLIDES: [isel-AVE-2021-week1-components-and-metadata.pdf](slides/isel-AVE-2021-week1-components-and-metadata.pdf)

## <a name="aula-02">Lesson 02 - Components and Metadata</a>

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

