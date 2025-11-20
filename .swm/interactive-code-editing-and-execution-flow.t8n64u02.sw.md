---
title: Interactive code editing and execution flow
---
This document describes the flow of handling user commands in the Scala REPL, enabling interactive editing and execution of code snippets. It covers starting the command, optionally invoking an external editor, checking code completeness, interpreting the code, and updating history with user feedback on incomplete inputs.

```mermaid
flowchart TD
 node1["Starting the command flow"]:::HeadingStyle
 click node1 goToHeading "Starting the command flow"
 node1 --> node2{"Is external editor defined?
(Handling edited code and invoking external editor)"}:::HeadingStyle
 click node2 goToHeading "Handling edited code and invoking external editor"
 node2 -->|"Yes"| node3{"Did editor process exit successfully?
(Handling edited code and invoking external editor)"}:::HeadingStyle
 click node3 goToHeading "Handling edited code and invoking external editor"
 node3 -->|"No"| node4["Notify user of editor error and ignore
(Handling edited code and invoking external editor)"]:::HeadingStyle
 click node4 goToHeading "Handling edited code and invoking external editor"
 node3 -->|"Yes"| node5{"Is edited text empty?
(Editing text with external editor or history)"}:::HeadingStyle
 click node5 goToHeading "Editing text with external editor or history"
 node5 -->|"Yes"| node6["Notify user that edited text is empty
(Editing text with external editor or history)"]:::HeadingStyle
 click node6 goToHeading "Editing text with external editor or history"
 node5 -->|"No"| node7{"Is edited text incomplete?
(Checking code completeness)"}:::HeadingStyle
 click node7 goToHeading "Checking code completeness"
 node7 -->|"Yes"| node8["Diagnose incomplete code and allow further editing
(Handling edited code and invoking external editor)"]:::HeadingStyle
 click node8 goToHeading "Handling edited code and invoking external editor"
 node7 -->|"No"| node9["Interpret edited text and update history
(Editing text with external editor or history)"]:::HeadingStyle
 click node9 goToHeading "Editing text with external editor or history"
 node2 -->|"No"| node10{"Can place text in recent history?
(Editing text with external editor or history)"}:::HeadingStyle
 click node10 goToHeading "Editing text with external editor or history"
 node10 -->|"Yes"| node11["Place text in recent history and notify
(Editing text with external editor or history)"]:::HeadingStyle
 click node11 goToHeading "Editing text with external editor or history"
 node10 -->|"No"| node12["Echo text with notification
(Editing text with external editor or history)"]:::HeadingStyle
 click node12 goToHeading "Editing text with external editor or history"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the command flow

This section describes the starting point of the command flow in the Scala REPL, where a simple wrapper function initiates the main editing function without specifying an editor, streamlining the interface for typical usage.

| Category       | Rule Name                           | Description                                                                                                                                              |
| -------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Wrapper initiation without editor   | The command flow must start with a wrapper function that initiates the main editing function without requiring an editor to be specified.                |
| Business logic | Command description passing         | The wrapper function must accept a command description string and pass it to the main editing function along with a None value for the editor parameter. |
| Business logic | Simplified interface for common use | The command flow interface must be simplified for common use by not requiring users to specify an editor when starting the command flow.                 |

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="539">

---

Here we start the flow with a simple wrapper that calls the main editing function with no editor specified, simplifying the interface for common use.

```scala
  def lineCommand(what: String): Result = editCommand(what, None)
```

---

</SwmSnippet>

# Parsing and preparing the edit command

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start editCommand with 'what' parameter"]
    click node1 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:575:580"
    node1 --> node2{"Is editor defined?"}
    
    node2 -->|"Yes"| node3["Handling edited code and invoking external editor"]
    
    node2 -->|"No"| node4["Handling edited code and invoking external editor"]
    
    node3 --> node5{"Is edited code incomplete?"}
    
    node5 -->|"Yes"| node3
    node5 -->|"No"| node4

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Checking code completeness"
node2:::HeadingStyle
click node3 goToHeading "Handling edited code and invoking external editor"
node3:::HeadingStyle
click node4 goToHeading "Handling edited code and invoking external editor"
node4:::HeadingStyle
click node5 goToHeading "Checking code completeness"
node5:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" pos="539:16:16" line-data="  def lineCommand(what: String): Result = editCommand(what, None)">`editCommand`</SwmToken> with 'what' parameter"]
%%     click node1 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:575:580"
%%     node1 --> node2{"Is editor defined?"}
%%     
%%     node2 -->|"Yes"| node3["Handling edited code and invoking external editor"]
%%     
%%     node2 -->|"No"| node4["Handling edited code and invoking external editor"]
%%     
%%     node3 --> node5{"Is edited code incomplete?"}
%%     
%%     node5 -->|"Yes"| node3
%%     node5 -->|"No"| node4
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node2 goToHeading "Checking code completeness"
%% node2:::HeadingStyle
%% click node3 goToHeading "Handling edited code and invoking external editor"
%% node3:::HeadingStyle
%% click node4 goToHeading "Handling edited code and invoking external editor"
%% node4:::HeadingStyle
%% click node5 goToHeading "Checking code completeness"
%% node5:::HeadingStyle
```

