---
title: "Ariadne.NET"
description: "Architecture rule packs for .NET — declare layers and dependency rules in YAML, generate correctly placed components, and check a solution against them."
tags: [".NET", "AI", "Architecture", "Roslyn"]
github: "https://github.com/MarcelRoozekrans/Ariadne.NET"
nuget: "https://www.nuget.org/packages/Ariadne.NET"
docs: "https://marcelroozekrans.github.io/Ariadne.NET/"
featured: false
order: 23
group: ai
packages: 5
---

A .NET library that enforces structural rules on AI-generated code. You describe an architecture in a declarative YAML rule pack: layers, allowed dependencies, component roles and naming. Ariadne.NET resolves the pack, generates correctly placed C# components, and checks existing solutions against it.

AI coding agents write behavior well but invent folder structures, improvise namespaces and break dependency rules without saying so. Here the AI declares intent and the library decides the structure. It runs from code, from the `ariadne` command-line tool, or as an MCP server, and a built-in clean-architecture pack gives you a starting point to extend.
