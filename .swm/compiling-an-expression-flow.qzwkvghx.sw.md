---
title: Compiling an expression flow
---
This document describes the flow of compiling an expression into executable code. The process begins by wrapping the expression in a module and creating a method to handle external references. The module is then packaged and compiled. Compilation units are processed starting from a specified phase. After compilation, the compiled class is loaded and a callable function is created to run the compiled code.

```mermaid
flowchart TD
 node1["Starting compilation and wrapping expression in a module"]:::HeadingStyle
 click node1 goToHeading "Starting compilation and wrapping expression in a module"
 node1 --> node2["Packaging and compiling the wrapped module"]:::HeadingStyle
 click node2 goToHeading "Packaging and compiling the wrapped module"
 node2 --> node3{"Are there compilation units to compile?
(Post-compilation handling in compileUnits)"}:::HeadingStyle
 click node3 goToHeading "Post-compilation handling in compileUnits"
 node3 -- Yes --> node4["Compiling compilation units
(Post-compilation handling in compileUnits)"]:::HeadingStyle
 click node4 goToHeading "Post-compilation handling in compileUnits"
 node3 -- No --> node5["Loading compiled class and creating invocation thunk"]:::HeadingStyle
 click node5 goToHeading "Loading compiled class and creating invocation thunk"
 node4 --> node5
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting compilation and wrapping expression in a module

This section describes the process of starting compilation by wrapping an expression in a module, extracting free terms, creating a wrapper module and method, compiling the module, and preparing it for dynamic invocation.

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="219">

---

In `compile` we start by building a syntactic block from the input expression and extracting free terms to handle external references lazily. Then we wrap the expression inside a generated module with a method that takes these free terms as parameters. This wrapping is necessary to create a self-contained unit that can be compiled and invoked dynamically. After wrapping, the module is compiled, loaded via reflection, and a thunk is returned that calls the compiled method with the free terms.

```scala
      def compile(expr0: Tree): () => Any = {
        val expr = build.SyntacticBlock(expr0 :: Nil)

        val freeTerms = expr.freeTerms // need to calculate them here, because later on they will be erased
        val thunks = freeTerms map (fte => () => fte.value) // need to be lazy in order not to distort evaluation order
        verify(expr)

        def wrapInModule(expr0: Tree): ModuleDef = {
          val (expr, freeTerms) = extractFreeTerms(expr0, wrapFreeTermRefs = true)

          val (obj, _) = rootMirror.EmptyPackageClass.newModuleAndClassSymbol(
            nextWrapperModuleName(), NoPosition, NoFlags)

          val minfo = ClassInfoType(List(ObjectTpe), newScope, obj.moduleClass)
          obj.moduleClass setInfo minfo
          obj setInfo obj.moduleClass.tpe

          val meth = obj.moduleClass.newMethod(newTermName(wrapperMethodName))
          def makeParam(schema: (FreeTermSymbol, TermName)) = {
            // see a detailed explanation of the STABLE trick in `GenSymbols.reifyFreeTerm`
            val (fv, name) = schema
            meth.newValueParameter(name, newFlags = if (fv.hasStableFlag) STABLE else 0) setInfo appliedType(definitions.FunctionClass(0).tpe, List(fv.tpe.resultType))
          }
          meth setInfo MethodType(freeTerms.map(makeParam _).toList, AnyTpe)
          minfo.decls enter meth
          def defOwner(tree: Tree): Symbol = tree find (_.isDef) map (_.symbol) match {
            case Some(sym) if sym != null && sym != NoSymbol => sym.owner
            case _ => NoSymbol
          }
          trace("wrapping ")(defOwner(expr) -> meth)
          val methdef = DefDef(meth, expr.changeOwner(defOwner(expr), meth))

          val moduledef = ModuleDef(
              obj,
              gen.mkTemplate(
                  List(TypeTree(ObjectTpe)),
                  noSelfType,
                  NoMods,
                  List(),
                  List(methdef),
                  NoPosition))
          trace("wrapped: ")(showAttributed(moduledef, printOwners = settings.Yshowsymowners.value, printKinds = settings.Yshowsymkinds.value))

          val cleanedUp = resetAttrs(moduledef)
          trace("cleaned up: ")(showAttributed(cleanedUp, printOwners = settings.Yshowsymowners.value, printKinds = settings.Yshowsymkinds.value))
          cleanedUp.asInstanceOf[ModuleDef]
        }

        val mdef = wrapInModule(expr)
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="226">

---

`wrapInModule` extracts free terms from the expression and wraps their references to delay evaluation. It creates new module and class symbols to represent the wrapper module. Then it sets up class info and module info to define the module's type. A method is created in the module class with parameters corresponding to the free terms, typed as functions returning the free term's result type. The expression's owner is changed to this method to maintain correct symbol ownership. Finally, the method and module definitions are constructed, attributes reset, and the cleaned module definition returned.

```scala
        def wrapInModule(expr0: Tree): ModuleDef = {
          val (expr, freeTerms) = extractFreeTerms(expr0, wrapFreeTermRefs = true)

          val (obj, _) = rootMirror.EmptyPackageClass.newModuleAndClassSymbol(
            nextWrapperModuleName(), NoPosition, NoFlags)

          val minfo = ClassInfoType(List(ObjectTpe), newScope, obj.moduleClass)
          obj.moduleClass setInfo minfo
          obj setInfo obj.moduleClass.tpe

          val meth = obj.moduleClass.newMethod(newTermName(wrapperMethodName))
          def makeParam(schema: (FreeTermSymbol, TermName)) = {
            // see a detailed explanation of the STABLE trick in `GenSymbols.reifyFreeTerm`
            val (fv, name) = schema
            meth.newValueParameter(name, newFlags = if (fv.hasStableFlag) STABLE else 0) setInfo appliedType(definitions.FunctionClass(0).tpe, List(fv.tpe.resultType))
          }
          meth setInfo MethodType(freeTerms.map(makeParam _).toList, AnyTpe)
          minfo.decls enter meth
          def defOwner(tree: Tree): Symbol = tree find (_.isDef) map (_.symbol) match {
            case Some(sym) if sym != null && sym != NoSymbol => sym.owner
            case _ => NoSymbol
          }
          trace("wrapping ")(defOwner(expr) -> meth)
          val methdef = DefDef(meth, expr.changeOwner(defOwner(expr), meth))

          val moduledef = ModuleDef(
              obj,
              gen.mkTemplate(
                  List(TypeTree(ObjectTpe)),
                  noSelfType,
                  NoMods,
                  List(),
                  List(methdef),
                  NoPosition))
          trace("wrapped: ")(showAttributed(moduledef, printOwners = settings.Yshowsymowners.value, printKinds = settings.Yshowsymkinds.value))

          val cleanedUp = resetAttrs(moduledef)
          trace("cleaned up: ")(showAttributed(cleanedUp, printOwners = settings.Yshowsymowners.value, printKinds = settings.Yshowsymkinds.value))
          cleanedUp.asInstanceOf[ModuleDef]
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="268">

---

After returning from `wrapInModule`, we wrap the generated module in a package and compile it using `wrapInPackageAndCompile`. This step creates a compilation unit with the module inside a package, which the compiler expects. It returns the symbol of the compiled module, which we use later to load the class and method via reflection in `compile`.

```scala
        val msym = wrapInPackageAndCompile(mdef.name, mdef)

```

---

</SwmSnippet>

## Packaging and compiling the wrapped module

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start: Receive packageName and code tree"] --> node2["Wrap code tree in package"]
    click node1 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:206:207"
    node2 --> node3["Create compilation unit with wrapped code"]
    click node2 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:207:209"
    node3 --> node4["Run compilation process"]
    click node3 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:210:213"
    node4 --> node5["Check for compilation errors"]
    click node4 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:213:214"
    node5 --> node6["Return symbol of compiled code"]
    click node5 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:214:217"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of packaging and compiling a wrapped module in the Scala compiler.

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="206">

---

`wrapInPackageAndCompile` takes the module definition, wraps it inside a package, and creates a new compilation unit with it. Then it starts a compiler run from the naming phase to compile this unit. After compilation, it returns the symbol of the compiled module, which is used later in `compile` to load and invoke the code.

```scala
      private def wrapInPackageAndCompile(packageName: TermName, tree: ImplDef): Symbol = {
        val pdef = PackageDef(Ident(packageName), List(tree))
        val unit = new CompilationUnit(NoSourceFile)
        unit.body = pdef

        val run = new Run
        reporter.reset()
        run.compileUnits(List(unit), run.namerPhase)
        throwIfErrors()

        tree.symbol
      }
```

---

</SwmSnippet>

## Starting compilation of compilation units

This section describes the compilation process of compilation units starting from a specified phase.

| Category       | Rule Name                  | Description                                                                                           |
| -------------- | -------------------------- | ----------------------------------------------------------------------------------------------------- |
| Business logic | Start from specified phase | The compilation must start from a specified phase, defaulting to the first phase if none is provided. |

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1542">

---

In `compileUnits` we receive a list of compilation units and a starting phase. We delegate the actual compilation to `compileUnitsInternal`, which handles the detailed compilation steps. This setup lets us control from which phase the compilation should start.

```scala
    def compileUnits(units: List[CompilationUnit], fromPhase: Phase = firstPhase): Unit =
      compileUnitsInternal(units, fromPhase)
```

---

</SwmSnippet>

### Internal compilation process of units

This section describes the internal compilation process of units in Scala 2, detailing how compilation units are handled and processed.

See <SwmLink doc-title="Compilation lifecycle management">[Compilation lifecycle management](\.swm\compilation-lifecycle-management.piacvy6l.sw.md)</SwmLink>

### Post-compilation handling in compileUnits

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start compileUnits"]
    click node1 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1550"
    node1 --> node2{"Are there compilation units in 'units' list?"}
    click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1550"
    node2 -->|"No"| node3["End - No units to compile"]
    click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1550"
    node2 -->|"Yes"| subgraph loop1["For each compilation unit in 'units'"]
        node4["Compile each unit starting from phase 'fromPhase'"]
        click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1550"
    end
    loop1 --> node5["End - Compilation complete"]
    click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1550"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

`compileUnitsInternal` is where the real compilation happens. It processes the compilation units starting from the given phase, updating symbols and compiler state. It's private because it's an internal implementation detail of the compiler.

```scala
    private def compileUnitsInternal(units: List[CompilationUnit], fromPhase: Phase): Unit = {
```

---

</SwmSnippet>

## Loading compiled class and creating invocation thunk

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start compile function"] --> node2["Get full class name"]
    click node1 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:270:271"
    node2 --> node3{"Is debug mode enabled?"}
    click node2 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:270:271"
    node3 -->|"Yes"| node4["Print generated class name"]
    click node3 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:271:272"
    node3 -->|"No"| node5["Load class by name"]
    click node5 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:273:275"
    node4 --> node5
    node5 --> node6["Find method to invoke"]
    click node6 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:274:275"
    node6 --> node7["Find singleton instance"]
    click node7 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:275:276"
    node7 --> node8["Invoke method with arguments"]
    click node8 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:291:294"
    node8 --> node9{"Does method return void?"}
    click node9 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:292:293"
    node9 -->|"Yes"| node10["Return unit ()"]
    click node10 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:292:293"
    node9 -->|"No"| node11["Return method result"]
    click node11 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:291:294"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="270">

---

After returning from `wrapInPackageAndCompile` in `compile`, we load the compiled class and method using Java reflection. We find the singleton instance of the module and the method named by wrapperMethodName. Then we return a thunk that, when called, invokes this method with the free terms passed as lazy thunks, preserving evaluation order.

```scala
        val className = msym.fullName
        if (settings.isDebug) println("generated: "+className)
        def moduleFileName(className: String) = className + "$"
        val jclazz = jClass.forName(moduleFileName(className), true, classLoader)
        val jmeth = jclazz.getDeclaredMethods.find(_.getName == wrapperMethodName).get
        val jfield = jclazz.getDeclaredFields.find(_.getName == NameTransformer.MODULE_INSTANCE_NAME).get
        val singleton = jfield.get(null)

        // @odersky writes: Not sure we will be able to drop this. I forgot the reason why we dereference () functions,
        // but there must have been one. So I propose to leave old version in comments to be resurrected if the problem resurfaces.
        // @Eugene writes: this dates back to the days when one could only reify functions
        // hence, blocks were translated into nullary functions, so
        // presumably, it was useful to immediately evaluate them to get the result of a block
        // @Eugene writes: anyways, I'll stash the old sources here in comments in case anyone wants to revive them
        // val result = jmeth.invoke(singleton, freeTerms map (sym => sym.asInstanceOf[FreeTermVar].value.asInstanceOf[AnyRef]): _*)
        // if (etpe.typeSymbol != FunctionClass(0)) result
        // else {
        //   val applyMeth = result.getClass.getMethod("apply")
        //   applyMeth.invoke(result)
        // }
        () => {
          val result = jmeth.invoke(singleton, thunks map (_.asInstanceOf[AnyRef]): _*)
          if (jmeth.getReturnType == java.lang.Void.TYPE) ()
          else result
        }
      }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