This section describes the process of parsing and preparing the edit command in the Scala REPL, focusing on handling edited code, invoking an external editor, and checking code completeness.

| Category        | Rule Name               | Description                                                                                     |
| --------------- | ----------------------- | ----------------------------------------------------------------------------------------------- |
| Data validation | Code Completeness Check | After editing, the system must check if the edited code is complete before proceeding.          |
| Business logic  | Editor Invocation       | If an external editor is defined, the system must invoke it to allow the user to edit the code. |
| Business logic  | Loop Until Complete     | The system must repeatedly allow editing and checking until the code is complete.               |

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="575">

---

In <SwmToken path="src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" pos="575:3:3" line-data="  def editCommand(what: String, editor: Option[String]): Result = {">`editCommand`</SwmToken> we define diagnose to handle incomplete code by calling incomplete with a message and the code, setting up feedback for partial inputs.

```scala
  def editCommand(what: String, editor: Option[String]): Result = {
    def diagnose(code: String): Unit = paste.incomplete("The edited code is incomplete!\n", "<edited>", code)

```

---

</SwmSnippet>

## Checking code completeness

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Display message to user"]
    click node1 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:871:872"
    node1 --> node2["Compile code snippet"]
    click node2 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:872:873"
    node2 --> node3{"Compilation successful?"}
    click node3 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:873:874"
    node3 -->|"Yes"| node4["Display success message"]
    click node4 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:873:874"
    node3 -->|"No"| node5["Skip success message"]
    node4 --> node6["Return true"]
    node5 --> node6
    click node6 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:874:875"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Display message to user"]
%%     click node1 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:871:872"
%%     node1 --> node2["Compile code snippet"]
%%     click node2 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:872:873"
%%     node2 --> node3{"Compilation successful?"}
%%     click node3 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:873:874"
%%     node3 -->|"Yes"| node4["Display success message"]
%%     click node4 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:873:874"
%%     node3 -->|"No"| node5["Skip success message"]
%%     node4 --> node6["Return true"]
%%     node5 --> node6
%%     click node6 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:874:875"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section checks if a given code snippet is incomplete but error-free by attempting to compile it wrapped inside an object, and informs the user about the status.

| Category       | Rule Name                            | Description                                                                                                                      |
| -------------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Display compilation status           | Always display a message to the user indicating that the code snippet is being checked for completeness.                         |
| Business logic | Check code completeness              | Determine if the code snippet is incomplete but does not contain errors by compiling it wrapped inside an object.                |
| Business logic | Inform on error-free incomplete code | If the code snippet compiles without errors, display a success message indicating no errors were found in the incomplete source. |
| Business logic | Return compilation result            | Return a boolean value indicating whether the code snippet is incomplete but error-free based on the compilation attempt.        |

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="870">

---

Incomplete tries compiling the code wrapped in an object to check if it's incomplete but error-free, echoing messages to inform the user.

```scala
    def incomplete(message: String, label: String, code: String): Boolean = {
      echo(message)
      val errless = intp.compileSources(new BatchSourceFile(label, s"object pastel {\n$code\n}"))
      if (errless) echo("No error found in incomplete source.")
      errless
    }
```

---

</SwmSnippet>

