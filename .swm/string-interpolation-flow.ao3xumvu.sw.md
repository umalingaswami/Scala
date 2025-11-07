---
title: String Interpolation Flow
---
This document explains how a format string and its arguments are transformed into a fully interpolated string. The flow enables developers to embed and format values within strings, supporting both compile-time and runtime formatting. Key steps include parsing the input, preparing arguments, handling conversions, and constructing the final result.

# Parsing and Validating Macro Application

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="47">

---

In <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="47:3:3" line-data="  def interpolateF: Tree = c.macroApplication match {">`interpolateF`</SwmToken>, we start by pattern matching on the macro application tree to extract the string parts and argument lists. The function checks that the number of parts is exactly one more than the number of arguments, which is necessary for correct interpolation. If the counts don't match, it aborts with an error. If everything checks out, we call <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="60:13:19" line-data="      if (badlyInvoked) c.macroApplication else interpolated(parts, args)">`interpolated(parts, args)`</SwmToken> to handle the actual interpolation logic. If the macro application doesn't match the expected structure, we bail out and return the original tree.

```scala
  def interpolateF: Tree = c.macroApplication match {
    //case q"$_(..$parts).f(..$args)" =>
    case Applied(Select(Apply(_, parts), _), _, argss) =>
      val args = argss.flatten
      def badlyInvoked = parts.lengthIs != args.length + 1 and {
        def because(s: String) = s"too $s arguments for interpolated string"
        val (p, msg) =
          if (parts.isEmpty) (c.prefix.tree.pos, "there are no parts")
          else if (parts.lengthIs > (args.length + 1))
            (if (args.isEmpty) c.enclosingPosition else args.last.pos, because("few"))
          else (args(parts.length-1).pos, because("many"))
        c.abort(p, msg)
      }
      if (badlyInvoked) c.macroApplication else interpolated(parts, args)
    case other =>
```

---

</SwmSnippet>

## Type Checking and Preparing Interpolation Arguments

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Start: Receive format string and arguments"]
  click node1 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:86:96"
  subgraph loop1["For each part of the format string"]
    node6["Recursively Processing String Parts and Format Specifiers"]
    
    node6 --> node2{"Needs string conversion?"}
    click node2 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:156:157"
    node2 -->|"Yes"| node3["Handling Default String Conversion and Conversion Objects"]
    
    node2 -->|"No"| node4{"Is indexed conversion for this argument?"}
    click node4 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:163:165"
    node4 -->|"Yes"| node5["Validating and Applying Conversion Specifiers"]
    
    node4 -->|"No"| node6
    node3 --> node6
    node5 --> node6
  end
  loop1 --> node7{"What is the result type?"}
  click node7 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:191:210"
  node7 -->|"All literals, no formatting"| node8["Return constant string"]
  click node8 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:192:192"
  node7 -->|"All arguments are literals"| node9["Return formatted string"]
  click node9 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:193:193"
  node7 -->|"Otherwise"| node10["Return concatenated or formatted result"]
  click node10 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:194:209"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node3 goToHeading "Handling Default String Conversion and Conversion Objects"
node3:::HeadingStyle
click node5 goToHeading "Validating and Applying Conversion Specifiers"
node5:::HeadingStyle
click node6 goToHeading "Recursively Processing String Parts and Format Specifiers"
node6:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Start: Receive format string and arguments"]
%%   click node1 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:86:96"
%%   subgraph loop1["For each part of the format string"]
%%     node6["Recursively Processing String Parts and Format Specifiers"]
%%     
%%     node6 --> node2{"Needs string conversion?"}
%%     click node2 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:156:157"
%%     node2 -->|"Yes"| node3["Handling Default String Conversion and Conversion Objects"]
%%     
%%     node2 -->|"No"| node4{"Is indexed conversion for this argument?"}
%%     click node4 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:163:165"
%%     node4 -->|"Yes"| node5["Validating and Applying Conversion Specifiers"]
%%     
%%     node4 -->|"No"| node6
%%     node3 --> node6
%%     node5 --> node6
%%   end
%%   loop1 --> node7{"What is the result type?"}
%%   click node7 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:191:210"
%%   node7 -->|"All literals, no formatting"| node8["Return constant string"]
%%   click node8 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:192:192"
%%   node7 -->|"All arguments are literals"| node9["Return formatted string"]
%%   click node9 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:193:193"
%%   node7 -->|"Otherwise"| node10["Return concatenated or formatted result"]
%%   click node10 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:194:209"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node3 goToHeading "Handling Default String Conversion and Conversion Objects"
%% node3:::HeadingStyle
%% click node5 goToHeading "Validating and Applying Conversion Specifiers"
%% node5:::HeadingStyle
%% click node6 goToHeading "Recursively Processing String Parts and Format Specifiers"
%% node6:::HeadingStyle
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="86">

