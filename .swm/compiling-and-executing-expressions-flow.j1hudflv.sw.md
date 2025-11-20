---
title: Compiling and executing expressions flow
---
This document describes compiling an expression by wrapping it into a module, compiling it in a package, and loading the compiled code to return an executable function. This enables dynamic execution of Scala expressions by producing a callable function encapsulating the compiled code and its free variables.

The main steps are:

- Wrapping the expression and extracting free terms
- Compiling the wrapped module in a package
- Loading the compiled code and returning an executable thunk

# Starting the compilation and wrapping expression

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Build expression and extract free terms"]
    click node1 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:219:225"
    node1 --> node2["Compiling the wrapped module in a package"]
    
    node2 --> node4["Loading compiled code and returning executable thunk"]
    
    node4 --> node5{"Is method return type void?"}
    node5 -->|"Yes"| node3["Loading compiled code and returning executable thunk"]
    node5 -->|"No"| node3["Loading compiled code and returning executable thunk"]
    
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Compiling the wrapped module in a package"
node2:::HeadingStyle
click node3 goToHeading "Loading compiled code and returning executable thunk"
node3:::HeadingStyle
click node4 goToHeading "Loading compiled code and returning executable thunk"
node4:::HeadingStyle
```

This section describes the process of starting the compilation of an expression by wrapping it into a module, compiling it, and preparing it for execution as a thunk.

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="219">

---

In `compile`, we start by wrapping the input expression into a syntactic block to standardize it and extract free terms. Then we verify the expression's correctness. Next, we define `wrapInModule` to create a module AST node that wraps the expression and its free terms as method parameters. This module is then compiled and loaded via reflection. Calling `wrapInPackageAndCompile` compiles this module, which is necessary to produce a class and method we can invoke later. This setup lets us return a thunk that calls the compiled method with the free terms when executed.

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
        val msym = wrapInPackageAndCompile(mdef.name, mdef)

```

---

</SwmSnippet>

## Compiling the wrapped module in a package

This section describes the process of wrapping a module in a package and compiling it from the namer phase to produce symbols and bytecode.

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="206">

---

`wrapInPackageAndCompile` puts the module in a package and compiles it from the namer phase, producing symbols and bytecode we can use next.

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

## Starting compilation of units

This section describes the process of starting compilation of units in the Scala compiler by forwarding compilation units and the starting phase to an internal method.

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1542">

---

In `compileUnits`, we just forward the list of compilation units and the starting phase to `compileUnitsInternal`. This hands off the actual compilation work to the internal method that runs the compiler phases.

```scala
    def compileUnits(units: List[CompilationUnit], fromPhase: Phase = firstPhase): Unit =
      compileUnitsInternal(units, fromPhase)
```

---

</SwmSnippet>

### Internal compilation of units

Internal compilation of units is a process within the Scala 2 repository that manages the compilation of individual code units internally to ensure consistency, correctness, and integration within the overall build.

See <SwmLink doc-title="Compilation phases processing flow">[Compilation phases processing flow](\.swm\compilation-phases-processing-flow.mj4nw16z.sw.md)</SwmLink>

### Post-compilation handling in compileUnits

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

We just returned from `compileUnitsInternal` which processed the compilation units through the compiler phases. This means the ASTs are now typed and ready for further steps or code generation.

```scala
    private def compileUnitsInternal(units: List[CompilationUnit], fromPhase: Phase): Unit = {
```

---

</SwmSnippet>

## Loading compiled code and returning executable thunk

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start compile function"] --> node2["Load generated class using classLoader"]
    click node1 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:270:271"
    node2 --> node3["Find method to invoke on class singleton"]
    click node2 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:273:275"
    node3 --> node4["Invoke method with arguments"]
    click node3 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:274:276"
    node4 --> node5{"Does method return void?"}
    click node4 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:291:293"
    node5 -->|"Yes"| node6["Return unit ()"]
    click node5 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:292:293"
    node5 -->|"No"| node7["Return method invocation result"]
    click node7 openCode "src/compiler/scala/tools/reflect/ToolBoxFactory.scala:291:293"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/ToolBoxFactory.scala" line="270">

---

We just returned from `wrapInPackageAndCompile` which compiled the module. Now in `compile`, we load the generated class and method via reflection. We find the singleton instance and the method named by `wrapperMethodName`. Finally, we return a zero-argument function (thunk) that calls this method with the free term thunks as arguments, delaying execution until needed.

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