## Starting compilation of source files

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Are there existing errors?"}
    click node1 openCode "src/compiler/scala/tools/nsc/Global.scala:1525:1526"
    node1 -->|"Yes"| node2["Do not compile due to errors"]
    click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:1525:1526"
    node1 -->|"No"| node3["Print sources to compile"]
    click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:1526:1527"
    node3 --> node4{"Are there sources to compile?"}
    click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:1531:1532"
    node4 -->|"No"| node5["Report deprecations and summarize errors"]
    click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:1527:1530"
    node4 -->|"Yes"| subgraph loop1["For each source file"]
        node6["Create compilation unit from source"]
        click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:1534:1535"
    end
    loop1 -->|"After all sources processed"| node7["Compile all compilation units"]
    click node7 openCode "src/compiler/scala/tools/nsc/Global.scala:1535:1536"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Are there existing errors?"}
%%     click node1 openCode "<SwmPath>[src/…/nsc/Global.scala](src/compiler/scala/tools/nsc/Global.scala)</SwmPath>:1525:1526"
%%     node1 -->|"Yes"| node2["Do not compile due to errors"]
%%     click node2 openCode "<SwmPath>[src/…/nsc/Global.scala](src/compiler/scala/tools/nsc/Global.scala)</SwmPath>:1525:1526"
%%     node1 -->|"No"| node3["Print sources to compile"]
%%     click node3 openCode "<SwmPath>[src/…/nsc/Global.scala](src/compiler/scala/tools/nsc/Global.scala)</SwmPath>:1526:1527"
%%     node3 --> node4{"Are there sources to compile?"}
%%     click node4 openCode "<SwmPath>[src/…/nsc/Global.scala](src/compiler/scala/tools/nsc/Global.scala)</SwmPath>:1531:1532"
%%     node4 -->|"No"| node5["Report deprecations and summarize errors"]
%%     click node5 openCode "<SwmPath>[src/…/nsc/Global.scala](src/compiler/scala/tools/nsc/Global.scala)</SwmPath>:1527:1530"
%%     node4 -->|"Yes"| subgraph loop1["For each source file"]
%%         node6["Create compilation unit from source"]
%%         click node6 openCode "<SwmPath>[src/…/nsc/Global.scala](src/compiler/scala/tools/nsc/Global.scala)</SwmPath>:1534:1535"
%%     end
%%     loop1 -->|"After all sources processed"| node7["Compile all compilation units"]
%%     click node7 openCode "<SwmPath>[src/…/nsc/Global.scala](src/compiler/scala/tools/nsc/Global.scala)</SwmPath>:1535:1536"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

CompileSources prepares compilation units from the source files and compiles them, or reports deprecations if no sources are provided.

| Category       | Rule Name                            | Description                                                                                                                               |
| -------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Report deprecations on empty sources | If no source files are provided, the system must report deprecated and conflicting settings and summarize errors instead of compiling.    |
| Business logic | Compile provided sources             | When source files are provided and no errors exist, the system must create compilation units from each source file and compile all units. |

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1525">

---

CompileSources prepares compilation units from the source files and compiles them, or reports deprecations if no sources are provided.

```scala
    def compileSources(sources: List[SourceFile]): Unit = if (!reporter.hasErrors) {
      printArgs(sources)
      def checkDeprecations() = {
        warnDeprecatedAndConflictingSettings()
        reporting.summarizeErrors()
      }
      sources match {
        case Nil => checkDeprecations()   // nothing to compile, report deprecated options
        case _   =>
          val units = sources.map(src => new CompilationUnit(scripted(src), warningFreshNameCreator))
          compileUnits(units)
      }
    }
```

---

</SwmSnippet>

## Delegating compilation of units

This section describes the delegation of the compilation process for units in the Scala compiler, specifically through the <SwmToken path="src/compiler/scala/tools/nsc/Global.scala" pos="1535:1:1" line-data="          compileUnits(units)">`compileUnits`</SwmToken> method which calls an internal method optionally starting from a specified phase.

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1542">

---

In <SwmToken path="src/compiler/scala/tools/nsc/Global.scala" pos="1542:3:3" line-data="    def compileUnits(units: List[CompilationUnit], fromPhase: Phase = firstPhase): Unit =">`compileUnits`</SwmToken> we delegate the compilation of units to an internal method, optionally starting from a specific phase.

```scala
    def compileUnits(units: List[CompilationUnit], fromPhase: Phase = firstPhase): Unit =
      compileUnitsInternal(units, fromPhase)
```

---

</SwmSnippet>

### Internal compilation process

