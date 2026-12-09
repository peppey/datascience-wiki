# Clean Architecture

Clean Architecture is a software design philosophy that organizes applications around business rules and use cases rather than frameworks, databases, or external technologies. Its primary goal is to create systems that are maintainable, testable, independent of infrastructure, and adaptable to changing requirements.

The architecture was introduced and popularized by Robert C. Martin (Uncle Bob). It combines ideas from Hexagonal Architecture, Onion Architecture, and other approaches that emphasize separation of concerns and dependency inversion.

## TL;DR

- **Core principle:** Business logic should not depend on external technologies or infrastructure.
- **Dependency Rule:** Dependencies must point inward, toward the application's core.
- **Separation of concerns:** Business rules, application logic, interfaces, and infrastructure are separated.
- **Testability:** Core logic can be tested independently of databases, APIs, or frameworks.
- **Flexibility:** External technologies can be replaced without fundamentally changing the business logic.
- **Main trade-off:** More abstraction and architectural complexity compared to a simple layered application.

## Core Concepts

### The Dependency Rule

The most important principle of Clean Architecture is the Dependency Rule:

> Source code dependencies must point inward, toward higher-level policies.

This means that inner layers must never depend on outer layers.

For example:
- Business logic must not depend on FastAPI, Flask, or Django.
- Domain entities must not depend on database models or ORM frameworks.
- Application use cases must not depend on specific API clients.
- Infrastructure components may depend on interfaces defined by the inner layers.

The direction of dependencies is more important than the physical arrangement of files or folders.

### The Architecture Layers

Clean Architecture is commonly represented as concentric circles. Each circle represents a different level of responsibility.

```text
+--------------------------------------------------+
|              Frameworks & Drivers                |
|                                                  |
|   +------------------------------------------+   |
|   |          Interface Adapters              |   |
|   |                                          |   |
|   |   +----------------------------------+   |   |
|   |   |       Application Layer          |   |   |
|   |   |                                  |   |   |
|   |   |   +--------------------------+   |   |   |
|   |   |   |       Domain Layer       |   |   |   |
|   |   |   |                          |   |   |   |
|   |   |   |   Entities & Business    |   |   |   |
|   |   |   |        Rules              |   |   |   |
|   |   |   +--------------------------+   |   |   |
|   |   +----------------------------------+   |   |
|   +------------------------------------------+   |
+--------------------------------------------------+

        Dependencies point inward
```

#### Domain Layer (Entities)

The innermost layer contains the fundamental business rules and domain concepts.

It represents what the system is fundamentally supposed to do, independently of how it is implemented.

Typical components:
- Domain entities
- Value objects
- Domain rules
- Domain services

Example:

```python
from dataclasses import dataclass

@dataclass
class AccidentRisk:
    probability: float

    def is_high_risk(self) -> bool:
        return self.probability >= 0.7
```

The entity encapsulates a business rule without knowing anything about APIs, databases, or ML frameworks.

#### Application Layer (Use Cases)

The application layer defines what the system does.

It coordinates domain objects and orchestrates application-specific workflows.

Typical responsibilities:
- Executing business use cases
- Coordinating domain entities
- Defining interfaces for external dependencies
- Managing application workflows

Example:

```python
class PredictAccidentRisk:
    def __init__(self, model):
        self.model = model

    def execute(self, company_data):
        probability = self.model.predict(company_data)

        risk = AccidentRisk(
            probability=float(probability)
        )

        return risk.is_high_risk()
```

The use case defines the workflow but does not need to know how the model is loaded, deployed, or accessed.

#### Interface Adapters

This layer translates data between the application and external systems.

It ensures that external formats and technologies do not leak into the inner layers.

Typical components:
- API controllers
- Presenters
- Repository implementations
- Data mappers
- Input and output DTOs

For example, a FastAPI endpoint can translate an HTTP request into an application use case call.

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/predict")
def predict(data: dict):
    result = predict_use_case.execute(data)

    return {"high_risk": result}
```

The API controller acts as an adapter between HTTP and the application layer.

#### Frameworks & Drivers (Infrastructure)

The outermost layer contains concrete technologies and external integrations.

Typical components:
- Databases
- Web frameworks
- ML frameworks
- External APIs
- File systems
- Message brokers
- Cloud services

Examples:
- FastAPI
- PostgreSQL
- SQLAlchemy
- PyTorch
- scikit-learn
- Google Cloud Storage

These technologies implement the interfaces required by the inner layers.

## Dependency Inversion Principle (DIP)

Clean Architecture relies heavily on the Dependency Inversion Principle, one of the SOLID principles.

The principle states:

1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend on details. Details should depend on abstractions.

Consider an application that needs an ML model to generate predictions.

A tightly coupled implementation might look like this:

```python
class PredictAccidentRisk:
    def __init__(self):
        self.model = load_model("model.pkl")

    def execute(self, data):
        return self.model.predict(data)
