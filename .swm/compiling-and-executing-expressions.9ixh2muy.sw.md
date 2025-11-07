---
title: Compiling and Executing Expressions
---
This document describes how an input expression is transformed into an executable function. The flow prepares the expression, packages and compiles it, and loads the compiled code for execution. This enables dynamic code evaluation, allowing expressions to be compiled and run at runtime.

# Preparing the Expression for Compilation

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="219">

---

In `compile`, we start by wrapping the input expression in a syntactic block, then extract free terms to capture any external variables. Thunks are created for these terms to preserve evaluation order. We verify the expression, and next, we call wrapInModule to encapsulate the expression and its dependencies in a module with a method that takes the free terms as parameters. This sets up the structure needed for later compilation and execution.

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

`wrapInModule` extracts free terms from the expression, creates a new module and class symbol, and sets up type info. It then builds a method in the module class, with parameters for each free term (as zero-arg functions). The method body is the original expression, with its owner changed to the new method symbol. The module definition is constructed, attributes are reset for cleanliness, and the cleaned module AST is returned.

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

After returning from wrapInModule in `compile`, we take the generated module definition and pass it to wrapInPackageAndCompile. This step wraps the module in a package, giving it a proper namespace so the compiler can process it as a complete compilation unit.

```scala
        val msym = wrapInPackageAndCompile(mdef.name, mdef)

```

---

</SwmSnippet>

## Packaging and Compiling the Module

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="206">

---

`wrapInPackageAndCompile` creates a package definition containing the module, wraps it in a CompilationUnit, and starts a compiler run at the namerPhase. It compiles the unit, checks for errors, and returns the symbol for the compiled tree. Next, we call compileUnits in Global to actually process the compilation unit.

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

## Processing Compilation Units

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1542">

---

In `compileUnits`, we kick off compilation for the provided units, starting from the specified phase. The actual work is done in compileUnitsInternal, which handles the details of compiling each unit.

```scala
    def compileUnits(units: List[CompilationUnit], fromPhase: Phase = firstPhase): Unit =
      compileUnitsInternal(units, fromPhase)
```

---

</SwmSnippet>

### Detailed Compilation of Units

See <SwmLink doc-title="Advancing Compilation Units Through Phases">[Advancing Compilation Units Through Phases](\.swm\advancing-compilation-units-through-phases.sprkh7u4.sw.md)</SwmLink>

### Internal Compilation Logic

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start compilation process"] --> node2{"Are there source code units to compile?"}
    click node1 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1544"
    click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1544"
    node2 -->|"No"| node4["End"]
    click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1544"
    node2 -->|"Yes"| node3["Begin compiling units"]
    click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1544"
    
    subgraph loop1["For each source code unit"]
      node3 --> node5["Compile unit starting from selected phase"]
      click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1544"
    end
    node5 --> node6["All units compiled"]
    click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:1544:1544"
    node6 --> node4
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

After returning from compileUnitsInternal in Global, any errors from compilation are handled, and the flow continues with the processed compilation units or symbols.

```scala
    private def compileUnitsInternal(units: List[CompilationUnit], fromPhase: Phase): Unit = {
```

---

</SwmSnippet>

## Loading and Invoking the Compiled Code

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Prepare to execute compiled code"] --> node2{"Is debug enabled?"}
    click node1 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:270:271"
    node2 -->|"Yes"| node3["Print generated class name"]
    click node2 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:271:271"
    node2 -->|"No"| node4["Find method and singleton instance"]
    node3 --> node4
    click node3 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:271:271"
    node4 --> node5["Invoke method with arguments"]
    click node4 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:273:276"
    node5 --> node6{"Does method return a value?"}
    click node5 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:291:291"
    node6 -->|"Yes"| node7["Return result from function"]
    click node6 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:293:293"
    node6 -->|"No"| node8["Return unit value from function"]
    click node7 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:293:293"
    click node8 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:292:292"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="270">

---

After returning from wrapInPackageAndCompile in `compile`, we use reflection to load the generated class, find the method, and invoke it on the singleton instance. The thunks for free terms are passed as arguments, and the result is returned, with special handling for void return types. The final output is a function that, when called, executes the compiled code.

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
