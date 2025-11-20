---
title: Compilation phases processing flow
---
This document describes the flow of processing compilation units through the compiler phases. It prepares the units, runs each phase in order, prints syntax trees and symbols as configured, validates code positions, runs checks, handles errors by resetting symbols, and reports statistics. This flow manages the transformation of source code through all compilation stages.

```mermaid
flowchart TD
  node1["Managing Compilation Phases and Timing
Run compilation phases in order"]
  node2{"Print syntax trees or symbols based on settings?"}
  node3["Validate code positions and run checks"]
  node4{"Compilation errors detected?"}
  node5["Reset symbols and loaders to maintain consistency"]
  node6["Advance to next phase or finish compilation"]

  node1 --> node2
  node2 --> node3
  node3 --> node4
  node4 -- Yes --> node5
  node4 -- No --> node6
  node5 --> node6
  node6 -->|"More phases"| node1
```

# Managing Compilation Phases and Timing

This section manages the compilation phases and timing within the Scala compiler, ensuring each phase runs in order, errors are handled, and optional timing and debugging outputs are produced.

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

In `compileUnitsInternal` we start by adding all compilation units and resetting the reporter. Then we set the starting phase and optionally start timing the whole compilation. The core is a loop that runs each compiler phase in order, timing and profiling them if enabled. After running a phase, it checks for errors and may run the package objects phase if needed. It also conditionally prints trees or symbols based on settings. Calling `printAllUnits` helps by outputting the current state of all compilation units' syntax trees, which is useful for debugging and understanding how the code evolves through phases.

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

## Outputting Syntax Trees with Change Detection

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Print header with current phase: $phase"]
    click node1 openCode "src/compiler/scala/tools/nsc/Global.scala:1747:1747"
    subgraph loop1["For each compilation unit"]
        node2["Print unit source"]
        click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:228:228"
        node3{"Is syntax tree null?"}
        click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:229:230"
        node4["Print ': tree is null'"]
        click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:229:230"
        node5["Get syntax tree source string"]
        click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:231:231"
        node6{"Is tree unchanged since last print?"}
        click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:234:235"
        node7["Print ': tree is unchanged since last printed phase'"]
        click node7 openCode "src/compiler/scala/tools/nsc/Global.scala:234:235"
        node8{"Show tree diff?"}
        click node8 openCode "src/compiler/scala/tools/nsc/Global.scala:238:244"
        node9["Print tree diff"]
        click node9 openCode "src/compiler/scala/tools/nsc/Global.scala:241:244"
        node10["Print full syntax tree"]
        click node10 openCode "src/compiler/scala/tools/nsc/Global.scala:246:247"
        node11["Update last printed phase and source"]
        click node11 openCode "src/compiler/scala/tools/nsc/Global.scala:248:249"
    end
    node1 --> loop1
    loop1 --> node2 --> node3
    node3 -->|"Yes"| node4 --> loop1
    node3 -->|"No"| node5 --> node6
    node6 -->|"Yes"| node7 --> loop1
    node6 -->|"No"| node8
    node8 -->|"Yes"| node9 --> node11 --> loop1
    node8 -->|"No"| node10 --> node11 --> loop1
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of outputting syntax trees during compilation phases with change detection to avoid redundant printing.

| Category       | Rule Name                    | Description                                                                                                                                  |
| -------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Phase header print           | Print a header indicating the current compilation phase before processing any compilation units.                                             |
| Business logic | Source file identification   | For each compilation unit, print the source file name to identify the unit being processed.                                                  |
| Business logic | Change detection             | Compare the current syntax tree string with the last printed version to detect changes since the last phase.                                 |
| Business logic | No change notification       | If the syntax tree has not changed since the last printed phase, print a message indicating no change instead of printing the tree again.    |
| Business logic | Diff or full print selection | If the syntax tree has changed, decide whether to print a diff or the full new syntax tree based on a user setting.                          |
| Business logic | Unified diff generation      | When printing a diff, generate a unified diff comparing the last printed source and the current source, and print it line by line.           |
| Technical step | State update after print     | After printing the syntax tree or diff, update the stored last printed source and phase to reflect the current state for future comparisons. |

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1746">

---

`printAllUnits` prints a header showing the current phase, then iterates over all compilation units calling `showUnit` on each. This delegates the detailed printing and change detection to `showUnit`, letting us see the state of each unit's syntax tree at this phase.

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

