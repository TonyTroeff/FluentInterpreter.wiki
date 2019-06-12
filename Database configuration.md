In this page you will learn how to properly configure your database tables, columns and constraints.

# Table of contents

- [Configuring tables](#configuring-tables)
  - [Name](#configuring-table-name)
- [Configuring columns](#configuring-columns)
  - [Name](#configuring-column-name)
  - [Type](#configuring-column-type)
  - [Default value](#configuring-default-value-for-a-column)
- [Configuring constraints](#configuring-constraints)
  - [Primary key](#primary-key)
  - [Foreign key](#foreign-key)
    - [One to many](#one-to-many)
    - [Many to one](#many-to-one)
  - [Index](#index)
  - [Unique index](#unique-index)

# Configuring tables

## Configuring table name

You can configure the table name using the `Name` extension method. Visit [this link](Naming&#32;conventions#applying-table-naming-convention) for more information.

# Configuring columns

## Configuring column name

You can configure a column name using the `Name` extension method of the selected property. Visit [this link](Naming&#32;conventions#applying-column-naming-convention) for more information.

## Configuring column types

You can configure a column type using some of the extension methods described in the [Type resolving section](Type&#32;resolving#type-resolving)

## Configuring default value for a column

You can configure a default value for a column using the `Default` extension method of the selected property.

```C#
class Table
{
    public ColumnType Column { get; set; }
}

class TableConfiguration : IEntityTypeConfiguration<Table>
{
    public void Configure(EntityTypeBuilder<Table> builder)
    {
        object defaultValue = // Some value
        builder.Property(p => p.Column).Default(defaultValue);
    }
}
```

# Configuring constraints

For all of the following configurations you have to include the `FluentInterpreter.DatabaseConfiguration` using directive. There is also an option to use a `string[]` with the properties' names that construct the constraint, but it's most recommended to use a lambda expression.

## Primary key

You can configure a primary key using the `PrimaryKey` extension method and passing as an argument the properties (or property) that construct the primary key constraint.

```C#
class Table
{
    public ColumnType FirstPrimaryKeyProperty { get; set; }
    public ColumnType SecondPrimaryKeyProperty { get; set; }
}

class TableConfiguration : IEntityTypeConfiguration<Table>
{
    public void Configure(EntityTypeBuilder<Table> builder)
    {
        builder.PrimaryKey(p => new { FirstPrimaryKeyProperty, SecondPrimaryKeyProperty });
    }
}
```

## Foreign key

You can configure a foreign key in two ways: using the `OneToMany` or the `ManyToOne` extension methods. Assume the following relation structure.

```C#
class DependentTable
{
    public int Id { get; set; }

    public int ForeignKeyProperty { get; set; }
    public PrincipalTable DependentNavigationProperty { get; set; }
    // Other properties go there.
}

class PrincipalTable
{
    public int Id { get; set; }

    public ICollection<DependentTable> PrincipalNavigationProperty { get; set; }
    // Other properties go there.
}
```

### One to many

To configure it from the perspective of the dependent table you can use the following piece of code for the upper structure.

```C#
class DependentTableConfiguration : IEntityTypeConfiguration<DependentTable>
{
    public void Configure(EntityTypeBuilder<DependentTable> builder)
    {
        builder.OneToMany(dt => dt.DependentNavigationProperty, pt => pt.PrincipalNavigationProperty, dt => dt.ForeignKeyProperty)
    }
}
```

### Many to one

To configure it from the perspective of the principal table you can use the following piece of code for the upper structure.

```C#
class PrincipalTableConfiguration : IEntityTypeConfiguration<PrincipalTable>
{
    public void Configure(EntityTypeBuilder<PrincipalTable> builder)
    {
        builder.ManyToOne(pt => pt.PrincipalNavigationProperty, dt => dt.DependentNavigationProperty, dt => dt.ForeignKeyProperty)
    }
}
```

## Index

You can configure an index using the `Index` extension method and passing as an argument the properties (or property) that construct the index constraint.

```C#
class Table
{
    public ColumnType FirstIndexProperty { get; set; }
    public ColumnType SecondIndexProperty { get; set; }
}

class TableConfiguration : IEntityTypeConfiguration<Table>
{
    public void Configure(EntityTypeBuilder<Table> builder)
    {
        builder.Index(p => new { FirstIndexProperty, SecondIndexProperty });
    }
}
```

TODO: Add filter description!

## Unique index

You can configure a unique index using the `Unique` extension method and passing as an argument the properties (or property) that construct the unique index constraint.

```C#
class Table
{
    public ColumnType FirstUniqueIndexProperty { get; set; }
    public ColumnType SecondUniqueIndexProperty { get; set; }
}

class TableConfiguration : IEntityTypeConfiguration<Table>
{
    public void Configure(EntityTypeBuilder<Table> builder)
    {
        builder.Unique(p => new { FirstUniqueIndexProperty, SecondUniqueIndexProperty });
    }
}
```
