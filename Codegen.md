# Overview

## Motivation

Building (RESTful) APIs in Java Spring Boot requires many of the same components: Controllers, Services, Mappers, Repository interfaces and/or data-access objects (DAOs), data-transfer-objects (DTO), and entity models. The business logic to implement CRUD operations for each domain is similar as well. Thus, many of these components can be abstracted with parameterized dependencies so that implementing them at the concrete level can be done with minimal lines of code. This abstraction is provided by the [components submodule](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components).

Although the [components submodule](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components) greatly improves a developer’s ability to quickly implement Spring Boot components with full CRUD functionality, the developer experience requires implementing and/or extending the interfaces and abstract classes that have been parameterized. This task can be tedious and reduce developer productivity.

To improve the developer experience by reducing the amount of code necessary to implement CRUD functionality for a domain’s Spring Boot components, the codegen project uses code generation technologies to auto implement the Controller, Service, Mapper, Repository interfaces and/or DAOs and DTOs based on a domain's Entity model. It is the Entity model that typically dictates differences in the business logic, after all.

## Limitations

This codegen project is in alpha and currently under active development to provide additional and more robust features.

As such, the following features are not yet supported:

* Generating DTO objects

* Attributes that are non-primitive objects (ie. Nested objects in an Entity)

* IDs are only generated UUIDs

* Business logic that 

* GraphQL

* Search using criteria specification search

The roadmap can be viewed under the [Codegen Project](https://github.com/users/BillyBolton/projects/7) linked to this GitHub repository.

Please see [next steps](#next steps) for plans to address these limitations.

As a summary

## Community Context

There are concerns about generating APIs based on introspecting database schemas ([ruslantalpa r/java on Reddit](https://www.reddit.com/r/java/comments/1byudbf/comment/kym3ob1/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)), which is related to how this project introspects Entity models to generate code for Spring Boot components. Indeed, this coupling is an anti-pattern to the DTO pattern and could expose sensitive attributes.

# Architecture

## Abstracted Components

## Annotation

The [codegen](https://github.com/BillyBolton/springharvest/tree/main/projects/core/codegen) submodule generates Spring Boot components for RESTful APIs, with GraphQL support planned in the roadmap. At compile time, the project uses annotation processing with Java Poet to write Java files compile time based on the [components](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components) submodule that 

## Annotation Processing


# Usage

## Examples

## Pitfalls

# Next Steps

## Nested Annotations

## DTO

- Implement DTO 1:1 based on Entity model
- Ability to exclude attributes in the DTO that are present in the Entity model.

## Business Logic for nested entities

## Criteria Specification Search

## Testing

## GraphQL Support