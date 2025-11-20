---
title: Inferring type arguments for approximate prototype types
---
This document explains the flow of inferring type arguments for an approximate prototype type with validation. The flow receives an approximate prototype type as input and attempts to infer type arguments that satisfy the type constraints. It first checks if the prototype type is fully defined, then instantiates its parameters with wildcards to attempt inference. After inference, it validates the inferred arguments by checking if the resulting type is compatible with the prototype. If validation passes, the inferred type arguments are returned; otherwise, no inference result is produced.

```mermaid
flowchart TD
  node1["Inferring types for approximate prototype types with validation checks
Is prototype type fully defined?
(Inferring types for approximate prototype types with validation checks)"]:::HeadingStyle
  node2["Return no inference result
(Inferring types for approximate prototype types with validation checks)"]:::HeadingStyle
  node3["Attempt to infer type arguments for prototype type
(Inferring types for approximate prototype types with validation checks)"]:::HeadingStyle
  node4["Is instantiated result type populated relative to prototype?
(Inferring types for approximate prototype types with validation checks)"]:::HeadingStyle
  node5["Return inferred type arguments
(Inferring types for approximate prototype types with validation checks)"]:::HeadingStyle

  node1 -->|"No"| node2
  node1 -->|"Yes"| node3
  node3 -->|"Inference fails"| node2
  node3 -->|"Inference succeeds"| node4
  node4 -->|"No"| node2
  node4 -->|"Yes"| node5

  click node1 goToHeading "Inferring types for approximate prototype types with validation checks"
  click node2 goToHeading "Inferring types for approximate prototype types with validation checks"
  click node3 goToHeading "Inferring types for approximate prototype types with validation checks"
  click node4 goToHeading "Inferring types for approximate prototype types with validation checks"
  click node5 goToHeading "Inferring types for approximate prototype types with validation checks"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Inferring types for approximate prototype types with validation checks

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is prototype type fully defined?"}
    click node1 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1146:1150"
    node1 -->|"No"| node2["Return None"]
    click node2 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1146:1150"
    node1 -->|"Yes"| node3["Instantiate type parameters with wildcards"]
    click node3 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1148:1150"
    node3 --> node4["Attempt inference for instantiated prototype type"]
    click node4 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1148:1167"
    node4 --> node5{"Is instantiated result type populated?"}
    click node5 openCode "src/reflect/scala/reflect/internal/Types.scala:4519:4554"
    node5 -->|"Yes"| node6["Return inferred type arguments"]
    click node6 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1148:1167"
    node5 -->|"No"| node2
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is prototype type fully defined?"}
%%     click node1 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1146:1150"
%%     node1 -->|"No"| node2["Return None"]
%%     click node2 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1146:1150"
%%     node1 -->|"Yes"| node3["Instantiate type parameters with wildcards"]
%%     click node3 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1148:1150"
%%     node3 --> node4["Attempt inference for instantiated prototype type"]
%%     click node4 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1148:1167"
%%     node4 --> node5{"Is instantiated result type populated?"}
%%     click node5 openCode "<SwmPath>[src/…/internal/Types.scala](src/reflect/scala/reflect/internal/Types.scala)</SwmPath>:4519:4554"
%%     node5 -->|"Yes"| node6["Return inferred type arguments"]
%%     click node6 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1148:1167"
%%     node5 -->|"No"| node2
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of inferring types for approximate prototype types with validation checks in the Scala 2 compiler.

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="1146">

---

In <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1146:3:3" line-data="      def inferForApproxPt =">`inferForApproxPt`</SwmToken>, we first verify that the prototype type is fully defined to ensure meaningful inference can happen. If it is, we move on to infer type arguments by instantiating with wildcards.

```scala
      def inferForApproxPt =
        if (isFullyDefined(pt)) {
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="167">

---

<SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="167:8:8" line-data="  private[typechecker] def isFullyDefined(tp: Type): Boolean = tp match {">`isFullyDefined`</SwmToken> checks if a type is fully specified by recursively examining its structure. It returns false for prototype or uninstantiated type variables, true for simple types, and recursively verifies components of compound types. If unsure, it tries to instantiate the type to decide.

```scala
  private[typechecker] def isFullyDefined(tp: Type): Boolean = tp match {
    case _: ProtoType | NoType                       => false
    case NoPrefix | ThisType(_) | ConstantType(_)    => true
    case TypeRef(pre, _, args)                       => isFullyDefined(pre) && (args forall isFullyDefined)
    case SingleType(pre, _)                          => isFullyDefined(pre)
    case RefinedType(ts, _)                          => ts forall isFullyDefined
    case TypeVar(_, constr) if constr.inst == NoType => false
    case _                                           => falseIfNoInstance { instantiate(tp); true }
  }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="1148">

---

After <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="167:8:8" line-data="  private[typechecker] def isFullyDefined(tp: Type): Boolean = tp match {">`isFullyDefined`</SwmToken> confirms the prototype type is concrete enough, <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1146:3:3" line-data="      def inferForApproxPt =">`inferForApproxPt`</SwmToken> calls <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1148:1:1" line-data="          inferFor(pt.instantiateTypeParams(ptparams, WildcardType.fillList(ptparams.length))) flatMap { targs =&gt;">`inferFor`</SwmToken> with the prototype type instantiated with wildcards. This tries to infer type arguments that fit the prototype, setting up the next steps in the flow.

```scala
          inferFor(pt.instantiateTypeParams(ptparams, WildcardType.fillList(ptparams.length))) flatMap { targs =>
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="1117">

---

<SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1117:3:3" line-data="      def inferFor(pt: Type): Option[List[Type]] = {">`inferFor`</SwmToken> creates fresh type variables for undetermined parameters and instantiates the result type with them. It checks if this instantiated result type is a subtype of the expected type. If yes, it uses variance info to solve for type arguments that satisfy constraints, returning them if successful.

```scala
      def inferFor(pt: Type): Option[List[Type]] = {
        val tvars   = undetparams map freshVar
        val resTpV  = resTp.instantiateTypeParams(undetparams, tvars)

        if (resTpV <:< pt) {
          try {
            // debuglog("TVARS "+ (tvars map (_.constr)))
            // look at the argument types of the primary constructor corresponding to the pattern
            val varianceFun: Variance.Extractor[Symbol] =
              if (ctorTp.paramTypes.isEmpty) varianceInType(ctorTp) else varianceInTypes(ctorTp.paramTypes)

            // Note: this is the only place where solvedTypes (or, indirectly, solve) is called
            // with upper = true.
            val targs = solvedTypes(tvars, undetparams, varianceFun, upper = true, lubDepth(resTp :: pt :: Nil))
            // checkBounds(tree, NoPrefix, NoSymbol, undetparams, targs, "inferred ")
            // no checkBounds here. If we enable it, test bug602 fails.
            // TODO: reinstate checkBounds, return params that fail to meet their bounds to undetparams
            Some(targs)
          } catch ifNoInstance { msg =>
            debuglog("NO INST "+ ((tvars, tvars map (_.constr))))
            NoConstructorInstanceError(tree, resTp, pt, msg)
            None
          }
        } else {
          debuglog("not a subtype: "+ resTpV +" </:< "+ pt)
          None
        }
      }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="1148">

---

After <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1148:1:1" line-data="          inferFor(pt.instantiateTypeParams(ptparams, WildcardType.fillList(ptparams.length))) flatMap { targs =&gt;">`inferFor`</SwmToken> returns inferred type arguments, <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1146:3:3" line-data="      def inferForApproxPt =">`inferForApproxPt`</SwmToken> instantiates the constructor type with these arguments and extracts the final result type. It then creates fresh type variables for the prototype parameters, deskolemizing GADT skolems to original skolems. It instantiates the prototype type with these variables and checks if the result type instance is populated relative to this. If yes, it instantiates the variables and returns the inferred arguments.

```scala
          inferFor(pt.instantiateTypeParams(ptparams, WildcardType.fillList(ptparams.length))) flatMap { targs =>
            val ctorTpInst = tree.tpe.instantiateTypeParams(undetparams, targs)
            val resTpInst  = skipImplicit(ctorTpInst.finalResultType)
            val ptvars     =
              ptparams map {
                // since instantiateTypeVar wants to modify the skolem that corresponds to the method's type parameter,
                // and it uses the TypeVar's origin to locate it, deskolemize the existential skolem to the method tparam skolem
                // (the existential skolem was created by adaptConstrPattern to introduce the type slack necessary to soundly deal with variant type parameters)
                case skolem if skolem.isGADTSkolem => freshVar(skolem.deSkolemize.asInstanceOf[TypeSymbol])
                case p => freshVar(p)
              }

            val ptV        = pt.instantiateTypeParams(ptparams, ptvars)

            if (isPopulated(resTpInst, ptV)) {
              ptvars foreach instantiateTypeVar
              debuglog("isPopulated "+ resTpInst +", "+ ptV +" vars= "+ ptvars)
              Some(targs)
            } else None
          }
        } else None

```

---

</SwmSnippet>

<SwmSnippet path="/src/reflect/scala/reflect/internal/Types.scala" line="4519">

---

<SwmToken path="src/reflect/scala/reflect/internal/Types.scala" pos="4519:3:3" line-data="  def isPopulated(tp1: Type, tp2: Type): Boolean = {">`isPopulated`</SwmToken> verifies that two types are structurally compatible, considering variance, existential types, and inheritance

```scala
  def isPopulated(tp1: Type, tp2: Type): Boolean = {
    def isConsistent(tp1: Type, tp2: Type): Boolean = (tp1.dealias, tp2.dealias) match {
      case (TypeRef(pre1, sym1, args1), TypeRef(pre2, sym2, args2)) =>
        assert(sym1 == sym2, (sym1, sym2))
        (    pre1 =:= pre2
          && forall3(args1, args2, sym1.typeParams) { (arg1, arg2, tparam) =>
               // if left-hand argument is a typevar, make it compatible with variance
               // this is for more precise pattern matching
               // todo: work this in the spec of this method
               // also: think what happens if there are embedded typevars?
               if (tparam.variance.isInvariant)
                 arg1 =:= arg2
               else !arg1.isInstanceOf[TypeVar] || {
                 if (tparam.variance.isContravariant) arg1 <:< arg2
                 else arg2 <:< arg1
               }
             }
        )
      case (et: ExistentialType, _) =>
        et.withTypeVars(isConsistent(_, tp2))
      case (_, et: ExistentialType) =>
        et.withTypeVars(isConsistent(tp1, _))
      case (_, _) =>
        throw new MatchError((tp1, tp2))
    }

    def check(tp1: Type, tp2: Type) = {
      val sym1 = tp1.typeSymbol
      if (sym1.isClass && sym1.hasFlag(FINAL) && sym1 != SingletonClass)
        tp1 <:< tp2 || isNumericValueClass(sym1) && isNumericValueClass(tp2.typeSymbol)
      else tp1.baseClasses forall (bc =>
        tp2.baseTypeIndex(bc) < 0 || isConsistent(tp1.baseType(bc), tp2.baseType(bc)))
    }

    check(tp1, tp2) && check(tp2, tp1)
  }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="1170">

---

After returning from <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1162:4:4" line-data="            if (isPopulated(resTpInst, ptV)) {">`isPopulated`</SwmToken>, <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1170:8:8" line-data="      inferFor(pt) orElse inferForApproxPt match {">`inferForApproxPt`</SwmToken> uses its result to decide if the inferred type arguments are valid. This snippet shows the inference strategy trying <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1170:1:1" line-data="      inferFor(pt) orElse inferForApproxPt match {">`inferFor`</SwmToken> first, then falling back to <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1170:8:8" line-data="      inferFor(pt) orElse inferForApproxPt match {">`inferForApproxPt`</SwmToken> if needed, improving robustness.

```scala
      inferFor(pt) orElse inferForApproxPt match {
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
