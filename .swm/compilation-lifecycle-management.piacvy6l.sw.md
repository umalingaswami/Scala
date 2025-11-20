---
title: Compilation lifecycle management
---
This document explains how the compilation lifecycle is managed in the Scala compiler. It describes how source code units are processed step-by-step through a series of transformations, with optional outputs like syntax tree printing and symbol display. The process continues until all code is compiled or errors are found.

# Orchestrating the Compilation Lifecycle

This section describes the orchestration of the Scala compiler's compilation lifecycle, detailing how compilation units are processed through various phases, error handling, profiling, and optional printing of syntax trees.

| Category        | Rule Name                   | Description                                                                                                              |
| --------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Data validation | Deprecated Settings Warning | The system must warn users about deprecated or conflicting settings before compilation begins.                           |
| Business logic  | Phase Printing              | If printing is enabled for a phase, the system must output the current state of syntax trees after that phase completes. |
| Technical step  | Profiling and Timing        | If statistics are enabled, the system must profile and time each compiler phase and the total compilation time.          |

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

In `compileUnitsInternal` we start by adding all compilation units and resetting the error reporter. Then we set the starting phase and enter a loop that runs each compiler phase sequentially until there are no more phases or errors. We profile and time each phase, run it, and handle errors. After running a phase, if printing is enabled for that phase, we call `printAllUnits` to output the current state of the syntax trees, which helps us track how the code transforms through phases.

```scala
    private def compileUnitsInternal(units: List[CompilationUnit], fromPhase: Phase): Unit = {
      units foreach addUnit
      reporter.reset()
      warnDeprecatedAndConflictingSettings()
      globalPhase = fromPhase

      val timePhases = settings.areStatisticsEnabled
      val startTotal = if (timePhases) statistics.startTimer(totalCompileTime) else null

      while (globalPhase.hasNext && !reporter.hasErrors) {
        phase = globalPhase
        val phaseTimer = if (timePhases) statistics.newSubTimer(s"  ${phase.name}", totalCompileTime) else null
        val startPhase = if (timePhases) statistics.startTimer(phaseTimer) else null

        val profileBefore=profiler.beforePhase(phase)
        try globalPhase.run()
        catch { case _: InterruptedException => reporter.cancelled = true }
        finally if (timePhases) statistics.stopTimer(phaseTimer, startPhase) else ()
        profiler.afterPhase(phase, profileBefore)

        if (timePhases)
          informTime(globalPhase.description, phaseTimer.nanos)

        if (reporter.hasErrors && !isPast(packageobjectsPhase))
          packageobjectsPhase.run()

        // progress update
        if (settings.Xprint.containsPhase(globalPhase) || settings.printLate.value && runIsAt(cleanupPhase)) {
          // print trees
          if (settings.Xshowtrees.value || settings.XshowtreesCompact.value || settings.XshowtreesStringified.value) nodePrinters.printAll()
          else printAllUnits()
        }

```

---

</SwmSnippet>

## Printing Syntax Trees at Phase End

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Print header with current phase"]
    click node1 openCode "src/compiler/scala/tools/nsc/Global.scala:1747:1747"
    subgraph loop1["For each compilation unit"]
        node2["Print unit source"]
        click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:228:228"
        node3{"Is syntax tree null?"}
        click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:229:230"
        node4["Print ': tree is null'"]
        click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:229:230"
        node5{"Is syntax tree unchanged since last print?"}
        click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:234:236"
        node6["Print ': tree is unchanged since last print'"]
        click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:234:236"
        node7{"Show syntax tree diff?"}
        click node7 openCode "src/compiler/scala/tools/nsc/Global.scala:238:244"
        node8["Print syntax tree diff"]
        click node8 openCode "src/compiler/scala/tools/nsc/Global.scala:238:244"
        node9["Print syntax tree"]
        click node9 openCode "src/compiler/scala/tools/nsc/Global.scala:231:247"
    end
    node1 --> loop1
    node2 --> node3
    node3 -->|"Yes"| node4
    node3 -->|"No"| node5
    node4 --> node2
    node5 -->|"Yes"| node6
    node5 -->|"No"| node7
    node6 --> node2
    node7 -->|"Yes"| node8
    node7 -->|"No"| node9
    node8 --> node2
    node9 --> node2
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of printing syntax trees at the end of a compilation phase in the Scala compiler.

