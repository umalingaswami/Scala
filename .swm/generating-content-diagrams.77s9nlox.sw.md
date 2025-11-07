---
title: Generating Content Diagrams
---
This document describes the flow for generating a content diagram from documentation templates. Users can customize the diagram by adding directives in documentation comments, which control what entities and relationships are shown. The resulting diagram visually illustrates the structure and relationships between documented entities.

```mermaid
flowchart TD
  node1["Starting the Diagram Generation"]:::HeadingStyle
  click node1 goToHeading "Starting the Diagram Generation"
  node1 --> node2["Parsing Diagram Directives"]:::HeadingStyle
  click node2 goToHeading "Parsing Diagram Directives"
  node2 --> node3{"Finalizing the Diagram Filter
(Finalizing the Diagram Filter)"}:::HeadingStyle
  click node3 goToHeading "Finalizing the Diagram Filter"
  node3 -->|"Show full diagram"| node4["Building Diagram Nodes and Edges"]:::HeadingStyle
  click node4 goToHeading "Building Diagram Nodes and Edges"
  node3 -->|"Show customized diagram"| node4
  node3 -->|"Show no diagram"| node5["No diagram returned"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the Diagram Generation

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" line="477">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:3:3" line-data="    def contentDiagram = makeContentDiagram(this)">`contentDiagram`</SwmToken> just kicks off the diagram creation by calling <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:7:7" line-data="    def contentDiagram = makeContentDiagram(this)">`makeContentDiagram`</SwmToken> with the current instance. This hands off the work to the diagram factory, which handles all the logic for building the diagram. We need to call into <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="37:3:3" line-data="               with DiagramFactory">`DiagramFactory`</SwmToken> next because that's where all the actual diagram construction happens—this function is just the entry point.

```scala
    def contentDiagram = makeContentDiagram(this)
