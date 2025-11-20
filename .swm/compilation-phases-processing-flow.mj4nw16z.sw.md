---
title: Compilation phases processing flow
---
This document describes the flow of processing source code units through the compiler phases. It starts by preparing the units and then runs each compilation phase sequentially, tracking time and optionally printing the state of the units. After each phase, it performs checks and validations, prints statistics if enabled, and cleans up resources after completion.

```mermaid
flowchart TD
  node1["Run compilation phase with timing
(Managing compilation phases and timing)"]:::HeadingStyle
  node2{"Errors detected or no more phases?
(Managing compilation phases and timing)"}:::HeadingStyle
  node3{"Print units state?" (based on settings)]
  node4["Post-printing phase actions and cleanup"]:::HeadingStyle

  node1 --> node2
  node2 -- No --> node3
  node2 -- Yes --> node4
  node3 -- Yes --> node4
  node3 -- No --> node4

  click node1 goToHeading "Managing compilation phases and timing"
  click node2 goToHeading "Managing compilation phases and timing"
  click node3 goToHeading "Printing compilation units with change detection"
  click node4 goToHeading "Post-printing phase actions and cleanup"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Managing compilation phases and timing

This section manages the compilation phases and timing within the Scala compiler, ensuring each phase runs sequentially, errors are handled, and performance statistics are optionally collected and reported.

| Category       | Rule Name                | Description                                                                                                                                                     |
| -------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | PhaseTimingAndStatistics | If statistics are enabled, timing for each compilation phase and total compilation time must be recorded and reported.                                          |
| Business logic | ConditionalStatePrinting | After certain phases, if configured, the current state of compilation units or syntax trees must be printed to provide visibility into the compilation process. |

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

In `compileUnitsInternal` we start by adding all compilation units and resetting error reporting. Then we set the current phase and enter a loop that runs each compiler phase one by one. We time each phase if stats are enabled and profile performance. After running a phase, we check settings to decide if we should print syntax trees. Calling `printAllUnits` here prints the current state of all compilation units, which helps us see the effect of the phase we just ran.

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

## Printing compilation units with change detection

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
        node5["Generate syntax tree source string"]
        click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:231:231"
        node6{"Is syntax tree unchanged since last print?"}
        click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:234:236"
        node7["Print ': tree is unchanged since last printed phase'"]
        click node7 openCode "src/compiler/scala/tools/nsc/Global.scala:234:236"
        node8["Print syntax tree source"]
        click node8 openCode "src/compiler/scala/tools/nsc/Global.scala:237:247"
        node9["Update last printed phase and source"]
        click node9 openCode "src/compiler/scala/tools/nsc/Global.scala:248:250"
        node3 -->|"Yes"| node4 --> loop1
        node3 -->|"No"| node5 --> node6
        node6 -->|"Yes"| node7 --> loop1
        node6 -->|"No"| node8 --> node9 --> loop1
    end
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the printing of compilation units during the Scala compiler phases, with logic to detect and handle unchanged syntax trees.

| Category       | Rule Name                    | Description                                                                                                                                                |
| -------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Print phase header           | Always print a header indicating the current compiler phase before printing any compilation units.                                                         |
| Business logic | Print source file name       | For each compilation unit, print the source file name before printing its syntax tree or related messages.                                                 |
| Business logic | Detect unchanged syntax tree | If the current syntax tree source string matches the last printed source, print a message indicating the tree is unchanged since the last printed phase.   |
| Business logic | Print syntax tree diff       | If the syntax tree has changed and the setting to show tree diffs is enabled, print a unified diff between the last printed source and the current source. |
| Business logic | Print full syntax tree       | If the syntax tree has changed and the setting to show tree diffs is disabled, print the full current syntax tree source string.                           |

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1746">

---

`printAllUnits` prints a header showing the current phase, then iterates over all compilation units calling `showUnit` on each. Calling `showUnit` lets us print each unit's syntax tree with detailed logic about whether to show diffs or full trees.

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

`showUnit` prints the source file name, then checks if the unit's body is null. If it is, it prints a message. Otherwise, it converts the tree to a string and compares it to the last printed source. If unchanged, it prints a message saying so. If changed, it prints either a diff or the full source, then updates the stored source and phase.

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

## Post-printing phase actions and cleanup

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1577">

---

After returning from `printAllUnits` in `compileUnitsInternal`, we check settings to snapshot symbols, show members, browse trees, validate positions, and run checkers. We also print statistics if enabled. Then we move to the next phase and continue the loop.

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

This snippet continues cleanup in `compileUnitsInternal` by resetting package classes for symbols if errors occurred, then stops the total compile timer and prints cumulative phase timings if stats are enabled.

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

Finally in `compileUnitsInternal` we clear all per-run caches to avoid stale data. If verbose mode is on, we print the name table size to help diagnose memory usage after compilation.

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
