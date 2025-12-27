# 🏗 Architecture Overview

This project follows **Clean Architecture (Use-Case Driven / Ports & Adapters)**.

The main goal of this architecture is to **separate business logic from frameworks and external services**, making the application:

- **Scalable** - Easy to grow and add new features
- **Testable** - Business logic can be tested without external dependencies
- **Maintainable** - Clear separation makes code easier to understand and modify
- **Flexible** - Easy to swap implementations (database, cache, auth, etc.)

The system is divided into **four main layers**, where dependencies always point **inward**.

```
┌─────────────────────────────────────┐
│        Presentation Layer           │
│    (Controllers, Guards, Pipes)     │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│        Application Layer            │
│      (Use Cases, DTOs, Ports)       │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│          Domain Layer               │
│  (Entities, Value Objects, Rules)   │
└─────────────────────────────────────┘
                   ▲
                   │
┌──────────────────┴──────────────────┐
│      Infrastructure Layer           │
│  (Database, Cache, External APIs)   │
└─────────────────────────────────────┘
```

---

## 📂 Project Structure

```
src/
├── domain/                      # 🎯 Core Business Logic
│   ├── entities/               # Business entities
│   ├── value-objects/          # Immutable domain values
│   ├── enums/                  # Domain enumerations
│   ├── repositories/           # Repository interfaces (ports)
│   ├── factories/              # Domain object factories
│   └── exceptions/             # Domain-specific exceptions
│
├── application/                 # 💼 Use Cases & Business Operations
│   ├── use-cases/              # Application use cases
│   ├── dtos/                   # Data Transfer Objects
│   ├── ports/                  # Service interfaces (ports)
│   │   ├── cache/              # Cache service interfaces
│   │   ├── email/              # Email service interfaces
│   │   └── events/             # Event dispatcher interfaces
│   └── exceptions/             # Application-specific exceptions
│
├── infrastructure/              # 🔧 Technical Implementation
│   ├── database/
│   │   ├── schemas/            # Database schemas (TypeORM, Prisma, etc.)
│   │   ├── repositories/       # Repository implementations (adapters)
│   │   └── mappers/            # Domain ↔ Database mappers
│   ├── cache/
│   │   └── redis/              # Redis cache implementation
│   ├── auth/
│   │   ├── jwt/                # JWT service implementation
│   │   └── strategies/         # Authentication strategies
│   ├── providers/              # External service implementations
│   ├── config/                 # Configuration files
│   └── modules/                # NestJS module configurations
│
├── presentation/                # 🌐 API Interface
│   ├── controllers/            # HTTP controllers
│   ├── requests/               # Request DTOs & validation
│   ├── responses/              # Response DTOs & transformers
│   ├── guards/                 # Authentication & authorization guards
│   ├── pipes/                  # Validation & transformation pipes
│   ├── decorators/             # Custom decorators
│   ├── interceptors/           # Request/response interceptors
│   └── filters/                # Exception filters
│
├── shared/                      # 🔄 Shared Utilities
│   ├── utils/                  # Common utility functions
│   ├── constants/              # Application constants
│   └── types/                  # Shared TypeScript types
│
└── main.ts                      # Application entry point
```

---

## 🎯 Layer Responsibilities

### 1️⃣ Domain Layer (Core Business Logic)

**The heart of the application** - contains pure business logic with **zero dependencies** on frameworks or external services.

#### Contains:

- **Entities** - Core business objects with identity (User, Product, Order)
- **Value Objects** - Immutable values (Email, Money, Address)
- **Enums** - Domain-specific enumerations (OrderStatus, UserRole)
- **Repository Interfaces** - Contracts for data access (IUserRepository)
- **Domain Factories** - Complex object creation with business rules
- **Domain Exceptions** - Business rule violations

#### Rules:

- ✅ Contains only business logic
- ✅ No framework dependencies
- ✅ Can be tested without any external systems
- ❌ Never imports from other layers