The Internal compilation process section describes the core steps and rules governing how Scala 2 source code is compiled internally within the repository.

See <SwmLink doc-title="Compilation phases processing flow">[Compilation phases processing flow](.swm%5Ccompilation-phases-processing-flow.cmohwiyd.sw.md)</SwmLink>

### Post-compilation handling in internal compile

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

CompileUnitsInternal runs the core compilation logic on the units, controlling phases and transformations.

```scala
    private def compileUnitsInternal(units: List[CompilationUnit], fromPhase: Phase): Unit = {
```

---

</SwmSnippet>

## Handling edited code and invoking external editor

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is editor defined?"}
    click node1 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:578:607"
    node1 -->|"No"| node2{"Can place text in recent history?"}
    click node2 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:604:605"
    node2 -->|"Yes"| node3["Echo #quot;Placing text in recent history.#quot;"]
    click node3 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:604:605"
    node2 -->|"No"| node4["Echo #quot;No EDITOR defined and you can't change history, echoing your text#quot;"]
    click node4 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:605:605"
    node1 -->|"Yes"| node5{"Did external editor process exit successfully?"}
    click node5 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:583:599"
    node5 -->|"No"| node6["Echo #quot;Error exit from editor, ignoring#quot;"]
    click node6 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:598:599"
    node5 -->|"Yes"| node7{"Is edited text empty?"}
    click node7 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:586:589"
    node7 -->|"Yes"| node8["Echo #quot;Edited text is empty.#quot;"]
    click node8 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:587:587"
    node7 -->|"No"| node9{"Is edited text incomplete?"}
    click node9 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:590:592"
    node9 -->|"Yes"| node10["Diagnose edited text"]
    click node10 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:576:576"
    node9 -->|"No"| node11["Interpret edited text"]
    click node11 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:590:591"
    node11 -->|"Incomplete"| node10
    node11 -->|"Complete"| node12["Historicize edited text and keep running"]
    click node12 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:593:594"
    node12 --> node13["Return result with edited line"]
    click node13 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:594:594"
    node8 --> node13
    node6 --> node13
    node4 --> node13
    node3 --> node13
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is editor defined?"}
%%     click node1 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:578:607"
%%     node1 -->|"No"| node2{"Can place text in recent history?"}
%%     click node2 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:604:605"
%%     node2 -->|"Yes"| node3["Echo #quot;Placing text in recent history.#quot;"]
%%     click node3 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:604:605"
%%     node2 -->|"No"| node4["Echo #quot;No EDITOR defined and you can't change history, echoing your text#quot;"]
%%     click node4 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:605:605"
%%     node1 -->|"Yes"| node5{"Did external editor process exit successfully?"}
%%     click node5 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:583:599"
%%     node5 -->|"No"| node6["Echo #quot;Error exit from editor, ignoring#quot;"]
%%     click node6 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:598:599"
%%     node5 -->|"Yes"| node7{"Is edited text empty?"}
%%     click node7 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:586:589"
%%     node7 -->|"Yes"| node8["Echo #quot;Edited text is empty.#quot;"]
%%     click node8 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:587:587"
%%     node7 -->|"No"| node9{"Is edited text incomplete?"}
%%     click node9 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:590:592"
%%     node9 -->|"Yes"| node10["Diagnose edited text"]
%%     click node10 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:576:576"
%%     node9 -->|"No"| node11["Interpret edited text"]
%%     click node11 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:590:591"
%%     node11 -->|"Incomplete"| node10
%%     node11 -->|"Complete"| node12["Historicize edited text and keep running"]
%%     click node12 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:593:594"
%%     node12 --> node13["Return result with edited line"]
%%     click node13 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:594:594"
%%     node8 --> node13
%%     node6 --> node13
%%     node4 --> node13
%%     node3 --> node13
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="578">

---

After incomplete returns, <SwmToken path="src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" pos="539:16:16" line-data="  def lineCommand(what: String): Result = editCommand(what, None)">`editCommand`</SwmToken> uses an external editor if specified to let the user modify code, then interprets the result, calling diagnose if incomplete.

