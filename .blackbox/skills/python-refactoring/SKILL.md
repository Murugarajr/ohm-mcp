---
name: python-refactoring
description: Expert Python code refactoring and architecture analysis using AST-based analysis. Handles complex refactoring scenarios, edge cases, dead code detection, type hints, performance optimization, and safe code transformations with automated backups and rollback capabilities.
---

# Python Refactoring - Python Code Quality & Refactoring Skill

## Overview

This skill provides comprehensive Python code refactoring capabilities using Abstract Syntax Tree (AST) analysis [memory:1]. It handles all corner cases and edge cases in Python refactoring scenarios, from simple function extraction to complex architectural transformations.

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