#### Example:

```typescript
// domain/entities/user.entity.ts
export class User {
  constructor(
    private id: string,
    private email: Email, // Value Object
    private role: UserRole // Enum
  ) {}

  changeEmail(newEmail: Email): void {
    // Business rule validation
    this.email = newEmail;
  }
}

// domain/repositories/user.repository.interface.ts
export interface IUserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
}
```

---

### 2️⃣ Application Layer (Use Cases)

**Orchestrates business logic** - defines what the application can do through use cases.

#### Contains:

- **Use Cases** - Application operations (CreateUserUseCase, PlaceOrderUseCase)
- **DTOs** - Data transfer between layers
- **Ports (Interfaces)** - Contracts for external services
  - Cache interfaces
  - Email/Notification interfaces
  - Event dispatcher interfaces
- **Application Exceptions** - Use case failures

#### Rules:

- ✅ Orchestrates domain objects
- ✅ Defines application workflows
- ✅ Depends only on Domain layer
- ❌ No framework-specific code
- ❌ No infrastructure details

#### Example:

```typescript
// application/use-cases/create-user.use-case.ts
export class CreateUserUseCase {
  constructor(
    private userRepository: IUserRepository, // Port
    private emailService: IEmailService // Port
  ) {}

  async execute(dto: CreateUserDto): Promise<UserResponseDto> {
    // 1. Create domain entity
    const user = User.create(dto.email, dto.name);

    // 2. Save using repository
    await this.userRepository.save(user);

    // 3. Send welcome email
    await this.emailService.sendWelcome(user.email);

    return UserMapper.toDto(user);
  }
}
```

---

### 3️⃣ Infrastructure Layer (Technical Implementation)

**Implements technical details** - provides concrete implementations of ports defined in Domain/Application layers.

#### Contains:

- **Database Implementations** - TypeORM, Prisma, MongoDB repositories
- **Schemas** - Database table/collection definitions
- **Mappers** - Convert between domain entities and database models
- **Cache** - Redis, Memcached implementations
- **External Services** - Payment gateways, email services, SMS
- **Auth** - JWT, OAuth, Passport strategies
- **Configuration** - Environment variables, app config

#### Rules:

- ✅ Implements ports (interfaces) from Domain/Application
- ✅ Contains all framework-specific code
- ✅ Can import from Domain and Application
- ❌ Never let infrastructure leak into domain

#### Example:

```typescript
// infrastructure/database/repositories/user.repository.ts
export class TypeOrmUserRepository implements IUserRepository {
  constructor(
    @InjectRepository(UserSchema)
    private userRepo: Repository<UserSchema>
  ) {}

  async findById(id: string): Promise<User | null> {
    const schema = await this.userRepo.findOne({ where: { id } });
    return schema ? UserMapper.toDomain(schema) : null;
  }

  async save(user: User): Promise<void> {
    const schema = UserMapper.toSchema(user);
    await this.userRepo.save(schema);
  }
}
```

---

### 4️⃣ Presentation Layer (API Interface)

**Handles HTTP communication** - translates HTTP requests into application use cases.

#### Contains:

- **Controllers** - Handle HTTP requests/responses
- **Request DTOs** - Input validation with class-validator
- **Response DTOs** - Standardized API responses
- **Guards** - Authentication & authorization
- **Pipes** - Validation & transformation
- **Decorators** - Custom parameter decorators
- **Interceptors** - Logging, transformation, caching
- **Exception Filters** - Error handling & formatting

#### Rules:

- ✅ Only handles HTTP concerns
- ✅ Delegates to Application layer (use cases)
- ✅ Validates and transforms data
- ❌ No business logic here
- ❌ No direct database access

#### Example:

```typescript
// presentation/controllers/user.controller.ts
@Controller("users")
export class UserController {
  constructor(private createUserUseCase: CreateUserUseCase) {}

  @Post()
  @UseGuards(AuthGuard)
  async create(@Body() request: CreateUserRequest) {
    return this.createUserUseCase.execute(request);
  }
}
```

