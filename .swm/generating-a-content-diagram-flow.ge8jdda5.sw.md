---
title: Generating a content diagram flow
---
This document explains the flow of generating a content diagram for Scala documentation. The flow receives a documentation template as input and produces a visual diagram representing the structure and relationships of the template's members. It determines filtering rules based on the template type and user directives, parses these directives to customize the diagram, finalizes the filter, and builds the diagram nodes and edges to produce a filtered content diagram.

```mermaid
flowchart TD
  node1["Starting the diagram creation process"]:::HeadingStyle
  click node1 goToHeading "Starting the diagram creation process"
  node1 --> node2{"Determine diagram filter based on template type and directives
(Determining the diagram filter from template annotations)"}:::HeadingStyle
  click node2 goToHeading "Determining the diagram filter from template annotations"
  node2 --> node3["Finalizing diagram filter after code compilation"]:::HeadingStyle
  click node3 goToHeading "Finalizing diagram filter after code compilation"
  node3 --> node4{"Is diagram hidden or empty after filtering?
(Building diagram nodes and edges with applied filter)"}:::HeadingStyle
  click node4 goToHeading "Building diagram nodes and edges with applied filter"
  node4 -->|"Yes"| node5["Return no diagram
(Building diagram nodes and edges with applied filter)"]:::HeadingStyle
  click node5 goToHeading "Building diagram nodes and edges with applied filter"
  node4 -->|"No"| node6["Build and return final diagram
(Building diagram nodes and edges with applied filter)"]:::HeadingStyle
  click node6 goToHeading "Building diagram nodes and edges with applied filter"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the diagram creation process

This section describes the initiation of the diagram creation process in the Scala documentation tool, where the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:3:3" line-data="    def contentDiagram = makeContentDiagram(this)">`contentDiagram`</SwmToken> method triggers the creation of a content diagram based on the current template.

| Category       | Rule Name                      | Description                                                                                                                                                                                                                                                             |
| -------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Content-based diagram building | The <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="37:3:3" line-data="               with DiagramFactory">`DiagramFactory`</SwmToken> must build the diagram structure strictly based on the content of the current template provided. |
| Business logic | Complete diagram output        | The diagram creation process must produce a complete and coherent diagram structure representing the template content without omissions.                                                                                                                                |

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" line="477">

---

Here, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:3:3" line-data="    def contentDiagram = makeContentDiagram(this)">`contentDiagram`</SwmToken> kicks off the process by calling <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:7:7" line-data="    def contentDiagram = makeContentDiagram(this)">`makeContentDiagram`</SwmToken> on the current template. This hands off the work to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="37:3:3" line-data="               with DiagramFactory">`DiagramFactory`</SwmToken>, which builds the actual diagram structure based on the template's content.

```scala
    def contentDiagram = makeContentDiagram(this)
```

---

</SwmSnippet>

# Constructing the diagram filter and preparing the diagram

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Create diagram filter"]
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:108:114"
    node1 --> node2{"Is diagram filter NoDiagramAtAll?"}
    
    node2 -->|"Yes"| node4["Return None"]
    node2 -->|"No"| subgraph loop1["For each member in package"]
        node3["Building diagram nodes and edges with applied filter"]
        
        node3 --> node3
    end
    node3 --> node5{"Are there nodes to show?"}
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:168:170"
    node5 -->|"No"| node4
    node5 -->|"Yes"| node6["Build and filter final diagram"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:171:205"
    node6 --> node7["Return diagram"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:206:212"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Building diagram nodes and edges with applied filter"
node2:::HeadingStyle
click node3 goToHeading "Building diagram nodes and edges with applied filter"
node3:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Create diagram filter"]
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:108:114"
%%     node1 --> node2{"Is diagram filter <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="117:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>?"}
%%     
%%     node2 -->|"Yes"| node4["Return None"]
%%     node2 -->|"No"| subgraph loop1["For each member in package"]
%%         node3["Building diagram nodes and edges with applied filter"]
%%         
%%         node3 --> node3
%%     end
%%     node3 --> node5{"Are there nodes to show?"}
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:168:170"
%%     node5 -->|"No"| node4
%%     node5 -->|"Yes"| node6["Build and filter final diagram"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:171:205"
%%     node6 --> node7["Return diagram"]
%%     click node7 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:206:212"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node2 goToHeading "Building diagram nodes and edges with applied filter"
%% node2:::HeadingStyle
%% click node3 goToHeading "Building diagram nodes and edges with applied filter"
%% node3:::HeadingStyle
```

