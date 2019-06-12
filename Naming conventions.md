In this page you will learn what naming conventions does the FluentInterpreter implement and how to configure your own custom conventions.

# Table of contents

- [Table](#table)
  - [Default convention](#default-table-convention)
  - [Implementing custom convention](#implementing-custom-table-convention)
  - [Applying naming convention](#applying-table-naming-convention)
- [Column](#column)
  - [Default convention](#default-column-convention)
  - [Implementing custom convention](#implementing-custom-column-convention)
  - [Applying naming convention](#applying-column-naming-convention)
- [Primary key](#primary-key)
  - [Default convention](#default-primary-key-convention)
  - [Implementing custom convention](#implementing-custom-primary-key-convention)
- [Foreign key](#foreign-key)
  - [Default convention](#default-foreign-key-convention)
  - [Implementing custom convention](#implementing-custom-foreign-key-convention)
- [Index](#index)
  - [Default convention](#default-index-convention)
  - [Implementing custom convention](#implementing-custom-index-convention)
- [Unique index](#unique-index)
  - [Default convention](#default-unique-index-convention)
  - [Implementing custom convention](#implementing-custom-unique-index-convention)

# Table

## Default table convention

A table name is formed as every word in the name of the entity class is pluralized and turned into pascal case.

| Entity name  | Table name     |
| :----------- | :------------- |
| Song         | Songs          |
| pet          | Pets           |
| Person       | People         |
| StudentGrade | StudentsGrades |

## Implementing custom table convention

All you have to do is implement the `ITableNaming` interface in the `FluentInterpreter.NamingConvention` namespace as shown below.

```C#
using FluentInterpreter.NamingConvention;

public class MyCustomTableNaming : ITableNaming
{
    public string GetTableName(Type type)
    {
        string result = // Your logic goes here.

        return result;
    }
}
```

Then you have to add an instance of your custom table naming to the `TableNaming` property of the `NamingServices` static class in the `FluentInterpreter.NamingConvention` namespace.

```C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a custom ITableNaming.
        NamingServices.TableNaming = new MyCustomTableNaming();

        // Your configuration logic goes here.
    }
}
```

## Applying table naming convention

To apply a naming convention to a table, you should call the `Name` extension method. Firstly, you have to include the `FluentInterpreter.DatabaseConfiguration` using directive. If you are using your own custom naming convention, be sure that you have assigned to the `TableNaming` property an instance of it!

```C#
public class Table
{
    // Your properties go here...
}

class TableConfiguration : IEntityTypeConfiguration<Table>
{
    public void Configure(EntityTypeBuilder<Table> builder)
    {
        builder.Name();
    }
}
```

# Column

## Default column convention

A column name is formed as the property name is turned into pascal case.

| Property name | Column name |
| :------------ | :---------- |
| name          | Name        |
| unique_id     | UniqueId    |

## Implementing custom column convention

All you have to do is implement the `IColumnNaming` interface in the `FluentInterpreter.NamingConvention` namespace as shown below.

```C#
using FluentInterpreter.NamingConvention;

public class MyCustomColumnNaming : IColumnNaming
{
    public string GetColumnName(string propertyName)
    {
        string result = // Your logic goes here.

        return result;
    }
}
```

Then you have to add an instance of your custom column naming to the `ColumnNaming` property of the `NamingServices` static class in the `FluentInterpreter.NamingConvention` namespace.

```C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a custom IColumnNaming.
        NamingServices.ColumnNaming = new MyCustomColumnNaming();

        // Your configuration logic goes here.
    }
}
```

## Applying column naming convention

To apply a naming convention to a column, you should call the `Name` extension method. Firstly, you have to include the `FluentInterpreter.PropertiesConfiguration` using directive. If you are using your own custom naming convention, be sure that you have assigned to the `ColumnNaming` property an instance of it!

```C#
public class Table
{
    public ColumnType Column { get; set; }
}

class TableConfiguration : IEntityTypeConfiguration<Table>
{
    public void Configure(EntityTypeBuilder<Table> builder)
    {
        builder.Property(t => t.Column).Name();
    }
}
```

# Primary key

## Default primary key convention

A primary key name is formed using the following template:
> PK\_TableName\_ColumnName01\_ColumnName02...

| Table name    | First column name | Second column name | Primary key name                     |
| :------------ | :---------------- | :----------------- | :----------------------------------- |
| student       | Name              |                    | PK_student_Name                      |
| Book          | ID                |                    | PK_Book_ID                           |
| BooksStudents | Book_ID           | StudentName        | PK_BooksStudents_Book_ID_StudentName |

## Implementing custom primary key convention

All you have to do is implement the `IPrimaryKeyNaming` interface in the `FluentInterpreter.NamingConvention` namespace as shown below.

```C#
using FluentInterpreter.NamingConvention;

public class MyCustomPrimaryKeyNaming : IPrimaryKeyNaming
{
    public string GetConstraintName(string tableName, string[] columns)
    {
        string result = // Your logic goes here.

        return result;
    }
}
```

Then you have to add an instance of your custom primary key naming to the `PrimaryKeyNaming` property of the `NamingServices` static class in the `FluentInterpreter.NamingConvention` namespace.

```C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a custom IPrimaryKeyNaming.
        NamingServices.PrimaryKeyNaming = new MyCustomPrimaryKeyNaming();

        // Your configuration logic goes here.
    }
}
```

# Foreign key

## Default foreign key convention

A foreign key name is formed using the following template:
> FK\_DependentTableName\_PrincipalTableName\_ColumnName01\_ColumnName02...

| Dependent table name | Principal table name | First column name | Second column name | Foreign key name                          |
| :------------------- | :------------------- | :---------------- | :----------------- | :---------------------------------------- |
| Car                  | color                | colorId           |                    | FK_Car_color_colorId                      |
| Manufacturers        | Products             | manufacturer_id   |                    | FK_Products_Manufacturers_manufacturer_id |
| Dependent            | Principal            | FirstId           | SecondId           | FK_Dependent_Principal_FirstId_SecondId   |

## Implementing custom foreign key convention

All you have to do is implement the `IForeignKeyNaming` interface in the `FluentInterpreter.NamingConvention` namespace as shown below.

```C#
using FluentInterpreter.NamingConvention;

public class MyCustomForeignKeyNaming : IForeignKeyNaming
{
    public string GetConstraintName(string dependentTable, string principalTable, string[] properties)
    {
        string result = // Your logic goes here.

        return result;
    }
}
```

Then you have to add an instance of your custom foreign key naming to the `ForeignKeyNaming` property of the `NamingServices` static class in the `FluentInterpreter.NamingConvention` namespace.

```C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a custom IForeignKeyNaming.
        NamingServices.ForeignKeyNaming = new MyCustomForeignKeyNaming();

        // Your configuration logic goes here.
    }
}
```

# Index

## Default index convention

An index name is formed using the following template:
> IX\_TableName\_ColumnName01\_ColumnName02...

| Table name | First column name | Second column name | Index name                           |
| :--------- | :---------------- | :----------------- | :----------------------------------- |
| Colors     | Code              |                    | IX_Colors_Code                       |
| Book       | ISBN              |                    | IX_Book_ISBN                         |
| Animals    | Name              | Age                | IX_Animals_Name_Age                  |

## Implementing custom index convention

All you have to do is implement the `IIndexNaming` interface in the `FluentInterpreter.NamingConvention` namespace as shown below.

```C#
using FluentInterpreter.NamingConvention;

public class MyCustomIndexNaming : IIndexNaming
{
    public string string GetConstraintName(string tableName, string[] properties)
    {
        string result = // Your logic goes here.

        return result;
    }
}
```

Then you have to add an instance of your custom index naming to the `IndexNaming` property of the `NamingServices` static class in the `FluentInterpreter.NamingConvention` namespace.

```C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a custom IIndexNaming.
        NamingServices.IndexNaming = new MyCustomIndexNaming();

        // Your configuration logic goes here.
    }
}
```

# Unique index

## Default unique index convention

A unique index name is formed using the following template:
> UX\_TableName\_ColumnName01\_ColumnName02...

| Table name | First column name | Second column name | Index name                           |
| :--------- | :---------------- | :----------------- | :----------------------------------- |
| Person     | Name              |                    | UX_Colors_Name                       |
| users      | Username          |                    | UX_users_Username                    |
| Book       | author            | nAME               | UX_Book_author_nAME                  |

## Implementing custom unique index convention

All you have to do is implement the `IUniqueIndexNaming` interface in the `FluentInterpreter.NamingConvention` namespace as shown below.

```C#
using FluentInterpreter.NamingConvention;

public class MyCustomUniqueIndexNaming : IUniqueIndexNaming
{
    public string string GetConstraintName(string tableName, string[] properties)
    {
        string result = // Your logic goes here.

        return result;
    }
}
```

Then you have to add an instance of your custom unique index naming to the `UniqueIndexNaming` property of the `NamingServices` static class in the `FluentInterpreter.NamingConvention` namespace.

```C#
public class MyDbContext : DbContext
{
    // Your DbSets go here.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Here (before applying any configurations) you should configure a custom IIndexNaming.
        NamingServices.UniqueIndexNaming = new MyCustomUniqueIndexNaming();

        // Your configuration logic goes here.
    }
}
```