---

## 🔁 Dependency Rule

**The most important rule in Clean Architecture:**

Dependencies **ALWAYS** point inward toward the Domain layer:

```
Presentation ───────────┐
                        ▼
Infrastructure ──> Application ──> Domain
```

- **Domain** depends on **nothing** (pure business logic)
- **Application** depends only on **Domain**
- **Infrastructure** depends on **Domain & Application** (implements their interfaces)
- **Presentation** depends on **Application** (calls use cases)

### Dependency Inversion Principle

The outer layers depend on **abstractions** (interfaces) defined in inner layers, not on concrete implementations.

```typescript
// ✅ CORRECT: Application depends on Domain interface
export class CreateUserUseCase {
  constructor(private userRepository: IUserRepository) {} // Interface from Domain
}

// ❌ WRONG: Application depends on Infrastructure
export class CreateUserUseCase {
  constructor(private userRepository: TypeOrmUserRepository) {} // Concrete class from Infrastructure
}
```

---

## 🔄 Data Flow Example

Let's trace a request through all layers:

```
1. HTTP Request arrives
   POST /users { "email": "user@example.com", "name": "John" }

   ↓

2. Presentation Layer (Controller)
   - Validates request with pipes
   - Checks authentication with guards
   - Calls use case

   ↓

3. Application Layer (Use Case)
   - Receives DTO
   - Orchestrates business logic
   - Uses domain entities
   - Calls repository interface

   ↓

4. Domain Layer (Entity)
   - Validates business rules
   - Ensures data integrity

   ↓

5. Infrastructure Layer (Repository)
   - Maps domain entity to database schema
   - Saves to database

   ↓

6. Response flows back up
   - Infrastructure returns to Application
   - Application returns DTO to Presentation
   - Presentation formats HTTP response
```

---

## ✅ Benefits

### 🧪 **Testability**

- Test business logic without database, HTTP, or external services
- Mock interfaces easily
- Fast unit tests

```typescript
// Test use case without infrastructure
const mockRepository: IUserRepository = {
  save: jest.fn(),
  findById: jest.fn(),
};
const useCase = new CreateUserUseCase(mockRepository);
```

### 🔧 **Flexibility**

- Switch from TypeORM to Prisma? Only change Infrastructure layer
- Replace Redis with Memcached? Only update cache adapter
- Move from REST to GraphQL? Only modify Presentation layer

### 📈 **Scalability**

- Add features without touching existing code
- Clear boundaries prevent tight coupling
- Easy to onboard new developers

### 🛡 **Maintainability**

- Each layer has a single responsibility
- Easy to locate and fix bugs
- Business logic isolated from technical details

### 🏢 **Industry Standard**

- Used by major companies (Netflix, Amazon, Google)
- Proven pattern for enterprise applications
- Follows SOLID principles

---

## 📋 Checklist for Clean Architecture

Use this checklist when implementing features:

- [ ] Domain entities are framework-agnostic
- [ ] Business rules are in Domain layer
- [ ] Use cases orchestrate business logic
- [ ] Repositories are interfaces in Domain, implementations in Infrastructure
- [ ] Controllers only handle HTTP concerns
- [ ] Dependencies point inward
- [ ] No business logic in Presentation or Infrastructure
- [ ] External services use Ports & Adapters pattern
- [ ] DTOs separate internal and external models
- [ ] Tests can run without database/external services

---

## 🚀 Getting Started

### 1. **Start with Domain**

Define your core entities and business rules first.

### 2. **Define Use Cases**

What can users do with your application?

### 3. **Create Interfaces**

Define repository and service interfaces (ports).

### 4. **Implement Infrastructure**

Build concrete implementations of your ports.

### 5. **Add Presentation**

Create controllers that call your use cases.