```

The use case directly depends on a concrete model-loading implementation.

This creates several problems:
- Replacing the model implementation requires modifying the use case.
- Unit testing becomes more difficult.
- Infrastructure concerns are mixed with application logic.

Instead, define an abstraction:

```python
from typing import Protocol

class RiskModel(Protocol):
    def predict(self, data) -> float:
        ...

class PredictAccidentRisk:
    def __init__(self, model: RiskModel):
        self.model = model

    def execute(self, data):
        return self.model.predict(data)
```

Now the application depends on an interface rather than a concrete implementation.

An infrastructure component can implement this interface:

```python
import joblib

class SklearnRiskModel:
    def __init__(self, model_path):
        self.model = joblib.load(model_path)

    def predict(self, data):
        return float(self.model.predict_proba(data)[0, 1])
```

The dependency direction is now inverted:

```text
Application Layer
       |
       v
  RiskModel Interface
       ^
       |
Infrastructure Layer
       |
       v
  SklearnRiskModel
```

The application defines what it needs. Infrastructure provides the implementation.

This makes it possible to replace scikit-learn with PyTorch, a remote inference API, or another implementation without changing the use case.

## Practical Project Structure

A typical Python implementation might use the following structure:

```text
project/
│
├── domain/
│   ├── entities/
│   │   └── accident_risk.py
│   └── services/
│       └── risk_rules.py
│
├── application/
│   ├── interfaces/
│   │   └── risk_model.py
│   └── use_cases/
│       └── predict_risk.py
│
├── adapters/
│   ├── api/
│   │   └── routes.py
│   └── repositories/
│       └── risk_repository.py
│
├── infrastructure/
│   ├── ml/
│   │   └── sklearn_model.py
│   └── database/
│       └── postgres_repository.py
│
├── main.py
└── tests/
    ├── test_domain.py
    └── test_use_cases.py
```

The exact folder structure is not prescribed by Clean Architecture. What matters is that the dependency direction is respected.

For example, the application layer defines the `RiskModel` interface, while the infrastructure layer implements it.

The application should never import `SklearnRiskModel` directly.

## Dependency Injection

Dependency Injection (DI) is a technique commonly used to implement Clean Architecture.

Instead of allowing a component to create its own dependencies, these dependencies are provided from the outside.

Example:

```python
# Composition root / application setup

model = SklearnRiskModel("model.pkl")

predict_use_case = PredictAccidentRisk(
    model=model
)
```

The composition root is responsible for assembling the application and connecting concrete implementations to their abstractions.

This keeps infrastructure initialization separate from business logic.

Dependency Injection can be implemented manually or with a dedicated dependency injection framework.

## Clean Architecture in Data Science and ML Engineering

Clean Architecture is particularly useful when ML systems evolve beyond experimentation and become production applications.

Consider an accident risk prediction service.

The application might need to:
- Receive company data through an API.
- Validate and transform incoming data.
- Generate predictions using an ML model.
- Apply business rules to prediction results.
- Store predictions in a database.
- Return results to an external application.

Without architectural separation, these responsibilities can easily become mixed in a single API endpoint or Python module.

A Clean Architecture approach separates them:

| Component | Responsibility |
|---|---|
| Domain | Defines accident risk rules and business entities |
| Application | Orchestrates prediction use cases |
| Interface Adapters | Handles HTTP requests and response mapping |
| Infrastructure | Loads ML models, connects to databases and external services |

### Example: ML Model Replacement

Suppose a prediction service initially uses a scikit-learn model.

Later, the model is replaced with a PyTorch model or a remotely deployed inference service.

With Clean Architecture, the application layer can continue using the same model interface.

Only the infrastructure implementation needs to change.

```text
             Application
                  |
                  v
              RiskModel
                  |
          +-------+-------+
          |       |       |
          v       v       v
       sklearn  PyTorch  Remote API
        Model    Model    Service
```

This separation is especially useful when:
- ML models are frequently retrained or replaced.
- Different inference backends need to be supported.
- Models are deployed independently of the application.
- Business rules must remain consistent across model versions.
- The system needs extensive automated testing.

### Testing

Clean Architecture makes it easier to test business logic without running the complete infrastructure.

For example, a mock model can be injected into a use case:

```python
class MockRiskModel:
    def predict(self, data):
        return 0.85

def test_predict_accident_risk():
    use_case = PredictAccidentRisk(
        model=MockRiskModel()
    )

    result = use_case.execute({"company_id": 123})

    assert result == 0.85