---

In <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="86:3:3" line-data="  def interpolated(parts: List[Tree], args: List[Tree]): Tree = {">`interpolated`</SwmToken>, we grab the argument types and set up buffers for the amended string and actual arguments. We enforce that all parts are string literals, and use helper methods like <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="97:3:3" line-data="    def argType(argi: Int, types: Type*): Type = {">`argType`</SwmToken> to check and convert argument types as needed. The loop then processes each part, handling format specifiers and conversions, and updates the buffers. The <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="95:3:3" line-data="    var formatting = false">`formatting`</SwmToken> flag tracks if we're doing more than just concatenation.

```scala
  def interpolated(parts: List[Tree], args: List[Tree]): Tree = {
    val argTypes = args.map(_.tpe)
    val argc = argTypes.length
    // amended parts and actual args to use, in amended.mkString.format(actuals)
    val amended = ListBuffer.empty[String]
    val actuals = ListBuffer.empty[Tree]
    val convert = ListBuffer.empty[Conversion]

    // whether this format does more than concatenate strings
    var formatting = false

    def argType(argi: Int, types: Type*): Type = {
      val tpe = argTypes(argi)
      types.find(t => t != AnyTpe && argConformsTo(argi, tpe, t))
        .orElse(types.find(t => t != AnyTpe && argConvertsTo(argi, tpe, t)))
        .orElse(types.find(t => t == AnyTpe && argConformsTo(argi, tpe, t)))
        .getOrElse {
          val msg = "type mismatch" + {
            val req = raw"required: (.*)".r.unanchored
            val all = types.map(req => global.analyzer.foundReqMsg(tpe, req))
            if (all.isEmpty) ""
            else if (all.length == 1) all.head
            else all.head + all.tail.map { case req(what) => what case _ => "?" }.mkString(", ", ", ", "")
          }
          c.error(args(argi).pos, msg)
          reported = true
          actuals += args(argi)
          types.head
        }
    }
    def argConformsTo(argi: Int, arg: Type, target: Type): Boolean = (arg <:< target).tap(if (_) actuals += args(argi))
    def argConvertsTo(argi: Int, arg: Type, target: Type): Boolean =
      c.inferImplicitView(args(argi), arg, target) match {
        case EmptyTree  => false
        case _ =>
          // let the compiler figure out how to apply the conversion
          val freshName = TermName(c.freshName("arg$"))
          val value = args(argi)
          val ValDef(_, _, _, rhs) = c.typecheck(ValDef(Modifiers(), freshName, TypeTree(target).setPos(value.pos.focus), value).setPos(value.pos)): @unchecked
          actuals += rhs
          true
      }

    // Append the nth part to the string builder, possibly prepending an omitted %s first.
    // Check the % fields in this part.
    def loop(remaining: List[Tree], n: Int): Unit =
      remaining match {
        case part0 :: remaining =>
          val part1 = part0 match {
            case Literal(Constant(x: String)) => x
            case _ => throw new IllegalArgumentException("internal error: argument parts must be a list of string literals")
          }
          val part = try StringContext.processEscapes(part1) catch escapeHatch(c)(part1, part0.pos)
          val matches = formatPattern.findAllMatchIn(part)

          def insertStringConversion(): Unit = {
            amended += "%s" + part
            val cv = Conversion(part0.pos, argc)
            cv.accepts(argType(n-1, AnyTpe))
            convert += cv
            cv.lintToString(argTypes(n-1))
          }
          def errorLeading(op: Conversion) = op.errorAt(Spec)(s"conversions must follow a splice; ${Conversion.literalHelp}")
          def accept(op: Conversion): Unit = {
            if (!op.isLeading) errorLeading(op)
            op.accepts(argType(n-1, op.acceptableVariants: _*))
            amended += part
            op.lintToString(argTypes(n-1))
          }

```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="97">

