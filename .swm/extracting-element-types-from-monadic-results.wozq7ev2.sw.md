---
title: Extracting element types from monadic results
---
This document explains how the element type is extracted from the monad result type of an unapply method, essential for pattern matching. It covers computing the unapply result type, symbol packing, existential type transformation, and extracting tuple components.

```mermaid
flowchart TD
 node1["Extracting the Monad Result Type"]:::HeadingStyle --> node2["Computing the Unapply Method's Result Type"]:::HeadingStyle
 click node1 goToHeading "Extracting the Monad Result Type"
 click node2 goToHeading "Computing the Unapply Method's Result Type"
 node2 --> node3["Existential Symbol Packing"]:::HeadingStyle
 click node3 goToHeading "Existential Symbol Packing"
 node3 --> node4{"Is unapply result an Option of a tuple?
(Extracting Tuple Component Types)"}:::HeadingStyle
 click node4 goToHeading "Extracting Tuple Component Types"
 node4 -->|"Yes"| node5{"Is tuple a Tuple1?"}
 node5 -->|"Yes"| node6["Return tuple as is
(Extracting Tuple Component Types)"]:::HeadingStyle
 node5 -->|"No"| node7["Return list of tuple component types
(Extracting Tuple Component Types)"]:::HeadingStyle
 node4 -->|"No"| node8["Return None or empty result
(Extracting Tuple Component Types)"]:::HeadingStyle
 click node6 goToHeading "Extracting Tuple Component Types"
 click node7 goToHeading "Extracting Tuple Component Types"
 click node8 goToHeading "Extracting Tuple Component Types"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Extracting the Monad Result Type

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Input: argument symbol (default unapplySelector)"] --> node2["Computing the Unapply Method's Result Type"]
    
    node2 --> node3["Symbol Packing with Context Ownership"]
    
    node3 --> node4["Existential Type Transformation"]
    
    node4 --> node5["Call elementTypeFromGet to derive element type"]
    click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:148:155"
    node5 --> node6["Return element type as result"]
    click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:148:155"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Computing the Unapply Method's Result Type"
node2:::HeadingStyle
click node3 goToHeading "Symbol Packing with Context Ownership"
node3:::HeadingStyle
click node4 goToHeading "Existential Type Transformation"
node4:::HeadingStyle
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" line="148">

---

In `resultOfGetInMonad` we begin by getting the unapply method's result type, which lets us figure out the monad's element type.

```scala
    private def resultOfGetInMonad(arg: Symbol = unapplySelector) =
      elementTypeFromGet(unapplyResultType(arg))

```

---

</SwmSnippet>

## Computing the Unapply Method's Result Type

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start unapplyResultType"] --> node2{"Is extractedBinder provided?"}
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:140:146"
    node2 -->|"Yes"| node3["Compute result type by applying extractedBinder"]
    click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:142:143"
    node2 -->|"No"| node4["Use function's result type directly"]
    click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:143:143"
    node3 --> node5["Pack symbols and final result type"]
    click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:142:143"
    node4 --> node5
    node5 --> node6["Return final unapply result type"]
    click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:145:146"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" line="140">

---

`unapplyResultType` figures out the type returned by the unapply method. It checks if there's a valid extracted binder symbol; if so, it applies the function's result type to that binder wrapped in a single type. Then it calls `packSymbols` to handle symbol packing with the parameters and final result type, which is key for correct type handling in the compiler.

```scala
    private def unapplyResultType(extractedBinder: Symbol = unapplySelector): Type = {
        val appliedToExtractedBinder =
          if (extractedBinder != NoSymbol) fun.tpe.resultType(List(SingleType(NoPrefix, extractedBinder)))
          else fun.tpe

        packSymbols(appliedToExtractedBinder.paramss.flatten, appliedToExtractedBinder.finalResultType)
      }
```

---

</SwmSnippet>

## Symbol Packing with Context Ownership

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Typers.scala" line="4375">

---

`packSymbols` wraps a global call adding the current context owner to correctly scope symbols during packing.

```scala
    def packSymbols(hidden: List[Symbol], tp: Type): Type = global.packSymbols(hidden, tp, context.owner)
