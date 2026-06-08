# Kotlin Code Templating Repositories Analysis

This document provides an analysis of the Kotlin code templating repositories found in this project.

## Overview

The project contains three main repositories for Kotlin code templating:

1. **gap-library-template**: Template for creating shared Kotlin libraries
2. **gap-template**: Template for creating Kotlin microservices/applications
3. **pidp-workflows**: Reusable GitHub workflows for Kotlin applications

## 1. gap-library-template

A template repository for creating shared libraries for GAP (Group API Platform) services.

### Purpose
- Creating reusable libraries that can be shared across GAP services
- Standardizing library development practices
- Simplifying dependency management

### Key Features
- Gradle setup for library projects with Java 21
- Standard project structure
- Publishing configuration to Artifactory
- PIDP workflow integration for CI/CD
- Documentation templates
- Semantic versioning implementation

### Structure
```
├── build.gradle.kts        # Gradle build configuration
├── settings.gradle.kts     # Gradle settings
├── gradle.properties       # Gradle properties
├── pidp.yaml               # PIDP configuration for library
├── version.properties      # Semantic versioning configuration
├── src/                    # Source code
│   ├── main/               # Main source code
│   │   └── kotlin/         # Kotlin source files (au.com.pexa.gap.library)
│   └── test/               # Test source code
```

### Notable Components
- **VersionInfo.kt**: Provides version information and compatibility checking
- **VersionCompatibility.kt**: Handles semantic versioning compatibility rules
- **SampleLibrary.kt**: Example library implementation

## 2. gap-template

A template repository for deploying containerized Kotlin applications to AWS EKS.

### Purpose
- Creating standardized microservices/applications
- Deploying containers to AWS EKS
- Ensuring consistent application structure

### Key Features
- Spring Boot application structure
- API endpoints and exception handling
- Docker containerization
- Terraform and Helm integration
- GitHub Actions workflows

### Structure
```
├── build.gradle.kts        # Gradle build configuration
├── settings.gradle.kts     # Gradle settings
├── Dockerfile              # Container definition
├── docker-compose.yml      # Local development setup
├── pidp.yaml               # PIDP configuration
├── src/                    # Source code
│   ├── main/               # Main source code
│   │   ├── kotlin/         # Kotlin source files (io.pexa.helloworldapi)
│   │   └── resources/      # Configuration files
│   ├── test/               # Unit tests
│   └── testIntegration/    # Integration tests
```

### Notable Components
- **Application.kt**: Main application entry point
- **HelloWorldDelegateImpl.kt**: Example API implementation
- **GlobalExceptionHandler.kt**: Centralized exception handling
- **WebConfig.kt**: Web configuration

## 3. pidp-workflows

Reusable GitHub workflows for PEXA applications deployed to EKS.

### Purpose
- Standardizing CI/CD processes
- Automating build, test, and deployment
- Managing dependencies

### Key Workflows
1. **Build Kotlin Application**
   - IaC Scanning via Bridgecrew
   - Build the application with tests
   - Static Code Analysis via SonarQube
   - Build multi-architecture container images
   - Scan for vulnerabilities
   - Push images to ECR

2. **Build JVM Library Gradle**
   - IaC Scanning via Bridgecrew
   - Build and test the library
   - Static Code Analysis via SonarQube
   - Generate dependency graph
   - Publish artifacts to Artifactory
   - Create GitHub release

3. **Dependabot AutoMerge**
   - Automates dependency updates
   - Labels PRs based on update type (patch, minor, major)
   - Enables auto-merge for safe updates
   - Requires manual review for major updates

## Key Differences

| Feature | gap-library-template | gap-template |
|---------|----------------------|--------------|
| Purpose | Shared libraries/modules | Standalone applications |
| Package Structure | au.com.pexa.gap.library.* | io.pexa.helloworldapi.* |
| Deployment | Maven artifacts to Artifactory | Containers to AWS EKS |
| Focus | Code reusability and versioning | API endpoints and services |
| Testing | Unit tests | Unit and integration tests |

## Integration

These templates work together to provide a comprehensive development ecosystem:

1. Libraries created with **gap-library-template** can be published and consumed by applications created with **gap-template**
2. Both templates utilize the CI/CD workflows from **pidp-workflows** for consistent build and deployment processes
3. The standardized structure ensures consistency across different teams and services

## Usage

Each template includes setup instructions in its README.md file, typically involving:
1. Creating a new repository from the template
2. Running a setup script to customize the template
3. Updating configuration files with project-specific information
4. Implementing the required business logic