```scala
    def edit(text: String): Result = editor match {
      case Some(ed) =>
        val tmp = File.makeTemp()
        tmp.writeAll(text)
        try {
          val pr = new ProcessResult(s"$ed ${tmp.path}")
          pr.exitCode match {
            case 0 =>
              tmp.safeSlurp() match {
                case Some(edited) if edited.trim.isEmpty => echo("Edited text is empty.")
                case Some(edited) =>
                  echo(edited.linesIterator map ("+" + _) mkString "\n")
                  val res = intp interpret edited
                  if (res == Incomplete) diagnose(edited)
                  else {
                    history.historicize(edited)
                    Result(lineToRecord = Some(edited), keepRunning = true)
                  }
                case None => echo("Can't read edited text. Did you delete it?")
              }
            case x => echo(s"Error exit from $ed ($x), ignoring")
          }
        } finally {
```

---

</SwmSnippet>

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="576">

---

Diagnose calls <SwmToken path="src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" pos="576:16:18" line-data="    def diagnose(code: String): Unit = paste.incomplete(&quot;The edited code is incomplete!\n&quot;, &quot;&lt;edited&gt;&quot;, code)">`paste.incomplete`</SwmToken> with a message and the code to handle incomplete input feedback.

```scala
    def diagnose(code: String): Unit = paste.incomplete("The edited code is incomplete!\n", "<edited>", code)
```

---

</SwmSnippet>

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="601">

---

After diagnose returns, <SwmToken path="src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" pos="539:16:16" line-data="  def lineCommand(what: String): Result = editCommand(what, None)">`editCommand`</SwmToken> parses 'what' to find lines or symbols to edit, then calls edit with that code.

```scala
          tmp.delete()
        }
      case None =>
        if (history.historicize(text)) echo("Placing text in recent history.")
        else echo(f"No EDITOR defined and you can't change history, echoing your text:%n$text")
    }

    // if what is a number, use it as a line number or range in history
    def isNum = what forall (c => c.isDigit || c == '-' || c == '+')
    // except that "-" means last value
    def isLast = (what == "-")
    if (isLast || !isNum) {
      intp.requestDefining(if (isLast) intp.mostRecentVar else what) match {
        case Some(req) => edit(req.line)
        case None      => echo(s"No symbol in scope: $what")
      }
    } else try {
      val s = what
      // line 123, 120+3, -3, 120-123, 120-, note -3 is not 0-3 but (cur-3,cur)
      val (start, len) =
        if ((s indexOf '+') > 0) {
          val (a,b) = s splitAt (s indexOf '+')
          (a.toInt, b.drop(1).toInt)
        } else {
          (s indexOf '-') match {
            case -1 => (s.toInt, 1)
            case 0  => val n = s.drop(1).toInt ; (history.index - n, n)
            case _ if s.last == '-' => val n = s.init.toInt ; (n, history.index - n)
            case i  => val n = s.take(i).toInt ; (n, s.drop(i+1).toInt - n)
          }
        }
      val index = (start - 1) max 0
      val text = history.asStrings(index, index + len) mkString "\n"
      edit(text)
    } catch {
      case _: NumberFormatException => echo(s"Bad range '$what'")
        echo("Use line 123, 120+3, -3, 120-123, 120-, note -3 is not 0-3 but (cur-3,cur)")
    }
  }
```

---

</SwmSnippet>

# Editing text with external editor or history

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is external editor configured?"}
    node1 -->|"Yes"| node2{"Did editor process exit successfully?"}
    node2 -->|"Yes"| node3{"Is edited text empty?"}
    node3 -->|"Yes"| node4["Notify: Edited text is empty"]
    node3 -->|"No"| node5{"Was edited text read successfully?"}
    node5 -->|"Yes"| node6["Show edited text with '+' prefix"]
    node6 --> node7{"Is interpretation incomplete?"}
    node7 -->|"Yes"| node8["Diagnose edited text"]
    node7 -->|"No"| node9["Update history with edited text"]
    node9 --> node10["Return result with edited line and keep running"]
    node5 -->|"No"| node11["Notify: Can't read edited text"]
    node2 -->|"No"| node12["Notify: Editor process error"]
    node1 -->|"No"| node13{"Was text placed in history?"}
    node13 -->|"Yes"| node14["Notify: Placing text in recent history"]
    node13 -->|"No"| node15["Notify: No editor and can't change history, echo text"]
    
    click node1 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:578:579"
    click node2 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:583:585"
    click node3 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:586:588"
    click node4 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:587:588"
    click node5 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:586:589"
    click node6 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:589:590"
    click node7 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:591:592"
    click node8 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:591:592"
    click node9 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:593:594"
    click node10 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:594:595"
    click node11 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:596:597"
    click node12 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:598:599"
    click node13 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:604:605"
    click node14 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:604:605"
    click node15 openCode "src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala:605:606"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is external editor configured?"}