---

<SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="97:3:3" line-data="    def argType(argi: Int, types: Type*): Type = {">`argType`</SwmToken> checks if the argument type matches any of the provided types, preferring direct conformity, then conversions, then <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="99:13:13" line-data="      types.find(t =&gt; t != AnyTpe &amp;&amp; argConformsTo(argi, tpe, t))">`AnyTpe`</SwmToken>. If nothing fits, it reports a type mismatch error and falls back to the first type in the list.

```scala
    def argType(argi: Int, types: Type*): Type = {
      val tpe = argTypes(argi)
      types.find(t => t != AnyTpe && argConformsTo(argi, tpe, t))
        .orElse(types.find(t => t != AnyTpe && argConvertsTo(argi, tpe, t)))
        .orElse(types.find(t => t == AnyTpe && argConformsTo(argi, tpe, t)))
        .getOrElse {
          val msg = "type mismatch" + {
            val req = raw"required: (.*)".r.unanchored
            val all = types.map(req => global.analyzer.foundReqMsg(tpe, req))
            if (all.isEmpty) ""
            else if (all.length == 1) all.head
            else all.head + all.tail.map { case req(what) => what case _ => "?" }.mkString(", ", ", ", "")
          }
          c.error(args(argi).pos, msg)
          reported = true
          actuals += args(argi)
          types.head
        }
    }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="156">

---

Back in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="52:24:24" line-data="        def because(s: String) = s&quot;too $s arguments for interpolated string&quot;">`interpolated`</SwmToken>, after checking the argument type with <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="97:3:3" line-data="    def argType(argi: Int, types: Type*): Type = {">`argType`</SwmToken>, we call <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="157:12:12" line-data="          else if (!matches.hasNext) insertStringConversion()">`insertStringConversion`</SwmToken> if there are no format matches or if the conversion is literal. This updates the amended string and conversion list to handle the argument as a string.

```scala
          if (n == 0) amended += part
          else if (!matches.hasNext) insertStringConversion()
          else {
            val cv = Conversion(matches.next(), part0.pos, argc)
            if (cv.kind != Kind.StringXn || cv.cc.isUpper || cv.width.nonEmpty || cv.flags.nonEmpty)
              formatting = true
            if (cv.isLiteral) insertStringConversion()
```

---

</SwmSnippet>

### Handling Default String Conversion and Conversion Objects

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="141">

---

In <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="141:3:3" line-data="          def insertStringConversion(): Unit = {">`insertStringConversion`</SwmToken>, we add '%s' plus the part to the amended string, create a Conversion object for the argument, validate it using <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="144:5:5" line-data="            cv.accepts(argType(n-1, AnyTpe))">`argType`</SwmToken>, add it to the conversion list, and lint it for issues.

```scala
          def insertStringConversion(): Unit = {
            amended += "%s" + part
            val cv = Conversion(part0.pos, argc)
            cv.accepts(argType(n-1, AnyTpe))
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="145">

---

After returning from <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="97:3:3" line-data="    def argType(argi: Int, types: Type*): Type = {">`argType`</SwmToken> in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="141:3:3" line-data="          def insertStringConversion(): Unit = {">`insertStringConversion`</SwmToken>, we use the type result to validate the Conversion object, add it to the conversion list, and run lint checks for issues.

```scala
            convert += cv
            cv.lintToString(argTypes(n-1))
          }
```

---

</SwmSnippet>

### Processing Indexed Conversions and Argument Matching

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="163">

---

After <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="141:3:3" line-data="          def insertStringConversion(): Unit = {">`insertStringConversion`</SwmToken> in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="52:24:24" line-data="        def because(s: String) = s&quot;too $s arguments for interpolated string&quot;">`interpolated`</SwmToken>, if the conversion is indexed and matches the argument position, we call accept to validate and process the conversion. If the index doesn't match, we warn and fall back to string conversion.

```scala
            else if (cv.isIndexed) {
              if (cv.index.getOrElse(-1) == n) accept(cv)
              else {
```

---

</SwmSnippet>

### Validating and Applying Conversion Specifiers

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node2{"Is conversion operation in leading position?"}
  click node2 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:150:150"
  node2 -->|"Yes"| node3["Report error: Leading conversion not allowed"]
  click node3 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:150:150"
  node2 -->|"No"| node4{"Does conversion operation accept the argument type?"}
  click node4 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:151:151"
  node4 -->|"Yes"| node5["Record conversion operation for further processing"]
  click node5 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:152:154"
  node4 -->|"No"| node6["Operation rejected: incompatible argument type"]
  click node6 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:151:151"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node2{"Is conversion operation in leading position?"}
%%   click node2 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:150:150"
%%   node2 -->|"Yes"| node3["Report error: Leading conversion not allowed"]
%%   click node3 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:150:150"
%%   node2 -->|"No"| node4{"Does conversion operation accept the argument type?"}
%%   click node4 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:151:151"
%%   node4 -->|"Yes"| node5["Record conversion operation for further processing"]
%%   click node5 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:152:154"
%%   node4 -->|"No"| node6["Operation rejected: incompatible argument type"]
%%   click node6 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:151:151"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="149">

---

In <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="149:3:3" line-data="          def accept(op: Conversion): Unit = {">`accept`</SwmToken>, we check if the conversion is leading, validate it against argument types using <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="151:5:5" line-data="            op.accepts(argType(n-1, op.acceptableVariants: _*))">`argType`</SwmToken> and <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="151:14:14" line-data="            op.accepts(argType(n-1, op.acceptableVariants: _*))">`acceptableVariants`</SwmToken>, update the amended string, and run linting for issues.

```scala
          def accept(op: Conversion): Unit = {
            if (!op.isLeading) errorLeading(op)
            op.accepts(argType(n-1, op.acceptableVariants: _*))
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="152">

---

After returning from <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="97:3:3" line-data="    def argType(argi: Int, types: Type*): Type = {">`argType`</SwmToken> in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="149:3:3" line-data="          def accept(op: Conversion): Unit = {">`accept`</SwmToken>, we use the type result to validate the conversion, update the amended string, and run lint checks for problems.

```scala
            amended += part
            op.lintToString(argTypes(n-1))
          }
```

---

</SwmSnippet>

### Handling Remaining Format Specifiers and Errors

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Start processing format parts"]
  click node1 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:166:183"
  node1 --> node2{"Does conversion apply to correct argument?"}
  click node2 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:166:169"
  node2 -->|"No"| node3["Warn and insert string conversion"]
  click node3 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:167:168"
  node2 -->|"Yes"| node4{"Is conversion an error?"}
  click node4 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:171:171"
  node4 -->|"No"| node5["Accept conversion"]
  click node5 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:171:171"
  node4 -->|"Yes"| node6["Handle error"]
  click node6 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:177:177"
  node3 --> node7
  node5 --> node7
  node6 --> node7
  
  subgraph loop1["For each remaining conversion in part"]
    node7 --> node8{"Is conversion valid (literal or indexed)?"}
    click node8 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:175:177"
    node8 -->|"Yes"| node9["Mark formatting as applied"]
    click node9 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:178:178"
    node8 -->|"No"| node10["Error: Invalid conversion"]
    click node10 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:177:177"
    node9 --> node7
    node10 --> node7
  end
  node7 -->|"All conversions processed"| node11["Move to next part or finish"]
  click node11 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:180:183"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Start processing format parts"]
%%   click node1 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:166:183"
%%   node1 --> node2{"Does conversion apply to correct argument?"}
%%   click node2 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:166:169"
%%   node2 -->|"No"| node3["Warn and insert string conversion"]
%%   click node3 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:167:168"
%%   node2 -->|"Yes"| node4{"Is conversion an error?"}
%%   click node4 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:171:171"
%%   node4 -->|"No"| node5["Accept conversion"]
%%   click node5 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:171:171"
%%   node4 -->|"Yes"| node6["Handle error"]
%%   click node6 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:177:177"
%%   node3 --> node7
%%   node5 --> node7
%%   node6 --> node7
%%   
%%   subgraph loop1["For each remaining conversion in part"]
%%     node7 --> node8{"Is conversion valid (literal or indexed)?"}
%%     click node8 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:175:177"
%%     node8 -->|"Yes"| node9["Mark formatting as applied"]
%%     click node9 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:178:178"
%%     node8 -->|"No"| node10["Error: Invalid conversion"]
%%     click node10 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:177:177"
%%     node9 --> node7
%%     node10 --> node7
%%   end
%%   node7 -->|"All conversions processed"| node11["Move to next part or finish"]
%%   click node11 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:180:183"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="166">

---

After accept in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="52:24:24" line-data="        def because(s: String) = s&quot;too $s arguments for interpolated string&quot;">`interpolated`</SwmToken>, if an indexed conversion doesn't match the argument, we warn and call <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="168:1:1" line-data="                insertStringConversion()">`insertStringConversion`</SwmToken> to treat the argument as a string and keep the interpolation working.

```scala
                // "$x$y%1" where "%1" follows a splice but does not apply to it
                c.warning(cv.groupPosAt(Index, 0), "Index is not this arg")
                insertStringConversion()
              }
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="171">

