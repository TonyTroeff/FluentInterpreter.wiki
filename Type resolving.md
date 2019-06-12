In this page you will learn how to properly resolve types and configure a type resolver for your project.

# Table of contents

- [Configuring default type resolver](#configuring-default-type-resolver)
- [Configuring custom type resolver](#configuring-custom-type-resolver)
- [Type resolving](#type-resolving)

# Configuring default type resolver

To configure a default type resolver for your database you should call the `ConfigureTypeResolver` extension method of the `DbContext` class located in the `FluentInterpreter.PropertiesConfiguration` namespace with no arguments. A pre-made `ITypeResolver` is configured if such exists for the current provider. See the [Versions page](Versions) for more information about the supported providers for your version of FluentInterpreter.

``` C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a default ITypeResolver.
        this.ConfigureTypeResolver();

        // Your configuration logic goes here.
    }
}
```

# Configuring custom type resolver

To develop your own custom type resolver, you have to create a new class and inherit the `ITypeResolver` interface. You may follow this guidances to configure it:

- You have to add a `KeyValuePair<Type, string>` to the `DefinedTypes` for the types that are inferred from usage.
- You have to implement your logic for resolving string types inside the `GetStringType` method, because in many database engines (like SqlServer for example) there are more than one string types depending on those parameters - the maximum length of the string, if it is fixed length, if it is unicode.
- You have to implement your logic for resolving floating point types inside the `GetFloatingPointType` method. That method accepts two additional parameters for the precision and the scale of the number. Depending on the database provider, they may be used for further type fitting.
- If the database engine you use provides a special type for money, then implement that logic inside the `GetMoneyType` method.

```C#
using FluentInterpreter.PropertiesConfiguration.TypesConfiguration

public class MyCustomTypeResolver : ITypeResolver
{
    TypeCollection DefinedTypes { get; } = new TypeCollection
    {
        // { Type, string }, { Type, string }, ...
    };

    string GetStringType(int length = 0, bool isUnicode = true, bool isFixedLength = false)
    {
        string result = // Your logic goes here.

        return result;
    }

    string GetFloatingPointType(int precision = 18, int scale = 0)
    {
        string result = // Your logic goes here.

        return result;
    }

    string GetMoneyType()
    {
        string result = // Your logic goes here.

        return result;
    }
}
```

To configure a custom type resolver for your database you should call the `ConfigureTypeResolver` extension method of the `DbContext` class located in the `FluentInterpreter.PropertiesConfiguration` namespace with an instance of your custom type resolver.

``` C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a default ITypeResolver.
        MyCustomTypeResolver typeResolver = new MyCustomTypeResolver();
        this.ConfigureTypeResolver(typeResolver);

        // Your configuration logic goes here.
    }
}
```

# Type resolving

You have to include the `FluentInterpreter.PropertiesConfiguration` using directive to use the type resolving feature. During the configuration process there are five different ways to resolve types:

1. If a column type can be determined without any additional parameters or logic, the you should cal the `ResolveType` extension method;
2. If a column is a string, then it is recommended to use the `StringType` extension method;
3. If a column is a floating point number, then it is recommended to use the `FloatingPointType` extension method;
4. If a column stores information about money, then you'd better use the `MoneyType` extension method;
5. If a column has any custom type that cannot be resolved using the type resolver, then you can configure it with the `CustomType` extension method.

Here is an example.

```C#
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
    public float Height { get; set; }
    public decimal Amount { get; set; }
    public CustomType CustomProperty { get; set; }
}

class PersonConfiguration : IEntityTypeConfiguration<Person>
{
    public void Configure(EntityTypeBuilder<Person> builder)
    {
        builder.Property(p => p.Age).ResolveType();
        builder.Property(p => p.Name).StringType(length: 150, isUnicode: true, isFixedLength: false);
        builder.Property(p => p.Height).FloatingPointType(precision: 6, scale: 3);
        builder.Property(p => p.Amount).MoneyType();
        builder.Property(p => p.CustomProperty).CustomType("MyCustomTypeThatCannotBeResolved");
    }
}
```
