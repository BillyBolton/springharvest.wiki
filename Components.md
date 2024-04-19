# Overview

## components-crud

The [components-crud](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components/components-crud) library offers abstracted components for RESTful Spring Boot APIs with CRUD operations.

## components-errors

The [components-errors](https://github.com/BillyBolton/springharvest/tree/main/projects/core/errors) library offers abstracted components to handle errors within a Spring Boot API.

## components-search

The [components-search](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components/components-search) library offers criteria search support for a RESTful Spring Boot API.

## components-shared

The [components-shared](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components/components-shared) library offers various components that are shared amongst all of the [component](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components) libraries.

## components-testing

The [components-testing](https://github.com/BillyBolton/springharvest/tree/main/projects/core/components/components-testing) library offers abstract integration tests that, once extended at the concrete level, provides sufficient coverage with minimal new code. Leveraging Dockerized TestContainers and Liquibase, each test is ran under a refreshed environment of valid entities so that bloating the logic of each test is mitigated.

# Examples

## books-catalogue

The [books-catalogue](https://github.com/BillyBolton/springharvest/tree/main/projects/examples/books-catalogue) submodule is an executable example that uses the libraries above.

### Getting Started

All library-based submodules, including the ones noted above, are non-executable.

Follow the instructions below to execute the example [books-catalogue](https://github.com/BillyBolton/springharvest/tree/main/projects/examples/books-catalogue) application: 

#### 1. Pre-Requisites

Complete the local environment setup steps [here](https://github.com/BillyBolton/springharvest/wiki/CONTRIBUTING#local-environment-setup).

#### 2. Execute

From the root of this repository, execute the following gradle command:

`./gradlew :projects:examples:books-catalogue bootRun -Pspring.profiles.active=postgres,liquibase`