---

After <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="141:3:3" line-data="          def insertStringConversion(): Unit = {">`insertStringConversion`</SwmToken> in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="52:24:24" line-data="        def because(s: String) = s&quot;too $s arguments for interpolated string&quot;">`interpolated`</SwmToken>, if the conversion isn't an error, we call accept to validate and process it, keeping the formatting logic consistent.

```scala
            else if (!cv.isError) accept(cv)
          }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="173">

---

After accept in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="52:24:24" line-data="        def because(s: String) = s&quot;too $s arguments for interpolated string&quot;">`interpolated`</SwmToken>, any remaining conversions are checked to make sure they're either literal or indexed, errors are reported if not, and formatting is flagged.

```scala
          // any remaining conversions in this part must be either literals or indexed
          while (matches.hasNext) {
            val cv = Conversion(matches.next(), part0.pos, argc)
            if (n == 0 && cv.hasFlag('<')) cv.badFlag('<', "No last arg")
            else if (!cv.isLiteral && !cv.isIndexed) errorLeading(cv)
            formatting = true
          }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="180">

---

Here we call loop to process each part and its conversions, updating the amended string and actuals buffers, and tracking if formatting is needed.

```scala
          loop(remaining, n = n + 1)
        case Nil =>
      }
    loop(parts, n = 0)

```

