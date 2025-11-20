---
title: >-
  VirtualCompiler and VirtualFileManager classes for in-memory Java and Scala
  compilation
---
# introduction

This document explains the design and main ideas behind the in-memory compilation setup for Java and Scala in <SwmPath>[src/…/testkit/VirtualCompilerTesting.scala](src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala)</SwmPath>. It answers these questions:

1. How does the system compile Java and Scala sources without touching the filesystem?
2. How are compiled class files stored and accessed in memory?
3. How does the Scala compiler integrate with this virtual setup?

# compiling java sources in memory

The method to compile Java sources, <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="60:3:3" line-data="  def compileJava(sources: (String, String)*): Unit = {">`compileJava`</SwmToken>, takes pairs of filenames and source code strings. It wraps each source string in an <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="63:3:3" line-data="        new InMemorySourcefile(new URI(&quot;vc:/&quot; + filename), content)">`InMemorySourcefile`</SwmToken>, which pretends to be a file but holds content in memory. This avoids filesystem dependencies and platform quirks.

The Java compiler task is created with a custom file manager (<SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="85:4:4" line-data="final class VirtualFileManager(dir: VirtualDirectory, del: StandardJavaFileManager)">`VirtualFileManager`</SwmToken>) that directs output class files into a virtual directory in memory instead of disk. The compilation is triggered by calling the task.

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="60">

---

This approach isolates Java compilation from the real filesystem, making tests more reliable and faster.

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
```

---

</SwmSnippet>

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="124">

---

&nbsp;

```scala
final class InMemorySourcefile(uri: URI, contents: String)
    extends SimpleJavaFileObject(uri, JavaFileObject.Kind.SOURCE) {
  override def getCharContent(ignoreEncodingErrors: Boolean) = contents
}
```

---

</SwmSnippet>

# storing and retrieving compiled class files

<SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="85:4:4" line-data="final class VirtualFileManager(dir: VirtualDirectory, del: StandardJavaFileManager)">`VirtualFileManager`</SwmToken> overrides methods to handle output and input of class files during Java compilation. When the compiler wants to write a class file, <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="90:5:5" line-data="  override def getJavaFileForOutput(">`getJavaFileForOutput`</SwmToken> returns a <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="99:3:3" line-data="    new SimpleJavaFileObject(uri, Kind.CLASS) {">`SimpleJavaFileObject`</SwmToken> backed by an <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="114:15:15" line-data="  private def mkFile(clasz: String): (AbstractFile, URI) = {">`AbstractFile`</SwmToken> inside a <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="85:9:9" line-data="final class VirtualFileManager(dir: VirtualDirectory, del: StandardJavaFileManager)">`VirtualDirectory`</SwmToken>. This means class files are stored in memory.

Similarly, <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="104:5:5" line-data="  override def getJavaFileForInput(loc: Location, clasz: String, kind: Kind): JavaFileObject = {">`getJavaFileForInput`</SwmToken> allows reading class files from the virtual directory when the compiler needs them on the classpath.

The helper method <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="98:12:12" line-data="    val (file, uri) = mkFile(clasz)">`mkFile`</SwmToken> constructs the path inside the virtual directory for a given class name, ensuring the directory structure matches package names.

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="85">

---

This design keeps all class files in memory, avoiding disk I/O and making the compilation environment self-contained.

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

# compiling scala sources in memory

The <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="73:3:3" line-data="  def compileScala(sources: (String, String)*): Unit = {">`compileScala`</SwmToken> method uses the Scala compiler Global instance configured to output class files into the same virtual directory. It creates compilation units from source strings and runs the compiler phases starting at the parser.

The Global instance is customized to include the virtual directory in its classpath, so it can find classes compiled in memory. This is done by overriding the platform's <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="52:5:5" line-data="        override val classPath = AggregateClassPath(List(">`classPath`</SwmToken> to aggregate the default classpath with the virtual directory classpath.

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="45">

---

This setup allows Scala sources to be compiled and loaded entirely in memory, consistent with the Java compilation approach.

```scala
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

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="73">

---

&nbsp;

```scala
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

# loading compiled classes

After compilation, the classloader method returns an <SwmToken path="src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" pos="82:3:3" line-data="    new AbstractFileClassLoader(output, getClass.getClassLoader)">`AbstractFileClassLoader`</SwmToken> rooted at the virtual directory. This classloader can load classes directly from the in-memory class files produced by either Java or Scala compilation.

<SwmSnippet path="/src/testkit/scala/tools/testkit/VirtualCompilerTesting.scala" line="81">

---

This completes the cycle of compiling sources and loading classes without touching the filesystem.

```scala
  def classloader: ClassLoader =
    new AbstractFileClassLoader(output, getClass.getClassLoader)
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
