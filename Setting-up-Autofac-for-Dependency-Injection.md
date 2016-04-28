# Adding References
Because I am working with an ASP.NET Web API project, I installed via NuGet two packages:
1. Autofac
2. Autofac.Integration.WebApi

With these packages installed, I was ready to start registering, resolving, and refactoring the code base!

# Registering Types
When implementing a DI container, the two main mechanisms by which the container works is to have a place to register types, as well as resolve abstractions. This section describes the first part.

## Normal Types
There are a few ways to register types with Autofac. I choose to go a code-based approach, as opposed to XML. The benefit here is that I have the compiler to tell me if I screwed something up.

The general pattern is: 

`containerBuilder.RegisterType<ConcreteType>().As<InterfaceConcreteTypeImplements>();`

## Decorators
Because I had previously implemented the [Decorator Pattern](https://en.wikipedia.org/wiki/Decorator_pattern), I needed a way to register this more complex relationship. To do this, I needed two parts:
1. Registering the inner type:

`containerBuilder.RegisterType<ConcreteInnerType>().Named<DecoratorInterface>("someName");`

2. Registering the decorator:

`containerBuilder.RegisterDecorator<DecoratorInterface>(
                (r, inner) => new ConcreteInnerType(inner),
                fromKey: "someName"
                );`

# Resolving
## General DI Lifecycle
## Autofac's Lifetime and Scope Management

# Challenges
## DbContext