```

---

</SwmSnippet>

## Existential Symbol Packing

<SwmSnippet path="/src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala" line="125">

---

`packSymbols` in ExistentialsAndSkolems.scala checks if there are hidden symbols. If none, it returns the type as is. Otherwise, it calls `existentialTransform` with the hidden symbols, type, and owner, passing `existentialAbstraction` as the creator function. This starts the process of transforming the type to handle existential quantification.

```scala
  final def packSymbols(hidden: List[Symbol], tp: Type, rawOwner: Symbol = NoSymbol): Type =
    if (hidden.isEmpty) tp
    else existentialTransform(hidden, tp, rawOwner)(existentialAbstraction(_, _))
}
```

---

</SwmSnippet>

## Existential Type Transformation

<SwmSnippet path="/src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala" line="95">

---

In `existentialTransform` we start by computing bounds for raw symbols excluding hidden ones using `existentialBoundsExcludingHidden`. Then for each raw symbol, we create a new existential symbol with the right owner and name, clone its bound info, and prepare substitutions to replace raw symbols with these new existentials. Finally, we call the creator function with the new symbols and substituted type to complete the transformation.

```scala
  final def existentialTransform[T](rawSyms: List[Symbol], tp: Type, rawOwner: Symbol = NoSymbol)(creator: (List[Symbol], Type) => T): T = {
    val allBounds = existentialBoundsExcludingHidden(rawSyms)
```

---

</SwmSnippet>

### Filtering and Adjusting Existential Bounds

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start existentialBoundsExcludingHidden"] --> loop1["For each symbol in hidden list"]
    
    subgraph loop1["For each symbol in hidden list"]
        node2{"Is type symbol hidden?"}
        node2 -->|"Yes"| node3["Recursively resolve upper bound"]
        node2 -->|"No"| node4["Use current type"]
        node3 --> node5{"Is upper bound a refined type?"}
        
        subgraph loop2["For each parent in refined type"]
            node6["Adjust parent with recursive bound resolution"]
        end
        
        node5 -->|"Yes"| node7["Adjust refined type with new parents"]
        node5 -->|"No"| node8["Use upper bound as is"]
        node7 --> node9["Calculate adjusted bound"]
        node8 --> node9
        node9 --> node10["Add symbol and bound to result map"]
    end
    node10 --> node11["Return map of adjusted existential bounds"]

    click node1 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:59:77"
    click node2 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:60:61"
    click node3 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:60:61"
    click node4 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:60:61"
    click node5 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:63:69"
    click node6 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:65:66"
    click node7 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:67:67"
    click node8 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:68:69"
    click node9 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:73:76"
    click node10 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:73:76"
    click node11 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:77:77"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala" line="59">

---

`existentialBoundsExcludingHidden` recursively adjusts upper bounds of hidden existential symbols to exclude them. It uses `safeBound` to climb up bounds until it finds a non-hidden symbol. For refined types, it applies this adjustment to all parents, creating a new refined type if needed. It returns a map from hidden symbols to their adjusted bounds, preserving polymorphic structures.

```scala
  private def existentialBoundsExcludingHidden(hidden: List[Symbol]): Map[Symbol, Type] = {
    @tailrec def safeBound(t: Type): Type =
      if (hidden contains t.typeSymbol) safeBound(t.typeSymbol.existentialBound.upperBound) else t

    def hiBound(s: Symbol): Type = safeBound(s.existentialBound.upperBound).resultType match {
      case tp @ RefinedType(parents, decls) =>
        val parents1 = parents mapConserve safeBound
        if (parents eq parents1) tp
        else copyRefinedType(tp, parents1, decls)
      case tp => tp
    }

    // Hanging onto lower bound in case anything interesting
    // happens with it.
    mapFrom(hidden)(s => s.existentialBound match {
      case GenPolyType(tparams, TypeBounds(lo, _)) => genPolyType(tparams, TypeBounds(lo, hiBound(s)))
      case _ => hiBound(s)
    })
  }
```

---

</SwmSnippet>

<SwmSnippet path="/src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala" line="63">

---

`hiBound` handles the upper bound of an existential symbol by applying `safeBound` and then pattern matching on the result. If it's a `RefinedType`, it applies `safeBound` to each parent and creates a new refined type only if parents changed. This preserves the structure while excluding hidden symbols.

```scala
    def hiBound(s: Symbol): Type = safeBound(s.existentialBound.upperBound).resultType match {
      case tp @ RefinedType(parents, decls) =>
        val parents1 = parents mapConserve safeBound
        if (parents eq parents1) tp
        else copyRefinedType(tp, parents1, decls)
      case tp => tp
    }
```

---

</SwmSnippet>

### Constructing New Existential Symbols and Substituting Types

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start existential transform"]
    subgraph loop1["For each raw symbol"]
        node2["Create new existential symbol with name"]
        node3{"Is symbol raw?"}
        node3 -->|"Yes"| node4["Assign rawOwner as owner"]
        node3 -->|"No"| node5["Assign symbol's owner"]
        node4 --> node6["Set info with substituted bounds"]
        node5 --> node6
        node6 --> node7["Collect new symbol"]
    end
    loop1 --> loop2
    subgraph loop2["For each new existential symbol"]
        node8["Modify info by substituting raw symbols"]
    end
    loop2 --> node9["Create final existential type with new symbols"]
    node9 --> node10["Return transformed type"]

    click node1 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:97:117"
    click node2 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:97:105"
    click node3 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:104:105"
    click node4 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:104:105"
    click node5 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:104:105"
    click node6 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:106:108"
    click node7 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:108:109"
    click node8 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:115:116"
    click node9 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:116:117"
    click node10 openCode "src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala:117:118"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/reflect/scala/reflect/internal/ExistentialsAndSkolems.scala" line="97">

---

We just returned from `existentialBoundsExcludingHidden`. Now in `existentialTransform`, for each raw symbol, we create a new existential symbol with the right owner and name, clone its bound info, and prepare substitutions to replace raw symbols with these new existentials. We then update the info of each new symbol with the substitution and call the creator function with the new symbols and the substituted type to finish the transformation.

```scala
    val typeParams: List[Symbol] = rawSyms map { sym =>
      val name = sym.name match {
        case x: TypeName  => x
        case x            => tpnme.singletonName(x)
      }
      def rawOwner0  = rawOwner orElse abort(s"no owner provided for existential transform over raw parameter: $sym")
      val bound      = allBounds(sym)
      val sowner     = if (isRawParameter(sym)) rawOwner0 else sym.owner
      val quantified = sowner.newExistential(name, sym.pos)

      quantified setInfo bound.cloneInfo(quantified)
    }
    // Higher-kinded existentials are not yet supported, but this is
    // tpeHK for when they are: "if a type constructor is expected/allowed,
    // tpeHK must be called instead of tpe."
    val typeParamTypes = typeParams map (_.tpeHK)
    def doSubst(info: Type) = info.subst(rawSyms, typeParamTypes)

    typeParams foreach (_ modifyInfo doSubst)
    creator(typeParams, doSubst(tp))
  }
```

---

</SwmSnippet>

## Extracting Tuple Component Types

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start resultOfGetInMonad"]
    node1 --> node2{"Is extractor result an Option of a tuple?"}
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:151:153"
    node2 -->|"Yes"| node3{"Is tuple a Tuple1?"}
    click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:151:153"
    node3 -->|"Yes"| node4["Return the tuple as is (do not unwrap)"]
    click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:151:153"
    node3 -->|"No"| node5["Return the list of tuple component types"]
    click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:151:153"
    node2 -->|"No"| node6["Return None or empty result"]
    click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala:151:153"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" line="151">

---

We just got back from `unapplyResultType`. Here in `resultOfGetInMonad`, we extract the component types of a tuple if the unapply returns an Option of a tuple. This helps us handle pattern matching on tuple elements correctly, and we explicitly avoid unwrapping Tuple1 to keep consistent behavior.

```scala
    // For a traditional extractor that returns an `Option[TupleN[..Ti..]]`, the component types `..Ti..`
    // Note, we do not unwrap a Tuple1... (similar for fromProductSelectors -- see pos/t796)
    private def fromTupleComponents: Option[List[Type]] =
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
