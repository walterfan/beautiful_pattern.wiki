# Basic patterns
微服务架构是一种应用架构类型，其中应用会开发为一系列服务。它提供了独立开发、部署和维护微服务架构图和服务的框架。

## Database per Microservice

## Event Sourcing

## CQRS

## Saga

## BFF

面向前端的后端

## API Gateway

## Strangler
Strangler 模式意味着通过使用新的微服务逐步替换特定功能，将单体应用程序增量地迁移到微服务架构。此外，新功能只在微服务中添加，而不再添加到遗留的单体应用中。然后配置一个 Facade （API 网关）来路由遗留单体应用和微服务间的请求。当某个功能从单体应用迁移到微服务，Facade 就会拦截客户端请求并路由到新的微服务。一旦迁移了所有的功能，遗留单体应用程序就会被“扼杀（Strangler）”，即退役。

## Circuit Breaker


## Externalize configuration

# Dependencies management
## Dependencies
* required
* optional
* hard
* soft
* internal
* external

## Principles
* Avoid Cyclic dependency in Microservices

A circular dependency is defined as a relationship between two or more application modules that are codependent. 
Circular dependencies in a microservices-based application can hurt the ability of services to scale or independently deploy, as well as violate the Circular Dependencies Principle

# Best Practices

1. Domain Driven Design
2. Database per Microservice
3. Micro Frontends
4. Continuous Delivery
5. Observability
6. Unified Tech Stack
7. Asynchronous Communication
8. Microservice First
9. Infrastructure over Libraries
10. Organizational Considerations

# Reference
* [Microservice Architecture and its 10 Most Important Design Patterns](https://towardsdatascience.com/microservice-architecture-and-its-10-most-important-design-patterns-824952d7fa41)
* [Effective Microservices: 10 Best Practices](https://towardsdatascience.com/effective-microservices-10-best-practices-c6e4ba0c6ee2)