```

---

</SwmSnippet>

# Preparing Diagram Construction

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" line="108">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="108:3:3" line-data="  def makeContentDiagram(pack: DocTemplateImpl): Option[Diagram] = {">`makeContentDiagram`</SwmToken>, we set up timing for performance tracking and then create a diagram filter by calling <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="114:7:7" line-data="    val diagramFilter = makeContentDiagramFilter(pack)">`makeContentDiagramFilter`</SwmToken>. This filter determines what gets included or excluded in the diagram, so we need to parse any diagram directives next, which happens in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="30:6:6" line-data="trait DiagramFactory extends DiagramDirectiveParser {">`DiagramDirectiveParser`</SwmToken>.

```scala
  def makeContentDiagram(pack: DocTemplateImpl): Option[Diagram] = {

    tFilter = 0
    tModel = -System.currentTimeMillis

    // the diagram filter
    val diagramFilter = makeContentDiagramFilter(pack)

```

---

</SwmSnippet>

## Parsing Diagram Directives

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Receive documentation template"] --> node2{"Is template a package or object?"}
  click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:87:88"
  node2 -->|"Yes"| node3["Set default diagram: Full"]
  click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:88:88"
  node2 -->|"No"| node4["Set default diagram: None"]
  click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:88:88"
  click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:88:88"
  node3 --> node5{"Is there a comment with a diagram directive?"}
  node4 --> node5
  click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:89:90"
  node5 -->|"Yes"| node6["Use diagram directive from comment"]
  click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:90:90"
  node5 -->|"No"| node7["Use default diagram type"]
  click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:92:92"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Receive documentation template"] --> node2{"Is template a package or object?"}
%%   click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:87:88"
%%   node2 -->|"Yes"| node3["Set default diagram: Full"]
%%   click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:88:88"
%%   node2 -->|"No"| node4["Set default diagram: None"]
%%   click node3 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:88:88"
%%   click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:88:88"
%%   node3 --> node5{"Is there a comment with a diagram directive?"}
%%   node4 --> node5
%%   click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:89:90"
%%   node5 -->|"Yes"| node6["Use diagram directive from comment"]
%%   click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:90:90"
%%   node5 -->|"No"| node7["Use default diagram type"]
%%   click node7 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:92:92"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="87">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="87:3:3" line-data="  def makeContentDiagramFilter(template: DocTemplateImpl): DiagramFilter = {">`makeContentDiagramFilter`</SwmToken> checks if the template has a comment with diagram directives. If it does, it parses those directives to customize the diagram filter; otherwise, it falls back to a default filter. We need to call into the directive parser next to actually interpret any customizations from the comments.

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

## Building the Diagram Filter

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="174">

---

In <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="174:5:5" line-data="  private def makeDiagramFilter(template: DocTemplateImpl,">`makeDiagramFilter`</SwmToken>, we parse the list of diagram directives, splitting them up and matching each entry to known flags or regex patterns for nodes and edges. If an entry doesn't match, we warn the user. This sets up all the flags and filters that control what the diagram will show or hide.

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

Here we're matching entries against node and edge patterns using regex, compiling those patterns, and adding them to the filter lists. This lets us later filter out nodes or edges based on user-specified patterns. Next, we need to move on to the rest of the directive parsing and filter construction.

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

### Compiling Diagram Filters

See <SwmLink doc-title="Compiling and Executing Expressions">[Compiling and Executing Expressions](.swm%5Ccompiling-and-executing-expressions.9ixh2muy.sw.md)</SwmLink>

### Finalizing the Diagram Filter

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Start: Determine diagram type"] --> node2{"Is hideDiagram0 true?"}
  click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:236:273"
  node2 -->|"hideDiagram0 = true"| node3["Show no diagram"]
  click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:246:247"
  click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:247:248"
  node2 -->|"hideDiagram0 = false"| node4{"Are all filters inactive?"}
  click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:248:255"
  node4 -->|"All filters inactive"| node5["Show full diagram"]
  click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:256:257"
  node4 -->|"Some filters active"| node6["Show customized diagram"]
  click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:258:266"
  node6 --> node7["Log debug info"]
  click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala:268:269"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Start: Determine diagram type"] --> node2{"Is <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="186:3:3" line-data="      var hideDiagram0: Boolean = false">`hideDiagram0`</SwmToken> true?"}
%%   click node1 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:236:273"
%%   node2 -->|"<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="186:3:3" line-data="      var hideDiagram0: Boolean = false">`hideDiagram0`</SwmToken> = true"| node3["Show no diagram"]
%%   click node2 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:246:247"
%%   click node3 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:247:248"
%%   node2 -->|"<SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="186:3:3" line-data="      var hideDiagram0: Boolean = false">`hideDiagram0`</SwmToken> = false"| node4{"Are all filters inactive?"}
%%   click node4 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:248:255"
%%   node4 -->|"All filters inactive"| node5["Show full diagram"]
%%   click node5 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:256:257"
%%   node4 -->|"Some filters active"| node6["Show customized diagram"]
%%   click node6 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:258:266"
%%   node6 --> node7["Log debug info"]
%%   click node7 openCode "<SwmPath>[src/…/diagram/DiagramDirectiveParser.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala)</SwmPath>:268:269"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" line="236">

---

Back in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="90:1:1" line-data="      makeDiagramFilter(template, template.comment.get.contentDiagram, defaultFilter, isInheritanceDiagram = false)">`makeDiagramFilter`</SwmToken> (after any regex pattern compilation and possible calls to the toolbox), we check the flags and filter lists. Depending on what was set, we return either <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="247:1:1" line-data="          NoDiagramAtAll">`NoDiagramAtAll`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="256:1:1" line-data="          FullDiagram">`FullDiagram`</SwmToken>, or an <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramDirectiveParser.scala" pos="258:1:1" line-data="          AnnotationDiagramFilter(">`AnnotationDiagramFilter`</SwmToken>. This determines how the diagram will be filtered when rendered.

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

## Building Diagram Nodes and Edges

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1{"Is diagram suppressed by filter?"}
  click node1 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:117:119"
  node1 -->|"Yes"| node2["Return no diagram"]
  click node2 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:118:118"
  node1 -->|"No"| node3["Collect entities for diagram"]
  click node3 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:126:128"
  subgraph loop1["For each entity in package"]
    node3 --> node4["Identify superclasses, build edges, update nodes"]
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:130:166"
    node4 --> node3
  end
  node3 --> node5{"Are there nodes to show?"}
  click node5 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:168:170"
  node5 -->|"No"| node6["Return no diagram"]
  click node6 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:169:169"
  node5 -->|"Yes"| node7{"Is package Scala root?"}
  click node7 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:182:200"
  node7 -->|"Yes"| node8["Special handling for AnyRef subtypes"]
  click node8 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:183:199"
  node7 -->|"No"| node9["Build standard diagram"]
  click node9 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:200:201"
  node8 --> node10["Apply final filter"]
  node9 --> node10
  click node10 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:203:204"
  node10 --> node11["Return diagram"]
  click node11 openCode "src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala:211:212"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1{"Is diagram suppressed by filter?"}
%%   click node1 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:117:119"
%%   node1 -->|"Yes"| node2["Return no diagram"]
%%   click node2 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:118:118"
%%   node1 -->|"No"| node3["Collect entities for diagram"]
%%   click node3 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:126:128"
%%   subgraph loop1["For each entity in package"]
%%     node3 --> node4["Identify superclasses, build edges, update nodes"]
%%     click node4 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:130:166"
%%     node4 --> node3
%%   end
%%   node3 --> node5{"Are there nodes to show?"}
%%   click node5 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:168:170"
%%   node5 -->|"No"| node6["Return no diagram"]
%%   click node6 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:169:169"
%%   node5 -->|"Yes"| node7{"Is package Scala root?"}
%%   click node7 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:182:200"
%%   node7 -->|"Yes"| node8["Special handling for <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="194:12:12" line-data="              val allAnyRefTypes = aggregationNode(&quot;All AnyRef subtypes&quot;)">`AnyRef`</SwmToken> subtypes"]
%%   click node8 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:183:199"
%%   node7 -->|"No"| node9["Build standard diagram"]
%%   click node9 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:200:201"
%%   node8 --> node10["Apply final filter"]
%%   node9 --> node10
%%   click node10 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:203:204"
%%   node10 --> node11["Return diagram"]
%%   click node11 openCode "<SwmPath>[src/…/diagram/DiagramFactory.scala](src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala)</SwmPath>:211:212"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" line="116">

---

Back in <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/ModelFactory.scala" pos="477:7:7" line-data="    def contentDiagram = makeContentDiagram(this)">`makeContentDiagram`</SwmToken>, we build up nodes and edges for the diagram, handling Scala core types specially to get the inheritance right.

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

Finally, we check if there are any nodes to show. If not, we return None. Otherwise, we build the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/model/diagram/DiagramFactory.scala" pos="197:1:1" line-data="                ContentDiagram(allAnyRefTypes::nodes, (mapNodes(nullTemplate), allAnyRefTypes::anyRefSubtypes)::edges.filterNot(_._1.tpl == Some(nullTemplate)))">`ContentDiagram`</SwmToken> from the filtered nodes and edges, with extra handling for the Scala package if needed, and apply the diagram filter before returning the result.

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
