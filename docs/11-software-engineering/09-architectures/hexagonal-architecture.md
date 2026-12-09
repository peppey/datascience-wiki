# Hexagonal Architecture (Ports and Adapters)

Hexagonal Architecture, also known as Ports and Adapters Architecture, is a software design pattern that isolates an application's core logic from external systems and technologies.

Its main goal is to make applications independent of external dependencies such as databases, APIs, user interfaces, frameworks, and infrastructure.

The architecture was introduced by Alistair Cockburn in 2005. It is based on the idea that an application should interact with the outside world through well-defined interfaces called ports, which are connected to external systems through adapters.

The term "hexagonal" refers to the visual representation of the architecture. The hexagon itself does not have any specific technical meaning or imply exactly six components.

## TL;DR

- **Core principle:** Isolate application logic from external systems.
- **Ports:** Define interfaces through which the application communicates with the outside world.
- **Adapters:** Implement these interfaces to connect the application to specific technologies.
- **Dependency Inversion:** The application core defines the interfaces; external components implement them.
- **Testability:** External dependencies can easily be replaced with mocks or alternative implementations.
- **Flexibility:** Databases, APIs, frameworks, and other technologies can be exchanged without changing the core application logic.
- **Main trade-off:** Additional interfaces and abstractions introduce complexity, especially in small applications.

## Core Concepts

### The Hexagon

Hexagonal Architecture separates an application into two main areas:

- **Inside:** The application core, containing business logic and application-specific behavior.
- **Outside:** External systems and technologies that interact with the application.

The application core does not directly depend on external technologies. Instead, communication happens through ports and adapters.

```text
              External Systems
                     |
             +-------+-------+
             |               |
          Adapter          Adapter
             |               |
             v               v
        +-------------------------+
        |                         |
        |     Application Core    |
        |                         |
        |      +----------+       |
        |      |  Ports   |       |
        |      +----------+       |
        |                         |
        +-------------------------+
             ^               ^
             |               |
          Adapter          Adapter
             |               |
          Database       External API
```

The application core remains independent of the technologies used to communicate with it.

The hexagon is simply a way of visualizing that the application can have multiple ports on different sides.

### Ports

Ports are interfaces that define how the application communicates with external components.

They describe what the application needs or what functionality it exposes, without specifying how the communication is implemented.

There are two main types of ports:

**Inbound Ports (Driving Ports)**

Inbound ports define how external actors interact with the application.

They represent functionality that the application exposes to the outside world.

Examples:
- REST API endpoints
- CLI commands
- User interface interactions
- Scheduled jobs
- Message consumers

An inbound port might define a use case such as:

```python
from typing import Protocol

class PredictRiskPort(Protocol):
    def execute(self, company_data: dict) -> float:
        ...
```

The interface defines what the application can do without specifying whether it is called through HTTP, a command-line interface, or another mechanism.

**Outbound Ports (Driven Ports)**

Outbound ports define dependencies that the application needs from external systems.

They describe what the application expects from its environment.

Examples:
- Database repositories
- ML model inference
- External APIs
- File storage
- Message brokers

For example:

```python
from typing import Protocol

class RiskModelPort(Protocol):
    def predict(self, features: list[float]) -> float:
        ...
```

The application defines the interface, while an external component provides the implementation.

### Adapters

Adapters connect the application core to external systems by implementing or using the corresponding ports.

They translate between the application's internal data structures and external formats or protocols.

There are two main types:

**Inbound Adapters (Driving Adapters)**

Inbound adapters invoke the application through inbound ports.

Examples:
- FastAPI controllers
- Flask routes
- CLI interfaces
- Message consumers
- GUI components

Example:

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/predict")
def predict(data: dict):
    return {
        "risk": predict_risk_use_case.execute(data)
    }
```

The FastAPI endpoint translates an HTTP request into an application use case call.

The application core does not need to know that FastAPI is being used.

**Outbound Adapters (Driven Adapters)**

Outbound adapters implement the interfaces defined by the application core.

Examples:
- PostgreSQL repositories
- SQLAlchemy implementations
- Scikit-learn models
- PyTorch inference services
- Cloud storage clients
- External REST API clients

Example:

```python
import joblib

