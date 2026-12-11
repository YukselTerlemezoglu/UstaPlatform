
# UstaPlatform — Plugin-Based Pricing and Service Matching System

UstaPlatform is a C# application developed using .NET Framework 4.8 that demonstrates layered software architecture, object-oriented programming, dynamic plugin loading, and rule-based pricing.

The system matches customer service requests with suitable service professionals and dynamically calculates service prices using externally loaded pricing plugins.

## Project Objectives

- Implement a modular and extensible software architecture.
- Match customer requests with suitable service professionals.
- Calculate service prices using configurable pricing rules.
- Load external DLL plugins dynamically through the .NET Reflection API.
- Separate domain models, infrastructure, pricing logic, and application components.

---

## Key Features

### Service Matching

- Customer request management.
- Service professional selection based on workload and rating.
- Work order generation.
- In-memory data repositories.

### Dynamic Pricing Engine

- Runtime discovery of external DLL plugins.
- Interface-based pricing rule implementation.
- Sequential execution of pricing rules.
- Base price and final price calculation.
- Extensible pricing logic without modifying the core pricing engine for each new rule.

### Plugin-Based Architecture

The pricing system uses the `IPricingRule` interface as a shared contract between the core application and external pricing plugins.

Example pricing plugins:

| Plugin | Pricing Adjustment |
|---|---|
| WeekendSurchargeRule.dll | +20% weekend surcharge |
| DistancePlus15Rule.dll | +15% long-distance surcharge |
| LoyaltyDiscountRule.dll | -10% customer loyalty discount |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| C# | Application and business logic |
| .NET Framework 4.8 | Application runtime |
| Reflection API | Dynamic plugin discovery and loading |
| Interfaces | Abstraction and plugin contracts |
| Layered Architecture | Separation of responsibilities |
| In-Memory Repositories | Data management |
| Console Application | Command-line interface |
| Visual Studio | Development environment |

---

## System Architecture

The solution is organized into separate layers to improve modularity, maintainability, and extensibility.

```mermaid
flowchart TD
    A[Customer Request] --> B[Console Application]
    B --> C[Matcher]
    C --> D[In-Memory Repositories]
    C --> E[Work Order]
    E --> F[Pricing Engine]
    G[External DLL Plugins] --> H[Reflection API]
    H --> F
    F --> I[Execute IPricingRule Implementations]
    I --> J[Final Price]
    J --> K[Console Output]
```

---

## Project Structure

```text
UstaPlatform/
├── UstaPlatform.sln
│
├── UstaPlatform.Domain/
│   ├── Usta.cs
│   ├── Citizen.cs
│   ├── Request.cs
│   ├── WorkOrder.cs
│   ├── Route.cs
│   ├── Schedule.cs
│   └── IPricingRule.cs
│
├── UstaPlatform.Infrastructure/
│   └── Repositories.cs
│
├── UstaPlatform.Pricing/
│   └── PricingEngine.cs
│
├── UstaPlatform.App/
│   └── Program.cs
│
└── Plugins/
    ├── WeekendSurchargeRule.dll
    ├── DistancePlus15Rule.dll
    └── LoyaltyDiscountRule.dll
```

### Layer Responsibilities

| Layer | Responsibility |
|---|---|
| Domain | Core entities and pricing rule contracts |
| Infrastructure | In-memory repositories and matching logic |
| Pricing | Plugin loading and pricing calculations |
| App | Application entry point and console interaction |
| Plugins | External pricing rule implementations |

---

## Application Workflow

1. A customer creates a service request.
2. The Matcher selects a suitable service professional based on workload and rating.
3. A work order is generated.
4. The PricingEngine scans the Plugins directory for DLL files.
5. The .NET Reflection API discovers implementations of `IPricingRule`.
6. The discovered pricing rules are executed sequentially.
7. The final price is calculated and displayed in the console.

---

## Getting Started

### Prerequisites

- Windows
- Visual Studio 2022
- .NET Framework 4.8 development tools
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YukselTerlemezoglu/UstaPlatform.git
cd UstaPlatform
```

### 2. Open the Solution

Open `UstaPlatform.sln` in Visual Studio.

### 3. Configure the Startup Project

Set `UstaPlatform.App` as the startup project.

### 4. Verify the Plugins

Ensure that the required pricing plugin DLL files are available in the Plugins directory used by the application.

### 5. Build and Run

Build the solution and press F5 to run the application.

Observe the base price and final price values displayed in the console after the pricing rules are applied.

---

## Technical Focus

This project demonstrates practical experience with:

- C# and object-oriented programming.
- Interface-based software design.
- Separation of concerns.
- Layered software architecture.
- Reflection-based dynamic type discovery.
- Runtime DLL loading.
- Plugin-based system design.
- Business logic implementation.
- Rule-based pricing calculations.
- Extensible and modular software development.

---

## Project Scope and Limitations

The current implementation is a console-based application using in-memory data repositories.

It does not currently include a web API, persistent database, or graphical user interface.

External DLL plugins should only be loaded from trusted sources, as dynamically loaded assemblies may execute code within the application process.

---

## Future Improvements

Potential improvements include:

- Graphical user interface using Windows Forms or WPF.
- Persistent database integration using Entity Framework and SQL Server.
- Improved plugin execution ordering and filtering.
- JSON or XML-based pricing rule configuration.
- Automated testing for matching and pricing logic.

---

## Author

**Yüksel Terlemezoğlu**

Computer Engineering Student at Yozgat Bozok University.

Interested in Artificial Intelligence, Backend Development, and Software Engineering.

- [GitHub](https://github.com/YukselTerlemezoglu)
- [LinkedIn](https://www.linkedin.com/in/yukselt/)
