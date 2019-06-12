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
        builder.PrimaryKey(p => new { FirstPrimaryKeyProperty, SecondPrimaryKeyProperty});
    }
}
```

## Foreign key

TODO

## Index

TODO

## Unique index

TODO
