# Overview

## Motivation

Building (RESTful) APIs in Java Spring Boot requires many of the same components: Controllers, Services, Mappers, Repository interfaces and/or data-access objects (DAOs), data-transfer-objects (DTO), and entity models. The business logic to implement CRUD operations for each domain is similar as well. Thus, many of these components can be abstracted with parameterized dependencies so that implementing them at the concrete level can be done with minimal lines of code. This abstraction is provided by the [components submodule](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components).

Although the [components submodule](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components) greatly improves a developer’s ability to quickly implement Spring Boot components with full CRUD functionality, the developer experience requires implementing and/or extending the interfaces and abstract classes that have been parameterized. This task can be tedious and reduce developer productivity.

To improve the developer experience further by reducing the amount of code necessary to implement CRUD functionality for a domain’s Spring Boot components, the codegen project uses code generation technologies to auto implement the Controller, Service, Mapper, Repository interfaces and/or DAOs and DTOs based on a domain's Entity model. It is the Entity model that typically dictates differences in the business logic, after all.

## Community Considerations

There are concerns about generating APIs based on introspecting database schemas ([ruslantalpa r/java on Reddit](https://www.reddit.com/r/java/comments/1byudbf/comment/kym3ob1/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)), which is related to how this project introspects Entity models to generate code for Spring Boot components. Indeed, this coupling is an anti-pattern to the DTO pattern and could expose sensitive attributes.

These concerns are addressed with plans to support generating DTO objects based on the Entity model in ways that can exclude sensitive properties. There will also be support for providing DTO objects to the code generator thereby giving full granular control to the developer. Please see [Next-Steps](#dto) for more information.

# Development

## Architecture

### Abstracted Components

As discussed in the [Motivation](#Motivation) section of this document, components have been abstracted to make implementing domain-driven APIs with Spring Boot easy with minimal amounts of new code.

In the [Codegen](https://github.com/BillyBolton/springharvest/tree/main/projects/core/codegen) submodule of this project, we take the level of abstraction even further by automatically generating the "minimal new code" that is required to implement at the concrete level of a specific domain. The abstracted components that are referenced for this generation are under the `/projects/core/components/.` submodule.

### Annotation


### Annotation Processing

# Usage

## 1. Setup

Complete the [Setup](https://github.com/BillyBolton/springharvest/wiki/Setup) guide.

## 2. Consume

Ingest the `dev.springharvest.codegen` dependency with the desired version into your preferred build tool.

**Maven**
```xml
<dependency>
  <groupId>dev.springharvest</groupId>
  <artifactId>codegen</artifactId>
  <version>${version}</version>
</dependency>
```
**Gradle**
```groovy
compileOnly "dev.springharvest:codegen:${version}"
annotationProcessor "dev.springharvest:codegen:${version}"
testAnnotationProcessor "dev.springharvest:codegen:${version}"
compileOnly files("$buildDir/generated/sources/annotationProcessor/java/main")
annotationProcessor files("$buildDir/generated/sources/annotationProcessor/java/main")
```

## 3. Annotate

Annotate a domain's Entity model with the `@Harvest` annotation and set the applicable values for `domainContextPath`, `domainNameSingular`, `domainNamePlural`, and `parentDomainName`.

See [Development](#development) documentation for more information.

### Constraints

The Entity being annotated with `@Harvest` must already have the `@Entity` annotation.

## 4. Clean & Build

## Example

The [books-catalogue-codegen](https://github.com/BillyBolton/springharvest/blob/main/projects/examples/books-catalogue-codegen/src/main/java/dev/springharvest/library/codegen/domains/authors/author/models/entities/AuthorEntity.java#L28) example can be referenced to view how the annotation is used.

Please note that since this example is a nested submodule for the project repository, its `build.gradle` file consumes adjacent submodules in the project as opposed to consuming the dependencies from GitHub. As such, the `build.gradle` configuration shown in this example may need changes to be used in your own project. Please reference the [Setup](https://github.com/BillyBolton/springharvest/wiki/Setup) guide for more information.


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