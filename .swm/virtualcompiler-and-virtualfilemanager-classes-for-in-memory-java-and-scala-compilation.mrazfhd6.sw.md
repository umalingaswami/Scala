---
title: >-
  VirtualCompiler and VirtualFileManager classes for in-memory Java and Scala
  compilation
---
# introduction

This document explains the design and implementation choices behind the <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="31:2:2" line-data="class VirtualCompiler {">`VirtualCompiler`</SwmToken> and <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="42:3:3" line-data="    new VirtualFileManager(output, dflt)">`VirtualFileManager`</SwmToken> classes, which enable in-memory compilation of Java and Scala code without touching the filesystem.

We will cover:

1. How the virtual compilation environment is set up to avoid filesystem dependencies.
2. How Java and Scala sources are compiled in memory.
3. How class files are managed and stored virtually during compilation.

# setting up the virtual compilation environment

The <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="31:2:2" line-data="class VirtualCompiler {">`VirtualCompiler`</SwmToken> class creates a virtual directory to hold compiled class files entirely in memory. This avoids platform-specific filesystem issues during testing or dynamic compilation.

The Java compiler instance is obtained from the system, and a custom <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="40:8:8" line-data="  lazy val fileManager: JavaFileManager = {">`JavaFileManager`</SwmToken> (<SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="42:3:3" line-data="    new VirtualFileManager(output, dflt)">`VirtualFileManager`</SwmToken>) is used to redirect output to the virtual directory instead of disk.

For Scala compilation, the Global compiler is configured to output class files to the same virtual directory. The classpath is extended to include this virtual directory so that compiled classes can be found during subsequent compilation phases.

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="36">

---

This setup isolates compilation artifacts from the real filesystem and allows tests or tools to run without side effects or dependencies on disk layout.

```scala
  /** The directory in which are placed classfiles. */
  lazy val output = new VirtualDirectory("out", maybeContainer = None)

  /** A javac file manager that places classfiles in `output`. */
  lazy val fileManager: JavaFileManager = {
    val dflt = javac.getStandardFileManager(null, Locale.ENGLISH, UTF_8)
    new VirtualFileManager(output, dflt)
  }

  /** A scala compiler. */
  lazy val scalac: Global = {
    val settings = new Settings()
    settings.usejavacp.value = true
    settings.outputDirs setSingleOutput output
    new Global(settings) {
      override lazy val platform = new super.GlobalPlatform() {
        override val classPath = AggregateClassPath(List(
          super.classPath,
          VirtualDirectoryClassPath(output),
        ))
      }
    }
  }
```

---

</SwmSnippet>

# compiling java and scala sources in memory

The <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="31:2:2" line-data="class VirtualCompiler {">`VirtualCompiler`</SwmToken> provides two methods: <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="60:3:3" line-data="  def compileJava(sources: (String, String)*): Unit = {">`compileJava`</SwmToken> and <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="73:3:3" line-data="  def compileScala(sources: (String, String)*): Unit = {">`compileScala`</SwmToken>.

<SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="60:3:3" line-data="  def compileJava(sources: (String, String)*): Unit = {">`compileJava`</SwmToken> takes pairs of filenames and source code strings, wraps them in <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="63:3:3" line-data="        new InMemorySourcefile(new URI(&quot;vc:/&quot; + filename), content)">`InMemorySourcefile`</SwmToken> objects (which present the source as JavaFileObjects), and invokes the Java compiler task with the virtual file manager. This compiles Java sources entirely in memory, writing class files to the virtual directory.

<SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="73:3:3" line-data="  def compileScala(sources: (String, String)*): Unit = {">`compileScala`</SwmToken> similarly takes filename-content pairs, creates Scala compilation units, and runs the Scala compiler phases starting from parsing. The output goes to the same virtual directory.

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="60">

---

Both methods avoid touching the real filesystem by using in-memory representations for sources and outputs.

```scala
  def compileJava(sources: (String, String)*): Unit = {
    val sourcefiles = sources.map {
      case (filename, content) =>
        new InMemorySourcefile(new URI("vc:/" + filename), content)
    }
    val writer = new OutputStreamWriter(System.out)
    assert {
      javac
        .getTask(writer, fileManager, null, null, null, sourcefiles.asJava)
        .call()
    }
  }

  def compileScala(sources: (String, String)*): Unit = {
    val run = new scalac.Run()
    val units = sources.map {
      case (filename, content) => scalac.newCompilationUnit(content, filename)
    }
    run.compileUnits(units.toList, run.parserPhase)
  }
```

---

</SwmSnippet>

# managing class files virtually during compilation

<SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="42:3:3" line-data="    new VirtualFileManager(output, dflt)">`VirtualFileManager`</SwmToken> extends <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="86:3:3" line-data="    extends ForwardingJavaFileManager[StandardJavaFileManager](del) {">`ForwardingJavaFileManager`</SwmToken> to intercept requests for output and input JavaFileObjects.

When the compiler wants to write a class file, <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="90:5:5" line-data="  override def getJavaFileForOutput(">`getJavaFileForOutput`</SwmToken> is called. This method creates a <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="99:3:3" line-data="    new SimpleJavaFileObject(uri, Kind.CLASS) {">`SimpleJavaFileObject`</SwmToken> backed by an <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="114:15:15" line-data="  private def mkFile(clasz: String): (AbstractFile, URI) = {">`AbstractFile`</SwmToken> inside the virtual directory, providing an output stream that writes into memory.

Similarly, <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="104:5:5" line-data="  override def getJavaFileForInput(loc: Location, clasz: String, kind: Kind): JavaFileObject = {">`getJavaFileForInput`</SwmToken> serves class files from the virtual directory when the compiler or runtime needs to read them.

The helper method <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="98:12:12" line-data="    val (file, uri) = mkFile(clasz)">`mkFile`</SwmToken> translates a class name into a path inside the virtual directory, ensuring class files are organized by package structure.

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="85">

---

This design lets the Java compiler read and write class files as if on disk, but all data stays in memory.

```scala
final class VirtualFileManager(dir: VirtualDirectory, del: StandardJavaFileManager)
    extends ForwardingJavaFileManager[StandardJavaFileManager](del) {
  import JavaFileManager.Location
  import JavaFileObject.Kind

  override def getJavaFileForOutput(
    loc: Location,
    clasz: String,
    kind: Kind,
    sibling: FileObject,
  ): JavaFileObject = {
    assert(loc == StandardLocation.CLASS_OUTPUT, loc)
    assert(kind == Kind.CLASS, kind)
    val (file, uri) = mkFile(clasz)
    new SimpleJavaFileObject(uri, Kind.CLASS) {
      override def openOutputStream() = file.output
    }
  }

  override def getJavaFileForInput(loc: Location, clasz: String, kind: Kind): JavaFileObject = {
    if (loc == StandardLocation.CLASS_PATH) {
      assert(kind == Kind.CLASS, kind)
      val (file, uri) = mkFile(clasz)
      new SimpleJavaFileObject(uri, Kind.CLASS) {
        override def openInputStream() = file.input
      }
    } else super.getJavaFileForInput(loc, clasz, kind)
  }

  private def mkFile(clasz: String): (AbstractFile, URI) = {
    val parts = clasz.split('.')
    val pkg = parts.init.foldLeft[AbstractFile](dir)(_ subdirectoryNamed _)
    val file = pkg.fileNamed(parts.last + ".class")
    val uri = new URI("vc:/" + parts.mkString("/") + ".class")
    (file, uri)
  }
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