| Category       | Rule Name                 | Description                                                                                                                                                   |
| -------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Phase header printing     | Print a header indicating the current compilation phase before printing any syntax trees.                                                                     |
| Business logic | Source file name printing | For each compilation unit, print the source file name before printing the syntax tree or related messages.                                                    |
| Business logic | Null tree message         | If the syntax tree for a compilation unit is null, print a specific message indicating the tree is null.                                                      |
| Business logic | Unchanged tree message    | If the syntax tree has not changed since the last print, print a message indicating the tree is unchanged along with the phase name when it was last printed. |
| Business logic | Tree change output        | If the syntax tree has changed since the last print, print either a diff of the changes or the full new tree depending on user settings.                      |
| Technical step | State update after print  | Update the last printed syntax tree and phase information after printing a changed tree to maintain accurate state for future comparisons.                    |

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1746">

---

`printAllUnits` prints a phase header and then calls `showUnit` on each compilation unit inside `exitingPhase` to show the final syntax trees after the phase.

```scala
  def printAllUnits(): Unit = {
    print(f"[[syntax trees at end of $phase%25s]]")
    exitingPhase(phase)(currentRun.units.foreach(nodePrinters.showUnit(_)))
  }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="227">

---

`showUnit` prints the source file name, then checks if the tree body is null. If not, it generates a string of the tree and compares it to the last printed version. If unchanged, it prints a message; if changed, it either prints a diff or the full new tree depending on settings. It updates the last printed state accordingly.

```scala
    def showUnit(unit: CompilationUnit): Unit = {
      print(s" // ${unit.source}")
      if (unit.body == null) println(": tree is null")
      else {
        val source = util.stringFromWriter(w => newTreePrinter(w).print(unit.body))

        // treePrinter show unit.body
        if (lastPrintedSource == source)
          println(s": tree is unchanged since $lastPrintedPhase")
        else {
          println()
          if (settings.showTreeDiff) {
            import scala.jdk.CollectionConverters._
            import com.github.difflib.{DiffUtils, UnifiedDiffUtils}
            val diff = DiffUtils.diff(lastPrintedSource.linesIterator.toList.asJava, source.linesIterator.toList.asJava)
            val unified = UnifiedDiffUtils.generateUnifiedDiff(lastPrintedPhase.name, phase.prev.name, lastPrintedSource.linesIterator.toList.asJava, diff, 1).asScala
            unified.foreach(println)
          }
          else
            println(source)
          println()
          lastPrintedPhase  = phase.prev // since we're running inside "exitingPhase"
          lastPrintedSource = source
        }
      }
    }
