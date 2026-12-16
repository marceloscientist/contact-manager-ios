# 📱 Contact Manager iOS

### Modern iOS Development | Clean Architecture Principles | AI-Assisted Engineering

Contact Manager iOS is a native iOS application designed to explore modern
software engineering practices, scalable architecture, and reusable user
interface components.

The project combines Swift development, the Model-View-ViewModel (MVVM)
architectural pattern, local data persistence, and design principles
inspired by Capgemini's Zodiac App Design System.

It also explores AI-assisted software development, using APEX as a
supporting tool throughout the engineering process.

---

## 🎯 Project Overview

The primary goal of Contact Manager iOS is to demonstrate how a
relatively simple application can be structured using professional
software engineering practices.

Rather than focusing exclusively on CRUD operations, the project
emphasizes:

- Separation of concerns
- Maintainable and testable code
- Reusable UI components
- Consistent user experience
- Data persistence abstraction
- Scalable application architecture
- Continuous integration
- AI-assisted development workflows

The application serves as a practical environment for exploring
architectural decisions and modern iOS development techniques.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Swift | Primary programming language |
| Xcode | Development environment |
| MVVM | Presentation architecture |
| Core Data | Local data persistence |
| Repository Pattern | Data access abstraction |
| Mapper Pattern | Data model transformation |
| XCTest | Unit testing |
| Git | Version control |
| GitHub | Source code management |
| GitHub Actions | Continuous integration |
| Zodiac App Design System | UI/UX design reference |
| APEX AI | AI-assisted development |

---

## 🏗️ Software Architecture

The application adopts the Model-View-ViewModel (MVVM) architectural
pattern, complemented by principles of separation of concerns and
dependency management.

The architecture aims to isolate business logic from presentation
and persistence responsibilities.

### Architectural Layers

#### Presentation Layer

Responsible for displaying information and handling user interactions.

Main responsibilities:

- Rendering user interfaces
- Managing presentation state
- Handling user interactions
- Communicating with ViewModels

#### ViewModel Layer

Acts as an intermediary between the user interface and the
application's data operations.

Main responsibilities:

- Preparing data for presentation
- Managing UI state
- Coordinating user actions
- Communicating with repositories

#### Domain Layer

Contains the application's core business models and domain concepts.

Its purpose is to represent business information independently
of persistence-specific implementations.

#### Data Layer

Responsible for managing local persistence and data access.

Main responsibilities:

- Core Data integration
- Repository implementations
- Entity mapping
- Data retrieval and persistence

### Repository Pattern

The Repository Pattern provides an abstraction between the
application's business logic and its persistence mechanism.

This approach helps reduce coupling between ViewModels and
Core Data-specific implementations.

Benefits include:

- Improved testability
- Easier maintenance
- Reduced persistence coupling
- Greater flexibility for future integrations

### Mapper Pattern

Mappers are responsible for converting persistence entities
into domain models and vice versa.

For example:

- `ContactEntity`: Core Data persistence representation
- `Contact`: Domain representation
- `ContactMapper`: Conversion between representations

This separation helps prevent persistence-specific details
from leaking into the domain and presentation layers.

---

## 🎨 Zodiac App Design System

One of the project's distinguishing characteristics is its
connection to the Zodiac App Design System initiative at Capgemini.

Zodiac provides the design reference for exploring consistent,
reusable, and scalable user interfaces.

### Design Principles

The project explores concepts such as:

- Visual consistency
- Reusable interface components
- Component-based UI development
- Consistent spacing and typography
- Maintainable interface patterns
- User experience standardization

### Design System Objectives

The adoption of design system principles aims to reduce
inconsistencies between screens and encourage a more structured
approach to interface development.

It also creates opportunities to explore how design standards
can be translated into native iOS components.

> **Note:** The project references Capgemini's Zodiac App Design
> System. The exact scope of direct component integration versus
> visual guideline adoption should be verified against the
> current implementation.

---

## 🤖 AI-Assisted Software Development

Artificial Intelligence was explored as a supporting capability
during the development process.

The project incorporates experience with APEX, an AI initiative
within Capgemini, to investigate how generative AI can assist
software engineering activities.

### Areas of AI Assistance

AI-assisted workflows were considered for activities such as:

#### Requirements Analysis

- Understanding functional requirements
- Breaking down implementation tasks
- Identifying technical considerations

#### Architecture and Design

- Evaluating architectural alternatives
- Exploring separation of concerns
- Reviewing implementation approaches

