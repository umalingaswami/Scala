---
title: Determining visibility and representing types flow
---
This document explains how Scala symbols' visibility is determined and how detailed type representations are constructed for documentation. The flow receives a symbol or type as input and outputs a classification of its access scope along with a formatted type string linked to documentation entities or external URLs.

The main steps are:

- Determine symbol access scope
- Construct type representations
- Format and link types
- Handle complex type forms

# Determining Symbol Access Scope

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is symbol private local?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:143:144"
    node1 -->|"Yes"| node2[PrivateInInstance]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:143:144"
    node1 -->|"No"| node3{"Is symbol protected local?"}
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:144:145"
    node3 -->|"Yes"| node4[ProtectedInInstance]
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:144:145"
    node3 -->|"No"| node5{"Does symbol have access boundary?"}
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:147:151"
    node5 -->|"No"| node14["Public"]
    click node14 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:157:158"
    node5 -->|"Yes"| node6{"Is qualified access boundary different from current template?"}
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:149:150"
    node6 -->|"Yes"| node7["PrivateInTemplate(Some qualified type)"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:156:157"
    node6 -->|"No"| node8["No qualified access boundary"]
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:150:151"
    node8 -->|"No"| node9{"Is symbol private?"}
    click node9 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:153:154"
    node9 -->|"Yes"| node10["PrivateInTemplate(None)"]
    click node10 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:153:154"
    node9 -->|"No"| node11{"Is symbol protected?"}
    click node11 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:154:155"
    node11 -->|"Yes"| node12["ProtectedInTemplate(Some qualified type)"]
    click node12 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala:154:155"
    node11 -->|"No"| node14

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is symbol private local?"}
%%     click node1 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:143:144"
%%     node1 -->|"Yes"| node2[<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="143:9:9" line-data="      if (sym.isPrivateLocal) PrivateInInstance()">`PrivateInInstance`</SwmToken>]
%%     click node2 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:143:144"
%%     node1 -->|"No"| node3{"Is symbol protected local?"}
%%     click node3 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:144:145"
%%     node3 -->|"Yes"| node4[<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="144:11:11" line-data="      else if (sym.isProtectedLocal) ProtectedInInstance()">`ProtectedInInstance`</SwmToken>]
%%     click node4 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:144:145"
%%     node3 -->|"No"| node5{"Does symbol have access boundary?"}
%%     click node5 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:147:151"
%%     node5 -->|"No"| node14["Public"]
%%     click node14 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:157:158"
%%     node5 -->|"Yes"| node6{"Is qualified access boundary different from current template?"}
%%     click node6 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:149:150"
%%     node6 -->|"Yes"| node7["<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="153:9:9" line-data="        if (sym.isPrivate) PrivateInTemplate(None)">`PrivateInTemplate`</SwmToken>(Some qualified type)"]
%%     click node7 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:156:157"
%%     node6 -->|"No"| node8["No qualified access boundary"]
%%     click node8 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:150:151"
%%     node8 -->|"No"| node9{"Is symbol private?"}
%%     click node9 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:153:154"
%%     node9 -->|"Yes"| node10["<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="153:9:9" line-data="        if (sym.isPrivate) PrivateInTemplate(None)">`PrivateInTemplate`</SwmToken>(None)"]
%%     click node10 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:153:154"
%%     node9 -->|"No"| node11{"Is symbol protected?"}
%%     click node11 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:154:155"
%%     node11 -->|"Yes"| node12["<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="154:11:11" line-data="        else if (sym.isProtected) ProtectedInTemplate(qual.map(tp))">`ProtectedInTemplate`</SwmToken>(Some qualified type)"]
%%     click node12 openCode "<SwmPath>[src/…/model/ModelFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala)</SwmPath>:154:155"
%%     node11 -->|"No"| node14
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" line="142">

---

The <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="142:3:3" line-data="    def visibility = {">`visibility`</SwmToken> function figures out the symbol's access scope by checking its modifiers and access boundaries, setting up the right context for further type processing.

```scala
    def visibility = {
      if (sym.isPrivateLocal) PrivateInInstance()
      else if (sym.isProtectedLocal) ProtectedInInstance()
      else {
        val qual =
          if (sym.hasAccessBoundary) {
            val qualTpl = makeTemplate(sym.privateWithin)
            if (qualTpl != inTpl) Some(qualTpl)
            else None
          } else None
        def tp(c: TemplateImpl) = makeType(c.sym.tpe, inTpl)
        if (sym.isPrivate) PrivateInTemplate(None)
        else if (sym.isProtected) ProtectedInTemplate(qual.map(tp))
        else qual match {
          case Some(q) => PrivateInTemplate(Some(tp(q)))
          case None => Public()
        }
      }
    }
```

---

</SwmSnippet>

# Constructing Type Representations

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="38">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="38:3:3" line-data="  def makeType(aType: Type, inTpl: TemplateImpl): TypeEntity = {">`makeType`</SwmToken>, the function starts building a detailed representation of a Scala type. It recursively breaks down the type into parts like function types, repeated parameters, and tuples, appending their string forms and links. This detailed decomposition is necessary to capture Scala's complex type structures for documentation.

```scala
  def makeType(aType: Type, inTpl: TemplateImpl): TypeEntity = {
    def createTypeEntity = new TypeEntity {
      private var nameBuffer = new StringBuilder
      private var refBuffer = new immutable.TreeMap[Int, (LinkTo, Int)]
      private def appendTypes0(types: List[Type], sep: String): Unit = types match {
        case Nil =>
        case tp :: Nil =>
          appendType0(tp)
        case tp :: tps =>
          appendType0(tp)
          nameBuffer.append(sep)
          appendTypes0(tps, sep)
      }

      private def appendType0(tpe: Type): Unit = tpe match {
        /* Type refs */
        case tp: TypeRef if definitions.isFunctionTypeDirect(tp) =>
          val args = tp.typeArgs
          nameBuffer append '('
          appendTypes0(args.init, ", ")
          nameBuffer append ") => "
          appendType0(args.last)
        case tp: TypeRef if definitions.isScalaRepeatedParamType(tp) =>
          appendType0(tp.args.head)
          nameBuffer append '*'
        case tp: TypeRef if definitions.isByNameParamType(tp) =>
          nameBuffer append "=> "
          appendType0(tp.args.head)
```

---

</SwmSnippet>

## Detailed Type Formatting and Linking

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start: Receive type"]
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:52:115"
    node1 --> node2{"Is function type?"}
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:54:59"
    node2 -->|"Yes"| node3["Format as function signature with args and return type"]
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:54:59"
    node2 -->|"No"| node4{"Is repeated param type?"}
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:60:62"
    node4 -->|"Yes"| node5["Format as repeated parameter with '*'"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:60:62"
    node4 -->|"No"| node6{"Is by-name param type?"}
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:63:65"
    node6 -->|"Yes"| node7["Format as by-name parameter with '=>'"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:63:65"
    node6 -->|"No"| node8{"Is tuple type?"}
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:66:70"
    node8 -->|"Yes"| node9["Format as tuple with elements"]
    click node9 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:66:70"
    node8 -->|"No"| node10{"Is general type reference?"}
    click node10 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:71:115"
    node10 -->|"Yes"| node11["Link to type definition or show name"]
    click node11 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:71:115"
    node10 -->|"No"| node12{"Is refined type?"}
    click node12 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:181:196"
    node12 -->|"Yes"| node13["Format as refined type with parents and members"]
    click node13 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:181:196"
    node12 -->|"No"| node14{"Is existential type?"}
    click node14 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:214:275"
    node14 -->|"Yes"| node15["Format with quantified variables and underlying type"]
    click node15 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:214:275"
    node14 -->|"No"| node16{"Is polymorphic type?"}
    click node16 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:203:213"
    node16 -->|"Yes"| node17["Format with type parameters and result type"]
    click node17 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:203:213"
    node16 -->|"No"| node18{"Is nullary method type?"}
    click node18 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:198:201"
    node18 -->|"Yes"| node19["Format as nullary method with '=>'"]
    click node19 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:198:201"
    node18 -->|"No"| node20{"Is single, super, or this type?"}
    click node20 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:302:313"
    node20 -->|"Yes"| node21["Format with prefixes and suffixes"]
    click node21 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:302:313"
    node20 -->|"No"| node22["Format as default type string"]
    click node22 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:314:315"

    subgraph loop1["For each type argument or quantified variable"]
        node3 --> node23["Append each argument separated by ', '"]
        click node23 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:55:59"
        node9 --> node23
        node15 --> node23
        node17 --> node23
    end
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start: Receive type"]
%%     click node1 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:52:115"
%%     node1 --> node2{"Is function type?"}
%%     click node2 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:54:59"
%%     node2 -->|"Yes"| node3["Format as function signature with args and return type"]
%%     click node3 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:54:59"
%%     node2 -->|"No"| node4{"Is repeated param type?"}
%%     click node4 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:60:62"
%%     node4 -->|"Yes"| node5["Format as repeated parameter with '*'"]
%%     click node5 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:60:62"
%%     node4 -->|"No"| node6{"Is <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="197:5:7" line-data="        /* Eval-by-name types */">`by-name`</SwmToken> param type?"}
%%     click node6 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:63:65"
%%     node6 -->|"Yes"| node7["Format as <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="197:5:7" line-data="        /* Eval-by-name types */">`by-name`</SwmToken> parameter with '=>'"]
%%     click node7 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:63:65"
%%     node6 -->|"No"| node8{"Is tuple type?"}
%%     click node8 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:66:70"
%%     node8 -->|"Yes"| node9["Format as tuple with elements"]
%%     click node9 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:66:70"
%%     node8 -->|"No"| node10{"Is general type reference?"}
%%     click node10 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:71:115"
%%     node10 -->|"Yes"| node11["Link to type definition or show name"]
%%     click node11 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:71:115"
%%     node10 -->|"No"| node12{"Is refined type?"}
%%     click node12 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:181:196"
%%     node12 -->|"Yes"| node13["Format as refined type with parents and members"]
%%     click node13 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:181:196"
%%     node12 -->|"No"| node14{"Is existential type?"}
%%     click node14 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:214:275"
%%     node14 -->|"Yes"| node15["Format with quantified variables and underlying type"]
%%     click node15 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:214:275"
%%     node14 -->|"No"| node16{"Is polymorphic type?"}
%%     click node16 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:203:213"
%%     node16 -->|"Yes"| node17["Format with type parameters and result type"]
%%     click node17 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:203:213"
%%     node16 -->|"No"| node18{"Is nullary method type?"}
%%     click node18 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:198:201"
%%     node18 -->|"Yes"| node19["Format as nullary method with '=>'"]
%%     click node19 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:198:201"
%%     node18 -->|"No"| node20{"Is single, super, or this type?"}
%%     click node20 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:302:313"
%%     node20 -->|"Yes"| node21["Format with prefixes and suffixes"]
%%     click node21 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:302:313"
%%     node20 -->|"No"| node22["Format as default type string"]
%%     click node22 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:314:315"
%% 
%%     subgraph loop1["For each type argument or quantified variable"]
%%         node3 --> node23["Append each argument separated by ', '"]
%%         click node23 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:55:59"
%%         node9 --> node23
%%         node15 --> node23
%%         node17 --> node23
%%     end
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="52">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="52:5:5" line-data="      private def appendType0(tpe: Type): Unit = tpe match {">`appendType0`</SwmToken>, the function handles many Scala type cases, converting them into string forms with links. For <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="54:6:6" line-data="        case tp: TypeRef if definitions.isFunctionTypeDirect(tp) =&gt;">`TypeRef`</SwmToken> cases, it normalizes templates and decides how to link symbols to documentation or external URLs. This linking is key for navigation and clarity in docs, so it calls <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="40:3:3" line-data="               with MemberLookup =&gt;">`MemberLookup`</SwmToken> to find external links when needed.

```scala
      private def appendType0(tpe: Type): Unit = tpe match {
        /* Type refs */
        case tp: TypeRef if definitions.isFunctionTypeDirect(tp) =>
          val args = tp.typeArgs
          nameBuffer append '('
          appendTypes0(args.init, ", ")
          nameBuffer append ") => "
          appendType0(args.last)
        case tp: TypeRef if definitions.isScalaRepeatedParamType(tp) =>
          appendType0(tp.args.head)
          nameBuffer append '*'
        case tp: TypeRef if definitions.isByNameParamType(tp) =>
          nameBuffer append "=> "
          appendType0(tp.args.head)
        case tp: TypeRef if definitions.isTupleTypeDirect(tp) =>
          val args = tp.typeArgs
          nameBuffer append '('
          appendTypes0(args, ", ")
          nameBuffer append ')'
        case TypeRef(pre, aSym, targs) =>
          val preSym = pre.widen.typeSymbol

          // scala/bug#3314/scala/bug#4888: Classes, Traits and Types can be inherited from a template to another:
          // class Enum { abstract class Value }
          // class Day extends Enum { object Mon extends Value /*...*/ }
          // ===> in such cases we have two options:
          // (0) if there's no inheritance taking place (Enum#Value) we can link to the template directly
          // (1) if we generate the doc template for Day, we can link to the correct member
          // (2) If the symbol comes from an external library for which we know the documentation URL, point to it.
          // (3) if we don't generate the doc template, we should at least indicate the correct prefix in the tooltip
          val bSym = normalizeTemplate(aSym)
          val owner =
            if ((preSym != NoSymbol) &&                  /* it needs a prefix */
                (preSym != bSym.owner) &&                /* prefix is different from owner */
                (aSym == bSym))                          /* normalization doesn't play tricks on us */
              preSym
            else
              bSym.owner

          val link =
            findTemplateMaybe(bSym) match {
              case Some(bTpl) if owner == bSym.owner =>
                // (0) the owner's class is linked AND has a template - lovely
                bTpl match {
                  case dtpl: DocTemplateEntity => LinkToTpl(dtpl)
                  case _ => Tooltip(bTpl.qualifiedName)
                }
              case _ =>
                val oTpl = findTemplateMaybe(owner)
                (oTpl, oTpl flatMap (findMember(bSym, _))) match {
                  case (Some(oTpl), Some(bMbr)) =>
                    // (1) the owner's class
                    LinkToMember(bMbr, oTpl)
                  case _ =>
                    val name = makeQualifiedName(bSym)
                    if (!bSym.owner.hasPackageFlag)
                      Tooltip(name)
                    else
                      findExternalLink(bSym, name).getOrElse (
                        // (3) if we couldn't find neither the owner nor external URL to link to, show a tooltip with the qualified name
                        Tooltip(name)
                      )
                }
            }

```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/MemberLookup.scala" line="55">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/MemberLookup.scala" pos="55:5:5" line-data="  override def findExternalLink(sym: Symbol, name: String): Option[LinkTo] = {">`findExternalLink`</SwmToken> adjusts the input symbol for special Scala classes and package flags to get the right symbol for external linking. It then finds the classpath entry and decides if the symbol is from the JDK or another library, returning the appropriate external URL link for documentation.

```scala
  override def findExternalLink(sym: Symbol, name: String): Option[LinkTo] = {
    val sym1 =
      if (sym == AnyClass || sym == AnyRefClass || sym == AnyValClass || sym == NothingClass)
        definitions.ScalaPackageClass.info.member(newTermName("package"))
      else if (sym.hasPackageFlag)
        /* Get package object which has associatedFile ne null */
        sym.info.member(newTermName("package"))
      else sym
    classpathEntryFor(sym1) flatMap { path =>
      if (isJDK(sym1)) {
        Some(LinkToExternalTpl(name, jdkUrl(path, sym1), makeTemplate(sym)))
      }
      else {
        settings.extUrlMapping get path map { url =>
          LinkToExternalTpl(name, url, makeTemplate(sym))
        }
      }
    }
  }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="117">

---

After returning from <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="40:3:3" line-data="               with MemberLookup =&gt;">`MemberLookup`</SwmToken>, in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="45:1:1" line-data="          appendType0(tp)">`appendType0`</SwmToken> we use <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="123:3:3" line-data="          def needsPrefix: Boolean = {">`needsPrefix`</SwmToken> to decide if a prefix is needed for a type symbol. It checks ownership differences and scans the current template's owner chain to avoid ambiguous references, excluding type parameters and existential symbols from prefixing.

```scala
          // scala/bug#4360 Showing prefixes when necessary
          // We check whether there's any directly accessible type with the same name in the current template OR if the
          // type is inherited from one template to another. There may be multiple symbols with the same name in scope,
          // but we won't show the prefix if our symbol is among them, only if *it's not* -- that's equal to showing
          // the prefix only for ambiguous references, not for overloaded ones.
          @nowarn("cat=lint-nonlocal-return")
          def needsPrefix: Boolean = {
            if ((owner != bSym.owner || preSym.isRefinementClass) && (normalizeTemplate(owner) != inTpl.sym))
              return true
            // don't get tricked into prefixing method type params and existentials:
            // I tried several tricks BUT adding the method for which I'm creating the type => that simply won't scale,
            // as ValueParams are independent of their parent member, and I really don't want to add this information to
            // all terms, as we're already over the allowed memory footprint
            if (aSym.isTypeParameterOrSkolem || aSym.isExistentiallyBound /* existential or existential skolem */)
              return false

            for (tpl <- inTpl.sym.ownerChain) {
              tpl.info.member(bSym.name) match {
                case NoSymbol =>
                  // No syms with that name, look further inside the owner chain
                case sym =>
                  // Symbol found -- either the correct symbol, another one OR an overloaded alternative
                  if (sym == bSym)
                    return false
                  else sym.info match {
                    case OverloadedType(owner, alternatives) =>
                      return alternatives.contains(bSym)
                    case _ =>
                      return true
                  }
              }
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="149">

---

This snippet continues the linking and prefix logic, then handles refined and existential types. It filters out common parents like <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="182:12:12" line-data="          val ignoreParents = Set[Symbol](AnyClass, ObjectClass)">`AnyClass`</SwmToken>, formats refinements with member counts, and appends quantified variables and underlying types for existential types, using wildcards and clauses for clarity.

```scala
            // if it's not found in the owner chain, we can safely leave out the prefix
            false
          }

          val prefix =
            if (!settings.docNoPrefixes.value && needsPrefix && (bSym != AnyRefClass /* which we normalize */)) {
              if (!owner.isRefinementClass) {
                val qName = makeQualifiedName(owner, Some(inTpl.sym))
                if (qName != "") qName + "." else ""
              }
              else {
                nameBuffer append "("
                appendType0(pre)
                nameBuffer append ")#"
                "" // we already appended the prefix
              }
            } else ""

          //DEBUGGING:
          //if (makeQualifiedName(bSym) == "pack1.A") println("needsPrefix(" + bSym + ", " + owner + ", " + inTpl.qualifiedName + ") => " + needsPrefix + "  and prefix=" + prefix)

          val name = prefix + bSym.nameString
          val pos0 = nameBuffer.length
          refBuffer += pos0 -> ((link, name.length))
          nameBuffer append name

          if (targs.nonEmpty) {
            nameBuffer append '['
            appendTypes0(targs, ", ")
            nameBuffer append ']'
          }
        /* Refined types */
        case RefinedType(parents, defs) =>
          val ignoreParents = Set[Symbol](AnyClass, ObjectClass)
          val filtParents = parents filterNot (x => ignoreParents(x.typeSymbol)) match {
            case Nil    => parents
            case ps     => ps
          }
          appendTypes0(filtParents, " with ")
          // XXX Still todo: properly printing refinements.
          // Since I didn't know how to go about displaying a multi-line type, I went with
          // printing single method refinements (which should be the most common) and printing
          // the number of members if there are more.
          defs.toList match {
            case Nil      => ()
            case x :: Nil => nameBuffer append (" { " + x.defString + " }")
            case xs       => nameBuffer append (" { ... /* %d definitions in type refinement */ }" format xs.size)
          }
        /* Eval-by-name types */
        case NullaryMethodType(result) =>
          nameBuffer append "=>"
          appendType0(result)

        /* Polymorphic types */
        case PolyType(tparams, result) =>
          assert(tparams.nonEmpty, "polymorphic type must have at least one type parameter")
          def typeParamsToString(tps: List[Symbol]): String =
            if (tps.isEmpty) ""
            else
              tps.map { tparam =>
                tparam.varianceString + tparam.unexpandedName + typeParamsToString(tparam.typeParams)
              }.mkString("[", ", ", "]")
          nameBuffer.append(typeParamsToString(tparams))
          appendType0(result)

        case et@ExistentialType(quantified, underlying) =>
          def appendInfoStringReduced(sym: Symbol, tp: Type): Unit = {
            if (sym.isType && !sym.isAliasType && !sym.isClass) {
                tp match {
                  case PolyType(tparams, _) =>
                    nameBuffer append "["
                    appendTypes0(tparams.map(_.tpe), ", ")
                    nameBuffer append "]"
                  case _ =>
                }
                tp.resultType match {
                  case rt @ TypeBounds(_, _) =>
                    appendType0(rt)
                  case rt                    =>
                    nameBuffer append " <: "
                    appendType0(rt)
                }
            } else {
              // fallback to the Symbol infoString
              nameBuffer append sym.infoString(tp)
            }
          }

          def appendClauses = {
            nameBuffer append " forSome {"
            var first = true
            for (sym <- quantified) {
              if (!first) { nameBuffer append ", " } else first = false
              if (sym.isSingletonExistential) {
                nameBuffer append "val "
                nameBuffer append tpnme.dropSingletonName(sym.name)
                nameBuffer append ": "
                appendType0(dropSingletonType(sym.info.upperBound))
              } else {
                if (sym.flagString != "") nameBuffer append (sym.flagString + " ")
                if (sym.keyString != "") nameBuffer append (sym.keyString + " ")
                nameBuffer append sym.varianceString
                nameBuffer append sym.nameString
                appendInfoStringReduced(sym, sym.info)
              }
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="255">

---

Here, the function formats the underlying type of an existential type. It uses wildcards for quantified variables when possible, wraps method and polymorphic types in parentheses, and appends <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="238:7:7" line-data="            nameBuffer append &quot; forSome {&quot;">`forSome`</SwmToken> clauses to complete the representation.

```scala
            nameBuffer append "}"
          }

          underlying match {
            case TypeRef(pre, sym, args) if et.isRepresentableWithWildcards =>
              appendType0(typeRef(pre, sym, Nil))
              nameBuffer append "["
              var first = true
              val qset = quantified.toSet
              for (arg <- args) {
                if (!first) { nameBuffer append ", " } else first = false
                arg match {
                  case TypeRef(_, sym, _) if (qset contains sym) =>
                    nameBuffer append "_"
                    appendInfoStringReduced(sym, sym.info)
                  case arg =>
                    appendType0(arg)
                }
              }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="274">

---

It returns a <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="38:18:18" line-data="  def makeType(aType: Type, inTpl: TemplateImpl): TypeEntity = {">`TypeEntity`</SwmToken> with the optimized string and links, handling complex Scala types with tailored string formatting.

```scala
              nameBuffer append "]"
            case MethodType(_, _) | NullaryMethodType(_) | PolyType(_, _) =>
              nameBuffer append "("
              appendType0(underlying)
              nameBuffer append ")"
              appendClauses
            case _ =>
              appendType0(underlying)
              appendClauses
          }

        case tb@TypeBounds(lo, hi) =>
          if (tb.lo != TypeBounds.empty.lo) {
            nameBuffer append " >: "
            appendType0(lo)
          }
          if (tb.hi != TypeBounds.empty.hi) {
            nameBuffer append " <: "
            appendType0(hi)
          }
        // case tpen: ThisType | SingleType | SuperType =>
        //   if (tpen.isInstanceOf[ThisType] && tpen.asInstanceOf[ThisType].sym.isEffectiveRoot) {
        //     appendType0 typeRef(NoPrefix, sym, Nil)
        //   } else {
        //     val underlying =
        //     val pre = underlying.typeSymbol.skipPackageObject
        //     if (pre.isOmittablePrefix) pre.fullName + ".type"
        //     else prefixString + "type"
        case tpen@ThisType(sym) =>
          appendType0(typeRef(NoPrefix, sym, Nil))
          nameBuffer append ".this"
          if (!tpen.underlying.typeSymbol.skipPackageObject.isOmittablePrefix) nameBuffer append ".type"
        case tpen@SuperType(thistpe, supertpe) =>
          nameBuffer append "super["
          appendType0(supertpe)
          nameBuffer append "]"
        case tpen@SingleType(pre, sym) =>
          appendType0(typeRef(pre, sym, Nil))
          if (!tpen.underlying.typeSymbol.skipPackageObject.isOmittablePrefix) nameBuffer append ".type"
        case tpen =>
          nameBuffer append tpen.toString
      }
```

---

</SwmSnippet>

## Linking Types to Documentation Entities

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start: Receive type to represent"] --> node2{"Is type a tuple?"}
    node2 -->|"Yes"| node3["Format as tuple with elements"]
    node2 -->|"No"| node4{"Is type a type reference?"}
    node4 -->|"Yes"| node5{"Is prefix needed for disambiguation?"}
    node5 -->|"Yes"| node6["Generate prefix and link to documentation"]
    node5 -->|"No"| node7["Link directly to owner"]
    node4 -->|"No"| node8{"Is type refined, polymorphic, or existential?"}
    node8 -->|"Yes"| node9["Format complex type"]
    node8 -->|"No"| node10["Format other types"]

    subgraph loop1["For each type argument or component"]
        node3
        node6
        node7
        node9
        node10
    end

    node3 --> node11["Return formatted type string"]
    node6 --> node11
    node7 --> node11
    node9 --> node11
    node10 --> node11

    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:66:327"
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:66:70"
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:67:70"
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:71:115"
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:123:151"
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:152:165"
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:82:90"
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:181:254"
    click node9 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:181:254"
    click node10 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:274:327"
    click node11 openCode "src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala:320:327"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start: Receive type to represent"] --> node2{"Is type a tuple?"}
%%     node2 -->|"Yes"| node3["Format as tuple with elements"]
%%     node2 -->|"No"| node4{"Is type a type reference?"}
%%     node4 -->|"Yes"| node5{"Is prefix needed for disambiguation?"}
%%     node5 -->|"Yes"| node6["Generate prefix and link to documentation"]
%%     node5 -->|"No"| node7["Link directly to owner"]
%%     node4 -->|"No"| node8{"Is type refined, polymorphic, or existential?"}
%%     node8 -->|"Yes"| node9["Format complex type"]
%%     node8 -->|"No"| node10["Format other types"]
%% 
%%     subgraph loop1["For each type argument or component"]
%%         node3
%%         node6
%%         node7
%%         node9
%%         node10
%%     end
%% 
%%     node3 --> node11["Return formatted type string"]
%%     node6 --> node11
%%     node7 --> node11
%%     node9 --> node11
%%     node10 --> node11
%% 
%%     click node1 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:66:327"
%%     click node2 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:66:70"
%%     click node3 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:67:70"
%%     click node4 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:71:115"
%%     click node5 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:123:151"
%%     click node6 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:152:165"
%%     click node7 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:82:90"
%%     click node8 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:181:254"
%%     click node9 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:181:254"
%%     click node10 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:274:327"
%%     click node11 openCode "<SwmPath>[src/…/model/ModelFactoryTypeSupport.scala](src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala)</SwmPath>:320:327"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="66">

---

After returning from <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="40:3:3" line-data="               with MemberLookup =&gt;">`MemberLookup`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="152:13:13" line-data="        def tp(c: TemplateImpl) = makeType(c.sym.tpe, inTpl)">`makeType`</SwmToken> decides how to link type symbols. It normalizes symbols, finds templates or members, and falls back to external links or tooltips. Prefixes are used to clarify ambiguous or inherited symbols.

```scala
        case tp: TypeRef if definitions.isTupleTypeDirect(tp) =>
          val args = tp.typeArgs
          nameBuffer append '('
          appendTypes0(args, ", ")
          nameBuffer append ')'
        case TypeRef(pre, aSym, targs) =>
          val preSym = pre.widen.typeSymbol

          // scala/bug#3314/scala/bug#4888: Classes, Traits and Types can be inherited from a template to another:
          // class Enum { abstract class Value }
          // class Day extends Enum { object Mon extends Value /*...*/ }
          // ===> in such cases we have two options:
          // (0) if there's no inheritance taking place (Enum#Value) we can link to the template directly
          // (1) if we generate the doc template for Day, we can link to the correct member
          // (2) If the symbol comes from an external library for which we know the documentation URL, point to it.
          // (3) if we don't generate the doc template, we should at least indicate the correct prefix in the tooltip
          val bSym = normalizeTemplate(aSym)
          val owner =
            if ((preSym != NoSymbol) &&                  /* it needs a prefix */
                (preSym != bSym.owner) &&                /* prefix is different from owner */
                (aSym == bSym))                          /* normalization doesn't play tricks on us */
              preSym
            else
              bSym.owner

          val link =
            findTemplateMaybe(bSym) match {
              case Some(bTpl) if owner == bSym.owner =>
                // (0) the owner's class is linked AND has a template - lovely
                bTpl match {
                  case dtpl: DocTemplateEntity => LinkToTpl(dtpl)
                  case _ => Tooltip(bTpl.qualifiedName)
                }
              case _ =>
                val oTpl = findTemplateMaybe(owner)
                (oTpl, oTpl flatMap (findMember(bSym, _))) match {
                  case (Some(oTpl), Some(bMbr)) =>
                    // (1) the owner's class
                    LinkToMember(bMbr, oTpl)
                  case _ =>
                    val name = makeQualifiedName(bSym)
                    if (!bSym.owner.hasPackageFlag)
                      Tooltip(name)
                    else
                      findExternalLink(bSym, name).getOrElse (
                        // (3) if we couldn't find neither the owner nor external URL to link to, show a tooltip with the qualified name
                        Tooltip(name)
                      )
                }
            }

```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="117">

---

Back in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="152:13:13" line-data="        def tp(c: TemplateImpl) = makeType(c.sym.tpe, inTpl)">`makeType`</SwmToken>, after <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="40:3:3" line-data="               with MemberLookup =&gt;">`MemberLookup`</SwmToken> returns, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="123:3:3" line-data="          def needsPrefix: Boolean = {">`needsPrefix`</SwmToken> checks ownership and the current template's owner chain to decide if a prefix is needed. It skips type parameters and existential symbols to avoid unnecessary prefixes.

```scala
          // scala/bug#4360 Showing prefixes when necessary
          // We check whether there's any directly accessible type with the same name in the current template OR if the
          // type is inherited from one template to another. There may be multiple symbols with the same name in scope,
          // but we won't show the prefix if our symbol is among them, only if *it's not* -- that's equal to showing
          // the prefix only for ambiguous references, not for overloaded ones.
          @nowarn("cat=lint-nonlocal-return")
          def needsPrefix: Boolean = {
            if ((owner != bSym.owner || preSym.isRefinementClass) && (normalizeTemplate(owner) != inTpl.sym))
              return true
            // don't get tricked into prefixing method type params and existentials:
            // I tried several tricks BUT adding the method for which I'm creating the type => that simply won't scale,
            // as ValueParams are independent of their parent member, and I really don't want to add this information to
            // all terms, as we're already over the allowed memory footprint
            if (aSym.isTypeParameterOrSkolem || aSym.isExistentiallyBound /* existential or existential skolem */)
              return false

            for (tpl <- inTpl.sym.ownerChain) {
              tpl.info.member(bSym.name) match {
                case NoSymbol =>
                  // No syms with that name, look further inside the owner chain
                case sym =>
                  // Symbol found -- either the correct symbol, another one OR an overloaded alternative
                  if (sym == bSym)
                    return false
                  else sym.info match {
                    case OverloadedType(owner, alternatives) =>
                      return alternatives.contains(bSym)
                    case _ =>
                      return true
                  }
              }
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="149">

---

This snippet continues the prefix and linking logic, then formats refined and existential types. It filters out common parents like <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="182:12:12" line-data="          val ignoreParents = Set[Symbol](AnyClass, ObjectClass)">`AnyClass`</SwmToken>, formats refinements with member counts, and appends quantified variables and underlying types for existential types, using wildcards and clauses for clarity.

```scala
            // if it's not found in the owner chain, we can safely leave out the prefix
            false
          }

          val prefix =
            if (!settings.docNoPrefixes.value && needsPrefix && (bSym != AnyRefClass /* which we normalize */)) {
              if (!owner.isRefinementClass) {
                val qName = makeQualifiedName(owner, Some(inTpl.sym))
                if (qName != "") qName + "." else ""
              }
              else {
                nameBuffer append "("
                appendType0(pre)
                nameBuffer append ")#"
                "" // we already appended the prefix
              }
            } else ""

          //DEBUGGING:
          //if (makeQualifiedName(bSym) == "pack1.A") println("needsPrefix(" + bSym + ", " + owner + ", " + inTpl.qualifiedName + ") => " + needsPrefix + "  and prefix=" + prefix)

          val name = prefix + bSym.nameString
          val pos0 = nameBuffer.length
          refBuffer += pos0 -> ((link, name.length))
          nameBuffer append name

          if (targs.nonEmpty) {
            nameBuffer append '['
            appendTypes0(targs, ", ")
            nameBuffer append ']'
          }
        /* Refined types */
        case RefinedType(parents, defs) =>
          val ignoreParents = Set[Symbol](AnyClass, ObjectClass)
          val filtParents = parents filterNot (x => ignoreParents(x.typeSymbol)) match {
            case Nil    => parents
            case ps     => ps
          }
          appendTypes0(filtParents, " with ")
          // XXX Still todo: properly printing refinements.
          // Since I didn't know how to go about displaying a multi-line type, I went with
          // printing single method refinements (which should be the most common) and printing
          // the number of members if there are more.
          defs.toList match {
            case Nil      => ()
            case x :: Nil => nameBuffer append (" { " + x.defString + " }")
            case xs       => nameBuffer append (" { ... /* %d definitions in type refinement */ }" format xs.size)
          }
        /* Eval-by-name types */
        case NullaryMethodType(result) =>
          nameBuffer append "=>"
          appendType0(result)

        /* Polymorphic types */
        case PolyType(tparams, result) =>
          assert(tparams.nonEmpty, "polymorphic type must have at least one type parameter")
          def typeParamsToString(tps: List[Symbol]): String =
            if (tps.isEmpty) ""
            else
              tps.map { tparam =>
                tparam.varianceString + tparam.unexpandedName + typeParamsToString(tparam.typeParams)
              }.mkString("[", ", ", "]")
          nameBuffer.append(typeParamsToString(tparams))
          appendType0(result)

        case et@ExistentialType(quantified, underlying) =>
          def appendInfoStringReduced(sym: Symbol, tp: Type): Unit = {
            if (sym.isType && !sym.isAliasType && !sym.isClass) {
                tp match {
                  case PolyType(tparams, _) =>
                    nameBuffer append "["
                    appendTypes0(tparams.map(_.tpe), ", ")
                    nameBuffer append "]"
                  case _ =>
                }
                tp.resultType match {
                  case rt @ TypeBounds(_, _) =>
                    appendType0(rt)
                  case rt                    =>
                    nameBuffer append " <: "
                    appendType0(rt)
                }
            } else {
              // fallback to the Symbol infoString
              nameBuffer append sym.infoString(tp)
            }
          }

          def appendClauses = {
            nameBuffer append " forSome {"
            var first = true
            for (sym <- quantified) {
              if (!first) { nameBuffer append ", " } else first = false
              if (sym.isSingletonExistential) {
                nameBuffer append "val "
                nameBuffer append tpnme.dropSingletonName(sym.name)
                nameBuffer append ": "
                appendType0(dropSingletonType(sym.info.upperBound))
              } else {
                if (sym.flagString != "") nameBuffer append (sym.flagString + " ")
                if (sym.keyString != "") nameBuffer append (sym.keyString + " ")
                nameBuffer append sym.varianceString
                nameBuffer append sym.nameString
                appendInfoStringReduced(sym, sym.info)
              }
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="255">

---

Here, the function formats the underlying type of an existential type. It uses wildcards for quantified variables when possible, wraps method and polymorphic types in parentheses, and appends <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="238:7:7" line-data="            nameBuffer append &quot; forSome {&quot;">`forSome`</SwmToken> clauses to complete the representation.

```scala
            nameBuffer append "}"
          }

          underlying match {
            case TypeRef(pre, sym, args) if et.isRepresentableWithWildcards =>
              appendType0(typeRef(pre, sym, Nil))
              nameBuffer append "["
              var first = true
              val qset = quantified.toSet
              for (arg <- args) {
                if (!first) { nameBuffer append ", " } else first = false
                arg match {
                  case TypeRef(_, sym, _) if (qset contains sym) =>
                    nameBuffer append "_"
                    appendInfoStringReduced(sym, sym.info)
                  case arg =>
                    appendType0(arg)
                }
              }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" line="274">

---

We finish <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="152:13:13" line-data="        def tp(c: TemplateImpl) = makeType(c.sym.tpe, inTpl)">`makeType`</SwmToken> by caching the created <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="38:18:18" line-data="  def makeType(aType: Type, inTpl: TemplateImpl): TypeEntity = {">`TypeEntity`</SwmToken> based on the type and template context if <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactoryTypeSupport.scala" pos="324:6:6" line-data="    if (settings.docNoPrefixes.value)">`docNoPrefixes`</SwmToken> is enabled. This avoids redundant work and speeds up doc generation while keeping correctness.

```scala
              nameBuffer append "]"
            case MethodType(_, _) | NullaryMethodType(_) | PolyType(_, _) =>
              nameBuffer append "("
              appendType0(underlying)
              nameBuffer append ")"
              appendClauses
            case _ =>
              appendType0(underlying)
              appendClauses
          }

        case tb@TypeBounds(lo, hi) =>
          if (tb.lo != TypeBounds.empty.lo) {
            nameBuffer append " >: "
            appendType0(lo)
          }
          if (tb.hi != TypeBounds.empty.hi) {
            nameBuffer append " <: "
            appendType0(hi)
          }
        // case tpen: ThisType | SingleType | SuperType =>
        //   if (tpen.isInstanceOf[ThisType] && tpen.asInstanceOf[ThisType].sym.isEffectiveRoot) {
        //     appendType0 typeRef(NoPrefix, sym, Nil)
        //   } else {
        //     val underlying =
        //     val pre = underlying.typeSymbol.skipPackageObject
        //     if (pre.isOmittablePrefix) pre.fullName + ".type"
        //     else prefixString + "type"
        case tpen@ThisType(sym) =>
          appendType0(typeRef(NoPrefix, sym, Nil))
          nameBuffer append ".this"
          if (!tpen.underlying.typeSymbol.skipPackageObject.isOmittablePrefix) nameBuffer append ".type"
        case tpen@SuperType(thistpe, supertpe) =>
          nameBuffer append "super["
          appendType0(supertpe)
          nameBuffer append "]"
        case tpen@SingleType(pre, sym) =>
          appendType0(typeRef(pre, sym, Nil))
          if (!tpen.underlying.typeSymbol.skipPackageObject.isOmittablePrefix) nameBuffer append ".type"
        case tpen =>
          nameBuffer append tpen.toString
      }
      appendType0(aType)
      val refEntity = refBuffer
      val name = optimize(nameBuffer.toString)
      nameBuffer = null
    }

    // scala/bug#4360: Entity caching depends on both the type AND the template it's in, as the prefixes might change for the
    // same type based on the template the type is shown in.
    if (settings.docNoPrefixes.value)
      typeCache.getOrElseUpdate(aType, createTypeEntity)
    else createTypeEntity
  }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
