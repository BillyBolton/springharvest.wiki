# Overview

## Motivation

Building (RESTful) APIs in Java Spring Boot requires many of the same components: Controllers, Services, Mappers, Repository interfaces and/or data-access objects (DAOs), data-transfer-objects (DTO), and entity models. The business logic to implement CRUD operations for each domain is similar as well. Thus, many of these components can be abstracted with parameterized dependencies so that implementing them at the concrete level can be done with minimal lines of code. This abstraction is provided by the [components submodule](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components).

Although the [components submodule](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components) greatly improves a developer’s ability to quickly implement Spring Boot components with full CRUD functionality, the developer experience requires implementing and/or extending the interfaces and abstract classes that have been parameterized. This task can be tedious and reduce developer productivity.

To improve the developer experience further by reducing the amount of code necessary to implement CRUD functionality for a domain’s Spring Boot components, the codegen project uses code generation technologies to auto implement the Controller, Service, Mapper, Repository interfaces and/or DAOs and DTOs based on a domain's Entity model. It is the Entity model that typically dictates differences in the business logic, after all.

## Community Considerations

There are concerns about generating APIs based on introspecting database schemas ([ruslantalpa r/java on Reddit](https://www.reddit.com/r/java/comments/1byudbf/comment/kym3ob1/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)), which is related to how this project introspects Entity models to generate code for Spring Boot components. Indeed, this coupling is an anti-pattern to the DTO pattern and could expose sensitive attributes.

These concerns are addressed with plans to support generating DTO objects based on the Entity model in ways that can exclude sensitive properties. There will also be support for providing DTO objects to the code generator thereby giving full granular control to the developer. Please see [Next-Steps](#dto) for more information.

# Usage

## Examples

### IDE Configuration

<details><summary>
JetBrains IntelliJ
</summary>

Please follow the documentation for <a href=https://www.jetbrains.com/help/idea/annotation-processors-support.html#-rsvyic_13>Configuring an annotation profile</a> in IntelliJ, ensuring that the `Enable annotation processing` setting is enabled.
</details>

<details>
<summary>
Eclipse
</summary>
Please follow the documentation for Eclipse JDT-APT Project <a href=https://eclipse.dev/jdt/apt/index.php>here</a>.
</details>

<details>
<summary>
VSCode
</summary>
Please follow the documentation for <a href=https://devblogs.microsoft.com/java/java-on-visual-studio-code-update-december-2022/#annotation-processing-support-in-gradle>Annotation processing support in Gradle</a> for VSCode.
</details>

### Annotation with Entity

# Development

## Architecture

### Abstracted Components



### Annotation


### Annotation Processing


## Pitfalls

# Next Steps

This codegen project is in alpha and currently under active development to provide additional and more robust features.

As such, the following features below are not yet supported but are planned for future development.

For more information about these and other planned features, please visit the backlog under the [Codegen Project](https://github.com/users/BillyBolton/projects/7) linked to this GitHub repository.

## Nested Annotations

## DTO

- Implement DTO 1:1 based on Entity model
- Ability to exclude attributes in the DTO that are present in the Entity model.

## Business Logic for nested entities

## Criteria Specification Search

## Testing

## GraphQL Support

## IDE Agnostic Annotation Processing

# Resources