class SklearnRiskModel:
    def __init__(self, model_path: str):
        self.model = joblib.load(model_path)

    def predict(self, features: list[float]) -> float:
        probability = self.model.predict_proba(
            [features]
        )[0, 1]

        return float(probability)
```

This adapter implements the `RiskModelPort` interface using a concrete scikit-learn model.

The application core only interacts with the port and remains independent of scikit-learn.

## Driving and Driven Architecture

An important distinction in Hexagonal Architecture is the difference between driving and driven components.

| Component | Direction | Responsibility |
|---|---|---|
| Driving Adapter | Outside → Inside | Initiates application functionality |
| Inbound Port | Outside → Inside | Defines exposed application functionality |
| Outbound Port | Inside → Outside | Defines required external functionality |
| Driven Adapter | Inside → Outside | Implements external dependencies |

A useful way to remember the distinction:

- **Driving components** initiate interactions with the application.
- **Driven components** are called by the application.

For example, when a user sends an HTTP request:
1. A FastAPI endpoint receives the request.
2. The inbound adapter calls an application use case.
3. The use case executes the business logic.
4. The use case calls an outbound port if external functionality is required.
5. A concrete adapter communicates with the database or ML model.

## Dependency Inversion

Hexagonal Architecture relies on the Dependency Inversion Principle (DIP), one of the SOLID principles.

The key idea is that high-level application logic should not depend directly on low-level infrastructure implementations.

Instead, both should depend on abstractions.

Consider an application that directly loads a machine learning model:

```python
class PredictRisk:
    def __init__(self):
        self.model = joblib.load("model.pkl")

    def execute(self, features):
        return self.model.predict_proba([features])[0, 1]
```

This implementation tightly couples the application logic to:
- scikit-learn
- joblib
- A specific model file
- A specific model-loading mechanism

A better approach is to define an outbound port:

```python
from typing import Protocol

class RiskModelPort(Protocol):
    def predict(self, features: list[float]) -> float:
        ...

class PredictRisk:
    def __init__(self, model: RiskModelPort):
        self.model = model

    def execute(self, features):
        return self.model.predict(features)
```

Now the application depends on an abstraction rather than a concrete implementation.

The infrastructure layer provides the implementation:

```python
class SklearnRiskModel:
    def __init__(self, model_path):
        self.model = joblib.load(model_path)

    def predict(self, features):
        return float(
            self.model.predict_proba([features])[0, 1]
        )
```

The resulting dependency structure looks like this:

```text
         Application Core
                |
                v
          RiskModelPort
                ^
                |
         SklearnRiskModel
         (Infrastructure)
```

The application defines what it needs. Infrastructure determines how that requirement is fulfilled.

## Practical Project Structure

A typical Python implementation might use the following structure:

```text
project/
│
├── application/
│   ├── ports/
│   │   ├── inbound/
│   │   │   └── predict_risk.py
│   │   └── outbound/
│   │       ├── risk_model.py
│   │       └── risk_repository.py
│   │
│   └── services/
│       └── predict_risk_service.py
│
├── domain/
│   ├── entities/
│   │   └── accident_risk.py
│   └── services/
│       └── risk_rules.py
│
├── adapters/
│   ├── inbound/
│   │   ├── api/
│   │   │   └── routes.py
│   │   └── cli/
│   │       └── commands.py
│   │
│   └── outbound/
│       ├── ml/
│       │   └── sklearn_model.py
│       └── persistence/
│           └── postgres_repository.py
│
├── infrastructure/
│   ├── database.py
│   └── config.py
│
├── main.py
└── tests/
    ├── test_domain.py
    └── test_application.py
