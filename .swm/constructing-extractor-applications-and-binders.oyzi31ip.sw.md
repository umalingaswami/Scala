---
title: Constructing Extractor Applications and Binders
---
This document describes the process of constructing extractor applications and binders used in pattern matching within the Scala compiler. It starts with receiving a pattern to match, determines the types involved, applies necessary checks such as length conditions for sequences, and finally assembles the components needed to perform pattern matching correctly during compilation.

```mermaid
flowchart TD
  node1["Constructing Extractor Applications and Binders"]:::HeadingStyle
  node1 --> node2["Determining Extractor Result Types"]:::HeadingStyle
  node2 --> node3["Generating Length Check Conditions for Sequence Patterns"]:::HeadingStyle
  node3 --> node4["Constructing ExtractorTreeMaker with Bindings and Guards"]:::HeadingStyle
  node4 --> node5["Finalizing ExtractorTreeMaker Construction with Subpattern References"]:::HeadingStyle
  click node1 goToHeading "Constructing Extractor Applications and Binders"
  click node2 goToHeading "Determining Extractor Result Types"
  click node3 goToHeading "Generating Length Check Conditions for Sequence Patterns"
  click node4 goToHeading "Constructing ExtractorTreeMaker with Bindings and Guards"
  click node5 goToHeading "Finalizing ExtractorTreeMaker Construction with Subpattern References"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% flowchart TD
%%   node1["Constructing Extractor Applications and Binders"]:::HeadingStyle
%%   node1 --> node2["Determining Extractor Result Types"]:::HeadingStyle
%%   node2 --> node3["Generating Length Check Conditions for Sequence Patterns"]:::HeadingStyle
%%   node3 --> node4["Constructing <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> with Bindings and Guards"]:::HeadingStyle
%%   node4 --> node5["Finalizing <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> Construction with Subpattern References"]:::HeadingStyle
%%   click node1 goToHeading "Constructing Extractor Applications and Binders"
%%   click node2 goToHeading "Determining Extractor Result Types"
%%   click node3 goToHeading "Generating Length Check Conditions for Sequence Patterns"
%%   click node4 goToHeading "Constructing <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> with Bindings and Guards"
%%   click node5 goToHeading "Finalizing <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> Construction with Subpattern References"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Constructing Extractor Applications and Binders

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Receive pattern binder or casted symbol"]
    node1 --> node2["Determining Extractor Result Types"]
    node2 --> node3{"Is pattern a simple Option extractor?"}
    node3 -->|"Yes"| node4["Generating Length Check Conditions for Sequence Patterns"]
    node3 -->|"No"| node5["Mutable binders identified"]
    node4 --> node5
    node5 --> node6{"Is substitution needed?"}
    node6 -->|"Yes"| node7["Return extractor with substitution"]
    node6 -->|"No"| node8["Return extractor only"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Determining Extractor Result Types"
node2:::HeadingStyle
click node4 goToHeading "Generating Length Check Conditions for Sequence Patterns"
node4:::HeadingStyle
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="535">

---

We start by building the extractor call and figuring out if substitution is needed. Then we create a binder symbol typed from the extractor's result. Calling <SwmPath>[src/…/patmat/PatternExpansion.scala](src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala)</SwmPath> next helps us get the precise result type and pattern expansion info needed downstream.

```scala
      def treeMakers(patBinderOrCasted: Symbol, pos: Position): List[TreeMaker] = {
        // the extractor call (applied to the binder bound by the flatMap corresponding
        // to the previous (i.e., enclosing/outer) pattern)
        val (extractorApply, needsSubst) = spliceApply(pos, patBinderOrCasted)
        // can't simplify this when subPatBinders.isEmpty, since UnitTpe is definitely
        // wrong when isSeq, and resultInMonad should always be correct since it comes
        // directly from the extractor's result type
        val binder         = freshSym(pos, resultInMonad(patBinderOrCasted))
```

---

</SwmSnippet>

## Determining Extractor Result Types

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" line="111">

---

In <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" pos="111:3:3" line-data="    def resultInMonad(extractedBinder: Symbol) =">`resultInMonad`</SwmToken>, we check if the pattern is boolean. If it is, we return Unit type since no meaningful value is extracted. Otherwise, we delegate to <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" pos="112:11:11" line-data="      if (isBool) UnitTpe else resultOfGetInMonad(extractedBinder)">`resultOfGetInMonad`</SwmToken> to get the actual result type from the extracted binder. This step is key to typing the extractor's output correctly.

```scala
    def resultInMonad(extractedBinder: Symbol) =
      if (isBool) UnitTpe else resultOfGetInMonad(extractedBinder)

```

---

</SwmSnippet>

### Extracting Result Types from Get Methods

See <SwmLink doc-title="Extracting element types from monadic results">[Extracting element types from monadic results](.swm%5Cextracting-element-types-from-monadic-results.wozq7ev2.sw.md)</SwmLink>

### Handling Expected Types for Subpatterns

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" line="114">

---

We just came back from <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="540:12:12" line-data="        // wrong when isSeq, and resultInMonad should always be correct since it comes">`resultInMonad`</SwmToken> in <SwmPath>[src/…/patmat/PatternExpansion.scala](src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala)</SwmPath>, and now we're looking at <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" pos="116:3:3" line-data="    def unapplyFormals: List[Type] =">`unapplyFormals`</SwmToken> which gives us the expected types for subpatterns. This helps handle <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala" pos="115:3:5" line-data="    // variable-length content, i.e., the elements and the final star pattern)">`variable-length`</SwmToken> content in patterns, making sure each subpattern is typed correctly for the matching process.

```scala
    // expected types for subpatterns (using repeated param type to absorb the
    // variable-length content, i.e., the elements and the final star pattern)
    def unapplyFormals: List[Type] =
```

---

</SwmSnippet>

## Constructing <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> with Bindings and Guards

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="543">

---

After returning from <SwmPath>[src/…/patmat/PatternExpansion.scala](src/compiler/scala/tools/nsc/transform/patmat/PatternExpansion.scala)</SwmPath>, we determine which binders might be mutable based on the extractor's type and pattern kind. Then we build the <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> with the extractor call, a length guard on the binder, the binder itself, and other details like sub-pattern binders and mutability info. We call <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:12:12" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`lengthGuard`</SwmToken> next to get the length check condition needed for this construction.

```scala
        val potentiallyMutableBinders: Set[Symbol] =
          if (extractorApply.tpe.typeSymbol.isNonBottomSubClass(OptionClass) && !isSeq)
            Set.empty
          else
            // Ensures we capture unstable bound variables eagerly. These can arise under name based patmat or by indexing into mutable Seqs. See run t9003.scala
            subPatBinders.toSet

        // types may refer to the dummy symbol unapplySelector (in case of dependent method type for the unapply method)
        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(
          subPatBinders,
```

---

</SwmSnippet>

## Generating Length Check Conditions for Sequence Patterns

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is minimal length required?"}
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:442:466"
    node1 -->|"No"| node2["No length guard needed"]
    click node2 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:442:466"
    node1 -->|"Yes"| node3{"Can binder compare length directly?"}
    click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:448:453"
    node3 -->|"Yes"| node4["Check length with direct comparison"]
    click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:448:453"
    node3 -->|"No"| node5["Check length by subtracting expected length"]
    click node5 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:448:453"
    node4 --> node6{"Is last pattern a wildcard-star?"}
    click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:459:461"
    node5 --> node6
    node6 -->|"Yes"| node7["Check if length is at least minimal length"]
    click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:460:461"
    node6 -->|"No"| node8["Check if length equals minimal length"]
    click node8 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:460:461"
    node7 --> node9{"Is binder valid and length condition met?"}
    click node9 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:464:465"
    node8 --> node9
    node9 -->|"Yes"| node10["Return length guard condition"]
    click node10 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:464:465"
    node9 -->|"No"| node2

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is minimal length required?"}
%%     click node1 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:442:466"
%%     node1 -->|"No"| node2["No length guard needed"]
%%     click node2 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:442:466"
%%     node1 -->|"Yes"| node3{"Can binder compare length directly?"}
%%     click node3 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:448:453"
%%     node3 -->|"Yes"| node4["Check length with direct comparison"]
%%     click node4 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:448:453"
%%     node3 -->|"No"| node5["Check length by subtracting expected length"]
%%     click node5 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:448:453"
%%     node4 --> node6{"Is last pattern a <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="457:15:17" line-data="          // when the last subpattern is a wildcard-star the expectedLength is but a lower bound">`wildcard-star`</SwmToken>?"}
%%     click node6 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:459:461"
%%     node5 --> node6
%%     node6 -->|"Yes"| node7["Check if length is at least minimal length"]
%%     click node7 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:460:461"
%%     node6 -->|"No"| node8["Check if length equals minimal length"]
%%     click node8 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:460:461"
%%     node7 --> node9{"Is binder valid and length condition met?"}
%%     click node9 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:464:465"
%%     node8 --> node9
%%     node9 -->|"Yes"| node10["Return length guard condition"]
%%     click node10 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:464:465"
%%     node9 -->|"No"| node2
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="442">

---

In <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="442:5:5" line-data="      protected def lengthGuard(binder: Symbol): Option[Tree] =">`lengthGuard`</SwmToken>, we first check if a length guard is needed by looking at <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="444:1:1" line-data="        checkedLength map { expectedLength =&gt;">`checkedLength`</SwmToken>. If so, we build a tree expression that compares the binder's length to the expected length. We call <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="452:11:11" line-data="            if (lengthCompareSym == NoSymbol) compareInts(Select(typedTree, nme.length), LIT(expectedLength))">`compareInts`</SwmToken> next to help create a comparison expression when <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="445:6:6" line-data="          // `binder.lengthCompare(expectedLength)`">`lengthCompare`</SwmToken> isn't available. This function returns an Option\[Tree\] representing the length check condition, relying on assumptions about the binder's sequence representation and <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="444:1:1" line-data="        checkedLength map { expectedLength =&gt;">`checkedLength`</SwmToken>.

```scala
      protected def lengthGuard(binder: Symbol): Option[Tree] =
        // no need to check unless it's an unapplySeq and the minimal length is non-trivially satisfied
        checkedLength map { expectedLength =>
          // `binder.lengthCompare(expectedLength)`
          // ...if binder has a lengthCompare method, otherwise
          // `scala.math.signum(binder.length - expectedLength)`
          def checkExpectedLength = {
            val tree = seqTree(binder, forceImmutable = false)
            val typedTree = typer.typed(tree)
            val lengthCompareSym = typedTree.tpe.member(nme.lengthCompare)
            if (lengthCompareSym == NoSymbol) compareInts(Select(typedTree, nme.length), LIT(expectedLength))
            else (typedTree DOT lengthCompareSym)(LIT(expectedLength))
          }

```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="439">

---

CompareInts takes two Trees representing integers and builds a Tree that calls <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="447:4:8" line-data="          // `scala.math.signum(binder.length - expectedLength)`">`scala.math.signum`</SwmToken> on their difference. It uses compiler internals like <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="440:1:3" line-data="        gen.mkMethodCall(termMember(ScalaPackage, &quot;math&quot;), TermName(&quot;signum&quot;), Nil, (t1 INT_- t2) :: Nil)">`gen.mkMethodCall`</SwmToken> and <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="440:5:5" line-data="        gen.mkMethodCall(termMember(ScalaPackage, &quot;math&quot;), TermName(&quot;signum&quot;), Nil, (t1 INT_- t2) :: Nil)">`termMember`</SwmToken> to create this AST node. The function assumes the inputs can be subtracted as integers.

```scala
      private def compareInts(t1: Tree, t2: Tree) =
        gen.mkMethodCall(termMember(ScalaPackage, "math"), TermName("signum"), Nil, (t1 INT_- t2) :: Nil)

      protected def lengthGuard(binder: Symbol): Option[Tree] =
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="456">

---

After <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="439:5:5" line-data="      private def compareInts(t1: Tree, t2: Tree) =">`compareInts`</SwmToken> returns, <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="442:5:5" line-data="      protected def lengthGuard(binder: Symbol): Option[Tree] =">`lengthGuard`</SwmToken> defines the comparison operator based on whether the last subpattern is a <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="457:15:17" line-data="          // when the last subpattern is a wildcard-star the expectedLength is but a lower bound">`wildcard-star`</SwmToken>. It then builds a condition that the binder is not null and satisfies the length comparison. This final tree expression is returned as an Option, encapsulating the length guard logic with domain-specific checks.

```scala
          // the comparison to perform
          // when the last subpattern is a wildcard-star the expectedLength is but a lower bound
          // (otherwise equality is required)
          def compareOp: (Tree, Tree) => Tree =
            if (isStar) _ INT_>= _
            else         _ INT_== _

          // `if (binder != null && $checkExpectedLength [== | >=] 0) then else zero`
          (seqTree(binder, forceImmutable = false) ANY_!= NULL) AND compareOp(checkExpectedLength, ZERO)
        }

      def checkedLength: Option[Int] =
```

---

</SwmSnippet>

## Finalizing <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> Construction with Subpattern References

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start treeMakers function"] --> node2{"Is totalArity > 0 and isSeq?"}
    click node1 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:553:559"
    node2 -->|"Yes"| node3["Generate sub-pattern references for sequence"]
    click node3 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:434:437"
    node2 -->|"No"| node4["Generate product elements up to totalArity"]
    click node4 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:434:437"
    node3 --> node5{"Is substitution needed?"}
    node4 --> node5
    node5 -->|"Yes"| node6["Return list with substitution and extractor tree makers"]
    click node6 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:560:564"
    node5 -->|"No"| node7["Return list with extractor tree maker only"]
    click node7 openCode "src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala:560:564"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="535:3:3" line-data="      def treeMakers(patBinderOrCasted: Symbol, pos: Position): List[TreeMaker] = {">`treeMakers`</SwmToken> function"] --> node2{"Is <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="435:4:4" line-data="        if (totalArity &gt; 0 &amp;&amp; isSeq) subPatRefsSeq(binder)">`totalArity`</SwmToken> > 0 and <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="435:12:12" line-data="        if (totalArity &gt; 0 &amp;&amp; isSeq) subPatRefsSeq(binder)">`isSeq`</SwmToken>?"}
%%     click node1 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:553:559"
%%     node2 -->|"Yes"| node3["Generate sub-pattern references for sequence"]
%%     click node3 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:434:437"
%%     node2 -->|"No"| node4["Generate product elements up to <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="435:4:4" line-data="        if (totalArity &gt; 0 &amp;&amp; isSeq) subPatRefsSeq(binder)">`totalArity`</SwmToken>"]
%%     click node4 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:434:437"
%%     node3 --> node5{"Is substitution needed?"}
%%     node4 --> node5
%%     node5 -->|"Yes"| node6["Return list with substitution and extractor tree makers"]
%%     click node6 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:560:564"
%%     node5 -->|"No"| node7["Return list with extractor tree maker only"]
%%     click node7 openCode "<SwmPath>[src/…/patmat/MatchTranslation.scala](src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala)</SwmPath>:560:564"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="553">

---

After <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="442:5:5" line-data="      protected def lengthGuard(binder: Symbol): Option[Tree] =">`lengthGuard`</SwmToken> returns, we call <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="553:1:1" line-data="          subPatRefs(binder),">`subPatRefs`</SwmToken> to get references to subpatterns based on the binder. These references are passed to the <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> along with other parameters, completing its construction with all necessary pattern details.

```scala
          subPatRefs(binder),
          potentiallyMutableBinders,
          isBool,
          checkedLength,
          patBinderOrCasted,
          ignoredSubPatBinders
        )
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="434">

---

SubPatRefs checks if <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="435:4:4" line-data="        if (totalArity &gt; 0 &amp;&amp; isSeq) subPatRefsSeq(binder)">`totalArity`</SwmToken> is greater than zero and if the pattern is a sequence. If so, it calls <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="435:15:15" line-data="        if (totalArity &gt; 0 &amp;&amp; isSeq) subPatRefsSeq(binder)">`subPatRefsSeq`</SwmToken> to get subpattern references for sequences; otherwise, it calls <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="436:3:3" line-data="        else productElemsToN(binder, totalArity)">`productElemsToN`</SwmToken> for fixed arity patterns. This logic tailors the references to the pattern type.

```scala
      protected def subPatRefs(binder: Symbol): List[Tree] = {
        if (totalArity > 0 && isSeq) subPatRefsSeq(binder)
        else productElemsToN(binder, totalArity)
      }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" line="560">

---

If substitution is needed, we add a <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="561:1:1" line-data="          SubstOnlyTreeMaker(unapplySelector, patBinderOrCasted) :: extractorTreeMaker :: Nil">`SubstOnlyTreeMaker`</SwmToken> before the <SwmToken path="src/compiler/scala/tools/nsc/transform/patmat/MatchTranslation.scala" pos="551:7:7" line-data="        val extractorTreeMaker = ExtractorTreeMaker(extractorApply, lengthGuard(binder), binder)(">`ExtractorTreeMaker`</SwmToken> to fix variable references.

```scala
        if (needsSubst)
          SubstOnlyTreeMaker(unapplySelector, patBinderOrCasted) :: extractorTreeMaker :: Nil
        else
          extractorTreeMaker :: Nil
      }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