---

</SwmSnippet>

### Recursively Processing String Parts and Format Specifiers

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  subgraph loop1["For each part in the list"]
    node1["Process part at current argument index"] --> node2{"Is part a string literal?"}
    click node1 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:133:134"
    click node2 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:135:137"
    node2 -->|"No"| node3["Raise error: Not a string literal"]
    click node3 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:136:136"
    node2 -->|"Yes"| node4["Process formatting conversions in part"]
    click node4 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:138:179"
    subgraph loop2["For each conversion in part"]
      node4 --> node5{"Is conversion indexed and matches argument?"}
      click node5 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:163:164"
      node5 -->|"Yes"| node6["Apply formatting conversion"]
      click node6 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:150:153"
      node5 -->|"No"| node7["Raise warning and apply string conversion"]
      click node7 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:167:168"
      node6 --> node8{"More conversions?"}
      node7 --> node8
      node8 -->|"Yes"| node5
      node8 -->|"No"| node9["Finish processing part"]
      click node8 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:174:179"
      click node9 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:180:180"
    end
    node3 --> node10["Continue to next part"]
    node9 --> node10
    click node10 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:180:180"
  end
  node10 --> node11["Return formatted result"]
  click node11 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:181:182"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   subgraph loop1["For each part in the list"]
%%     node1["Process part at current argument index"] --> node2{"Is part a string literal?"}
%%     click node1 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:133:134"
%%     click node2 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:135:137"
%%     node2 -->|"No"| node3["Raise error: Not a string literal"]
%%     click node3 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:136:136"
%%     node2 -->|"Yes"| node4["Process formatting conversions in part"]
%%     click node4 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:138:179"
%%     subgraph loop2["For each conversion in part"]
%%       node4 --> node5{"Is conversion indexed and matches argument?"}
%%       click node5 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:163:164"
%%       node5 -->|"Yes"| node6["Apply formatting conversion"]
%%       click node6 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:150:153"
%%       node5 -->|"No"| node7["Raise warning and apply string conversion"]
%%       click node7 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:167:168"
%%       node6 --> node8{"More conversions?"}
%%       node7 --> node8
%%       node8 -->|"Yes"| node5
%%       node8 -->|"No"| node9["Finish processing part"]
%%       click node8 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:174:179"
%%       click node9 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:180:180"
%%     end
%%     node3 --> node10["Continue to next part"]
%%     node9 --> node10
%%     click node10 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:180:180"
%%   end
%%   node10 --> node11["Return formatted result"]
%%   click node11 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:181:182"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="131">