```

This structure is illustrative rather than mandatory.

The important point is that ports belong to the application core, while adapters provide the concrete implementations or entry points.

Some projects place domain and application logic in a single core package. Others distinguish them more explicitly.

## Dependency Injection and Composition Root

Dependency Injection (DI) is commonly used to connect ports with their adapters.

The application core defines its dependencies but does not instantiate the concrete implementations itself.

Instead, these are provided externally.

Example:

```python
# Application setup / composition root

model = SklearnRiskModel("model.pkl")

predict_risk_use_case = PredictRisk(
    model=model
)
```

The composition root is responsible for assembling the application and connecting the required adapters to their ports.

This makes it possible to use different implementations in production, testing, or development environments.

For example:

```python
# Production
model = SklearnRiskModel("model.pkl")

# Testing
model = MockRiskModel()

# Alternative deployment
model = RemoteInferenceAdapter(
    endpoint="http://model-service/predict"
)
```

The application logic remains unchanged.

## Hexagonal Architecture in Data Science and ML Engineering

Hexagonal Architecture is particularly useful when machine learning experiments evolve into production applications.

ML systems often involve several external dependencies:
- Model artifacts and model registries
- Feature stores
- Databases
- Object storage
- Inference endpoints
- External APIs
- Monitoring systems

Without clear architectural boundaries, these dependencies can become tightly coupled to business logic.

Consider an accident risk prediction service.

The application should:
1. Receive company data.
2. Validate and process the input.
3. Generate a prediction.
4. Apply domain-specific business rules.
5. Persist the prediction.
6. Return the result.

A possible architecture:

```text
             Driving Adapters
                    |
          +---------+---------+
          |                   |
       FastAPI              CLI
          |                   |
          +---------+---------+
                    |
                    v
          +-------------------+
          |                   |
          |  Application Core |
          |                   |
          |  PredictRisk      |
          |                   |
          +-------------------+
                    |
              Outbound Ports
                    |
          +---------+---------+
          |         |         |
          v         v         v
        ML Model  Database  Storage
          |         |         |
          v         v         v
       sklearn   PostgreSQL  S3
```

The application core does not need to know which API framework, database, or model implementation is being used.

### Replacing ML Models

Suppose a prediction service initially uses a scikit-learn model.

Later, the model is replaced with a PyTorch model or a separately deployed inference service.

Without architectural separation, changing the model implementation might require modifications across multiple parts of the application.

With Hexagonal Architecture, the application depends only on the `RiskModelPort`.

Different adapters can implement the same interface:

```text
                RiskModelPort
                      |
           +----------+----------+
           |          |          |
           v          v          v
        sklearn    PyTorch    Remote API
         Model      Model     Adapter
```

The application can switch between implementations without changing its core logic.

This is especially useful when:
- Models are frequently retrained or replaced.
- Different inference backends need to be supported.
- Models are deployed independently of the application.
- Local inference and remote inference need to coexist.
- The same business logic is used across multiple interfaces.

### Testing

One of the biggest advantages of Hexagonal Architecture is that external dependencies can be replaced with test doubles.

For example, an application use case can be tested using a mock ML model:

```python
class MockRiskModel:
    def predict(self, features):
        return 0.85

def test_predict_risk():
    use_case = PredictRisk(
        model=MockRiskModel()
    )

    result = use_case.execute([1.0, 2.0, 3.0])

    assert result == 0.85
