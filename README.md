<div align="center">

# RapidKit

## Open-source backend project generators and reusable application modules

Build backend applications from supported Python and Node.js project kits,
then evolve them with reusable modules and project-aware workflows.

[RapidKit](https://www.getrapidkit.com) · [RapidKit Core](https://github.com/chistiq/rapidkit-core) · [PyPI](https://pypi.org/project/rapidkit-core/) · [Workspai](https://www.workspai.com)

[![RapidKit Core on PyPI](https://img.shields.io/pypi/v/rapidkit-core?style=flat-square&label=RapidKit%20Core&color=3776ab)](https://pypi.org/project/rapidkit-core/)
[![Workspai for VS Code v0.52.0](https://img.shields.io/badge/VS%20Code-v0.52.0-007acc?style=flat-square&logo=visualstudiocode)](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode)

</div>

---

## Build Backend Projects with RapidKit Core

RapidKit Core is the open-source engine and CLI for scaffolding, operating, and
evolving supported backend projects. It provides project generators, reusable
modules, and lifecycle commands for local development and CI. Current supported
backend kits include FastAPI and NestJS; support depends on the selected kit and
its documented runtime requirements.

RapidKit Core requires Python 3.11 or newer. It is published as the
rapidkit-core package on PyPI.

### Quick start

    pipx install rapidkit-core
    rapidkit --version
    rapidkit create project fastapi.standard my-api
    cd my-api
    rapidkit init
    rapidkit dev

See the [RapidKit Core README](https://github.com/chistiq/rapidkit-core) and
[project documentation](https://www.getrapidkit.com/docs) for supported kits,
modules, commands, and setup requirements.

## Workspai: Workspace Intelligence for Existing Software

Workspai is a separate, related Chistiq product. It helps developers and AI
coding agents work with registered software projects through a canonical
Workspace Model, a derived Knowledge Graph, task-scoped context, diagnostics,
and evidence-aware verification.

A Workspai workspace may contain multiple projects with different languages,
frameworks, runtimes, and tools. The CLI keeps project and workspace scope
explicit and reports evidence limitations. Generated host instructions provide
guidance; optional host hooks can gate supported tool entry points, but do not
prove that every host or model loaded or followed the instructions.

## Products and Repositories

| Product | Responsibility | Link |
| --- | --- | --- |
| **RapidKit Core** | Backend project generators, modules, and project lifecycle commands | [Source](https://github.com/chistiq/rapidkit-core) · [PyPI](https://pypi.org/project/rapidkit-core/) |
| **Workspai CLI** | Workspace and project intelligence, task context, graph evidence, diagnostics, and verification | [Source](https://github.com/chistiq/workspai) · [npm](https://www.npmjs.com/package/workspai) |
| **Workspai for VS Code** | Workspace operations and supported AI workflows inside VS Code | [Marketplace](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode) · [Source](https://github.com/chistiq/rapidkit-vscode) |
| **Reference examples** | Example applications and multi-project workspace scenarios | [Source](https://github.com/chistiq/rapidkit-examples) |

## Explore and Contribute

- [RapidKit website](https://www.getrapidkit.com)
- [RapidKit Core issues](https://github.com/chistiq/rapidkit-core/issues)
- [RapidKit Core discussions](https://github.com/chistiq/rapidkit-core/discussions)
- [Chistiq open-source projects](https://github.com/chistiq)

RapidKit is built by [Chistiq](https://chistiq.com), the intelligence
infrastructure company behind RapidKit and Workspai.
