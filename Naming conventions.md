In this page you will learn what naming conventions does the FluentInterpreter implement and how to configure your own custom conventions.

# Table of contents

- [Default naming conventions](#default-naming-conventions)
  - [Table](#table)
  - [Property](#property)
  - [Primary key](#primary-key)
  - [Foreign key](#foreign-key)
  - [Index](#index)
  - [Unique index](#unique-index)
- [Creating custom naming conventions](#creating-custom-naming-conventions)

# Default naming conventions

## Table

Every word in the name of the entity class is pascalized and pluralized.

| Entity name  | Table name     |
| :----------- | :------------- |
| Song         | Songs          |
| pet          | Pets           |
| Person       | People         |
| StudentGrade | StudentsGrades |

## Property

The property name is pascalized.

| Property name | Column name |
| :------------ | :---------- |
| name          | Name        |
| unique_id     | UniqueId    |

## Primary key

PK\_TableName\_PropertyName01\_PropertyName02\_PropertyName03...

## Foreign key

FK\_DependentTableName\_PrincipalTableName\_PropertyName01\_PropertyName02\_PropertyName03...

## Index

IX\_TableName\_PropertyName01\_PropertyName02\_PropertyName03...

## Unique index

UX\_TableName\_PropertyName01\_PropertyName02\_PropertyName03...

# Creating custom naming conventions

TODO
