---
title: Inheritance Diagram Creation Flow
---
This document describes the flow of creating an inheritance diagram that visually represents class hierarchies and implicit conversions. It processes template directives and annotations to construct filters that control diagram visibility. The output is a filtered inheritance diagram that helps users understand class relationships and implicit conversions.

```mermaid
flowchart TD
 node1["Starting the inheritance diagram creation"]:::HeadingStyle --> node2["Constructing the diagram filter and setup"]:::HeadingStyle
 node2 --> node3["Determining diagram visibility rules from template annotations"]:::HeadingStyle
 node3 --> node4["Parsing diagram directives into visibility filters"]:::HeadingStyle
 node4 --> node5["Finalizing the diagram filter based on parsed directives"]:::HeadingStyle
 node5 --> node6["Building and filtering the inheritance diagram nodes and edges"]:::HeadingStyle
click node1 goToHeading "Starting the inheritance diagram creation"
click node2 goToHeading "Constructing the diagram filter and setup"
click node3 goToHeading "Determining diagram visibility rules from template annotations"
click node4 goToHeading "Parsing diagram directives into visibility filters"
click node5 goToHeading "Finalizing the diagram filter based on parsed directives"
click node6 goToHeading "Building and filtering the inheritance diagram nodes and edges"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the inheritance diagram creation

This section describes the initiation of the inheritance diagram creation process in the Scala documentation tool.

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" line="476">

---

Here, the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="476:3:3" line-data="    def inheritanceDiagram = makeInheritanceDiagram(this)">`inheritanceDiagram`</SwmToken> method kicks off the process by calling <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="476:7:7" line-data="    def inheritanceDiagram = makeInheritanceDiagram(this)">`makeInheritanceDiagram`</SwmToken> with the current template. This hands off the work to <SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>, which builds the actual diagram structure based on the template's details.

```scala
    def inheritanceDiagram = makeInheritanceDiagram(this)
```

---

</SwmSnippet>

# Constructing the diagram filter and setup

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Create inheritance diagram filter for template"] --> node2{"Should diagram be created?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:45:47"
    node2 -->|"No"| node3["Return None (no diagram)"]
    
    node2 -->|"Yes"| node4["Building and filtering the inheritance diagram nodes and edges"]
    
    node4 --> node5{"Is template AnyRefClass?"}
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:88:90"
    node5 -->|"Yes"| node6["Use aggregation node for all user-defined classes"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:89:89"
    node5 -->|"No"| node7["Use collected inheritance nodes"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:91:97"
    node6 --> node8["Return filtered inheritance diagram"]
    node7 --> node8
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:97:97"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Determining diagram visibility rules from template annotations"
node2:::HeadingStyle
click node4 goToHeading "Building and filtering the inheritance diagram nodes and edges"
node4:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Create inheritance diagram filter for template"] --> node2{"Should diagram be created?"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:45:47"
%%     node2 -->|"No"| node3["Return None (no diagram)"]
%%     
%%     node2 -->|"Yes"| node4["Building and filtering the inheritance diagram nodes and edges"]
%%     
%%     node4 --> node5{"Is template <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="88:10:10" line-data="        if (tpl.sym == AnyRefClass)">`AnyRefClass`</SwmToken>?"}
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:88:90"
%%     node5 -->|"Yes"| node6["Use aggregation node for all <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="89:12:14" line-data="          subclasses = List(aggregationNode(&quot;All user-defined classes and traits&quot;))">`user-defined`</SwmToken> classes"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:89:89"
%%     node5 -->|"No"| node7["Use collected inheritance nodes"]
%%     click node7 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:91:97"
%%     node6 --> node8["Return filtered inheritance diagram"]
%%     node7 --> node8
%%     click node8 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:97:97"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node2 goToHeading "Determining diagram visibility rules from template annotations"
%% node2:::HeadingStyle
%% click node4 goToHeading "Building and filtering the inheritance diagram nodes and edges"
%% node4:::HeadingStyle
```

This section describes the process of constructing the inheritance diagram filter and setting up the inheritance diagram based on template directives.