`showUnit` prints the source file name, then checks if the unit's body is null and prints a message if so. Otherwise, it converts the syntax tree to a string and compares it to the last printed source. If unchanged, it prints a note saying so. If changed, it either prints a diff or the full new source, then updates the stored source and phase to track this state for the next call.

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

## Continuing Phase Processing and Error Handling After Printing

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start compilation phases loop"] --> node2{"Print symbols attached to AST nodes?"}
    node2 -->|"Yes"| node3["Print symbols snapshot"]
    node2 -->|"No"| node4{"Show members in current phase?"}
    node3 --> node4
    node4 -->|"Yes"| node5["Show members"]
    node4 -->|"No"| node6{"Browse trees with viewer?"}
    node5 --> node6
    node6 -->|"Yes"| node7["Browse trees"]
    node6 -->|"No"| node8{"Validate positions if no errors and validation enabled?"}
    node7 --> node8
    node8 -->|"Yes"| loop1["For each compilation unit: Validate positions"]
    node8 -->|"No"| node9{"Run tree checkers after previous phase?"}
    loop1 --> node9
    node9 -->|"Yes"| node10["Run tree checkers"]
    node9 -->|"No"| node11{"Print statistics for phase?"}
    node10 --> node11
    node11 -->|"Yes"| loop3["For each statistics quantity: Inform line"]
    node11 -->|"No"| node12["Advance phase"]
    loop3 --> node12
    node12 --> node13{"Compilation errors occurred?"}
    node13 -->|"Yes"| loop2["For each symbol and file: Reset symbols"]
    node13 -->|"No"| node14["Clear caches and print name table size if verbose"]
    loop2 --> node14
    node14 --> node15{"Trace symbol activity?"}
    node15 -->|"Yes"| node16["Trace symbols in trees"]
    node15 -->|"No"| node17{"Show members if default setting?"}
    node16 --> node17
    node17 --> node18["Clear caches and print name table size if verbose"]
    node14 --> node18
    node18 --> node19["End compilation phases loop"]

    click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:1578:1580"
    click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:1578:1580"
    click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:1582:1583"
    click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:1582:1583"
    click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:1586:1587"
    click node7 openCode "src/compiler/scala/tools/nsc/Global.scala:1586:1587"
    click node8 openCode "src/compiler/scala/tools/nsc/Global.scala:1589:1591"
    click loop1 openCode "src/compiler/scala/tools/nsc/Global.scala:1590:1591"
    click node9 openCode "src/compiler/scala/tools/nsc/Global.scala:1596:1597"
    click node10 openCode "src/compiler/scala/tools/nsc/Global.scala:1596:1597"
    click node11 openCode "src/compiler/scala/tools/nsc/Global.scala:1600:1602"
    click loop3 openCode "src/compiler/scala/tools/nsc/Global.scala:1635:1636"
    click node12 openCode "src/compiler/scala/tools/nsc/Global.scala:1603:1604"
    click node13 openCode "src/compiler/scala/tools/nsc/Global.scala:1621:1627"
    click loop2 openCode "src/compiler/scala/tools/nsc/Global.scala:1621:1627"
    click node14 openCode "src/compiler/scala/tools/nsc/Global.scala:1640:1643"
    click node15 openCode "src/compiler/scala/tools/nsc/Global.scala:1614:1616"
    click node16 openCode "src/compiler/scala/tools/nsc/Global.scala:1614:1616"
    click node17 openCode "src/compiler/scala/tools/nsc/Global.scala:1618:1619"
    click node18 openCode "src/compiler/scala/tools/nsc/Global.scala:1640:1643"
    click node19 openCode "src/compiler/scala/tools/nsc/Global.scala:1643:1643"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1577">

---

After returning from `printAllUnits` in `compileUnitsInternal`, the function continues the phase loop by conditionally printing symbols, members, or browsing trees based on settings. It validates positions if enabled, advances to the next phase, runs checkers, and prints statistics. If errors are detected, it resets symbols and their loaders to keep symbol info consistent for later phases or runs.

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

This snippet continues error recovery by resetting package classes after symbol resets. It then stops the total compile timer and prints cumulative timing stats for phases, wrapping up the timing and error handling part of `compileUnitsInternal`.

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

At the end of `compileUnitsInternal`, the function clears all per-run caches to reset state for future compilations. If verbose logging is enabled, it prints the size of the name table, giving a snapshot of memory usage after compilation.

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