```

The test does not require:
- A running database
- A loaded ML model
- An API server
- External services

This allows application behavior to be tested independently of infrastructure.

## Advantages and Disadvantages

### Advantages

- **Testability:** External dependencies can easily be mocked or replaced.
- **Flexibility:** Databases, frameworks, and ML implementations can be exchanged.
- **Maintainability:** Changes in infrastructure have limited impact on the application core.
- **Separation of concerns:** Business logic and technical implementation are clearly separated.
- **Multiple interfaces:** The same application core can be accessed through REST APIs, CLI tools, or message consumers.
- **Technology independence:** The core application is not tied to a specific framework or vendor.
- **Reusability:** Application logic can be reused across different delivery mechanisms.

### Disadvantages

- **Architectural overhead:** Ports and adapters introduce additional interfaces and classes.
- **Initial complexity:** Developers need to understand the dependency direction and architectural boundaries.
- **Boilerplate code:** Simple operations can require multiple layers of translation.
- **Overengineering:** Small scripts and simple CRUD applications may not benefit from this architecture.
- **Interface maintenance:** Changes to application requirements may require updates to ports and their adapters.

Hexagonal Architecture is not automatically the best choice for every application. Its benefits become more apparent as the number of external integrations, application interfaces, and changing infrastructure requirements increases.

## Hexagonal Architecture vs. Related Architectures

Hexagonal Architecture shares several principles with other architectural approaches, especially Clean Architecture and Onion Architecture.

| Architecture | Main Focus | Key Principle |
|---|---|---|
| Layered Architecture | Separation into technical layers | Each layer has a distinct responsibility |
| Hexagonal Architecture | Isolation from external systems | Ports and Adapters |
| Onion Architecture | Domain-centered organization | Dependencies point inward |
| Clean Architecture | Separation of business rules from implementation details | Dependency Rule |
| Microservices Architecture | Distribution across independent services | Independent deployment |

### Hexagonal Architecture vs. Clean Architecture

Both architectures aim to isolate application logic from infrastructure and external technologies.

The main difference is how they describe and organize the architecture:

- Hexagonal Architecture focuses on ports and adapters as the boundaries between the application and its environment.
- Clean Architecture defines more explicit layers, including Entities, Use Cases, Interface Adapters, and Frameworks & Drivers.

Hexagonal Architecture emphasizes the interaction model, while Clean Architecture provides a broader organizational model.

In practice, both approaches can be combined.

### Hexagonal Architecture vs. Onion Architecture

Onion Architecture organizes software into concentric layers with the domain model at the center.

Hexagonal Architecture instead visualizes an application core surrounded by ports and adapters.

Both approaches:
- Keep business logic independent of infrastructure.
- Use dependency inversion.
- Support independent testing.
- Allow external technologies to be replaced.

The distinction is primarily in the conceptual organization and emphasis.

## Best Practices

- Define ports based on application requirements rather than specific technologies.
- Keep ports inside the application core.
- Implement outbound ports in the adapter or infrastructure layer.
- Keep inbound adapters thin and focused on translating external requests.
- Avoid passing framework-specific objects into the application core.
- Use Dependency Injection to connect ports and adapters.
- Keep the composition root responsible for assembling dependencies.
- Test application logic independently of infrastructure.
- Avoid creating unnecessary abstractions for components that do not need to be replaceable.
- Keep business rules independent of database schemas and API formats.

## Common Mistakes

| Mistake | Why It Is a Problem |
|---|---|
| Defining ports in the infrastructure layer | The application becomes dependent on external implementation details |
| Application core directly importing adapters | Violates the intended dependency direction |
| Putting business logic into API controllers | Couples business behavior to the delivery mechanism |
| Creating an interface for every class | Introduces unnecessary complexity |
| Treating the hexagon as a fixed six-component structure | The number of ports and adapters is not limited |
| Confusing adapters with ports | Ports define contracts; adapters implement or use them |
| Passing ORM or framework objects into the core | External dependencies leak into application logic |

## Further Topics

- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Onion Architecture](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Dependency Inversion Principle](https://en.wikipedia.org/wiki/Dependency_inversion_principle)
- [Alistair Cockburn – Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)

## Summary

Hexagonal Architecture is a software design approach that isolates application logic from external systems through well-defined ports and adapters.

The application core defines the interfaces it exposes and the external capabilities it requires. Adapters connect these interfaces to concrete technologies such as databases, APIs, ML frameworks, and cloud services.

For Data Science and ML Engineering, this architecture is particularly useful when experimental code evolves into production systems with multiple external dependencies.

It allows ML models, databases, APIs, and infrastructure components to change independently while preserving the application's core logic.

The goal is not to introduce as many interfaces as possible, but to establish clear boundaries between application behavior and technical implementation.