| Category       | Rule Name                                                                                                                                                                                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Diagram creation conditional                                                                                                                                                             | If the template directives indicate that no diagram should be created, the system must return None, meaning no inheritance diagram is generated.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Business logic | <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="88:10:10" line-data="        if (tpl.sym == AnyRefClass)">`AnyRefClass`</SwmToken> aggregation | When the template is identified as <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="88:10:10" line-data="        if (tpl.sym == AnyRefClass)">`AnyRefClass`</SwmToken>, the inheritance diagram must use an aggregation node representing all <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="89:12:14" line-data="          subclasses = List(aggregationNode(&quot;All user-defined classes and traits&quot;))">`user-defined`</SwmToken> classes instead of individual nodes. |
| Business logic | Direct inheritance nodes                                                                                                                                                                 | For templates other than <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="88:10:10" line-data="        if (tpl.sym == AnyRefClass)">`AnyRefClass`</SwmToken>, the inheritance diagram must use the collected inheritance nodes directly without aggregation.                                                                                                                                                                                                                                                               |
| Business logic | Directive-based filtering                                                                                                                                                                | The diagram filter must be constructed by parsing the template's directives to decide which parts of the inheritance diagram to show or hide.                                                                                                                                                                                                                                                                                                                                                                                                                       |

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" line="40">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="40:3:3" line-data="  def makeInheritanceDiagram(tpl: DocTemplateImpl): Option[Diagram] = {">`makeInheritanceDiagram`</SwmToken>, we initialize timing variables and then create a diagram filter by calling <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="46:7:7" line-data="    val diagramFilter = makeInheritanceDiagramFilter(tpl)">`makeInheritanceDiagramFilter`</SwmToken>. This filter decides which parts of the diagram to show or hide based on the template's directives, so we need to parse those directives next in <SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>.

```scala
  def makeInheritanceDiagram(tpl: DocTemplateImpl): Option[Diagram] = {

    tFilter = 0
    tModel = -System.currentTimeMillis

    // the diagram filter
    val diagramFilter = makeInheritanceDiagramFilter(tpl)

```

---

</SwmSnippet>

## Determining diagram visibility rules from template annotations

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is template a class, trait, or AnyRef class?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:75:76"
    node1 -->|"Yes"| node2["Set default filter to FullDiagram"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:76:77"
    node1 -->|"No"| node3["Set default filter to NoDiagramAtAll"]
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:78:79"
    node2 --> node4{"Does template have a comment?"}
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:80:81"
    node3 --> node4
    node4 -->|"Yes"| node5["Create diagram filter using comment's inheritDiagram"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:81:82"
    node4 -->|"No"| node6["Use default filter"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:83:84"
    node5 --> node7["Return diagram filter"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:84:85"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is template a class, trait, or <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="953:23:23" line-data="        // we don&#39;t want to expose too many links to AnyRef, that will just be redundant information">`AnyRef`</SwmToken> class?"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:75:76"
%%     node1 -->|"Yes"| node2["Set default filter to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="76:1:1" line-data="        FullDiagram">`FullDiagram`</SwmToken>"]
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:76:77"
%%     node1 -->|"No"| node3["Set default filter to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="53:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>"]
%%     click node3 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:78:79"
%%     node2 --> node4{"Does template have a comment?"}
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:80:81"
%%     node3 --> node4
%%     node4 -->|"Yes"| node5["Create diagram filter using comment's <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="81:12:12" line-data="      makeDiagramFilter(template, template.comment.get.inheritDiagram, defaultFilter, isInheritanceDiagram = true)">`inheritDiagram`</SwmToken>"]
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:81:82"
%%     node4 -->|"No"| node6["Use default filter"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:83:84"
%%     node5 --> node7["Return diagram filter"]
%%     click node7 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:84:85"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section defines the rules for determining the visibility of diagrams in Scala documentation based on template annotations and comments.

| Category       | Rule Name                                                                                                                                                                                                                                                                                             | Description                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Override Filter with <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="81:12:12" line-data="      makeDiagramFilter(template, template.comment.get.inheritDiagram, defaultFilter, isInheritanceDiagram = true)">`inheritDiagram`</SwmToken> Directive | If the template has a comment with an <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="81:12:12" line-data="      makeDiagramFilter(template, template.comment.get.inheritDiagram, defaultFilter, isInheritanceDiagram = true)">`inheritDiagram`</SwmToken> directive, the diagram filter is created based on that directive, overriding the default filter. |

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="72">

---

MakeInheritanceDiagramFilter picks a default filter based on template type, then parses directives if present to refine visibility rules.

```scala
  def makeInheritanceDiagramFilter(template: DocTemplateImpl): DiagramFilter = {

    val defaultFilter =
      if (template.isClass || template.isTrait || template.sym == AnyRefClass)
        FullDiagram
      else
        NoDiagramAtAll

    if (template.comment.isDefined)
      makeDiagramFilter(template, template.comment.get.inheritDiagram, defaultFilter, isInheritanceDiagram = true)
    else
      defaultFilter
  }
```

---

</SwmSnippet>

## Parsing diagram directives into visibility filters

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Are there any directives?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:179:181"
    node1 -->|"No"| node2["Return default filter"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:180:181"
    node1 -->|"Yes"| subgraph loop1["For each directive entry"]
        node7{"Directive entry matches known hide flags?"}
        click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:207:221"
        node7 -->|"Yes"| node8["Set corresponding hide flag"]
        click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:209:220"
        node7 -->|"No"| node9{"Directive entry matches node/edge hide patterns?"}
        click node9 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:221:234"
        node9 -->|"Yes"| node10["Add to hideNodesFilter or hideEdgesFilter"]
        click node10 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:221:234"
        node9 -->|"No"| node11["Issue warning about unknown directive"]
        click node11 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:238:243"
        node11 --> node7
    end
    loop1 -->|"All entries processed"| node3{"Return filter based on flags"}
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:246:272"
    node3 -->|"hideDiagram = true"| node4["Return NoDiagramAtAll"]
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:246:247"
    node3 -->|"no flags set"| node5["Return FullDiagram"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:248:256"
    node3 -->|"some flags set"| node6["Return AnnotationDiagramFilter"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:258:266"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Are there any directives?"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:179:181"
%%     node1 -->|"No"| node2["Return default filter"]
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:180:181"
%%     node1 -->|"Yes"| subgraph loop1["For each directive entry"]
%%         node7{"Directive entry matches known hide flags?"}
%%         click node7 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:207:221"
%%         node7 -->|"Yes"| node8["Set corresponding hide flag"]
%%         click node8 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:209:220"
%%         node7 -->|"No"| node9{"Directive entry matches node/edge hide patterns?"}
%%         click node9 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:221:234"
%%         node9 -->|"Yes"| node10["Add to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="265:1:1" line-data="            hideNodesFilter = hideNodesFilter0,">`hideNodesFilter`</SwmToken> or <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="266:1:1" line-data="            hideEdgesFilter = hideEdgesFilter0)">`hideEdgesFilter`</SwmToken>"]
%%         click node10 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:221:234"
%%         node9 -->|"No"| node11["Issue warning about unknown directive"]
%%         click node11 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:238:243"
%%         node11 --> node7
%%     end
%%     loop1 -->|"All entries processed"| node3{"Return filter based on flags"}
%%     click node3 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:246:272"
%%     node3 -->|"<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="209:4:4" line-data="          case &quot;hideDiagram&quot; =&gt;">`hideDiagram`</SwmToken> = true"| node4["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="53:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>"]
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:246:247"
%%     node3 -->|"no flags set"| node5["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="76:1:1" line-data="        FullDiagram">`FullDiagram`</SwmToken>"]
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:248:256"
%%     node3 -->|"some flags set"| node6["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="258:1:1" line-data="          AnnotationDiagramFilter(">`AnnotationDiagramFilter`</SwmToken>"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:258:266"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section parses diagram directives to create visibility filters that control what parts of a diagram are shown or hidden based on user annotations.

| Category       | Rule Name                        | Description                                                                                                                                                                                                                                                                                                     |
| -------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Default filter fallback          | If no diagram directives are provided, the system returns the default diagram filter without changes.                                                                                                                                                                                                           |
| Business logic | Hide entire diagram              | If the directive <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="209:4:4" line-data="          case &quot;hideDiagram&quot; =&gt;">`hideDiagram`</SwmToken> is present, the entire diagram is hidden and no nodes or edges are shown.                         |
| Business logic | Inheritance diagram filters      | For inheritance diagrams, specific directives can hide incoming implicits, outgoing implicits, superclasses, or subclasses.                                                                                                                                                                                     |
| Business logic | Hide inherited nodes             | For non-inheritance diagrams, the directive <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="219:4:4" line-data="          case &quot;hideInheritedNodes&quot; if !isInheritanceDiagram =&gt;">`hideInheritedNodes`</SwmToken> hides nodes that are inherited. |
| Business logic | Known hide flags                 | Directives matching known hide flags set corresponding flags that control visibility of diagram components.                                                                                                                                                                                                     |
| Business logic | Regex-based node and edge hiding | Directives matching node or edge hide patterns add regex filters that exclude matching nodes or edges from the diagram.                                                                                                                                                                                         |
| Business logic | Full diagram default             | If no visibility flags are set after processing directives, the system returns a filter that shows the full diagram.                                                                                                                                                                                            |
| Business logic | Selective diagram filtering      | If some visibility flags are set, the system returns a filter that applies those flags to selectively hide parts of the diagram.                                                                                                                                                                                |

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="174">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="174:5:5" line-data="  private def makeDiagramFilter(template: DocTemplateImpl,">`makeDiagramFilter`</SwmToken>, we parse the directives list to set flags controlling diagram visibility. We handle directives differently based on whether it's an inheritance diagram. We also build regex filters for nodes and edges to hide. This parsing shapes the filter that decides what the diagram will show.

```scala
  private def makeDiagramFilter(template: DocTemplateImpl,
                                directives: List[String],
                                defaultFilter: DiagramFilter,
                                isInheritanceDiagram: Boolean): DiagramFilter = directives match {

    // if there are no specific diagram directives, return the default filter (either FullDiagram or NoDiagramAtAll)
    case Nil =>
      defaultFilter

    // compute the exact filters. By including the annotation, the diagram is automatically added
    case _ =>
      tFilter -= System.currentTimeMillis
      var hideDiagram0: Boolean = false
      var hideIncomingImplicits0: Boolean = false
      var hideOutgoingImplicits0: Boolean = false
      var hideSuperclasses0: Boolean = false
      var hideSubclasses0: Boolean = false
      var hideInheritedNodes0: Boolean = false
      var hideNodesFilter0: List[Pattern] = Nil
      var hideEdgesFilter0: List[(Pattern, Pattern)] = Nil

      def warning(message: String) = {
        // we need the position from the package object (well, ideally its comment, but yeah ...)
        val sym = if (template.sym.hasPackageFlag) template.sym.packageObject else template.sym
        assert((sym != global.NoSymbol) || (sym == global.rootMirror.RootPackage))
        global.runReporting.warning(sym.pos, message, WarningCategory.Scaladoc, sym)
      }

      def preparePattern(className: String) =
        "^" + className.stripPrefix("\"").stripSuffix("\"").replaceAll("\\.", "\\\\.").replaceAll("\\*", ".*") + "$"

      // separate entries:
      val entries = directives.foldRight("")(_ + " " + _).split(",").map(_.trim)
      for (entry <- entries)
        entry match {
          case "hideDiagram" =>
              hideDiagram0 = true
          case "hideIncomingImplicits" if isInheritanceDiagram =>
              hideIncomingImplicits0 = true
          case "hideOutgoingImplicits" if isInheritanceDiagram  =>
              hideOutgoingImplicits0 = true
          case "hideSuperclasses" if isInheritanceDiagram =>
              hideSuperclasses0 = true
          case "hideSubclasses" if isInheritanceDiagram =>
              hideSubclasses0 = true
          case "hideInheritedNodes" if !isInheritanceDiagram =>
              hideInheritedNodes0 = true
          case HideNodesRegex(last) =>
            val matcher = NodeSpecPattern.matcher(entry)
            while (matcher.find()) {
              val classPattern = Pattern.compile(preparePattern(matcher.group()))
              hideNodesFilter0 ::= classPattern
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="228">

---

Here we parse complex node and edge hiding directives using regex patterns. We also warn about unrecognized directives to help users fix annotation mistakes. After this, the flow calls <SwmPath>[src/…/reflect/ToolBoxFactory.scala](src/compiler/scala/tools/reflect/ToolBoxFactory.scala)</SwmPath> to handle any dynamic code evaluation needed for the diagram filters.

```scala
            val matcher = NodeSpecPattern.matcher(entry)
            while (matcher.find()) {
              val class1Pattern = Pattern.compile(preparePattern(matcher.group()))
              assert(matcher.find()) // it's got to be there, just matched it!
              val class2Pattern = Pattern.compile(preparePattern(matcher.group()))
              hideEdgesFilter0 ::= ((class1Pattern, class2Pattern))
            }
          case "" =>
```

---

</SwmSnippet>

### Dynamic code evaluation for diagram filters

This section covers the dynamic code evaluation feature used for diagram filters in the Scala 2 repository.

| Category       | Rule Name                 | Description                                                                                                         |
| -------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Business logic | Consistent Filter Results | Filters applied via dynamic code evaluation must produce consistent and repeatable results for the same input data. |

See <SwmLink doc-title="Compiling and executing expressions flow">[Compiling and executing expressions flow](.swm%5Ccompiling-and-executing-expressions-flow.j1hudflv.sw.md)</SwmLink>

### Finalizing the diagram filter based on parsed directives

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start filter determination"] --> node2{"Is entire diagram hidden?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:236:273"
    node2 -->|"Yes"| node3["Return NoDiagramAtAll"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:246:247"
    node2 -->|"No"| node4{"Are all hide flags and filters empty or false?"}
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:248:255"
    node4 -->|"Yes"| node5["Return FullDiagram"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:256:256"
    node4 -->|"No"| node6["Return AnnotationDiagramFilter with specified hide flags and filters"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:258:266"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start filter determination"] --> node2{"Is entire diagram hidden?"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:236:273"
%%     node2 -->|"Yes"| node3["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="53:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>"]
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:246:247"
%%     node2 -->|"No"| node4{"Are all hide flags and filters empty or false?"}
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:248:255"
%%     node4 -->|"Yes"| node5["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="76:1:1" line-data="        FullDiagram">`FullDiagram`</SwmToken>"]
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:256:256"
%%     node4 -->|"No"| node6["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="258:1:1" line-data="          AnnotationDiagramFilter(">`AnnotationDiagramFilter`</SwmToken> with specified hide flags and filters"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:258:266"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="236">

---

After returning from <SwmPath>[src/…/reflect/ToolBoxFactory.scala](src/compiler/scala/tools/reflect/ToolBoxFactory.scala)</SwmPath>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="81:1:1" line-data="      makeDiagramFilter(template, template.comment.get.inheritDiagram, defaultFilter, isInheritanceDiagram = true)">`makeDiagramFilter`</SwmToken> finishes by constructing the final <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="72:12:12" line-data="  def makeInheritanceDiagramFilter(template: DocTemplateImpl): DiagramFilter = {">`DiagramFilter`</SwmToken> based on flags and regex filters. It returns <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="247:1:1" line-data="          NoDiagramAtAll">`NoDiagramAtAll`</SwmToken> if the diagram is hidden, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="256:1:1" line-data="          FullDiagram">`FullDiagram`</SwmToken> if no filters apply, or an <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="258:1:1" line-data="          AnnotationDiagramFilter(">`AnnotationDiagramFilter`</SwmToken> with the specified rules. It also logs debug info if enabled.

```scala
            // don't need to do anything about it
          case _ =>
            warning("Could not understand diagram annotation in " + template.kind + " " + template.qualifiedName +
              ": unmatched entry \"" + entry + "\".\n" +
              "  This could be because:\n" +
              "   - you forgot to separate entries by commas\n" +
              "   - you used a tag that is not allowed in the current context (like @contentDiagram hideSuperclasses)\n"+
              "   - you did not use one of the allowed tags (see docs.scala-lang.org for scaladoc annotations)")
        }
      val result =
        if  (hideDiagram0)
          NoDiagramAtAll
        else if ((hideNodesFilter0.isEmpty) &&
                 (hideEdgesFilter0.isEmpty) &&
                 (hideIncomingImplicits0 == false) &&
                 (hideOutgoingImplicits0 == false) &&
                 (hideSuperclasses0 == false) &&
                 (hideSubclasses0 == false) &&
                 (hideInheritedNodes0 == false) &&
                 (hideDiagram0 == false))
          FullDiagram
        else
          AnnotationDiagramFilter(
            hideDiagram = hideDiagram0,
            hideIncomingImplicits = hideIncomingImplicits0,
            hideOutgoingImplicits = hideOutgoingImplicits0,
            hideSuperclasses = hideSuperclasses0,
            hideSubclasses = hideSubclasses0,
            hideInheritedNodes = hideInheritedNodes0,
            hideNodesFilter = hideNodesFilter0,
            hideEdgesFilter = hideEdgesFilter0)

      if (settings.docDiagramsDebug.value && result != NoDiagramAtAll && result != FullDiagram)
        settings.printMsg(template.kind + " " + template.qualifiedName + " filter: " + result)
      tFilter += System.currentTimeMillis

      result
  }
```

---

</SwmSnippet>

## Building and filtering the inheritance diagram nodes and edges

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Generate diagram?"}
    node1 -->|"No"| node2["Return no diagram"]
    node1 -->|"Yes"| node3["Create main node for template entity"]

    subgraph loop1["For each superclass"]
        node4["Create superclass node"]
    end

    subgraph loop2["For each incoming implicit conversion"]
        node5["Create incoming implicit node"]
    end

    subgraph loop3["For each subclass"]
        node6["Create subclass node"]
    end

    subgraph loop4["For each outgoing implicit conversion"]
        node7["Create outgoing implicit node"]
    end

    node3 --> node8{"Include superclasses?"}
    node8 -->|"Yes"| loop1
    node8 -->|"No"| node9["Continue"]

    node3 --> node10{"Include incoming implicit conversions?"}
    node10 -->|"Yes"| loop2
    node10 -->|"No"| node11["Continue"]

    node3 --> node12{"Include subclasses?"}
    node12 -->|"Yes"| node16{"Is root class?"}
    node12 -->|"No"| node13["Continue"]

    node16 -->|"Yes"| node17["Create special subclass node #quot;All user-defined classes and traits#quot;"]
    node16 -->|"No"| loop3

    node3 --> node14{"Include outgoing implicit conversions?"}
    node14 -->|"Yes"| loop4
    node14 -->|"No"| node15["Continue"]

    node9 --> node19["Create filtered inheritance diagram"]
    node11 --> node19
    node13 --> node19
    node15 --> node19
    loop1 --> node19
    loop2 --> node19
    loop3 --> node19
    node4 --> node19
    loop4 --> node19
    node17 --> node19

    node19 --> node20["Return diagram"]

    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:53:55"
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:54:55"
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:57:58"
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:61:63"
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:66:69"
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:73:76"
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:78:81"
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:91:92"
    click node9 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:91:92"
    click node10 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:92:93"
    click node11 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:92:93"
    click node12 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:93:94"
    click node13 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:93:94"
    click node14 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:94:95"
    click node15 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:94:95"
    click node16 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:88:90"
    click node17 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:89:90"
    click node19 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:97:98"
    click node20 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:104:105"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Generate diagram?"}
%%     node1 -->|"No"| node2["Return no diagram"]
%%     node1 -->|"Yes"| node3["Create main node for template entity"]
%% 
%%     subgraph loop1["For each superclass"]
%%         node4["Create superclass node"]
%%     end
%% 
%%     subgraph loop2["For each incoming implicit conversion"]
%%         node5["Create incoming implicit node"]
%%     end
%% 
%%     subgraph loop3["For each subclass"]
%%         node6["Create subclass node"]
%%     end
%% 
%%     subgraph loop4["For each outgoing implicit conversion"]
%%         node7["Create outgoing implicit node"]
%%     end
%% 
%%     node3 --> node8{"Include superclasses?"}
%%     node8 -->|"Yes"| loop1
%%     node8 -->|"No"| node9["Continue"]
%% 
%%     node3 --> node10{"Include incoming implicit conversions?"}
%%     node10 -->|"Yes"| loop2
%%     node10 -->|"No"| node11["Continue"]
%% 
%%     node3 --> node12{"Include subclasses?"}
%%     node12 -->|"Yes"| node16{"Is root class?"}
%%     node12 -->|"No"| node13["Continue"]
%% 
%%     node16 -->|"Yes"| node17["Create special subclass node #quot;All <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="89:12:14" line-data="          subclasses = List(aggregationNode(&quot;All user-defined classes and traits&quot;))">`user-defined`</SwmToken> classes and traits#quot;"]
%%     node16 -->|"No"| loop3
%% 
%%     node3 --> node14{"Include outgoing implicit conversions?"}
%%     node14 -->|"Yes"| loop4
%%     node14 -->|"No"| node15["Continue"]
%% 
%%     node9 --> node19["Create filtered inheritance diagram"]
%%     node11 --> node19
%%     node13 --> node19
%%     node15 --> node19
%%     loop1 --> node19
%%     loop2 --> node19
%%     loop3 --> node19
%%     node4 --> node19
%%     loop4 --> node19
%%     node17 --> node19
%% 
%%     node19 --> node20["Return diagram"]
%% 
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:53:55"
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:54:55"
%%     click node3 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:57:58"
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:61:63"
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:66:69"
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:73:76"
%%     click node7 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:78:81"
%%     click node8 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:91:92"
%%     click node9 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:91:92"
%%     click node10 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:92:93"
%%     click node11 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:92:93"
%%     click node12 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:93:94"
%%     click node13 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:93:94"
%%     click node14 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:94:95"
%%     click node15 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:94:95"
%%     click node16 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:88:90"
%%     click node17 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:89:90"
%%     click node19 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:97:98"
%%     click node20 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:104:105"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" line="48">

---

Back in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="476:7:7" line-data="    def inheritanceDiagram = makeInheritanceDiagram(this)">`makeInheritanceDiagram`</SwmToken> after getting the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="53:4:4" line-data="      if (diagramFilter == NoDiagramAtAll)">`diagramFilter`</SwmToken> from <SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>, we build nodes for the main template, superclasses, subclasses, and implicit conversions. We apply the filter to exclude nodes as specified, then assemble and return the final filtered inheritance diagram.

```scala
    def implicitTooltip(from: DocTemplateEntity, to: TemplateEntity, conv: ImplicitConversion) =
      Some(from.qualifiedName + " can be implicitly converted to " + conv.targetType + " by the implicit method "
        + conv.conversionShortName + " in " + conv.convertorOwner.kind + " " + conv.convertorOwner.qualifiedName)

    val result =
      if (diagramFilter == NoDiagramAtAll)
        None
      else {
        // the main node
        val thisNode = ThisNode(tpl.resultType, Some(tpl))(Some(tpl.qualifiedName + " (this " + tpl.kind + ")"))

        // superclasses
        val superclasses: List[Node] =
          tpl.parentTypes.collect {
            case p: (TemplateEntity, TypeEntity) => NormalNode(p._2, Some(p._1))()
          }.reverse

        // incoming implicit conversions
        lazy val incomingImplicitNodes = tpl.incomingImplicitlyConvertedClasses.map {
          case (incomingTpl, conv) =>
            ImplicitNode(makeType(incomingTpl.sym.tpe, tpl), Some(incomingTpl))(implicitTooltip(from=incomingTpl, to=tpl, conv=conv))
        }

        // subclasses
        var subclasses: List[Node] =
          tpl.directSubClasses.collect {
            case d: TemplateImpl => NormalNode(makeType(d.sym.tpe, tpl), Some(d))()
          }.sortBy(_.tpl.get.name)(implicitly[Ordering[String]].reverse)

        // outgoing implicit conversions
        lazy val outgoingImplicitNodes = tpl.outgoingImplicitlyConvertedClasses.map {
          case (outgoingTpl, outgoingType, conv) =>
            ImplicitNode(outgoingType, Some(outgoingTpl))(implicitTooltip(from=tpl, to=tpl, conv=conv))
        }

        // TODO: Everyone should be able to use the @{inherit,content}Diagram annotation to change the diagrams.
        // Currently, it's possible to leave nodes and edges out, but there's no way to create new nodes and edges
        // The implementation would need to add the annotations and the logic to select nodes (or create new ones)
        // and add edges to the diagram -- I bet it wouldn't take too long for someone to do it (one or two days
        // at most) and it would be a great add to the diagrams.
        if (tpl.sym == AnyRefClass)
          subclasses = List(aggregationNode("All user-defined classes and traits"))

        val filteredSuperclasses = if (diagramFilter.hideSuperclasses) Nil else superclasses
        val filteredIncomingImplicits = if (diagramFilter.hideIncomingImplicits) Nil else incomingImplicitNodes
        val filteredSubclasses = if (diagramFilter.hideSubclasses) Nil else subclasses
        val filteredImplicitOutgoingNodes = if (diagramFilter.hideOutgoingImplicits) Nil else outgoingImplicitNodes

        // final diagram filter
        filterDiagram(InheritanceDiagram(thisNode, filteredSuperclasses.reverse, filteredSubclasses.reverse, filteredIncomingImplicits, filteredImplicitOutgoingNodes), diagramFilter)
      }

    tModel += System.currentTimeMillis
    DiagramStats.addFilterTime(tFilter)
    DiagramStats.addModelTime(tModel-tFilter)

    result
  }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
