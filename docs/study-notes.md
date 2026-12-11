# Programming Project Structure and Organization

The directory structures presented in this study are illustrative examples, not mandatory standards or universal rules.

They are intended to demonstrate possible ways of organizing programming projects according to different levels of complexity and purposes.

Not every project needs all the directories or files shown in these examples. Some projects may require fewer components, while others may need different directories, tools, or organizational approaches.

**Quick Reference:** [Mini Dictionary](mini-dictionary.md)

## 1. Introduction

Project structure refers to the way files and directories are organized within a software project.

A well-organized structure makes a project easier to understand and maintain.

There is no single directory structure suitable for every project. The organization should reflect the project's size, complexity, purpose, and requirements.

## 2. Core Principles

### 2.1 Simplicity

Start with a structure that is appropriate for the project's current needs. Avoid unnecessary directories and files.

### 2.2 Separation of Concerns

Organize different responsibilities into separate modules or directories.

For example, source code, tests, documentation, and datasets should generally have clearly defined locations.

### 2.3 Consistency

Use consistent naming conventions and organizational patterns throughout the project.

### 2.4 Scalability

A project structure should allow the project to grow without requiring unnecessary reorganizations.

### 2.5 Discoverability

Files and directories should have clear names and predictable locations, making information easier to find.

## 3. Project Structures by Size

The following examples illustrate possible structures for projects with different levels of complexity. They are reference models, not mandatory standards.

### 3.1 Tiny Projects

Very small projects may need only a few files in the root directory.

Typical files:
- README.md
- .gitignore
- Main source code file

Example: a simple calculator or a small programming exercise.

### 3.2 Small Projects

Small projects may benefit from separating source code, tests, and dependencies.

Typical directories:
- src/
- tests/

Typical files:
- README.md
- .gitignore
- requirements.txt

### 3.3 Medium Projects

Medium projects often require more modular organization.

Possible components:
- Source code organized into a Python package.
- Separate modules for configuration, core logic, and services.
- Dedicated tests.
- Additional documentation.
- Project configuration through pyproject.toml.

### 3.4 Large Projects

Large projects may require more detailed separation of responsibilities.

Possible components:
- API
- Core
- Models
- Services
- Repositories
- Integrations
- Unit, integration, and end-to-end tests.
- Documentation and automation.
- Infrastructure and configuration files.

The exact organization depends on the software architecture and development requirements.

### 3.5 Scientific and Research Projects

Scientific projects often require additional organization to support reproducibility and data management.

Possible directories:
- data/raw/
- data/interim/
- data/processed/
- src/
- tests/
- notebooks/
- results/
- reports/
- docs/

Separating original data, processed data, source code, experiments, and results makes research workflows easier to understand and reproduce.

## 4. Python Project Organization

Python projects can use different directory layouts.

One common approach is the src layout:

```text
project/
├── pyproject.toml
├── README.md
├── src/
│   └── my_project/
│       ├── __init__.py
│       └── main.py
└── tests/
```

The src layout separates the importable package from the project root.

Another approach is the flat layout, where the package is placed directly in the project root.

Neither layout is universally required. The choice depends on the project's needs and development workflow.

## 5. Naming Conventions

Clear and consistent names help developers understand a project.

Common conventions include:

- snake_case: my_module.py
- PascalCase: MyClass
- camelCase: myFunction
- kebab-case: my-project

Python's PEP 8 recommends lowercase names, with words separated by underscores, for module and package names.

Repository names commonly use kebab-case, although other conventions are also used.

## 6. GitHub Repository Recommendations

A well-documented repository may include:

- README.md: project overview and instructions.
- LICENSE: usage and distribution terms.
- .gitignore: files Git should ignore.
- CONTRIBUTING.md: contribution guidelines.
- CODE_OF_CONDUCT.md: community expectations.
- CHANGELOG.md: project change history.

Not every project needs all these files. Their usefulness depends on the project's purpose and audience.

## 7. Practical Examples

This repository includes practical directory structure examples for:

- Tiny projects.
- Small projects.
- Medium projects.
- Large projects.
- Scientific projects.

See the [Practical Examples](../examples/) directory. 

These examples show different ways to organize a project. They are starting points, not fixed rules. Each project has its own needs, and its structure should reflect them.

## 9. References

1. Better Code, Better Science. Chapter 6: Project Organization. https://bettercode-book.org/book-project-organization.html

2. Poldrack et al. (2024). BIDS: A framework for organizing and describing neuroimaging data. Imaging Neuroscience. https://doi.org/10.1162/imag_a_00103

3. MIT Communication Lab / Broad Institute. File Structure. https://mitcommlab.mit.edu/broad/commkit/file-structure/

4. Python Packaging Authority (PyPA). src layout vs flat layout. https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/

5. GitHub Docs. Best practices for repositories. https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories

6. Cookiecutter Data Science. Project Organization. https://cookiecutter-data-science.drivendata.org/

7. Harvard Kempner Institute. Package Development. https://handbook.eng.kempnerinstitute.harvard.edu/s2_swe_for_research/package_development.html