---

In <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="131:3:3" line-data="    def loop(remaining: List[Tree], n: Int): Unit =">`loop`</SwmToken>, we enforce that each part is a string literal, process escape sequences, find format specifiers, and recursively handle conversions and errors, updating buffers and flags as we go.

```scala
    def loop(remaining: List[Tree], n: Int): Unit =
      remaining match {
        case part0 :: remaining =>
          val part1 = part0 match {
            case Literal(Constant(x: String)) => x
            case _ => throw new IllegalArgumentException("internal error: argument parts must be a list of string literals")
          }
          val part = try StringContext.processEscapes(part1) catch escapeHatch(c)(part1, part0.pos)
          val matches = formatPattern.findAllMatchIn(part)

          def insertStringConversion(): Unit = {
            amended += "%s" + part
            val cv = Conversion(part0.pos, argc)
            cv.accepts(argType(n-1, AnyTpe))
            convert += cv
            cv.lintToString(argTypes(n-1))
          }
          def errorLeading(op: Conversion) = op.errorAt(Spec)(s"conversions must follow a splice; ${Conversion.literalHelp}")
          def accept(op: Conversion): Unit = {
            if (!op.isLeading) errorLeading(op)
            op.accepts(argType(n-1, op.acceptableVariants: _*))
            amended += part
            op.lintToString(argTypes(n-1))
          }

```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="156">

---

After <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="97:3:3" line-data="    def argType(argi: Int, types: Type*): Type = {">`argType`</SwmToken> in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="131:3:3" line-data="    def loop(remaining: List[Tree], n: Int): Unit =">`loop`</SwmToken>, if there are no format matches or the conversion is literal, we call <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="157:12:12" line-data="          else if (!matches.hasNext) insertStringConversion()">`insertStringConversion`</SwmToken> to handle the argument as a string and update the buffers.

