---
title: "Mnemosyne.NET"
description: "Procedural memory for .NET agents — store, find and reuse proven problem-solving procedures, called Reasonlets, on PostgreSQL with pgvector."
tags: [".NET", "AI", "Agents", "Memory"]
github: "https://github.com/MarcelRoozekrans/Mnemosyne.NET"
nuget: "https://www.nuget.org/packages/Mnemosyne.NET"
docs: "https://marcelroozekrans.github.io/Mnemosyne.NET/"
featured: false
order: 25
group: ai
packages: 6
---

Procedural memory for .NET agents: store, find and reuse the problem-solving procedures that worked, as Reasonlets. Where Rag.NET answers "what do we know?" and Minos.NET "what decision should be made?", Mnemosyne.NET answers "how did we solve this before, and did it work?"

It ships the records and interfaces, a default facade with ranking, a PostgreSQL and pgvector store, a run evaluator that asks a Minos.NET decision model, a capture guard that runs AI.Sentinel's detectors, and a context provider that recalls and captures for Microsoft Agent Framework agents. It is a preview, so the API may change before 1.0.
