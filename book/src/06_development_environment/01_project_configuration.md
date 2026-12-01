# Project Configuration

* [`[project]`](01_project_configuration.md#the-project-section) --- Defines a project.
  * [`name`](01_project_configuration.md#the-name-field) --- The name of the project.
  * [`version`](01_project_configuration.md#the-version-field) --- The version of the project.
  * [`authors`](01_project_configuration.md#the-authors-field) --- The authors of the project.
  * [`description`](01_project_configuration.md#the-description-field) --- A description of the project.
  * [`license`](01_project_configuration.md#the-license-field) --- The project license.
  * [`repository`](01_project_configuration.md#the-repository-field) --- URL of the project source repository.
  * [`categories`](01_project_configuration.md#the-categories-field) --- The categories of the project.
* [`[build]`](01_project_configuration.md#the-build-section) --- Build settings.
* [`[format]`](01_project_configuration.md#the-format-section) --- Format settings.
* [`[lint]`](01_project_configuration.md#the-lint-section) --- Lint settings.
* [`[test]`](01_project_configuration.md#the-test-section) --- Test settings.
* [`[publish]`](01_project_configuration.md#the-publish-section) --- Publish settings.
* [`[synth]`](01_project_configuration.md#the-synth-section) --- Synthesis settings.
* [`[[sv.filesets]]`](01_project_configuration.md#the-sv-filesets-section) --- SystemVerilog files.
* [`[properties]`](01_project_configuration.md#the-properties-section) --- Project properties.
* [`[dependencies]`](01_project_configuration.md#the-dependencies-section) --- Library dependencies.
* [`[[components]]`](01_project_configuration.md#the-components-section) --- Verification component packages.
* [`[[exports]]`](01_project_configuration.md#the-exports-section) --- Packages importing the types exported from Veryl.

## The `[project]` section {#the-project-section}

The first section of `Veryl.toml` is `[project]`.
The mandatory fields are `name` and `version`.

### The `name` field {#the-name-field}

The project name is used as prefix in the generated codes.
So the name must start with alphabet or `_`, and use only alphanumeric characters or `_`.

### The `version` field {#the-version-field}

The project version should follow [Semantic Versioning](https://semver.org/).
The version is constructed by the following three numbers.

* Major -- increment at incompatible changes
* Minor -- increment at adding features with backward compatibility
* Patch -- increment at bug fixes with backward compatibility

```toml
[project]
version = "0.1.0"
```

### The `authors` field {#the-authors-field}

The optional `authors` field lists in an array the people or organizations that are considered the "authors" of the project.
The format of each string in the list is free. Name only, e-mail address only, and name with e-mail address included within angled brackets are commonly used.

```toml
[project]
authors = ["Fnu Lnu", "anonymous@example.com", "Fnu Lnu <anonymous@example.com>"]
```

### The `description` field {#the-description-field}

The `description` is a short blurb about the project. This should be plane text (not Markdown).

### The `license` field {#the-license-field}

The `license` field contains the name of license that the project is released under.
The string should be follow [SPDX 2.3 license expression](https://spdx.github.io/spdx-spec/v2.3/SPDX-license-expressions).

```toml
[project]
license = "MIT OR Apache-2.0"
```

### The `repository` field {#the-repository-field}

The `repository` field should be a URL to the source repository for the project.

```toml
[project]
repository = "https://github.com/veryl-lang/veryl"
```

### The `categories` field {#the-categories-field}

The optional `categories` field lists the categories which the project belongs to.
It is used by the [Veryl registry](https://registry.veryl-lang.org) to classify the project.

```toml
[project]
categories = ["interconnect", "verification"]
```

The recognized categories are defined by the registry itself, not by the Veryl compiler.
A category which the registry doesn't recognize is reported as a warning by `veryl register` and ignored.

## The `[build]` section {#the-build-section}

The `[build]` section contains the configurations of code generation.
Available configurations is [here](./01_project_configuration/01_build.md).

## The `[format]` section {#the-format-section}

The `[format]` section contains the configurations of code formatter.
Available configurations is [here](./01_project_configuration/02_format.md).

## The `[lint]` section {#the-lint-section}

The `[lint]` section contains the configurations of linter.
Available configurations is [here](./01_project_configuration/03_lint.md).

## The `[test]` section {#the-test-section}

The `[test]` section contains the configurations of test by RTL simulator.
Available configurations is [here](./01_project_configuration/04_test.md).

## The `[publish]` section {#the-publish-section}

The `[publish]` section contains the configurations of publishing.
Available configurations is [here](./01_project_configuration/05_publish.md).

## The `[synth]` section {#the-synth-section}

The `[synth]` section contains the configurations of the synthesizer.
Available configurations is [here](./01_project_configuration/06_synth.md).

## The `[[sv.filesets]]` entries {#the-sv-filesets-section}

A `[[sv.filesets]]` entry specifies SystemVerilog files, such as IPs, which are managed together with the project.
Available configurations is [here](./01_project_configuration/07_sv.md).

## The `[properties]` section {#the-properties-section}

The `[properties]` section contains project properties.
A project property is a compile time constant which can be referenced from the source code of the project through the `$prop` namespace.

The name of a property should be a valid identifier of Veryl because it is referenced as an identifier in the source code.
The value of a property is an integer or a boolean.
The type of a property is decided by the given value, and an integer property has `i64` type, and a boolean property has `bbool` type in the source code.

```toml
[properties]
DATA_WIDTH   = 32
ENABLE_DEBUG = false
```

The value defined here is the default value of the property.
It can be overridden by the project which depends on this project.
Please see [Project Property](../05_language_reference/20_project_property.md) for the usage in the source code, and [Dependencies](./02_dependencies.md#project-property-override) for overriding.

## The `[dependencies]` section {#the-dependencies-section}

The `[dependencies]` section contains library dependencies.
Available configurations is [here](./02_dependencies.md).

## The `[[components]]` entries {#the-components-section}

A `[[components]]` entry registers a cargo package of verification components written in Rust.
Available configurations is [here](../05_language_reference/13_integrated_test/02_writing_a_component.md).

## The `[[exports]]` entries {#the-exports-section}

An `[[exports]]` entry declares a cargo package which imports the packages and interfaces marked [`#[export]`](../05_language_reference/06_declaration/08_attribute.md#export-attribute).
Available configurations is [here](../05_language_reference/13_integrated_test/02_writing_a_component.md#types-imported-from-veryl).