```scala
          if (n == 0) amended += part
          else if (!matches.hasNext) insertStringConversion()
          else {
            val cv = Conversion(matches.next(), part0.pos, argc)
            if (cv.kind != Kind.StringXn || cv.cc.isUpper || cv.width.nonEmpty || cv.flags.nonEmpty)
              formatting = true
            if (cv.isLiteral) insertStringConversion()
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="163">

---

After <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="141:3:3" line-data="          def insertStringConversion(): Unit = {">`insertStringConversion`</SwmToken> in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="131:3:3" line-data="    def loop(remaining: List[Tree], n: Int): Unit =">`loop`</SwmToken>, if the conversion is indexed and matches the argument, we call accept to validate and process it. If not, we warn and fall back to string conversion.

```scala
            else if (cv.isIndexed) {
              if (cv.index.getOrElse(-1) == n) accept(cv)
              else {
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="166">

---

After accept in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="131:3:3" line-data="    def loop(remaining: List[Tree], n: Int): Unit =">`loop`</SwmToken>, if the indexed conversion doesn't match the argument, we warn and call <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="168:1:1" line-data="                insertStringConversion()">`insertStringConversion`</SwmToken> to handle the argument as a string.

```scala
                // "$x$y%1" where "%1" follows a splice but does not apply to it
                c.warning(cv.groupPosAt(Index, 0), "Index is not this arg")
                insertStringConversion()
              }
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="171">

---

After <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="141:3:3" line-data="          def insertStringConversion(): Unit = {">`insertStringConversion`</SwmToken> in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="131:3:3" line-data="    def loop(remaining: List[Tree], n: Int): Unit =">`loop`</SwmToken>, if the conversion isn't an error, we call accept to validate and process it, keeping the formatting logic consistent.

```scala
            else if (!cv.isError) accept(cv)
          }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="173">

---

After accept in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="131:3:3" line-data="    def loop(remaining: List[Tree], n: Int): Unit =">`loop`</SwmToken>, any remaining conversions are checked to make sure they're either literal or indexed, errors are reported if not, and formatting is flagged.

```scala
          // any remaining conversions in this part must be either literals or indexed
          while (matches.hasNext) {
            val cv = Conversion(matches.next(), part0.pos, argc)
            if (n == 0 && cv.hasFlag('<')) cv.badFlag('<', "No last arg")
            else if (!cv.isLiteral && !cv.isIndexed) errorLeading(cv)
            formatting = true
          }
```

---

</SwmSnippet>

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="180">

---

After loop finishes, the amended string and conversion buffers are set up, and the formatting flag tells us if we need runtime formatting or just concatenation.

```scala
          loop(remaining, n = n + 1)
        case Nil =>
      }
    loop(parts, n = 0)
```

---

</SwmSnippet>

### Building the Final Interpolated Result

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node2{"Are there any actual values?"}
  click node2 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:192:192"
  node2 -->|"No actuals & No formatting"| node3["Return constant string"]
  click node3 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:192:192"
  node2 -->|"Yes"| node4{"Are all actuals string literals and no warning reported?"}
  click node4 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:193:193"
  node4 -->|"Yes"| node5["Return formatted string with actual values"]
  click node5 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:193:193"
  node4 -->|"No"| node6{"Is formatting required?"}
  click node6 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:194:199"
  node6 -->|"No"| node7["Concatenate amended strings and actual values"]
  click node7 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:195:197"
  node6 -->|"Yes"| node8["Construct formatted string using StringOps"]
  click node8 openCode "src/compiler/scala/tools/reflect/FormatInterpolator.scala:200:209"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node2{"Are there any actual values?"}
%%   click node2 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:192:192"
%%   node2 -->|"No actuals & No formatting"| node3["Return constant string"]
%%   click node3 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:192:192"
%%   node2 -->|"Yes"| node4{"Are all actuals string literals and no warning reported?"}
%%   click node4 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:193:193"
%%   node4 -->|"Yes"| node5["Return formatted string with actual values"]
%%   click node5 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:193:193"
%%   node4 -->|"No"| node6{"Is formatting required?"}
%%   click node6 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:194:199"
%%   node6 -->|"No"| node7["Concatenate amended strings and actual values"]
%%   click node7 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:195:197"
%%   node6 -->|"Yes"| node8["Construct formatted string using <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="190:11:11" line-data="    //q&quot;{..$evals; new StringOps(${fstring.toString}).format(..$ids)}&quot;">`StringOps`</SwmToken>"]
%%   click node8 openCode "<SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>:200:209"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="185">

---

After loop in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="52:24:24" line-data="        def because(s: String) = s&quot;too $s arguments for interpolated string&quot;">`interpolated`</SwmToken>, we check the formatting flag and argument types to decide if we return a constant string, do compile-time formatting, concatenate, or build a runtime format call.

```scala
    def constantly(s: String) = {
      val k = Constant(s)
      Literal(k).setType(ConstantType(k))
    }

    //q"{..$evals; new StringOps(${fstring.toString}).format(..$ids)}"
    val format = amended.mkString
    if (actuals.isEmpty && !formatting) constantly(format)
    else if (!reported && actuals.forall(treeInfo.isLiteralString)) constantly(format.format(actuals.map(_.asInstanceOf[Literal].value.value).toIndexedSeq: _*))
    else if (!formatting) {
      withoutLinting { // already warned
        concatenate(amended.map(p => constantly(p.stripPrefix("%s"))).toList, actuals.toList)
      }
    }
    else {
      val scalaPackage = Select(Ident(nme.ROOTPKG), TermName("scala"))
      val newStringOps = Select(
        New(Select(Select(Select(scalaPackage,
          TermName("collection")), TermName("immutable")), TypeName("StringOps"))),
        termNames.CONSTRUCTOR
      )
      val expr = Apply(Select(Apply(newStringOps, List(Literal(Constant(format)))), TermName("format")), actuals.toList)
      val p = c.macroApplication.pos
      expr.setPos(p.makeTransparent)
    }
  }
```

---

</SwmSnippet>

## Graceful Fallback for Unexpected Macro Applications

<SwmSnippet path="/src/compiler/scala/tools/reflect/FormatInterpolator.scala" line="62">

---

After returning from interpolated in <SwmToken path="src/compiler/scala/tools/reflect/FormatInterpolator.scala" pos="47:3:3" line-data="  def interpolateF: Tree = c.macroApplication match {">`interpolateF`</SwmToken>, if the macro application structure was unexpected, we call bail to report the issue and just return the original tree as a fallback.

```scala
      bail(s"Unexpected application ${showRaw(other)}")
      other
  }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
