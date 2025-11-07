---
title: Optimizing Pattern-Matching Switch Cases
---
This document describes how a list of pattern-matching cases is transformed into an optimized set of switch cases for pattern matching. The flow ensures that only reachable cases are included, redundant cases are removed, and guarded cases are efficiently collapsed or merged. The result is a finalized list of switch cases, ready for efficient pattern matching.

```mermaid
flowchart TD
  node1["Switch Case Generation and Preprocessing"]:::HeadingStyle
  click node1 goToHeading "Switch Case Generation and Preprocessing"
  node1 --> node2{"Are all cases reachable?
(Detecting Unreachable Pattern Cases)"}:::HeadingStyle
  click node2 goToHeading "Detecting Unreachable Pattern Cases"
  node2 -->|"No"| node5["Final Switch Case Assembly"]:::HeadingStyle
  click node5 goToHeading "Final Switch Case Assembly"
  node2 -->|"Yes"| node3{"Do cases have guards?"}
  node3 -->|"No"| node5
  node3 -->|"Yes"| node4["Collapsing Guarded Pattern Cases"]:::HeadingStyle
  click node4 goToHeading "Collapsing Guarded Pattern Cases"
  node4 --> node5
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Switch Case Generation and Preprocessing

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1{"Are there zero or one cases?"}
  click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:419:420"
  node1 -->|"Yes"| node2["Return empty list"]
  click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:419:419"
  node1 -->|"No"| node3["Detecting Unreachable Pattern Cases"]
  
  node3 --> node4{"Are all cases reachable?"}
  click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:468:470"
  node4 -->|"No"| node2
  node4 -->|"Yes"| node5{"Do all cases lack guards?"}
  click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:471:473"
  node5 -->|"Yes"| node6["Return cases (add default if needed)"]
  click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:471:473"
  node5 -->|"No"| node7["Collapsing Guarded Pattern Cases"]
  
  node7 -->|"Collapse failed"| node2
  node7 -->|"Collapse succeeded"| node6
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node3 goToHeading "Detecting Unreachable Pattern Cases"
node3:::HeadingStyle
click node7 goToHeading "Collapsing Guarded Pattern Cases"
node7:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1{"Are there zero or one cases?"}
%%   click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:419:420"
%%   node1 -->|"Yes"| node2["Return empty list"]
%%   click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:419:419"
%%   node1 -->|"No"| node3["Detecting Unreachable Pattern Cases"]
%%   
%%   node3 --> node4{"Are all cases reachable?"}
%%   click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:468:470"
%%   node4 -->|"No"| node2
%%   node4 -->|"Yes"| node5{"Do all cases lack guards?"}
%%   click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:471:473"
%%   node5 -->|"Yes"| node6["Return cases (add default if needed)"]
%%   click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:471:473"
%%   node5 -->|"No"| node7["Collapsing Guarded Pattern Cases"]
%%   
%%   node7 -->|"Collapse failed"| node2
%%   node7 -->|"Collapse succeeded"| node6
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node3 goToHeading "Detecting Unreachable Pattern Cases"
%% node3:::HeadingStyle
%% click node7 goToHeading "Collapsing Guarded Pattern Cases"
%% node7:::HeadingStyle
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="417">

---

In <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="417:3:3" line-data="      def apply(cases: List[(Symbol, List[TreeMaker])], pt: Type): List[CaseDef] =">`apply`</SwmToken>, we process cases by their <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="417:16:16" line-data="      def apply(cases: List[(Symbol, List[TreeMaker])], pt: Type): List[CaseDef] =">`TreeMaker`</SwmToken> type, build CaseDefs, and check for unreachable cases with <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="468:7:7" line-data="          val allReachable = unreachableCase(caseDefsWithGuards).map(cd =&gt; reportUnreachable(cd.body.pos)).isEmpty">`unreachableCase`</SwmToken> to avoid generating unsafe switch code.

```scala
      def apply(cases: List[(Symbol, List[TreeMaker])], pt: Type): List[CaseDef] =
        // generate if-then-else for 1 case switch (avoids verify error... can't imagine a one-case switch being faster than if-then-else anyway)
        if (cases.isEmpty || cases.tail.isEmpty) Nil
        else {
          val caseDefs = traverseOpt(cases) { case (scrutSym, makers) =>
            makers match {
              // default case
              case GuardAndBodyTreeMakers(guard, body) =>
                Some(defaultCase(scrutSym, guard, body))
              // constant (or typetest for typeSwitch)
              case SwitchableTreeMaker(pattern) :: GuardAndBodyTreeMakers(guard, body) =>
                Some(CaseDef(pattern, guard, body))
              // alternatives
              case AlternativesTreeMaker(_, altss, pos) :: GuardAndBodyTreeMakers(guard, body) if alternativesSupported =>
                // succeed iff they were all switchable
                val switchableAlts = traverseOpt(altss) {
                  case SwitchableTreeMaker(pattern) :: Nil =>
                    Some(pattern)
                  case _ =>
                    None
                }

                switchableAlts map { switchableAlts =>
                  def extractConst(t: Tree) = t match {
                    case Literal(const) => const
                    case _              => t
                  }
                  // scala/bug#7290 Discard duplicate alternatives that would crash the backend
                  val distinctAlts = distinctBy(switchableAlts)(extractConst)
                  if (distinctAlts.size < switchableAlts.size) {
                    val duplicated = switchableAlts.groupBy(extractConst).flatMap(_._2.drop(1).take(1)) // report the first duplicated
                    typer.context.warning(pos,
                      s"Pattern contains duplicate alternatives: ${duplicated.mkString(", ")}",
                      WarningCategory.OtherMatchAnalysis)
                  }
                  CaseDef(Alternative(distinctAlts), guard, body)
                }
              case _ =>
                // debug.patmat("can't emit switch for "+ makers)
                None //failure (can't translate pattern to a switch)
            }
          }

          val caseDefsWithGuards = caseDefs match {
            case None      => return Nil
            case Some(cds) => cds
          }

          // a switch with duplicate cases yields a verify error,
          // and a switch with duplicate cases and guards cannot soundly be rewritten to an unguarded switch
          // (even though the verify error would disappear, the behaviour would change)
          val allReachable = unreachableCase(caseDefsWithGuards).map(cd => reportUnreachable(cd.body.pos)).isEmpty

```

---

</SwmSnippet>

## Detecting Unreachable Pattern Cases

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start checking cases for reachability"]
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:404:406"
    subgraph loop1["For each case in the list"]
      node1 --> node2{"Is current case a default case or subsumed by another?"}
      
      node2 -->|"Yes"| node3["Return next case as unreachable"]
      click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:407:407"
      node2 -->|"No"| node4{"Is guard always false?"}
      
      node4 -->|"Yes"| node3
      node4 -->|"No"| node1
    end
    node1 --> node5["No unreachable case found"]
    click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:411:411"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Pattern Implication Between Cases"
node2:::HeadingStyle
click node4 goToHeading "Final Unreachable Case Detection"
node4:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start checking cases for reachability"]
%%     click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:404:406"
%%     subgraph loop1["For each case in the list"]
%%       node1 --> node2{"Is current case a default case or subsumed by another?"}
%%       
%%       node2 -->|"Yes"| node3["Return next case as unreachable"]
%%       click node3 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:407:407"
%%       node2 -->|"No"| node4{"Is guard always false?"}
%%       
%%       node4 -->|"Yes"| node3
%%       node4 -->|"No"| node1
%%     end
%%     node1 --> node5["No unreachable case found"]
%%     click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:411:411"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node2 goToHeading "Pattern Implication Between Cases"
%% node2:::HeadingStyle
%% click node4 goToHeading "Final Unreachable Case Detection"
%% node4:::HeadingStyle
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="404">

---

In <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="404:3:3" line-data="      def unreachableCase(cases: List[CaseDef]): Option[CaseDef] = {">`unreachableCase`</SwmToken>, we start by looping through the cases, using predicates like <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="407:15:15" line-data="          case head :: next :: _ if isDefault(head)                                    =&gt; Some(next) // subsumed by the next case, but faster">`isDefault`</SwmToken> and <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="408:12:12" line-data="          case head :: rest if !isGuardedCase(head) || head.guard.tpe =:= ConstantTrue =&gt; rest find caseImplies(head) match { case s @ Some(_) =&gt; s case None =&gt; loop(rest) }">`isGuardedCase`</SwmToken> to spot unreachable ones. We call <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="408:35:35" line-data="          case head :: rest if !isGuardedCase(head) || head.guard.tpe =:= ConstantTrue =&gt; rest find caseImplies(head) match { case s @ Some(_) =&gt; s case None =&gt; loop(rest) }">`caseImplies`</SwmToken> to check if any later case logically covers the current one, which is key for finding cases that can't be matched.

```scala
      def unreachableCase(cases: List[CaseDef]): Option[CaseDef] = {
        @tailrec
        def loop(cases: List[CaseDef]): Option[CaseDef] = cases match {
          case head :: next :: _ if isDefault(head)                                    => Some(next) // subsumed by the next case, but faster
          case head :: rest if !isGuardedCase(head) || head.guard.tpe =:= ConstantTrue => rest find caseImplies(head) match { case s @ Some(_) => s case None => loop(rest) }
```

---

</SwmSnippet>

### Pattern Implication Between Cases

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Given two pattern cases"] --> node2["Extract patterns from cases"]
  click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:384:384"
  node2 --> node3["Check if first pattern always implies the second (patternImplies)"]
  click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:384:384"
  node3 --> node4{"Does implication hold?"}
  click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:384:384"
  node4 -->|"Yes"| node5["First case guarantees the second"]
  click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:384:384"
  node4 -->|"No"| node6["No guarantee between cases"]
  click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:384:384"
  click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:384:384"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Given two pattern cases"] --> node2["Extract patterns from cases"]
%%   click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:384:384"
%%   node2 --> node3["Check if first pattern always implies the second (<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="384:21:21" line-data="      private def caseImplies(x: CaseDef)(y: CaseDef) = patternImplies(x.pat)(y.pat)">`patternImplies`</SwmToken>)"]
%%   click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:384:384"
%%   node3 --> node4{"Does implication hold?"}
%%   click node3 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:384:384"
%%   node4 -->|"Yes"| node5["First case guarantees the second"]
%%   click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:384:384"
%%   node4 -->|"No"| node6["No guarantee between cases"]
%%   click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:384:384"
%%   click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:384:384"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="384">

---

<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="384:5:5" line-data="      private def caseImplies(x: CaseDef)(y: CaseDef) = patternImplies(x.pat)(y.pat)">`caseImplies`</SwmToken> checks if one case's pattern always matches when another does, by delegating to <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="384:21:21" line-data="      private def caseImplies(x: CaseDef)(y: CaseDef) = patternImplies(x.pat)(y.pat)">`patternImplies`</SwmToken>. This is how we spot redundant cases.

```scala
      private def caseImplies(x: CaseDef)(y: CaseDef) = patternImplies(x.pat)(y.pat)
```

---

</SwmSnippet>

### Pattern Matching and Type Implication

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Does pattern x always match pattern y?"]
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:385:399"
    node1 --> node2{"Is x an alternative?"}
    click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:387:387"
    subgraph loop1["For each alternative in x"]
      node2 -->|"Yes"| node3["Check if any alternative in x matches y"]
      click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:387:387"
      node3 --> node15["Return true if any alternative matches"]
      click node15 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:387:387"
    end
    node2 -->|"No"| node4{"Is y an alternative?"}
    click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:388:388"
    subgraph loop2["For each alternative in y"]
      node4 -->|"Yes"| node5["Check if x matches any alternative in y"]
      click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:388:388"
      node5 --> node16["Return true if any alternative matches"]
      click node16 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:388:388"
    end
    node4 -->|"No"| node6{"Are both literals with equal values?"}
    click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:390:390"
    node6 -->|"Yes"| node7["Return true"]
    click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:390:390"
    node6 -->|"No"| node8{"Is x a wildcard?"}
    click node8 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:391:391"
    node8 -->|"Yes"| node9["Return true"]
    click node9 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:391:391"
    node8 -->|"No"| node10{"Are both typed wildcards and does type of y imply type of x?"}
    click node10 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:393:393"
    node10 -->|"Yes"| node11["Return true if type of y implies type of x"]
    click node11 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala:55:67"
    node10 -->|"No"| node12{"Are there binders to ignore?"}
    click node12 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:394:397"
    node12 -->|"Yes"| node13["Ignore binders and check implication"]
    click node13 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:394:397"
    node12 -->|"No"| node14["Return false"]
    click node14 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:398:399"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Does pattern x always match pattern y?"]
%%     click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:385:399"
%%     node1 --> node2{"Is x an alternative?"}
%%     click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:387:387"
%%     subgraph loop1["For each alternative in x"]
%%       node2 -->|"Yes"| node3["Check if any alternative in x matches y"]
%%       click node3 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:387:387"
%%       node3 --> node15["Return true if any alternative matches"]
%%       click node15 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:387:387"
%%     end
%%     node2 -->|"No"| node4{"Is y an alternative?"}
%%     click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:388:388"
%%     subgraph loop2["For each alternative in y"]
%%       node4 -->|"Yes"| node5["Check if x matches any alternative in y"]
%%       click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:388:388"
%%       node5 --> node16["Return true if any alternative matches"]
%%       click node16 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:388:388"
%%     end
%%     node4 -->|"No"| node6{"Are both literals with equal values?"}
%%     click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:390:390"
%%     node6 -->|"Yes"| node7["Return true"]
%%     click node7 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:390:390"
%%     node6 -->|"No"| node8{"Is x a wildcard?"}
%%     click node8 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:391:391"
%%     node8 -->|"Yes"| node9["Return true"]
%%     click node9 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:391:391"
%%     node8 -->|"No"| node10{"Are both typed wildcards and does type of y imply type of x?"}
%%     click node10 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:393:393"
%%     node10 -->|"Yes"| node11["Return true if type of y implies type of x"]
%%     click node11 openCode "<SwmPath>[src/…/patmat/MatchAnalysis.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala)</SwmPath>:55:67"
%%     node10 -->|"No"| node12{"Are there binders to ignore?"}
%%     click node12 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:394:397"
%%     node12 -->|"Yes"| node13["Ignore binders and check implication"]
%%     click node13 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:394:397"
%%     node12 -->|"No"| node14["Return false"]
%%     click node14 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:398:399"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="385">

---

In <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="385:5:5" line-data="      private def patternImplies(x: Tree)(y: Tree): Boolean = (x, y) match {">`patternImplies`</SwmToken>, we recursively check if one pattern implies another, handling alternatives, literals, wildcards, and type tests. For Typed patterns, we call into <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala" pos="441:2:2" line-data="trait MatchAnalysis extends MatchApproximation {">`MatchAnalysis`</SwmToken> to check type implication, which is needed for correct handling of <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala" pos="60:27:27" line-data="    // this allows us to reuse subtyping as a model for implication between instanceOf tests">`instanceOf`</SwmToken> checks.

```scala
      private def patternImplies(x: Tree)(y: Tree): Boolean = (x, y) match {
        // since alternatives are flattened, must treat them as separate cases
        case (Alternative(pats), _) => pats.exists(p => patternImplies(p)(y))
        case (_, Alternative(pats)) => pats.exists(q => patternImplies(x)(q))
        // regular switch
        case (Literal(Constant(cx)), Literal(Constant(cy))) => cx == cy
        case (Ident(nme.WILDCARD), _)                       => true
        // type-switch for catch
        case (Typed(Ident(nme.WILDCARD), tpX), Typed(Ident(nme.WILDCARD), tpY)) => instanceOfTpImplies(tpY.tpe, tpX.tpe)
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala" line="55">

---

<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala" pos="55:3:3" line-data="  def instanceOfTpImplies(tp: Type, tpImplied: Type) = {">`instanceOfTpImplies`</SwmToken> normalizes the implied type to Any for value or reference types, then uses subtyping to check if one type implies another. This makes <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala" pos="60:27:27" line-data="    // this allows us to reuse subtyping as a model for implication between instanceOf tests">`instanceOf`</SwmToken> checks consistent and avoids edge cases in Scala's type system.

```scala
  def instanceOfTpImplies(tp: Type, tpImplied: Type) = {
    val tpValue = isPrimitiveValueType(tp)

    // pretend we're comparing to Any when we're actually comparing to AnyVal or AnyRef
    // (and the subtype is respectively a value type or not a value type)
    // this allows us to reuse subtyping as a model for implication between instanceOf tests
    // the latter don't see a difference between AnyRef, Object or Any when comparing non-value types -- scala/bug#6022
    val tpImpliedNormalizedToAny =
      if (tpImplied =:= (if (tpValue) AnyValTpe else AnyRefTpe)) AnyTpe
      else tpImplied

    tp <:< tpImpliedNormalizedToAny
  }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="394">

---

Back in <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="395:24:24" line-data="        case (Bind(_, x), Bind(_, y))                                           =&gt; patternImplies(x)(y)">`patternImplies`</SwmToken>, after checking type implication with <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchAnalysis.scala" pos="441:2:2" line-data="trait MatchAnalysis extends MatchApproximation {">`MatchAnalysis`</SwmToken>, we handle binders by peeling them off and recursively checking the underlying patterns. If none of the cases match, we return false.

```scala
        // peel off binders -- they don't influence matching
        case (Bind(_, x), Bind(_, y))                                           => patternImplies(x)(y)
        case (Bind(_, x), y)                                                    => patternImplies(x)(y)
        case (x, Bind(_, y))                                                    => patternImplies(x)(y)
        case _                                                                  => false
      }
```

---

</SwmSnippet>

### Final Unreachable Case Detection

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start checking pattern match cases"]
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:406:414"
    subgraph loop1["For each case in the list"]
      node2{"Default case followed by another?"}
      click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:407:407"
      node2 -->|"Yes"| node3["Next case is unreachable"]
      click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:407:407"
      node2 -->|"No"| node4{"Unguarded or always true?"}
      click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:408:408"
      node4 -->|"Yes"| node5{"Any following case implied by this one?"}
      click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:408:408"
      node5 -->|"Yes"| node6["Following case is unreachable"]
      click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:408:408"
      node5 -->|"No"| node7{"Current case always false?"}
      click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:409:409"
      node4 -->|"No"| node7
      node7 -->|"Yes"| node8["Current case is unreachable"]
      click node8 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:409:409"
      node7 -->|"No"| node9["Check next case"]
      click node9 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:410:410"
    end
    node9 --> node10["No unreachable case found"]
    click node10 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:411:411"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start checking pattern match cases"]
%%     click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:406:414"
%%     subgraph loop1["For each case in the list"]
%%       node2{"Default case followed by another?"}
%%       click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:407:407"
%%       node2 -->|"Yes"| node3["Next case is unreachable"]
%%       click node3 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:407:407"
%%       node2 -->|"No"| node4{"Unguarded or always true?"}
%%       click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:408:408"
%%       node4 -->|"Yes"| node5{"Any following case implied by this one?"}
%%       click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:408:408"
%%       node5 -->|"Yes"| node6["Following case is unreachable"]
%%       click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:408:408"
%%       node5 -->|"No"| node7{"Current case always false?"}
%%       click node7 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:409:409"
%%       node4 -->|"No"| node7
%%       node7 -->|"Yes"| node8["Current case is unreachable"]
%%       click node8 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:409:409"
%%       node7 -->|"No"| node9["Check next case"]
%%       click node9 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:410:410"
%%     end
%%     node9 --> node10["No unreachable case found"]
%%     click node10 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:411:411"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="409">

---

Back in <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="404:3:3" line-data="      def unreachableCase(cases: List[CaseDef]): Option[CaseDef] = {">`unreachableCase`</SwmToken>, after implication checks, we keep looping to catch any unreachable cases.

```scala
          case head :: _ if head.guard.tpe =:= ConstantFalse                           => Some(head)
          case _ :: rest                                                               => loop(rest)
          case _                                                                       => None
        }
        loop(cases)
      }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="406">

---

<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="406:3:3" line-data="        def loop(cases: List[CaseDef]): Option[CaseDef] = cases match {">`loop`</SwmToken> walks through the cases, using <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="407:15:15" line-data="          case head :: next :: _ if isDefault(head)                                    =&gt; Some(next) // subsumed by the next case, but faster">`isDefault`</SwmToken> and <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="408:12:12" line-data="          case head :: rest if !isGuardedCase(head) || head.guard.tpe =:= ConstantTrue =&gt; rest find caseImplies(head) match { case s @ Some(_) =&gt; s case None =&gt; loop(rest) }">`isGuardedCase`</SwmToken> to decide how to process each. It checks guards against <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="408:27:27" line-data="          case head :: rest if !isGuardedCase(head) || head.guard.tpe =:= ConstantTrue =&gt; rest find caseImplies(head) match { case s @ Some(_) =&gt; s case None =&gt; loop(rest) }">`ConstantTrue`</SwmToken> and <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="409:19:19" line-data="          case head :: _ if head.guard.tpe =:= ConstantFalse                           =&gt; Some(head)">`ConstantFalse`</SwmToken>, and calls <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="408:35:35" line-data="          case head :: rest if !isGuardedCase(head) || head.guard.tpe =:= ConstantTrue =&gt; rest find caseImplies(head) match { case s @ Some(_) =&gt; s case None =&gt; loop(rest) }">`caseImplies`</SwmToken> to see if any later case covers the current one, helping spot unreachable cases.

```scala
        def loop(cases: List[CaseDef]): Option[CaseDef] = cases match {
          case head :: next :: _ if isDefault(head)                                    => Some(next) // subsumed by the next case, but faster
          case head :: rest if !isGuardedCase(head) || head.guard.tpe =:= ConstantTrue => rest find caseImplies(head) match { case s @ Some(_) => s case None => loop(rest) }
          case head :: _ if head.guard.tpe =:= ConstantFalse                           => Some(head)
          case _ :: rest                                                               => loop(rest)
          case _                                                                       => None
        }
```

---

</SwmSnippet>

## Guarded Case Handling and Collapsing

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1{"Are all cases reachable?"}
  click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:470:470"
  node1 -->|"No"| node2["Return empty list"]
  click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:470:470"
  node1 -->|"Yes"| node3{"Are there any guards in cases?"}
  click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:471:471"
  node3 -->|"No"| node4{"Is last case a default?"}
  click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:472:472"
  node4 -->|"Yes"| node5["Return cases"]
  click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:472:472"
  node4 -->|"No"| node6["Add default case and return cases"]
  click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:473:473"
  node3 -->|"Yes"| node7["Collapse guarded cases and push guards into body"]
  click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:478:478"
  node7 -->|"Success"| node8["Return collapsed cases"]
  click node8 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:478:478"
  node7 -->|"Failure"| node2

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1{"Are all cases reachable?"}
%%   click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:470:470"
%%   node1 -->|"No"| node2["Return empty list"]
%%   click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:470:470"
%%   node1 -->|"Yes"| node3{"Are there any guards in cases?"}
%%   click node3 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:471:471"
%%   node3 -->|"No"| node4{"Is last case a default?"}
%%   click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:472:472"
%%   node4 -->|"Yes"| node5["Return cases"]
%%   click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:472:472"
%%   node4 -->|"No"| node6["Add default case and return cases"]
%%   click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:473:473"
%%   node3 -->|"Yes"| node7["Collapse guarded cases and push guards into body"]
%%   click node7 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:478:478"
%%   node7 -->|"Success"| node8["Return collapsed cases"]
%%   click node8 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:478:478"
%%   node7 -->|"Failure"| node2
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="470">

---

Back in <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="417:3:3" line-data="      def apply(cases: List[(Symbol, List[TreeMaker])], pt: Type): List[CaseDef] =">`apply`</SwmToken>, after checking for unreachable cases, we either return the case definitions or, if there are guards, call <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="478:12:12" line-data="            val (collapsed, needDefaultLabel) = collapseGuardedCases(caseDefsWithGuards)">`collapseGuardedCases`</SwmToken> to merge cases with identical patterns but different guards. This step only happens if all cases are reachable.

```scala
          if (!allReachable) Nil
          else if (noGuards(caseDefsWithGuards)) {
            if (isDefault(caseDefsWithGuards.last)) caseDefsWithGuards
            else caseDefsWithGuards :+ defaultCase()
          } else {
            // collapse identical cases with different guards, push guards into body for all guarded cases
            // this translation is only sound if there are no unreachable (duplicate) cases
            // it should only be run if there are guarded cases, and on failure it returns Nil
            val (collapsed, needDefaultLabel) = collapseGuardedCases(caseDefsWithGuards)

```

---

</SwmSnippet>

## Collapsing Guarded Pattern Cases

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="274">

---

In <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="274:5:5" line-data="      private def collapseGuardedCases(cases: List[CaseDef]): (List[CaseDef], Boolean) = {">`collapseGuardedCases`</SwmToken>, we group cases that imply the first case (using <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="334:10:10" line-data="            else remainingCases.tail partition (caseImplies(currCase))">`caseImplies`</SwmToken>), then collapse them into one <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="274:12:12" line-data="      private def collapseGuardedCases(cases: List[CaseDef]): (List[CaseDef], Boolean) = {">`CaseDef`</SwmToken> if they're equal and the unguarded case comes last or is missing. We also unify binders and fold guards into nested Ifs for the body.

```scala
      private def collapseGuardedCases(cases: List[CaseDef]): (List[CaseDef], Boolean) = {
        // requires(same.forall(caseEquals(same.head)))
        // requires(same.nonEmpty, same)
        def collapse(same: List[CaseDef], isDefault: Boolean): CaseDef = {
          val commonPattern = same.head.pat
          // jump to default case (either the user-supplied one or the synthetic one)
          // unless we're collapsing the default case: then we re-use the same body as the synthetic catchall (throwing a matcherror, rethrowing the exception)
          val jumpToDefault: Tree =
            if (isDefault || !canJump) defaultBody
            else Apply(Ident(defaultLabel), Nil)

          val guardedBody = same.foldRight(jumpToDefault) {
            // the last case may be unguarded (we know it's the last one since fold's accum == jumpToDefault)
            // --> replace jumpToDefault by the unguarded case's body
            case (CaseDef(_, EmptyTree, b), `jumpToDefault`)       => b
            case (cd @ CaseDef(_, g, b), els) if isGuardedCase(cd) => If(g, b, els)
            case x                                                 => throw new MatchError(x)
          }

          // if the cases that we're going to collapse bind variables,
          // must replace them by the single binder introduced by the collapsed case
          val binders = same.collect { case CaseDef(x @ Bind(_, _), _, _) if x.symbol != NoSymbol => x.symbol }
          val (pat, guardedBodySubst) =
            if (binders.isEmpty) (commonPattern, guardedBody)
            else {
              // create a single fresh binder to subsume the old binders (and their types)
              // TODO: I don't think the binder's types can actually be different (due to checks in caseEquals)
              // if they do somehow manage to diverge, the lub might not be precise enough and we could get a type error
              // TODO: reuse name exactly if there's only one binder in binders
              val binder = freshSym(binders.head.pos, lub(binders.map(_.tpe)), binders.head.name.toString)

              // the patterns in same are equal (according to caseEquals)
              // we can thus safely pick the first one arbitrarily, provided we correct binding
              val origPatWithoutBind = commonPattern match {
                case Bind(_, orig) => orig
                case o => o
              }
              // need to replace `defaultSym` as well -- it's used in `defaultBody` (see `jumpToDefault` above)
              val unifiedBody = guardedBody.substituteSymbols(defaultSym :: binders, binder :: binders.map(_ => binder))
              (Bind(binder, origPatWithoutBind), unifiedBody)
            }

          val samePos = wrappingPos(same.flatMap(k => List(k.pat, k.body)))
          atPos(samePos)(CaseDef(pat, EmptyTree, guardedBodySubst))
        }

        // requires cases.exists(isGuardedCase) (otherwise the rewrite is pointless)
        var remainingCases = cases
        val collapsed      = scala.collection.mutable.ListBuffer.empty[CaseDef]

        // when some of collapsed cases (except for the default case itself) did not include an unguarded case
        // we'll need to emit a labeldef for the default case
        var needDefault  = false

        while (remainingCases.nonEmpty) {
          val currCase              = remainingCases.head
          val currIsDefault         = isDefault(CaseDef(currCase.pat, EmptyTree, EmptyTree))
          val (impliesCurr, others) =
            // the default case is implied by all cases, no need to partition (and remainingCases better all be default cases as well)
            if (currIsDefault) (remainingCases.tail, Nil)
            else remainingCases.tail partition (caseImplies(currCase))

          val unguardedComesLastOrAbsent =
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="337">

---

Back in <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="274:5:5" line-data="      private def collapseGuardedCases(cases: List[CaseDef]): (List[CaseDef], Boolean) = {">`collapseGuardedCases`</SwmToken>, after grouping by implication, we check with <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="352:18:18" line-data="          if (unguardedComesLastOrAbsent /*(1)*/ &amp;&amp; impliesCurr.forall(caseEquals(currCase)) /*(2)*/) {">`caseEquals`</SwmToken> that all cases in the group are equal. This is needed to safely collapse them into one <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="274:12:12" line-data="      private def collapseGuardedCases(cases: List[CaseDef]): (List[CaseDef], Boolean) = {">`CaseDef`</SwmToken>, especially when handling default cases and jumps.

```scala
            (!isGuardedCase(currCase) && impliesCurr.isEmpty) || { val LastImpliesCurr = impliesCurr.length - 1
            impliesCurr.indexWhere(oc => !isGuardedCase(oc)) match {
              // if all cases are guarded we will have to jump to the default case in the final else
              // (except if we're collapsing the default case itself)
              case -1 =>
                if (!currIsDefault) needDefault = true
                true

              // last case is not guarded, no need to jump to the default here
              // note: must come after case -1 => (since LastImpliesCurr may be -1)
              case LastImpliesCurr => true

              case _ => false
            }}

          if (unguardedComesLastOrAbsent /*(1)*/ && impliesCurr.forall(caseEquals(currCase)) /*(2)*/) {
```

---

</SwmSnippet>

### Pattern Equality for Case Grouping

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Compare two pattern-matching cases"] --> node2{"What type of patterns?"}
  click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:368:368"
  click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:369:381"
  node2 -->|"Both are alternatives"| loop1
  subgraph loop1["For each sub-pattern in both alternatives"]
    loop1a["Check all sub-patterns in first match some in second"]
    click loop1a openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:370:371"
    loop1b["Check all sub-patterns in second match some in first"]
    click loop1b openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:372:372"
    loop1a --> loop1b
    loop1b --> node6["Equivalent"]
    click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:370:372"
  end
  node2 -->|"One is alternative"| node4["Check all sub-patterns match the other pattern"]
  click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:373:374"
  node4 --> node6
  node2 -->|"Both are literals"| node5{"Are constant values equal?"}
  click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:376:376"
  node5 -->|"Yes"| node6
  node5 -->|"No"| node7["Not equivalent"]
  click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:380:381"
  node2 -->|"Both are wildcards"| node8["Equivalent"]
  click node8 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:377:377"
  node8 --> node6
  node2 -->|"Both are type-bound wildcards"| node9{"Are types equal?"}
  click node9 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:379:379"
  node9 -->|"Yes"| node6
  node9 -->|"No"| node7
  node2 -->|"None of the above"| node7
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Compare two pattern-matching cases"] --> node2{"What type of patterns?"}
%%   click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:368:368"
%%   click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:369:381"
%%   node2 -->|"Both are alternatives"| loop1
%%   subgraph loop1["For each sub-pattern in both alternatives"]
%%     loop1a["Check all sub-patterns in first match some in second"]
%%     click loop1a openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:370:371"
%%     loop1b["Check all sub-patterns in second match some in first"]
%%     click loop1b openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:372:372"
%%     loop1a --> loop1b
%%     loop1b --> node6["Equivalent"]
%%     click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:370:372"
%%   end
%%   node2 -->|"One is alternative"| node4["Check all sub-patterns match the other pattern"]
%%   click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:373:374"
%%   node4 --> node6
%%   node2 -->|"Both are literals"| node5{"Are constant values equal?"}
%%   click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:376:376"
%%   node5 -->|"Yes"| node6
%%   node5 -->|"No"| node7["Not equivalent"]
%%   click node7 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:380:381"
%%   node2 -->|"Both are wildcards"| node8["Equivalent"]
%%   click node8 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:377:377"
%%   node8 --> node6
%%   node2 -->|"Both are type-bound wildcards"| node9{"Are types equal?"}
%%   click node9 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:379:379"
%%   node9 -->|"Yes"| node6
%%   node9 -->|"No"| node7
%%   node2 -->|"None of the above"| node7
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="368">

---

<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="368:5:5" line-data="      private def caseEquals(x: CaseDef)(y: CaseDef) = patternEquals(x.pat)(y.pat)">`caseEquals`</SwmToken> just checks if two <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="368:10:10" line-data="      private def caseEquals(x: CaseDef)(y: CaseDef) = patternEquals(x.pat)(y.pat)">`CaseDef`</SwmToken> patterns are equal using <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="368:21:21" line-data="      private def caseEquals(x: CaseDef)(y: CaseDef) = patternEquals(x.pat)(y.pat)">`patternEquals`</SwmToken>. Guards and bodies aren't considered here, since we're only grouping by pattern.

```scala
      private def caseEquals(x: CaseDef)(y: CaseDef) = patternEquals(x.pat)(y.pat)
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="369">

---

<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="369:5:5" line-data="      private def patternEquals(x: Tree)(y: Tree): Boolean = (x, y) match {">`patternEquals`</SwmToken> compares patterns by structure, handling Alternatives as sets (using forall/exists), matching literals by value, wildcards by identifier, and Typed nodes by type. It's more than a simple equality check—it's tailored for Scala's AST.

```scala
      private def patternEquals(x: Tree)(y: Tree): Boolean = (x, y) match {
        case (Alternative(xs), Alternative(ys)) =>
          xs.forall(x => ys.exists(patternEquals(x))) &&
          ys.forall(y => xs.exists(patternEquals(y)))
        case (Alternative(pats), _) => pats.forall(p => patternEquals(p)(y))
        case (_, Alternative(pats)) => pats.forall(q => patternEquals(x)(q))
        // regular switch
        case (Literal(Constant(cx)), Literal(Constant(cy))) => cx == cy
        case (Ident(nme.WILDCARD), Ident(nme.WILDCARD))     => true
        // type-switch for catch
        case (Bind(_, Typed(Ident(nme.WILDCARD), tpX)), Bind(_, Typed(Ident(nme.WILDCARD), tpY))) => tpX.tpe =:= tpY.tpe
        case _ => false
      }
```

---

</SwmSnippet>

### Collapsing and Finalizing Guarded Case Groups

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Are there implied cases for current case AND is current case NOT guarded?"}
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:353:355"
    node1 -->|"Yes"| node2["Keep current case as-is"]
    click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:354:354"
    node1 -->|"No"| node3{"Did process fail?"}
    click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:359:362"
    node3 -->|"No"| node4["Collapse current case with implied cases"]
    click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:355:355"
    node3 -->|"Yes"| node5["Clear all collapsed cases and set remaining cases to empty"]
    click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:360:362"
    node2 --> node6["Update remaining cases"]
    click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:358:358"
    node4 --> node6
    node6 --> node7["Return collapsed cases and needDefault"]
    click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:365:366"
    node5 --> node7
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Are there implied cases for current case AND is current case NOT guarded?"}
%%     click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:353:355"
%%     node1 -->|"Yes"| node2["Keep current case as-is"]
%%     click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:354:354"
%%     node1 -->|"No"| node3{"Did process fail?"}
%%     click node3 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:359:362"
%%     node3 -->|"No"| node4["Collapse current case with implied cases"]
%%     click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:355:355"
%%     node3 -->|"Yes"| node5["Clear all collapsed cases and set remaining cases to empty"]
%%     click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:360:362"
%%     node2 --> node6["Update remaining cases"]
%%     click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:358:358"
%%     node4 --> node6
%%     node6 --> node7["Return collapsed cases and <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="326:3:3" line-data="        var needDefault  = false">`needDefault`</SwmToken>"]
%%     click node7 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:365:366"
%%     node5 --> node7
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="353">

---

Back in <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="274:5:5" line-data="      private def collapseGuardedCases(cases: List[CaseDef]): (List[CaseDef], Boolean) = {">`collapseGuardedCases`</SwmToken>, once we've checked all cases in a group are equal, we collapse them into one <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="274:12:12" line-data="      private def collapseGuardedCases(cases: List[CaseDef]): (List[CaseDef], Boolean) = {">`CaseDef`</SwmToken> and add it to the result. If collapsing isn't possible, we clear everything and bail out.

```scala
            collapsed += (
              if (impliesCurr.isEmpty && !isGuardedCase(currCase)) currCase
              else collapse(currCase :: impliesCurr, currIsDefault)
            )

            remainingCases = others
          } else { // fail
            collapsed.clear()
            remainingCases = Nil
          }
        }

        (collapsed.toList, needDefault)
      }
```

---

</SwmSnippet>

## Final Switch Case Assembly

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1{"Are there any cases? (collapsed.isEmpty)"}
  node1 -->|"Yes"| node2["Return no cases"]
  click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:480:480"
  click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:480:480"
  node1 -->|"No"| node3{"Is a default label needed and cannot jump? (needDefaultLabel && !canJump)"}
  click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:480:480"
  node3 -->|"Yes"| node2
  node3 -->|"No"| node4{"Is the last case a default?"}
  click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:492:493"
  node4 -->|"Yes"| node5{"Is a default label needed?"}
  click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:494:495"
  node5 -->|"No"| node6["Return all cases"]
  click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:494:494"
  node5 -->|"Yes"| node7["Wrap last case in default label and return all cases"]
  click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:495:495"
  node4 -->|"No"| node8["Add a new default case wrapped in label and return all cases"]
  click node8 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala:496:496"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1{"Are there any cases? (<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="480:4:6" line-data="            if (collapsed.isEmpty || (needDefaultLabel &amp;&amp; !canJump)) Nil">`collapsed.isEmpty`</SwmToken>)"}
%%   node1 -->|"Yes"| node2["Return no cases"]
%%   click node1 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:480:480"
%%   click node2 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:480:480"
%%   node1 -->|"No"| node3{"Is a default label needed and cannot jump? (<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="478:7:7" line-data="            val (collapsed, needDefaultLabel) = collapseGuardedCases(caseDefsWithGuards)">`needDefaultLabel`</SwmToken> && !<SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="282:9:9" line-data="            if (isDefault || !canJump) defaultBody">`canJump`</SwmToken>)"}
%%   click node3 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:480:480"
%%   node3 -->|"Yes"| node2
%%   node3 -->|"No"| node4{"Is the last case a default?"}
%%   click node4 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:492:493"
%%   node4 -->|"Yes"| node5{"Is a default label needed?"}
%%   click node5 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:494:495"
%%   node5 -->|"No"| node6["Return all cases"]
%%   click node6 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:494:494"
%%   node5 -->|"Yes"| node7["Wrap last case in default label and return all cases"]
%%   click node7 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:495:495"
%%   node4 -->|"No"| node8["Add a new default case wrapped in label and return all cases"]
%%   click node8 openCode "<SwmPath>[src/…/patmat/MatchOptimization.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala)</SwmPath>:496:496"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" line="480">

---

Back in <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchOptimization.scala" pos="417:3:3" line-data="      def apply(cases: List[(Symbol, List[TreeMaker])], pt: Type): List[CaseDef] =">`apply`</SwmToken>, after collapsing guarded cases, we check if the result is empty or if a default label is needed but can't jump—if so, we bail out. Otherwise, we wrap the last case in a label if needed, type the body, and assemble the final list of CaseDefs for the switch.

```scala
            if (collapsed.isEmpty || (needDefaultLabel && !canJump)) Nil
            else {
              def wrapInDefaultLabelDef(cd: CaseDef): CaseDef =
                if (needDefaultLabel) deriveCaseDef(cd){ b =>
                  // If `b` is synthesized in SwitchMaker (by `collapseGuardedCases` or by `defaultCase`)
                  // it is not yet typed. In order to assign the correct type to the label, type the case body.
                  // See scala/scala#10926, pos/t13060.scala.
                  val b1 = if (b.tpe == null) typer.typed(b, pt) else b
                  defaultLabel setInfo MethodType(Nil, b1.tpe.deconst)
                  LabelDef(defaultLabel, Nil, b1)
                } else cd

              val last = collapsed.last
              if (isDefault(last)) {
                if (!needDefaultLabel) collapsed
                else collapsed.init :+ wrapInDefaultLabelDef(last)
              } else collapsed :+ wrapInDefaultLabelDef(defaultCase())
            }
          }
        }
    }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
