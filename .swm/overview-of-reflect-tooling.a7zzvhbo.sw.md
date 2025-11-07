---
title: Overview of Reflect Tooling
---
# Overview of Reflect Tooling

Reflect tooling in Scala 2 provides runtime reflection capabilities integrated within the compiler infrastructure. It enables dynamic inspection and manipulation of Scala code structures during compilation or execution, supporting advanced metaprogramming techniques.

The core of Reflect tooling is implemented through classes such as ReflectMain and ReflectGlobal. These classes extend fundamental compiler traits to facilitate reflective operations by configuring the compiler environment and class loaders specifically for reflection tasks.

ReflectMain acts as a driver that initializes the compiler environment tailored for reflection. It sets up class loaders based on compiler settings, allowing the dynamic loading and manipulation of Scala code at runtime.

This setup is essential for enabling features like macros and runtime code evaluation, where the compiler must dynamically load classes, typecheck code fragments, and execute code during runtime.

# Location and Structure

The Reflect tools are organized under the directory <SwmPath>[src/…/tools/reflect/](src/compiler/scala/tools/reflect/)</SwmPath>. This directory contains various supporting classes responsible for reflection setup, toolbox creation, and code formatting.

Key files include <SwmPath>[src/…/reflect/ToolBoxFactory.scala](src/compiler/scala/tools/reflect/ToolBoxFactory.scala)</SwmPath>, <SwmPath>[src/…/reflect/ToolBox.scala](src/compiler/scala/tools/reflect/ToolBox.scala)</SwmPath>, <SwmPath>[src/…/reflect/ReflectGlobal.scala](src/compiler/scala/tools/reflect/ReflectGlobal.scala)</SwmPath>, <SwmPath>[src/…/reflect/FormatInterpolator.scala](src/compiler/scala/tools/reflect/FormatInterpolator.scala)</SwmPath>, and <SwmPath>[src/…/reflect/FastStringInterpolator.scala](src/compiler/scala/tools/reflect/FastStringInterpolator.scala)</SwmPath>. These components collectively manage the lifecycle of reflection tasks, from setting up the environment to formatting code snippets.

# Using Reflect Tooling

To utilize Reflect tooling, the compiler environment is configured via ReflectMain and ReflectGlobal. These classes prepare the necessary class loaders and extend compiler traits to enable reflection.

Developers interact with Reflect primarily through toolbox APIs, which provide methods to compile, define, or evaluate Scala code trees dynamically. This allows runtime metaprogramming where code fragments can be generated, typechecked, compiled, and executed on the fly.

# Reflect API Endpoints

Reflect exposes several API endpoints that facilitate dynamic code operations. Two important endpoints are `typecheck` and `compile`.

The `typecheck` endpoint analyzes and validates Scala abstract syntax trees (ASTs) against expected types and modes. It populates symbols and types within the tree and applies necessary transformations to reflect desugarings. This endpoint supports different modes such as term, type, and pattern, and can operate silently or throw errors on failure. It ensures that code fragments are well-typed before further compilation or evaluation.

The `compile` endpoint takes a Scala AST and produces a function that executes the compiled code when invoked. This endpoint is crucial for dynamic code execution, enabling runtime compilation of code fragments. It requires that all type variables in the tree are resolved before compilation and does not accept trees that have already been typechecked due to non-idempotency.

# Example Usage

In <SwmPath>[src/…/reflect/ToolBox.scala](src/compiler/scala/tools/reflect/ToolBox.scala)</SwmPath>, methods such as `compile`, `define`, and `eval` demonstrate how Reflect tooling is used to dynamically compile and execute Scala code fragments. These methods enable runtime metaprogramming by allowing code to be generated and run dynamically within the compiler environment.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