This section describes the process of constructing a diagram filter and preparing the diagram for visualization in Scala documentation.

| Category       | Rule Name                                | Description                                                                                                                                                                                                                                                                                       |
| -------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | No diagram output for empty filter       | If the constructed diagram filter results in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="117:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>, no diagram should be generated and the output should be None. |
| Business logic | Build nodes and edges per package member | For each member in the package, nodes and edges should be built and filtered according to the diagram filter to represent the package structure accurately.                                                                                                                                       |
| Business logic | Abort diagram if no nodes                | If no nodes remain after filtering, the diagram generation should be aborted and None returned.                                                                                                                                                                                                   |
| Business logic | Build and filter final diagram           | The final diagram must be built and filtered according to the diagram filter before being returned as output.                                                                                                                                                                                     |

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" line="108">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="108:3:3" line-data="  def makeContentDiagram(pack: DocTemplateImpl): Option[Diagram] = {">`makeContentDiagram`</SwmToken> sets up timing and calls <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="114:7:7" line-data="    val diagramFilter = makeContentDiagramFilter(pack)">`makeContentDiagramFilter`</SwmToken> to get the filter that controls what the diagram will include.

```scala
  def makeContentDiagram(pack: DocTemplateImpl): Option[Diagram] = {

    tFilter = 0
    tModel = -System.currentTimeMillis

    // the diagram filter
    val diagramFilter = makeContentDiagramFilter(pack)

```

---

</SwmSnippet>

## Determining the diagram filter from template annotations

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is template a package or object?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:87:93"
    node1 -->|"Yes"| node2["Set default filter to FullDiagram"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:88:88"
    node1 -->|"No"| node3["Set default filter to NoDiagramAtAll"]
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:88:88"
    node2 --> node4{"Is comment defined on template?"}
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:89:89"
    node3 --> node4
    node4 -->|"Yes"| node5["Create diagram filter using comment's contentDiagram"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:90:90"
    node4 -->|"No"| node6["Use default filter"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:92:92"
    node5 --> node6
    node6["Return the chosen diagram filter"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:93:93"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is template a package or object?"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:87:93"
%%     node1 -->|"Yes"| node2["Set default filter to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="88:21:21" line-data="    val defaultFilter = if (template.isPackage || template.isObject) FullDiagram else NoDiagramAtAll">`FullDiagram`</SwmToken>"]
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:88:88"
%%     node1 -->|"No"| node3["Set default filter to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="117:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>"]
%%     click node3 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:88:88"
%%     node2 --> node4{"Is comment defined on template?"}
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:89:89"
%%     node3 --> node4
%%     node4 -->|"Yes"| node5["Create diagram filter using comment's <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:3:3" line-data="    def contentDiagram = makeContentDiagram(this)">`contentDiagram`</SwmToken>"]
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:90:90"
%%     node4 -->|"No"| node6["Use default filter"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:92:92"
%%     node5 --> node6
%%     node6["Return the chosen diagram filter"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:93:93"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section defines how the diagram filter is determined from template annotations in Scala documentation generation.

| Category       | Rule Name                             | Description                                                                                                                                                                                                                                                                                                                                   |
| -------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Default filter for package or object  | If the template is a package or an object, the default diagram filter must be set to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="88:21:21" line-data="    val defaultFilter = if (template.isPackage \|\| template.isObject) FullDiagram else NoDiagramAtAll">`FullDiagram`</SwmToken>. |
| Business logic | Default filter for other templates    | If the template is not a package or object, the default diagram filter must be set to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="117:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>.                                                                  |
| Business logic | Custom filter from comment directives | If the template has a comment with diagram directives, the diagram filter must be created by parsing those directives to customize diagram visibility.                                                                                                                                                                                        |
| Business logic | Fallback to default filter            | If the template does not have a comment with diagram directives, the default filter must be used as the diagram filter.                                                                                                                                                                                                                       |

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="87">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="87:3:3" line-data="  def makeContentDiagramFilter(template: DocTemplateImpl): DiagramFilter = {">`makeContentDiagramFilter`</SwmToken> checks if the template is a package or object and sets a default filter accordingly. If the template has a comment with diagram directives, it calls <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="90:1:1" line-data="      makeDiagramFilter(template, template.comment.get.contentDiagram, defaultFilter, isInheritanceDiagram = false)">`makeDiagramFilter`</SwmToken> to parse those directives and create a precise filter that controls diagram visibility.

```scala
  def makeContentDiagramFilter(template: DocTemplateImpl): DiagramFilter = {
    val defaultFilter = if (template.isPackage || template.isObject) FullDiagram else NoDiagramAtAll
    if (template.comment.isDefined)
      makeDiagramFilter(template, template.comment.get.contentDiagram, defaultFilter, isInheritanceDiagram = false)
    else
      defaultFilter
  }
```

---

</SwmSnippet>

## Parsing diagram directives into filter flags and patterns

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Are there any diagram directives?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:179:181"
    node1 -->|"No"| node2["Return default filter"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:180:181"
    node1 -->|"Yes"| subgraph loop1["For each directive entry"]
        node3["Process directive to set filter flags"]
        click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:206:234"
    end
    loop1 --> node4{"Which filter to return?"}
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:246:272"
    node4 -->|"hideDiagram = true"| node5["Return NoDiagramAtAll"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:246:247"
    node4 -->|"No filters set"| node6["Return FullDiagram"]
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:248:256"
    node4 -->|"Filters set"| node7["Return AnnotationDiagramFilter with flags"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:257:272"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Are there any diagram directives?"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:179:181"
%%     node1 -->|"No"| node2["Return default filter"]
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:180:181"
%%     node1 -->|"Yes"| subgraph loop1["For each directive entry"]
%%         node3["Process directive to set filter flags"]
%%         click node3 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:206:234"
%%     end
%%     loop1 --> node4{"Which filter to return?"}
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:246:272"
%%     node4 -->|"<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="209:4:4" line-data="          case &quot;hideDiagram&quot; =&gt;">`hideDiagram`</SwmToken> = true"| node5["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="117:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>"]
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:246:247"
%%     node4 -->|"No filters set"| node6["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="88:21:21" line-data="    val defaultFilter = if (template.isPackage || template.isObject) FullDiagram else NoDiagramAtAll">`FullDiagram`</SwmToken>"]
%%     click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:248:256"
%%     node4 -->|"Filters set"| node7["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="258:1:1" line-data="          AnnotationDiagramFilter(">`AnnotationDiagramFilter`</SwmToken> with flags"]
%%     click node7 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:257:272"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes how diagram directives are parsed into filter flags and patterns to control the visibility and filtering of diagram elements in Scala documentation.

| Category       | Rule Name                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Default filter fallback       | If no diagram directives are provided, the system returns the default diagram filter, which can be either a full diagram or no diagram at all.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Business logic | Hide entire diagram           | If the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="209:4:4" line-data="          case &quot;hideDiagram&quot; =&gt;">`hideDiagram`</SwmToken> directive is present, the system returns a filter that hides the entire diagram regardless of other directives.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Business logic | Inheritance diagram filtering | Inheritance-specific directives such as <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="211:4:4" line-data="          case &quot;hideIncomingImplicits&quot; if isInheritanceDiagram =&gt;">`hideIncomingImplicits`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="213:4:4" line-data="          case &quot;hideOutgoingImplicits&quot; if isInheritanceDiagram  =&gt;">`hideOutgoingImplicits`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="215:4:4" line-data="          case &quot;hideSuperclasses&quot; if isInheritanceDiagram =&gt;">`hideSuperclasses`</SwmToken>, and <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="217:4:4" line-data="          case &quot;hideSubclasses&quot; if isInheritanceDiagram =&gt;">`hideSubclasses`</SwmToken> only apply when the diagram is an inheritance diagram. |
| Business logic | Non-inheritance node hiding   | The <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="127:15:15" line-data="          case d: TemplateEntity if ((!diagramFilter.hideInheritedNodes) \|\| (d.inTemplate == pack)) =&gt; d">`hideInheritedNodes`</SwmToken> directive applies only to non-inheritance diagrams to hide inherited nodes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Business logic | Pattern-based filtering       | Directives can include regex patterns to specify nodes and edges to hide, enabling fine-grained filtering based on pattern matching.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Business logic | Combined directive processing | When multiple directives are present, all applicable flags and filters are combined to produce a final <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="87:12:12" line-data="  def makeContentDiagramFilter(template: DocTemplateImpl): DiagramFilter = {">`DiagramFilter`</SwmToken> that reflects all user preferences.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="174">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="174:5:5" line-data="  private def makeDiagramFilter(template: DocTemplateImpl,">`makeDiagramFilter`</SwmToken>, we parse the list of directive strings from the template's annotations. We split them by commas, then match each entry to known keywords or regex patterns. This sets flags for hiding parts of the diagram like nodes, edges, or inheritance details. The function handles inheritance-specific directives differently and compiles regex patterns to filter nodes and edges. Finally, it decides which <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="176:4:4" line-data="                                defaultFilter: DiagramFilter,">`DiagramFilter`</SwmToken> to return based on these flags and filters.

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

This part compiles regex patterns from directives to filter nodes and edges, enabling pattern-based diagram filtering.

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

### Compiling code snippets for diagram evaluation

This section covers the process of compiling code snippets specifically for the purpose of evaluating diagrams within the Scala 2 repository.

See <SwmLink doc-title="Compiling an expression flow">[Compiling an expression flow](.swm%5Ccompiling-an-expression-flow.qzwkvghx.sw.md)</SwmLink>

### Finalizing diagram filter after code compilation

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is entire diagram hidden? (hideDiagram0)"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:236:273"
    node1 -->|"Yes"| node2["Return NoDiagramAtAll"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:246:247"
    node1 -->|"No"| node3{"Are all filters in default state?"}
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:248:256"
    node3 -->|"Yes"| node4["Return FullDiagram"]
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:256:257"
    node3 -->|"No"| node5["Return custom AnnotationDiagramFilter with specified hide/show settings"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:258:266"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is entire diagram hidden? (<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="186:3:3" line-data="      var hideDiagram0: Boolean = false">`hideDiagram0`</SwmToken>)"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:236:273"
%%     node1 -->|"Yes"| node2["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="117:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>"]
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:246:247"
%%     node1 -->|"No"| node3{"Are all filters in default state?"}
%%     click node3 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:248:256"
%%     node3 -->|"Yes"| node4["Return <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="88:21:21" line-data="    val defaultFilter = if (template.isPackage || template.isObject) FullDiagram else NoDiagramAtAll">`FullDiagram`</SwmToken>"]
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:256:257"
%%     node3 -->|"No"| node5["Return custom <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="258:1:1" line-data="          AnnotationDiagramFilter(">`AnnotationDiagramFilter`</SwmToken> with specified hide/show settings"]
%%     click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:258:266"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="236">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="90:1:1" line-data="      makeDiagramFilter(template, template.comment.get.contentDiagram, defaultFilter, isInheritanceDiagram = false)">`makeDiagramFilter`</SwmToken> finishes by returning a filter based on flags and patterns, choosing between hiding, showing fully, or applying custom filters.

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

## Building diagram nodes and edges with applied filter

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is diagramFilter set to NoDiagramAtAll?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:117:119"
    node1 -->|"Yes"| node2["Return None (no diagram)"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:118:119"
    node1 -->|"No"| node3["Initialize nodesAll, mapNodes, nodesShown, edgesAll"]
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:120:127"

    subgraph loop1["For each class or trait in package"]
        node3 --> node4["Check if node should be included based on diagramFilter"]
        click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:147:158"
        node4 -->|"Include"| node5["Add node and its subclasses to nodesShown and edgesAll"]
        click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:147:156"
        node4 -->|"Exclude"| node6["Skip node"]
        click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:157:158"
    end

    node5 --> node7{"Is nodesShown empty?"}
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:168:170"
    node6 --> node7
    node7 -->|"Yes"| node8["Return None (no diagram)"]
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:168:170"
    node7 -->|"No"| node9["Handle special cases for ScalaPackage and certain classes"]
    click node9 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:182:201"
    node9 --> node10["Create diagram with nodes and edges"]
    click node10 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:201:204"
    node10 --> node11["Filter diagram based on diagramFilter"]
    click node11 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:203:204"
    node11 --> node12["Update timing and statistics"]
    click node12 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:207:210"
    node12 --> node13["Return final diagram"]
    click node13 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:211:212"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="114:3:3" line-data="    val diagramFilter = makeContentDiagramFilter(pack)">`diagramFilter`</SwmToken> set to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="117:8:8" line-data="      if (diagramFilter == NoDiagramAtAll)">`NoDiagramAtAll`</SwmToken>?"}
%%     click node1 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:117:119"
%%     node1 -->|"Yes"| node2["Return None (no diagram)"]
%%     click node2 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:118:119"
%%     node1 -->|"No"| node3["Initialize <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="126:3:3" line-data="        val nodesAll = pack.members collect {">`nodesAll`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="120:3:3" line-data="        var mapNodes = Map[TemplateEntity, Node]()">`mapNodes`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="121:3:3" line-data="        var nodesShown = Set[TemplateEntity]()">`nodesShown`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="122:3:3" line-data="        var edgesAll = List[(TemplateEntity, List[TemplateEntity])]()">`edgesAll`</SwmToken>"]
%%     click node3 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:120:127"
%% 
%%     subgraph loop1["For each class or trait in package"]
%%         node3 --> node4["Check if node should be included based on <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="114:3:3" line-data="    val diagramFilter = makeContentDiagramFilter(pack)">`diagramFilter`</SwmToken>"]
%%         click node4 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:147:158"
%%         node4 -->|"Include"| node5["Add node and its subclasses to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="121:3:3" line-data="        var nodesShown = Set[TemplateEntity]()">`nodesShown`</SwmToken> and <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="122:3:3" line-data="        var edgesAll = List[(TemplateEntity, List[TemplateEntity])]()">`edgesAll`</SwmToken>"]
%%         click node5 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:147:156"
%%         node4 -->|"Exclude"| node6["Skip node"]
%%         click node6 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:157:158"
%%     end
%% 
%%     node5 --> node7{"Is <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="121:3:3" line-data="        var nodesShown = Set[TemplateEntity]()">`nodesShown`</SwmToken> empty?"}
%%     click node7 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:168:170"
%%     node6 --> node7
%%     node7 -->|"Yes"| node8["Return None (no diagram)"]
%%     click node8 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:168:170"
%%     node7 -->|"No"| node9["Handle special cases for <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="133:4:4" line-data="            case (ScalaPackage, NullClass) =&gt;">`ScalaPackage`</SwmToken> and certain classes"]
%%     click node9 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:182:201"
%%     node9 --> node10["Create diagram with nodes and edges"]
%%     click node10 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:201:204"
%%     node10 --> node11["Filter diagram based on <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="114:3:3" line-data="    val diagramFilter = makeContentDiagramFilter(pack)">`diagramFilter`</SwmToken>"]
%%     click node11 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:203:204"
%%     node11 --> node12["Update timing and statistics"]
%%     click node12 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:207:210"
%%     node12 --> node13["Return final diagram"]
%%     click node13 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:211:212"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" line="116">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:7:7" line-data="    def contentDiagram = makeContentDiagram(this)">`makeContentDiagram`</SwmToken>, after getting the diagram filter, we collect all relevant members as nodes, filter them, and build edges based on superclass relationships. We handle special Scala package symbols like <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="133:7:7" line-data="            case (ScalaPackage, NullClass) =&gt;">`NullClass`</SwmToken> and <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="134:5:5" line-data="              List(makeTemplate(AnyRefClass))">`AnyRefClass`</SwmToken> to adjust the diagram structure. Nodes are mapped to <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="162:1:1" line-data="              NormalNode(node.resultType, Some(node))()">`NormalNode`</SwmToken> or <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="164:1:1" line-data="              OutsideNode(node.resultType, Some(node))()">`OutsideNode`</SwmToken> depending on their relation to the package. This builds the graph structure for the diagram.

```scala
    val result =
      if (diagramFilter == NoDiagramAtAll)
        None
      else {
        var mapNodes = Map[TemplateEntity, Node]()
        var nodesShown = Set[TemplateEntity]()
        var edgesAll = List[(TemplateEntity, List[TemplateEntity])]()

        // classes is the entire set of classes and traits in the package, they are the superset of nodes in the diagram
        // we collect classes, traits and objects without a companion, which are usually used as values(e.g. scala.None)
        val nodesAll = pack.members collect {
          case d: TemplateEntity if ((!diagramFilter.hideInheritedNodes) || (d.inTemplate == pack)) => d
        }

        def listSuperClasses(member: MemberTemplateImpl) = {
          // TODO: Everyone should be able to use the @{inherit,content}Diagram annotation to add nodes to diagrams.
          (pack.sym, member.sym) match {
            case (ScalaPackage, NullClass) =>
              List(makeTemplate(AnyRefClass))
            case (ScalaPackage, NothingClass) =>
              (List(NullClass) ::: ScalaValueClasses) map { makeTemplate(_) }
            case _ =>
              member.parentTypes map {
                case (template, tpe) => template
              } filter {
                nodesAll.contains(_)
              }
          }
        }

        // for each node, add its subclasses
        for (node <- nodesAll) {
          node match {
            case dnode: MemberTemplateImpl =>
              val superClasses = listSuperClasses(dnode)

              if (superClasses.nonEmpty) {
                nodesShown += dnode
                nodesShown ++= superClasses
              }
              edgesAll ::= dnode -> superClasses
            case _ =>
          }

          mapNodes += node -> (
            if (node.inTemplate == pack && (node.isDocTemplate || node.isAbstractType || node.isAliasType))
              NormalNode(node.resultType, Some(node))()
            else
              OutsideNode(node.resultType, Some(node))()
          )
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" line="168">

---

Finally in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:7:7" line-data="    def contentDiagram = makeContentDiagram(this)">`makeContentDiagram`</SwmToken>, we check if any nodes are shown. If not, we return None. Otherwise, we build the final diagram with filtered nodes and edges. For the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="182:10:10" line-data="            if (pack.sym == ScalaPackage) {">`ScalaPackage`</SwmToken>, we add a special aggregation node for all <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="194:12:12" line-data="              val allAnyRefTypes = aggregationNode(&quot;All AnyRef subtypes&quot;)">`AnyRef`</SwmToken> subtypes, though the aggregation code is commented out. The diagram is then filtered using the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="203:6:6" line-data="          filterDiagram(diagram, diagramFilter)">`diagramFilter`</SwmToken> to respect user directives before returning.

```scala
        if (nodesShown.isEmpty)
          None
        else {
          val nodes = nodesAll.filter(nodesShown.contains(_)).flatMap(mapNodes.get(_))
          val edges = edgesAll.map {
            case (entity, superClasses) => {
              (mapNodes(entity), superClasses flatMap { mapNodes.get(_) })
            }
          } filterNot {
            case (node, superClassNodes) => superClassNodes.isEmpty
          }

          val diagram =
            // TODO: Everyone should be able to use the @{inherit,content}Diagram annotation to change the diagrams.
            if (pack.sym == ScalaPackage) {
              // Tried it, but it doesn't look good:
              // var anyRefSubtypes: List[Node] = List(mapNodes(makeTemplate(AnyRefClass)))
              // var dirty = true
              // do {
              //   val length = anyRefSubtypes.length
              //   anyRefSubtypes :::= edges.collect { case p: (Node, List[Node]) if p._2.exists(anyRefSubtypes.contains(_)) => p._1 }
              //   anyRefSubtypes = anyRefSubtypes.distinct
              //   dirty = (anyRefSubtypes.length != length)
              // } while (dirty)
              // println(anyRefSubtypes)
              val anyRefSubtypes = Nil
              val allAnyRefTypes = aggregationNode("All AnyRef subtypes")
              val nullTemplate = makeTemplate(NullClass)
              if (nullTemplate.isDocTemplate)
                ContentDiagram(allAnyRefTypes::nodes, (mapNodes(nullTemplate), allAnyRefTypes::anyRefSubtypes)::edges.filterNot(_._1.tpl == Some(nullTemplate)))
              else
                ContentDiagram(nodes, edges)
            } else
              ContentDiagram(nodes, edges)

          filterDiagram(diagram, diagramFilter)
        }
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