```

This test does not require:
- A running database
- A loaded ML model
- An API server
- External services

The application logic can be tested independently of infrastructure.

## Clean Architecture vs. Related Architectures

Clean Architecture shares several fundamental principles with other architectural approaches. However, the concepts differ in their emphasis and organization.

| Architecture | Main Focus | Key Principle |
|---|---|---|
| Layered Architecture | Separation into technical layers | Each layer has a distinct responsibility |
| Hexagonal Architecture | Isolation from external systems | Ports and Adapters |
| Onion Architecture | Domain-centered organization | Dependencies point inward |
| Clean Architecture | Separation of business rules from implementation details | Dependency Rule |
| Microservices Architecture | Distribution across independent services | Independent deployment and bounded services |

### Clean Architecture vs. Hexagonal Architecture

Hexagonal Architecture, also known as Ports and Adapters, focuses on isolating an application's core from external systems.

The core defines ports (interfaces), while adapters implement the communication with external technologies.

Clean Architecture generalizes similar ideas into a more explicit layered model, distinguishing entities, use cases, interface adapters, and infrastructure.

Both approaches aim to:
- Isolate business logic.
- Invert dependencies.
- Improve testability.
- Allow infrastructure to be replaced independently.

### Clean Architecture vs. Onion Architecture

Onion Architecture also places the domain model at the center and requires dependencies to point inward.

The main difference is the emphasis:
- Onion Architecture focuses strongly on the domain model and domain services.
- Clean Architecture explicitly distinguishes enterprise business rules from application-specific use cases and interface adapters.

In practice, both approaches are closely related and often lead to similar implementations.

### Clean Architecture vs. Layered Architecture

Traditional Layered Architecture typically organizes applications into presentation, business logic, and data access layers.

However, dependencies often flow from the presentation layer through the business layer toward the database.

Clean Architecture places stricter requirements on dependency direction.

The database and external frameworks are implementation details, not the foundation of the application.

## Advantages and Disadvantages

### Advantages

- **Maintainability:** Changes in infrastructure have limited impact on business logic.
- **Testability:** Core functionality can be tested without external dependencies.
- **Flexibility:** Frameworks, databases, and ML implementations can be replaced.
- **Separation of concerns:** Responsibilities are clearly defined.
- **Scalability of development:** Different components can be developed and maintained independently.
- **Technology independence:** Business logic is not tied to a specific framework or vendor.

### Disadvantages

- **Architectural overhead:** More interfaces, abstractions, and modules need to be maintained.
- **Initial complexity:** The architecture requires a deeper understanding of dependency management.
- **Boilerplate code:** Simple operations can require multiple layers of translation.
- **Overengineering:** Small applications may not benefit from such a strict separation.
- **Learning curve:** Developers need to understand the difference between domain, application, adapters, and infrastructure.

Clean Architecture is not automatically better for every project. For small scripts, prototypes, or straightforward CRUD applications, a simpler architecture may be more appropriate.

## Best Practices

- Keep domain entities independent of frameworks and infrastructure.
- Define interfaces in the layers that need the corresponding functionality.
- Use Dependency Injection to provide concrete implementations.
- Keep use cases focused on a single application responsibility.
- Avoid passing framework-specific objects into the domain layer.
- Separate database models from domain entities when their responsibilities differ.
- Test business rules independently from infrastructure.
- Avoid introducing abstractions without a concrete architectural benefit.
- Keep the composition root responsible for assembling dependencies.

## Common Mistakes

| Mistake | Why It Is a Problem |
|---|---|
| Domain entities importing ORM models | Infrastructure leaks into the domain |
| Use cases directly loading ML models | Application logic becomes coupled to infrastructure |
| Interfaces defined only in the infrastructure layer | Dependency direction may be inverted incorrectly |
| Passing HTTP request objects into domain logic | Framework dependencies leak inward |
| Creating interfaces for every class | Unnecessary abstraction and complexity |
| Treating folder structure as the architecture | Dependency rules matter more than directory names |

## Further Topics

- [Hexagonal Architecture (Ports and Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- [Onion Architecture](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Dependency Inversion Principle](https://en.wikipedia.org/wiki/Dependency_inversion_principle)
- [Domain-Driven Design](https://www.domainlanguage.com/ddd/)
- [Robert C. Martin – The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

## Summary

Clean Architecture is a design approach that separates business rules from implementation details. Its central principle is that dependencies should point inward, keeping the domain and application logic independent of external technologies.

For Data Science and ML Engineering, this separation is particularly valuable when experimental code evolves into production systems. It allows ML models, databases, APIs, and infrastructure components to change independently while preserving the application's core business logic.

The goal is not to introduce as many layers or abstractions as possible, but to establish clear boundaries that make software easier to test, maintain, and evolve.