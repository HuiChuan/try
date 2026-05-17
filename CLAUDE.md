# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

This is a multi-module Maven project demonstrating a layered Java architecture with the following modules:

- **try-web**: Web layer (Spring MVC) - handles HTTP requests and responses
- **try-service**: Service layer - contains business logic interfaces
- **try-domain**: Domain layer - DTOs, VOs, BOs, enums, and constants
- **try-dao**: Data Access layer - MyBatis mappers and entity classes
- **try-worker**: Worker layer - background task processing with thread pools
- **try-manager**: Manager layer - common business logic and cross-cutting concerns
- **try-common**: Common utilities - shared helper classes and tools
- **try-rpc**: RPC layer - Dubbo service interfaces

## Key Technologies

- **Spring Framework 4.3.26.RELEASE** - Core dependency injection and web framework
- **MyBatis 3.4.1** - ORM framework for database operations
- **Apache Dubbo 2.7.3** - RPC framework for service communication
- **C3P0 0.9.1.2** - Database connection pooling
- **Redis (Jedis 2.5.0)** - Caching support
- **Lombok 1.18.4** - Code generation boilerplate reduction
- **TestNG 6.11** - Testing framework

## Build and Development Commands

### Maven Commands
```bash
# Build all modules
mvn clean compile

# Build WAR package for web module
cd try-web && mvn clean package

# Run tests
mvn test

# Skip tests during build
mvn clean install -DskipTests

# Build with specific profile (test, yfb, online)
mvn clean package -Ptest
```

### Module Dependencies
The project follows a strict dependency hierarchy:
- Web → Service, Domain, Worker
- Service → Domain
- Domain → DAO
- Manager → Common utilities
- RPC module is consumed by Service layer

## Spring Configuration

Spring configuration is modularized in `try-web/src/main/resources/spring/`:
- `spring-config-service.xml` - Service bean definitions
- `spring-config-datasource.xml` - Database and MyBatis configuration
- `spring-config-worker.xml` - Worker thread pool configuration
- `spring-config-provider.xml` - Dubbo provider configuration
- `spring-config-consumer.xml` - Dubbo consumer configuration
- `spring-config-cache.xml` - Cache strategy configuration

### Cache Strategy Implementation
The project supports two cache strategies:
1. **DefaultCacheStrategy**: In-memory HashMap-based caching
2. **RedisCacheStrategy**: Redis-based caching with serialization

Cache strategy is selected through Spring configuration and can be switched via `CacheStrategy` interface implementation.

### Worker Pattern
Background tasks use a thread pool pattern in the worker layer:
- `GatherWorker` manages a ThreadPoolExecutor for batch processing
- Tasks are queued with `BlockingDeque<Runnable>`
- Worker tracks running state with `AtomicBoolean`
- Configuration is loaded from `common.properties`

## Database Configuration

Database settings are in `try-web/src/main/resources/properties/db.properties`. The project uses:
- MySQL connector 5.1.38
- C3P0 connection pooling
- MyBatis with XML mapper configuration

## Development Notes

- All modules use Java 1.7/1.8 compatibility
- Controllers return either ModelAndView for JSP views or @ResponseBody for JSON
- Service interfaces are in try-service, implementations should follow the naming convention `*ServiceImpl`
- RPC interfaces are defined in try-rpc, consumed in service implementations
- Domain objects follow DTO/VO/BO pattern for separation of concerns
- Workers use thread pools for concurrent processing with proper shutdown handling