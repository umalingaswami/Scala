---
title: Advancing Compilation Units Through Phases
---
This document outlines how compilation units progress through the compilation pipeline, with optional debug output and statistics to support inspection and analysis. The flow maintains compiler consistency by resetting internal state when errors are detected and clearing caches at the end.

# Managing Compilation Phases and Debug Actions

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1544">

---

In `compileUnitsInternal`, we kick off the compilation by adding units, resetting the reporter, and setting up timing if needed. The main loop runs each phase, profiles and times it, and then checks settings to decide if we should print trees. Calling printAllUnits here lets us inspect the state of all syntax trees after the current phase, which is key for debugging transformations before moving to the next phase.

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

## Printing Syntax Trees for All Compilation Units

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1746">

---

`printAllUnits` prints a phase header and then shows each unit's tree using showUnit, all wrapped in the correct phase context.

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

`showUnit` prints the source file, checks if the tree has changed since the last phase, and either prints a message, the whole tree, or a diff if enabled. This makes it easy to see what changed between phases and avoids redundant output.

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

## Handling Debug Output and Advancing Compilation State

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start compilation finalization"]
    click node1 openCode "src/compiler/scala/tools/nsc/Global.scala:1577:1577"
    node1 --> node2{"Print symbols?"}
    click node2 openCode "src/compiler/scala/tools/nsc/Global.scala:1578:1579"
    node2 -->|"Yes"| node3["Print symbols"]
    click node3 openCode "src/compiler/scala/tools/nsc/Global.scala:1579:1579"
    node2 -->|"No"| node4
    node3 --> node4
    node4{"Show members for phase?"}
    click node4 openCode "src/compiler/scala/tools/nsc/Global.scala:1582:1583"
    node4 -->|"Yes"| node5["Show members"]
    click node5 openCode "src/compiler/scala/tools/nsc/Global.scala:1583:1583"
    node4 -->|"No"| node6
    node5 --> node6
    node6{"Launch tree browser for phase?"}
    click node6 openCode "src/compiler/scala/tools/nsc/Global.scala:1586:1587"
    node6 -->|"Yes"| node7["Launch tree browser"]
    click node7 openCode "src/compiler/scala/tools/nsc/Global.scala:1587:1587"
    node6 -->|"No"| node8
    node7 --> node8
    node8{"Validate positions for phase?"}
    click node8 openCode "src/compiler/scala/tools/nsc/Global.scala:1589:1590"
    node8 -->|"Yes"| loop1
    node8 -->|"No"| node10
    subgraph loop1["For each compilation unit"]
        node9["Validate positions"]
        click node9 openCode "src/compiler/scala/tools/nsc/Global.scala:1590:1590"
    end
    loop1 --> node10
    node10{"Run tree checkers for previous phase?"}
    click node10 openCode "src/compiler/scala/tools/nsc/Global.scala:1596:1597"
    node10 -->|"Yes"| node11["Run tree checkers"]
    click node11 openCode "src/compiler/scala/tools/nsc/Global.scala:1597:1597"
    node10 -->|"No"| node12
    node11 --> node12
    node12{"Print statistics for phase?"}
    click node12 openCode "src/compiler/scala/tools/nsc/Global.scala:1600:1601"
    node12 -->|"Yes"| node13["Print statistics"]
    click node13 openCode "src/compiler/scala/tools/nsc/Global.scala:1601:1601"
    node12 -->|"No"| node14
    node13 --> node14
    node14["Advance phase"]
    click node14 openCode "src/compiler/scala/tools/nsc/Global.scala:1603:1603"
    node14 --> node15["Report compilation finished"]
    click node15 openCode "src/compiler/scala/tools/nsc/Global.scala:1607:1607"
    node15 --> node16["Summarize errors"]
    click node16 openCode "src/compiler/scala/tools/nsc/Global.scala:1609:1609"
    node16 --> node17{"Did errors occur?"}
    click node17 openCode "src/compiler/scala/tools/nsc/Global.scala:1621:1627"
    node17 -->|"Yes"| loop2
    node17 -->|"No"| loop3
    subgraph loop2["For each symbol source"]
        node18["Reset symbol sources"]
        click node18 openCode "src/compiler/scala/tools/nsc/Global.scala:1622:1627"
    end
    loop2 --> loop3
    subgraph loop3["For each package class owner"]
        node19["Reset package classes"]
        click node19 openCode "src/compiler/scala/tools/nsc/Global.scala:1629:1629"
    end
    loop3 --> node20{"Report cumulative timers/statistics?"}
    click node20 openCode "src/compiler/scala/tools/nsc/Global.scala:1631:1636"
    node20 -->|"Yes"| loop4
    node20 -->|"No"| node22
    subgraph loop4["For each statistics quantity"]
        node21["Print cumulative timers"]
        click node21 openCode "src/compiler/scala/tools/nsc/Global.scala:1635:1636"
    end
    loop4 --> node22
    node22{"Verbose output?"}
    click node22 openCode "src/compiler/scala/tools/nsc/Global.scala:1641:1642"
    node22 -->|"Yes"| node23["Print name table size"]
    click node23 openCode "src/compiler/scala/tools/nsc/Global.scala:1642:1642"
    node22 -->|"No"| node24["Clear caches"]
    click node24 openCode "src/compiler/scala/tools/nsc/Global.scala:1640:1640"
    node23 --> node24
    node24 --> node25["End"]
    click node25 openCode "src/compiler/scala/tools/nsc/Global.scala:1643:1643"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/nsc/Global.scala" line="1577">

---

Back in `compileUnitsInternal`, after returning from printAllUnits, we run extra debug actions like printing symbols, showing members, and browsing trees if enabled. Then we validate positions, advance the phase, run checkers, and print statistics as needed. If errors are found, we reset symbols to keep the compiler state clean.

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

After handling errors and resetting symbols, we also reset package classes for symbol owners to make sure the compiler's internal state is clean before moving on. If timing and statistics are enabled, we print cumulative timing info for all phases.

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

Finally, we clear all per-run caches to avoid stale data, and if verbose mode is on, we print the name table size to give a quick view of memory usage after compilation.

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
