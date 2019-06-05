# Documentation

## Summary

The [FluentInterpreter NuGet package](https://www.nuget.org/packages/FluentInterpreter/) provides:

1. Naming conventions for tables, columns and constraints;
2. Type resolving functionality with some pre-made type resolvers (see which are the supported providers for the version you use in the Versions page);
3. Options for customizing both the name conventions and the type resolvers. Examples are shown in every page.

## Prerequisites

To use the FluentInterpreter you have to install the NuGet package in the project (or projects) where your configuration logic is located.

To configure a type resolver for your database you should call the `ConfigureTypeResolver` extension method of the `DbContext` class located in the `FluentInterpreter.PropertiesConfiguration` namespace. You can pass to that method your own custom implementation of the `ITypeResolver` interface. Otherwise a default one is assigned if such exists for the current provider.

    public class MyDbContext : DbContext
    {
        // Your DbSets go here.

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            // Here (before applying any configurations) you should configure a default or a custom ITypeResolver.
            this.ConfigureTypeResolver();
            // this.ConfigureTypeResolver(new MyCustomTypeResolver());

            // Your configration logic goes here.
        }
    }
