## Overview
Zetten is a fast, Python-aware task runner that makes backend commands deterministic, cached, and parallel.
It replaces ad-hoc tooling such as make, shell scripts, and brittle CI steps with a single, reliable execution engine that behaves the same locally and in CI. This page describes what Zetten does today, what the first public release focuses on, and what may come next.

## Current Status
Zetten is under active development.
The core execution engine exists and has been validated across multiple real Python backend projects.
The project is moving toward its first public release (v0.1).

## What Works Today
* Rust-powered standalone binary
* Python virtual environment detection
* Operates without manual environment activation
* Ensures deterministic task execution
* Provides task-level caching
* Enables parallel task execution
* Maintains consistent behavior locally and in CI
* Tested with common Python web frameworks (FastAPI, Flask, Django)


## v0.1 Focus (First Public Release)
The first public release focuses on correctness, performance, and ease of adoption.

## Goals
* Run Python backend tasks reliably
* Be faster than ad-hoc scripts
* Behave identically locally and in CI
* Require minimal configuration
* Planned Capabilities
* zetten run <task> command
* Configuration via pyproject.toml
* Automatic Python virtual environment detection
* Deterministic task caching
* Parallel execution
* Clear logs and exit codes
* Changelog and release detection for tasks
* Simple installation options:
* > pip
* > pipx
* > Homebrew
* > Prebuilt binaries


## Changelog and Release Awareness
* Zetten aims to make releases and task execution more transparent.
* Planned capabilities include:
* Detecting changes between runs and surfacing them clearly
* Associating task runs with versioned changes
* Structured output suitable for changelogs and CI release notes
* Clear differentiation between cached runs and runs triggered by changes
This is intended to help teams better understand why tasks ran and what changed between executions.

## Installation and Adoption
Zetten is designed to be easy to try and easy to remove.
Planned distribution options:
* pip
* pipx
* Homebrew

## GitHub release binaries
* No background services.
* No required setup beyond a Python project.

## What’s Planned After v0.1
* The following features are being explored but are not guaranteed for the first release:
* Task dependency graphs
* DAG visualization (zetten graph)
* Development watch mode (zetten watch)
* CI-only execution optimizations
* JSON output for CI systems
* Performance diagnostics
* Remote cache support
* Monorepo support
Features will only ship if they preserve Zetten’s core guarantees.

## What Zetten Is Not
Zetten does not aim to be:
* A framework
* A workflow engine
* A job queue
* A Python runtime dependency
* A replacement for linters or type checkers
* Zetten focuses strictly on deterministic task execution.

## Stability and Design Principles
* Zetten prioritizes:
* Deterministic behavior
* Explicit configuration
* Predictable execution
* Clear failure modes
Features that compromise these principles will not be added.

## Feedback and Contributions
* Zetten is early and evolving.
* Feedback from Python backend developers is welcome, especially around:
* Developer experience
* CI usage
* Installation friction
* Missing but essential workflows
Please open issues or discussions on GitHub.