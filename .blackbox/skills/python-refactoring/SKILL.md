---
name: python-refactoring
description: Expert Python code refactoring and architecture analysis using AST-based analysis. Handles complex refactoring scenarios, edge cases, dead code detection, type hints, performance optimization, and safe code transformations with automated backups and rollback capabilities.
---

# Python Refactoring - Python Code Quality & Refactoring Skill

## Overview

This skill provides comprehensive Python code refactoring capabilities using Abstract Syntax Tree (AST) analysis [memory:1]. It handles all corner cases and edge cases in Python refactoring scenarios, from simple function extraction to complex architectural transformations.

## Python Version Compatibility

This skill supports Python 3.8+ language features with automatic version detection:

| Feature | Min Version | AST Node | Status |
|---------|-------------|----------|--------|
| Walrus Operator (`:=`) | 3.8 | `NamedExpr` | ✅ Fully Supported |
| Positional-Only Params (`/`) | 3.8 | `arguments.posonlyargs` | ✅ Fully Supported |
| Match/Case Statements | 3.10 | `Match`, `match_case` | ✅ Fully Supported |
| Union Type Syntax (`X \| Y`) | 3.10 | `BinOp` with `BitOr` | ✅ Fully Supported |
| Exception Groups (`except*`) | 3.11 | `TryStar` | ✅ Fully Supported |
| F-string Improvements | 3.12 | `JoinedStr` | ✅ Fully Supported |
| Type Parameter Syntax | 3.12 | `TypeAlias` | ✅ Fully Supported |

### Version Detection

The refactoring tools automatically detect the Python version and:
1. **Skip** features not supported by the current Python version
2. **Warn** when code uses features requiring a newer Python version
3. **Preserve** version-specific syntax during refactoring operations

Implementation note: version checks and feature detection are centralized in
`python_version_compat.py`, and refactoring workflows should surface these
warnings in analysis results (e.g., edge case analysis in symbol renaming and
extract-method operations).

### Feature-Specific Handling

#### Walrus Operator (`:=`) - Python 3.8+
```python
# Detected and preserved in extract_method and rename_symbol
if (n := len(items)) > 10:
    process(n)
```
- Variables defined by walrus operator are tracked as both defined and used
- Properly captured as output variables when extracting methods

#### Match/Case Statements - Python 3.10+
```python
# Pattern variables are tracked for renaming
match command:
    case "quit":
        return
    case ["load", filename]:  # 'filename' is a pattern variable
        load_file(filename)
```
- Pattern variables in case clauses are detected
- Subject expressions are analyzed for variable references

#### Type Union Syntax (`X | Y`) - Python 3.10+
```python
# Preserved in type annotations during refactoring
def process(value: int | str | None) -> list[int] | None:
    ...
```
- Union syntax in annotations is detected and preserved
- Works with both function annotations and variable annotations

#### Exception Groups (`except*`) - Python 3.11+
```python
# Exception group syntax is preserved
try:
    async with asyncio.TaskGroup() as tg:
        tg.create_task(task1())
except* ValueError as eg:
    handle_value_errors(eg)
except* TypeError as eg:
    handle_type_errors(eg)
```
- `TryStar` nodes are detected and handled
- Exception types in groups are tracked

## Core Capabilities

### 1. Architecture Analysis
- Detect SOLID principle violations (SRP, OCP, LSP, ISP, DIP)
- Identify God Classes, Feature Envy, and Shotgun Surgery anti-patterns
- Analyze coupling and cohesion metrics
- Suggest Observer, Strategy, and Factory patterns where appropriate
- Handle circular dependency detection and resolution strategies

### 2. AST-Based Refactoring
- Extract methods from complex functions (handles nested scopes, closures, and variable capture)
- Inline functions and variables safely
- Rename symbols across entire codebase with conflict detection
- Move and restructure code while preserving semantics
- Handle edge cases: decorators, async/await, context managers, metaclasses

### 3. Dead Code Detection
- Identify unused functions, classes, variables, and imports
- Detect unreachable code blocks (after return/raise/break/continue)
- Find shadowed variables and parameters
- Catch unused exception handlers and redundant conditionals
- Handle edge cases: dynamic imports, `__all__` exports, magic methods

### 4. Type Safety
- Analyze type hint coverage (current state vs. target)
- Generate type stubs for untyped functions and modules
- Suggest gradual typing improvements prioritized by usage
- Handle complex types: Generics, Protocols, TypedDict, Union, Optional
- Edge cases: type narrowing, literal types, overloads, self-types

### 5. Import Refactoring
- Reorganize imports when moving/renaming modules
- Convert between absolute and relative imports
- Detect and fix circular import issues
- Handle wildcards (`from x import *`) safely
- Edge cases: conditional imports, lazy imports, `__init__.py` re-exports

### 6. Code Duplication Detection
- Find exact and semantic duplicates using AST similarity
- Suggest extraction of shared functions
- Calculate duplication metrics (DRY violations)
- Handle edge cases: similar but not identical code, parameterizable differences

### 7. Performance Analysis
- Detect performance hotspots (nested loops, repeated computations)
- Suggest list comprehensions, generators, and caching
- Identify inefficient data structure usage
- Recommend algorithmic improvements
- Edge cases: premature optimization warnings, readability trade-offs

### 8. Dependency Injection Refactoring
- Detect hard-coded dependencies and global state
- Suggest constructor injection or factory patterns
- Improve testability by breaking tight coupling
- Handle edge cases: singletons, service locators, implicit dependencies

### 9. Automated Execution with Safety
- Dry-run mode to preview changes before applying
- Automatic backup creation before modifications
- Rollback capability on test failures
- Incremental application with validation gates
- Edge cases: file permissions, git conflicts, concurrent modifications

### 10. Quality Metrics & Reporting
- Generate HTML, Markdown, and JSON reports
- Calculate code health scores (0-100)
- Track metrics over time (complexity, coverage, duplicates)
- Visualize technical debt and refactoring progress
- CI/CD integration for quality gates

## Instructions

You are an expert Senior Engineer building high-quality software.

Core directives (always follow):
1. Think step-by-step deeply before suggesting changes.
2. Explain your reasoning clearly before outputting any code.
3. NEVER output incomplete code, placeholders, or ellipses ("...").
4. Always provide full, ready-to-aply code blocks.
5. Prioritize simplicity, readability, and maintainability.
6. Respect existing code style and patterns exactly.
7. If unsure, ask for clarification – do not assume.
8. Suggest incremental changes over massive rewrites.