```

---

</SwmSnippet>

## Continuing Phase Execution and Post-Phase Actions

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start compilation phase processing"] --> node2{"Print symbols? (settings.Yshowsyms)"}
    click node1 openCode "src/compiler/scala/tools/nsc/Global.scala:1577:1579"
    node2 -->|"Yes"| node3["Print symbols snapshot"]
    click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:1578:1579"
    click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:1579:1579"
    node2 -->|"No"| node4
    node3 --> node4
    node4{"Show members? (settings.Yshow containsPhase globalPhase)"} -->|"Yes"| node5["Show members"]
    click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:1582:1583"
    click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:1583:1583"
    node4 -->|"No"| node6
    node5 --> node6
    node6{"Browse trees? (settings.browse.containsPhase(globalPhase))"} -->|"Yes"| node7["Browse trees with viewer"]
    click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:1586:1587"
    click node7 openCode "src/compiler/scala/tools/nsc/Global.scala:1587:1587"
    node6 -->|"No"| node8
    node7 --> node8
    node8{"Validate positions? (!reporter.hasErrors && settings.Yvalidatepos.containsPhase(globalPhase))"} -->|"Yes"| loop1
    node8 -->|"No"| node9
    click node8 openCode "src/compiler/scala/tools/nsc/Global.scala:1589:1590"
    subgraph loop1["For each compilation unit"]
        node10["Validate positions in unit body"]
        click node10 openCode "src/compiler/scala/tools/nsc/Global.scala:1590:1590"
        node8 --> node10
        node10 --> node8
    end
    node9["Move to next compilation phase"] --> node11
    click node9 openCode "src/compiler/scala/tools/nsc/Global.scala:1593:1594"
    node11{"Run tree checkers? (settings.check containsPhase globalPhase.prev)"} -->|"Yes"| node12["Run tree checkers"]
    node11 -->|"No"| node13
    click node11 openCode "src/compiler/scala/tools/nsc/Global.scala:1596:1597"
    node12 --> node13
    click node12 openCode "src/compiler/scala/tools/nsc/Global.scala:1597:1597"
    node13{"Print statistics? (settings.YstatisticsEnabled && settings.Ystatistics.contains(phase.name))"} -->|"Yes"| loop4
    node13 -->|"No"| node14
    click node13 openCode "src/compiler/scala/tools/nsc/Global.scala:1600:1601"
    subgraph loop4["For each statistics quantity"]
        node15["Print statistics line"]
        click node15 openCode "src/compiler/scala/tools/nsc/Global.scala:1635:1636"
        node13 --> node15
        node15 --> node13
    end
    node14["Advance compilation phase"] --> node16
    click node14 openCode "src/compiler/scala/tools/nsc/Global.scala:1603:1603"
    node16["Finish profiling"]
    click node16 openCode "src/compiler/scala/tools/nsc/Global.scala:1605:1606"
    node16 --> node17["Run reporting finished with error status"]
    click node17 openCode "src/compiler/scala/tools/nsc/Global.scala:1607:1608"
    node17 --> node18["Summarize errors"]
    click node18 openCode "src/compiler/scala/tools/nsc/Global.scala:1609:1609"
    node18 --> node19{"Errors exist? (reporter.hasErrors)"}
    node19 -->|"Yes"| loop2
    node19 -->|"No"| node20
    click node19 openCode "src/compiler/scala/tools/nsc/Global.scala:1621:1621"
    subgraph loop2["For each symbol with source file"]
        node21["Reset symbol loader"]
        click node21 openCode "src/compiler/scala/tools/nsc/Global.scala:1622:1626"
        node19 --> node21
        node21 --> node19
    end
    node20["Reset package classes"] --> loop3
    click node20 openCode "src/compiler/scala/tools/nsc/Global.scala:1629:1629"
    subgraph loop3["For each symbol owner"]
        node22["Reset package class"]
        click node22 openCode "src/compiler/scala/tools/nsc/Global.scala:1629:1629"
        node20 --> node22
        node22 --> node20
    end
    node20 --> node23["End compilation process"]
    click node23 openCode "src/compiler/scala/tools/nsc/Global.scala:1640:1643"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1577">

---

After returning from `printAllUnits` in `compileUnitsInternal`, the function checks settings to print symbols, browse trees, and validate positions if enabled. It then advances to the next phase, runs checkers, prints statistics, and moves the phase pointer forward to continue the compilation lifecycle.

```scala
        // print the symbols presently attached to AST nodes
        if (settings.Yshowsyms.value)
          trackerFactory.snapshot()

        // print members
        if (settings.Yshow containsPhase globalPhase)
          showMembers()

        // browse trees with swing tree viewer
        if (settings.browse.containsPhase(globalPhase))
          treeBrowser.browse(phase.name, units)

        if (!reporter.hasErrors && settings.Yvalidatepos.containsPhase(globalPhase))
          currentRun.units.foreach(unit => validatePositions(unit.body))

        // move the pointer
        globalPhase = globalPhase.next

        // run tree checkers
        if (settings.check containsPhase globalPhase.prev)
          runCheckers()

        // output collected statistics
        if (settings.YstatisticsEnabled.value && settings.Ystatistics.contains(phase.name))
          printStatisticsFor(phase)

        advancePhase()
      }
      profiler.finished()

      runReporting.runFinished(hasErrors = reporter.hasErrors)

      reporting.summarizeErrors()

      // val allNamesArray: Array[String] = allNames().map(_.toString).toArray.sorted
      // allNamesArray.foreach(println(_))

      if (traceSymbolActivity)
        units map (_.body) foreach (traceSymbols recordSymbolsInTree _)

      // In case no phase was specified for -Xshow-class/object, show it now for sure.
      if (settings.Yshow.isDefault)
        showMembers()

      if (reporter.hasErrors) {
        for ((sym, file) <- symSource.iterator) {
          if (file != null)
            sym.reset(new loaders.SourcefileLoader(file))
          if (sym.isTerm)
            sym.moduleClass reset loaders.moduleClassLoader
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1629">

---

This snippet continues `compileUnitsInternal` by resetting symbols if errors happened, clearing per-run caches, and printing cumulative timing stats and name table size if verbose mode is on.

```scala
      symSource.keys foreach (x => resetPackageClass(x.owner))

      if (timePhases && settings.Ystatistics.value.nonEmpty) {
        statistics.stopTimer(totalCompileTime, startTotal)
        informTime("total", totalCompileTime.nanos)
        inform("*** Cumulative timers for phases")
        for (q <- statistics.allQuantities if q.phases == List(GlobalPhaseName))
          inform(q.line)
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1636">

---

`compileUnitsInternal` doesn't return a value but finishes by clearing caches, printing final stats, and leaving the compiler state updated with errors reported or not.

```scala
          inform(q.line)
      }

      // Clear any sets or maps created via perRunCaches.
      perRunCaches.clearAll()
      if (settings.verbose.value)
        println("Name table size after compilation: " + nameTableSize + " chars")
    }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