%%     node1 -->|"Yes"| node2{"Did editor process exit successfully?"}
%%     node2 -->|"Yes"| node3{"Is edited text empty?"}
%%     node3 -->|"Yes"| node4["Notify: Edited text is empty"]
%%     node3 -->|"No"| node5{"Was edited text read successfully?"}
%%     node5 -->|"Yes"| node6["Show edited text with '+' prefix"]
%%     node6 --> node7{"Is interpretation incomplete?"}
%%     node7 -->|"Yes"| node8["Diagnose edited text"]
%%     node7 -->|"No"| node9["Update history with edited text"]
%%     node9 --> node10["Return result with edited line and keep running"]
%%     node5 -->|"No"| node11["Notify: Can't read edited text"]
%%     node2 -->|"No"| node12["Notify: Editor process error"]
%%     node1 -->|"No"| node13{"Was text placed in history?"}
%%     node13 -->|"Yes"| node14["Notify: Placing text in recent history"]
%%     node13 -->|"No"| node15["Notify: No editor and can't change history, echo text"]
%%     
%%     click node1 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:578:579"
%%     click node2 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:583:585"
%%     click node3 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:586:588"
%%     click node4 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:587:588"
%%     click node5 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:586:589"
%%     click node6 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:589:590"
%%     click node7 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:591:592"
%%     click node8 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:591:592"
%%     click node9 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:593:594"
%%     click node10 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:594:595"
%%     click node11 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:596:597"
%%     click node12 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:598:599"
%%     click node13 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:604:605"
%%     click node14 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:604:605"
%%     click node15 openCode "<SwmPath>[src/…/shell/ILoop.scala](src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala)</SwmPath>:605:606"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section manages editing text using an external editor if configured, interpreting the edited text, handling incomplete interpretations by diagnosing, updating history, and providing user notifications based on the editing outcomes.

| Category        | Rule Name                                 | Description                                                                                                                                                          |
| --------------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | Empty edited text notification            | If the edited text is empty after trimming, notify the user that the edited text is empty and do not update history or interpret the text.                           |
| Business logic  | Display edited text                       | If the edited text is successfully read and is not empty, display the edited text prefixed with '+' for user confirmation.                                           |
| Business logic  | Incomplete interpretation diagnosis       | If the interpretation of the edited text is incomplete, invoke a diagnostic process to assist the user in completing the input.                                      |
| Business logic  | Update history on complete interpretation | If the interpretation of the edited text is complete, update the history with the edited text and return a result indicating the line to record and to keep running. |
| Business logic  | History update without editor             | If no external editor is configured, attempt to place the original text in the recent history and notify the user of this action.                                    |

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="578">

---

In edit we handle editing text via an external editor if set, interpreting the result and calling diagnose if incomplete.

```scala
    def edit(text: String): Result = editor match {
      case Some(ed) =>
        val tmp = File.makeTemp()
        tmp.writeAll(text)
        try {
          val pr = new ProcessResult(s"$ed ${tmp.path}")
          pr.exitCode match {
            case 0 =>
              tmp.safeSlurp() match {
                case Some(edited) if edited.trim.isEmpty => echo("Edited text is empty.")
                case Some(edited) =>
                  echo(edited.linesIterator map ("+" + _) mkString "\n")
                  val res = intp interpret edited
                  if (res == Incomplete) diagnose(edited)
                  else {
                    history.historicize(edited)
                    Result(lineToRecord = Some(edited), keepRunning = true)
                  }
                case None => echo("Can't read edited text. Did you delete it?")
              }
            case x => echo(s"Error exit from $ed ($x), ignoring")
          }
        } finally {
```

---

</SwmSnippet>

<SwmSnippet path="/src/repl-frontend/scala/tools/nsc/interpreter/shell/ILoop.scala" line="601">

---

After diagnose returns, edit handles the case of no editor by trying to add text to history or echoing it back with a message.

```scala
          tmp.delete()
        }
      case None =>
        if (history.historicize(text)) echo("Placing text in recent history.")
        else echo(f"No EDITOR defined and you can't change history, echoing your text:%n$text")
    }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
