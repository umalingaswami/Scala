---
title: Inferring Type Arguments for Pattern Matching Types
---
This document describes how type arguments are inferred for pattern matching types. The system checks if the expected type is fully defined and infers type arguments directly when possible. If not, it uses approximation to deduce compatible type arguments, enabling flexible pattern matching even with incomplete type information.

# Inferring Type Arguments for Pattern Matching Types

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Start type inference"] --> node2{"Is expected type fully defined?"}
  click node1 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1146:1147"
  click node2 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1147:1147"
  node2 -->|"Yes"| node3["Infer type arguments for fully defined type"]
  click node3 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1117:1144"
  node3 -->|"Success"| node6["Return inferred type arguments"]
  node3 -->|"Failure"| node4["Infer type arguments for approximated type"]
  click node4 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1148:1167"
  node4 --> node5{"Is result type populated?"}
  click node5 openCode "src/reflect/scala/reflect/internal/Types.scala:4519:4554"
  node5 -->|"Yes"| node6["Return inferred type arguments"]
  click node6 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1165:1166"
  node5 -->|"No"| node7["Return no result"]
  click node7 openCode "src/compiler/scala/tools/nsc/typechecker/Infer.scala:1166:1167"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Start type inference"] --> node2{"Is expected type fully defined?"}
%%   click node1 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1146:1147"
%%   click node2 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1147:1147"
%%   node2 -->|"Yes"| node3["Infer type arguments for fully defined type"]
%%   click node3 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1117:1144"
%%   node3 -->|"Success"| node6["Return inferred type arguments"]
%%   node3 -->|"Failure"| node4["Infer type arguments for approximated type"]
%%   click node4 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1148:1167"
%%   node4 --> node5{"Is result type populated?"}
%%   click node5 openCode "<SwmPath>[src/…/internal/Types.scala](src/reflect/scala/reflect/internal/Types.scala)</SwmPath>:4519:4554"
%%   node5 -->|"Yes"| node6["Return inferred type arguments"]
%%   click node6 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1165:1166"
%%   node5 -->|"No"| node7["Return no result"]
%%   click node7 openCode "<SwmPath>[src/…/typechecker/Infer.scala](src/compiler/scala/tools/nsc/typechecker/Infer.scala)</SwmPath>:1166:1167"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="1146">

---

In <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1146:3:3" line-data="      def inferForApproxPt =">`inferForApproxPt`</SwmToken>, we start by checking if the prototype type (<SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1147:6:6" line-data="        if (isFullyDefined(pt)) {">`pt`</SwmToken>) is fully defined. This is necessary because if <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1147:6:6" line-data="        if (isFullyDefined(pt)) {">`pt`</SwmToken> isn't fully defined, inferring type arguments doesn't make sense. Only after confirming this do we move on to instantiate type parameters with wildcards and try to infer type arguments. This sets up the rest of the inference flow.

```scala
      def inferForApproxPt =
        if (isFullyDefined(pt)) {
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="167">

---

<SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="167:8:8" line-data="  private[typechecker] def isFullyDefined(tp: Type): Boolean = tp match {">`isFullyDefined`</SwmToken> checks if a type is concrete by recursively inspecting its structure. It handles all the different type cases in Scala's type system, making sure there are no unresolved type variables or wildcards left. If it can't decide directly, it tries to instantiate the type as a last resort.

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

Back in <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1146:3:3" line-data="      def inferForApproxPt =">`inferForApproxPt`</SwmToken>, after confirming the prototype type is fully defined, we call <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1148:1:1" line-data="          inferFor(pt.instantiateTypeParams(ptparams, WildcardType.fillList(ptparams.length))) flatMap { targs =&gt;">`inferFor`</SwmToken> with the type parameters instantiated as wildcards. This kicks off the actual inference of type arguments, which is only meaningful now that the type structure is concrete.

```scala
          inferFor(pt.instantiateTypeParams(ptparams, WildcardType.fillList(ptparams.length))) flatMap { targs =>
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/typechecker/Infer.scala" line="1117">

---

<SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1117:3:3" line-data="      def inferFor(pt: Type): Option[List[Type]] = {">`inferFor`</SwmToken> sets up fresh type variables for the undetermined parameters and plugs them into the result type. It only proceeds if the result type is a subtype of the expected type, then tries to solve the type variables using variance info and upper bounds. If it can't solve them, or the subtype check fails, it bails out early.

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

After getting type arguments from <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1148:1:1" line-data="          inferFor(pt.instantiateTypeParams(ptparams, WildcardType.fillList(ptparams.length))) flatMap { targs =&gt;">`inferFor`</SwmToken>, <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1146:3:3" line-data="      def inferForApproxPt =">`inferForApproxPt`</SwmToken> instantiates the constructor type and result type with those arguments, then creates fresh variables for the prototype parameters—deskolemizing GADTSkolems as needed. It then checks if the result type instance is populated with respect to these variables using <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1162:4:4" line-data="            if (isPopulated(resTpInst, ptV)) {">`isPopulated`</SwmToken>. If so, it finalizes the inference; otherwise, it gives up.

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

<SwmToken path="src/reflect/scala/reflect/internal/Types.scala" pos="4519:3:3" line-data="  def isPopulated(tp1: Type, tp2: Type): Boolean = {">`isPopulated`</SwmToken> checks if two types are compatible for pattern matching by doing more than just equality or subtyping. It looks at type references, variance, existentials, and base class relationships, and requires consistency in both directions. This is needed for the kind of type inference Scala does in pattern matching.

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

At the end of <SwmToken path="src/compiler/scala/tools/nsc/typechecker/Infer.scala" pos="1170:8:8" line-data="      inferFor(pt) orElse inferForApproxPt match {">`inferForApproxPt`</SwmToken>, we try both inference strategies and return the first one that works.

```scala
      inferFor(pt) orElse inferForApproxPt match {
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
