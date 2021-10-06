#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryTableExtensions Class
Handle table defenitions, create/modify/delete tables based on the code table classes, and compare between server database and code tables, and more.  
<br/>Use Code First feature, or/and modify the database from the code, with just one or two lines of code.  
```csharp
public static class TQueryTableExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryTableExtensions  
### Methods
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTables(Dapper_TQuery_TQueryDatabase)'></a>
## TQueryTableExtensions.CreateAllTables(TQueryDatabase) Method
Creates all Tables on the server database, based on the code classes with [Table] attribute.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static void CreateAllTables(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTables(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to perform the Create All Tables command.  
  
  
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTables(Dapper_TQuery_TQueryDatabaseExtended)'></a>
## TQueryTableExtensions.CreateAllTables(TQueryDatabaseExtended) Method
Creates all Tables on the server database, based on the code classes with [Table] attribute.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static Dapper.TQuery.TQueryDatabaseExtended CreateAllTables(this Dapper.TQuery.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTables(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended') to perform the Create All Tables command.  
  
#### Returns
[TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will create all Tables on the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Create All Tables command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTablesIfNotExists(Dapper_TQuery_TQueryDatabase)'></a>
## TQueryTableExtensions.CreateAllTablesIfNotExists(TQueryDatabase) Method
Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static void CreateAllTablesIfNotExists(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTablesIfNotExists(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to perform the Create All Tables command.  
  
  
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTablesIfNotExists(Dapper_TQuery_TQueryDatabaseExtended)'></a>
## TQueryTableExtensions.CreateAllTablesIfNotExists(TQueryDatabaseExtended) Method
Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static Dapper.TQuery.TQueryDatabaseExtended CreateAllTablesIfNotExists(this Dapper.TQuery.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTablesIfNotExists(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended') to perform the Create All Tables command.  
  
#### Returns
[TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will create all non-exists Tables on the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Create All Tables command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryTableExtensions.CreateTable&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Creates a Table on the server database, based on the code table properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static void CreateTable<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.CreateTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Create Table command.  
  
  
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryTableExtensions.CreateTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Creates a Table on the server database, based on the code table properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> CreateTable<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.CreateTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Create Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.CreateTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will Create the Table in the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Create Table command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Creates a Table on the server database if not exists, based on the code table properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static void CreateTableIfNotExists<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Create Table command.  
  
  
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Creates a Table on the server database if not exists, based on the code table properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> CreateTableIfNotExists<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Create Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will Create the Table in the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Create Table command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_DropAllTables(Dapper_TQuery_TQueryDatabase)'></a>
## TQueryTableExtensions.DropAllTables(TQueryDatabase) Method
Removes all Tables on the server database, based on the code classes with [Table] attribute.  
```csharp
public static int DropAllTables(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropAllTables(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to perform the Drop All Tables command.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='Dapper_TQuery_TQueryTableExtensions_DropAllTables(Dapper_TQuery_TQueryDatabaseExtended)'></a>
## TQueryTableExtensions.DropAllTables(TQueryDatabaseExtended) Method
Removes all Tables on the server database, based on the code classes with [Table] attribute.  
```csharp
public static Dapper.TQuery.TQueryDatabaseExtended DropAllTables(this Dapper.TQuery.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropAllTables(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to perform the Drop All Tables command.  
  
#### Returns
[TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will remove all Tables on the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Drop All Tables command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryTableExtensions.DropTable&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Removes a Table from the server database.  
```csharp
public static void DropTable<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Drop Table command.  
  
  
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryTableExtensions.DropTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Removes a Table from the server database.  
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> DropTable<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Drop Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will remove the Table from the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Drop Table command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Removes a Table from the server database if exists.  
```csharp
public static int DropTableIfExists<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Drop Table command.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Removes a Table from the server database if exists.  
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> DropTableIfExists<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Drop Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will remove the Table from the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Drop Table command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_GetAllServerDbTablesType(Dapper_TQuery_TQueryDatabase)'></a>
## TQueryTableExtensions.GetAllServerDbTablesType(TQueryDatabase) Method
Returns a list of all table defenitions from the server database.  
```csharp
public static System.Collections.Generic.Dictionary<string,object> GetAllServerDbTablesType(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetAllServerDbTablesType(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to get all database tables and their fields.  
  
#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
An [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') which the Key is the table name, and the Value is an Dynamic Class as an [System.Dynamic.DynamicObject](https://docs.microsoft.com/en-us/dotnet/api/System.Dynamic.DynamicObject 'System.Dynamic.DynamicObject') including the table defenition, fields, and attributes.   
  
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)'></a>
## TQueryTableExtensions.GetDiffServerDbToCodeDb(TQueryDatabase) Method
Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.  
```csharp
public static System.Collections.Generic.List<Dapper.TQuery.TQueryTableExtensions.CompareDb> GetDiffServerDbToCodeDb(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to compare the server database with all tables on the code classes.    
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[CompareDb](TQueryTableExtensions_CompareDb.md 'Dapper.TQuery.TQueryTableExtensions.CompareDb')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of [CompareDb](TQueryTableExtensions_CompareDb.md 'Dapper.TQuery.TQueryTableExtensions.CompareDb') objects, which includes all differences between the server database and the code classes with [Table] attribute.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryTableExtensions.GetDiffServerTableToCodeTable&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Compares the server table and the code class with that table name, checks each field and their properties.  
```csharp
public static System.Collections.Generic.List<Dapper.TQuery.TQueryTableExtensions.CompareDb> GetDiffServerTableToCodeTable<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.GetDiffServerTableToCodeTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Drop Table command.  
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[CompareDb](TQueryTableExtensions_CompareDb.md 'Dapper.TQuery.TQueryTableExtensions.CompareDb')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of [CompareDb](TQueryTableExtensions_CompareDb.md 'Dapper.TQuery.TQueryTableExtensions.CompareDb') objects, which includes all differences between the server database and the code classes with [Table] attribute.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_IsEqualServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)'></a>
## TQueryTableExtensions.IsEqualServerDbToCodeDb(TQueryDatabase) Method
Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.  
```csharp
public static bool IsEqualServerDbToCodeDb(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_IsEqualServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to compare the server database with all tables on the code classes.    
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if all tables, fields, and properties on the server database matches the code classes with [Table] attribute. Otherwise, returns false.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryTableExtensions.ModifyTable&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties.   
Available modifications: Add field, Remove field, Change field datatype.   
```csharp
public static int ModifyTable<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.ModifyTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Modify Table command.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryTableExtensions.ModifyTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties.   
Available modifications: Add field, Remove field, Change field datatype.   
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> ModifyTable<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.ModifyTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Modify Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.ModifyTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will Modify the Table in the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Modify Table command.  
  
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryTableExtensions.OverrideTable&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Overrides a Table on the server database, based on the code table properties.   
Caution! This action will DELETE the current table on the Server with all the records, and then create a new blank Table with the current code properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static int OverrideTable<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.OverrideTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Create Table command.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryTableExtensions.OverrideTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Overrides a Table on the server database, based on the code table properties.   
Caution! This action will DELETE the current table on the Server with all the records, and then create a new blank Table with the current code properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> OverrideTable<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.OverrideTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Override Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions.md#Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.OverrideTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will Override the Table in the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Override Table command.  
  