#### Implementation Support

- Supporting Swift development
- Exploring reusable abstractions
- Identifying potential improvements

#### Quality and Documentation

- Reviewing implementation decisions
- Supporting test scenario identification
- Improving technical documentation

### Human-Centered Engineering

AI is treated as a development assistant rather than
an autonomous decision-maker.

Architectural decisions, implementation validation,
and technical responsibility remain with the developer.

The objective is to combine AI-assisted productivity
with sound engineering judgment.

---

## 💾 Data Persistence

The project uses Core Data as its local persistence technology.

Core Data provides a framework for managing structured
application data within the Apple ecosystem.

The persistence architecture separates storage entities
from domain models through repository and mapping abstractions.

### Persistence Components

| Component | Responsibility |
|-----------|----------------|
| ContactEntity | Persistence representation |
| Contact | Domain model |
| ContactMapper | Model conversion |
| ContactRepository | Data access abstraction |

This structure supports future architectural evolution,
including the possibility of introducing remote data sources.

---

## 🧪 Testing Strategy

The project considers automated testing an important part
of maintainable software development.

XCTest is the native testing framework selected for
the application's testing strategy.

### Testing Areas

The architecture is designed to facilitate tests for:

- Domain model behavior
- Data mapping
- Repository operations
- ViewModel logic
- Data transformation

Repository abstractions can also support mock implementations,
allowing ViewModels to be tested independently of Core Data.

> Test coverage and currently implemented test suites
> should be verified in the repository.

---

## 🔄 Continuous Integration

GitHub Actions is used as the project's continuous
integration solution.

The CI configuration is maintained in:

`.github/workflows/ci.yml`

The purpose of continuous integration is to support
consistent validation of changes throughout development.

Potential validation stages include:

1. Source code checkout
2. Environment configuration
3. Dependency resolution
4. Application build
5. Automated test execution

The exact pipeline stages depend on the current
GitHub Actions workflow configuration.

---

## 🌿 Git Workflow

The project follows a branch-based development strategy
inspired by Git Flow.

### Main Branches

| Branch | Purpose |
|--------|---------|
| main | Stable application code |
| develop | Integration of ongoing development |
| feature/* | Isolated feature development |

### Development Process

1. Create a feature branch from `develop`.
2. Implement the required changes.
3. Commit changes with descriptive messages.
4. Open a Pull Request targeting `develop`.
5. Review and validate the implementation.
6. Merge approved changes.
7. Promote stable changes to `main` when appropriate.

This workflow encourages traceability and controlled
integration of new features.

---

## 🚀 Getting Started

### Prerequisites

Before running the project, ensure that you have:

- macOS
- Xcode
- An iOS Simulator or compatible physical device
- Git

### Clone the Repository

```bash
git clone https://github.com/marceloscientist/contact-manager-ios.git
```

Navigate to the project directory:

```bash
cd contact-manager-ios
```

### Open in Xcode

Open the project's `.xcodeproj` or `.xcworkspace`
file, depending on the repository configuration.

### Build and Run

1. Select the appropriate application scheme.
2. Choose an available iOS Simulator.
3. Build the application using `Cmd + B`.
4. Run the application using `Cmd + R`.

### Run Tests

If automated tests are configured:

1. Open the project in Xcode.
2. Select the appropriate test scheme.
3. Execute tests using `Cmd + U`.

---

## 📈 Future Improvements

Potential areas for future exploration include:

- Remote API integration
- Contact synchronization
- Enhanced search and filtering
- Expanded automated test coverage
- Additional reusable UI components
- Improved accessibility
- Enhanced error handling
- Offline-first synchronization strategies
- Further design system integration

These items represent possible improvements rather than
confirmed implementation commitments.

---

## 📚 Key Learning Areas

This project provides practical experience with:

- Native iOS application development
- MVVM architecture
- Repository Pattern
- Data mapping
- Core Data persistence
- Design system adoption
- Software maintainability
- Continuous integration
- Git branching strategies
- AI-assisted software engineering

---

## 👨‍💻 Author

**Marcelo de Carvalho Santana**

Software Developer | Software Architecture Enthusiast

GitHub: [@marceloscientist](https://github.com/marceloscientist)

---

## 📄 Disclaimer

This repository is an independent learning and development project.

References to Capgemini's Zodiac App Design System and APEX
are provided to describe the technical and methodological
context explored during development.

This project is not presented as an official Capgemini
product or an officially supported implementation of
its internal tools or design systems.
