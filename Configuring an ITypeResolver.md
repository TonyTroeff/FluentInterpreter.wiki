# Configuring a type resolver for your database

## In this page

In this page you will see some examples how to properly configure a type resolver for your database.

- [Default type resolver](#default-type-resolver)
- [Custom type resolver](#custom-type-resolver)

## Default type resolver

To configure a default type resolver for your database you should call the `ConfigureTypeResolver` extension method of the `DbContext` class located in the `FluentInterpreter.PropertiesConfiguration` namespace with no arguments. A pre-made `ITypeResolver` is configured if such exists for the current provider. See the [Versions page](Versions)

    public class MyDbContext : DbContext
    {
        // Your DbSets go here.

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            // Here (before applying any configurations) you should configure a default ITypeResolver.
            this.ConfigureTypeResolver();

            // Your configration logic goes here.
        }
    }

## Custom type resolver

To configure a custom type resolver for your database you should call the `ConfigureTypeResolver` extension method of the `DbContext` class located in the `FluentInterpreter.PropertiesConfiguration` namespace with the instance of the implementation of the `ITypeResolver` interface.

    public class MyDbContext : DbContext
    {
        // Your DbSets go here.

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            // Here (before applying any configurations) you should configure a default ITypeResolver.
            MyCustomTypeResolver typeResolver = new MyCustomTypeResolver();
            this.ConfigureTypeResolver(typeResolver);

            // Your configration logic goes here.
        }
    }
