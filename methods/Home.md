#### [Dapper.TQuery](Home 'Home')
### Namespaces
<a name='Dapper_TQuery'></a>
## Dapper.TQuery Namespace
Communicate with any database the fastest way with easiest configuration, and strongly typed written.
<br/>This Library was created to replace [Entity Framework](https://docs.microsoft.com/en-us/ef/ 'https://docs.microsoft.com/en-us/ef/') complexity, Slow-performing, and diagnose issues. Learn more [here](https://www.iamtimcorey.com/blog/137806/entity-framework 'https://www.iamtimcorey.com/blog/137806/entity-framework').
<br/>It is based on the Dapper library, with the following advantages:
<br/>Use Dapper with most of Linq methods as an [System.Linq.IQueryable](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records. [Dapper.NET and IQueryable issue](https://stackoverflow.com/q/27563096/6509536 'https://stackoverflow.com/q/27563096/6509536').
<br/>Use Code First feature, or/and modify the database from the code, with just one or two lines of code.
<br/>Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.
<br/>Gives a strong typed coding experience, to querying the database similar to entity framework, and avoid spelling mistakes on table and field names.
### Classes
<a name='Dapper_TQuery_TQueryable_T_'></a>
## TQueryable&lt;T&gt; Class
An [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse which will be used to query and/or modify the Database with Dapper.TQuery method extensions.
```csharp
public class TQueryable<T> : Dapper.TQuery.TQueryGet<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryable_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryable_T__T 'Dapper.TQuery.TQueryable&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; [Dapper.TQuery.TQueryGet&lt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;')[T](Home#Dapper_TQuery_TQueryable_T__T 'Dapper.TQuery.TQueryable&lt;T&gt;.T')[&gt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;') &#129106; TQueryable&lt;T&gt;  
  
<a name='Dapper_TQuery_TQueryableBool_T_'></a>
## TQueryableBool&lt;T&gt; Class
An [TQueryableBool&lt;T&gt;](Home#Dapper_TQuery_TQueryableBool_T_ 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instanse which will be used for the 'Boolean' method extensions.
```csharp
public class TQueryableBool<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableBool_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryableBool_T__T 'Dapper.TQuery.TQueryableBool&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryableBool&lt;T&gt;  

| Methods | |
| :--- | :--- |
| [Execute()](TQueryableBool_T__Execute() 'Dapper.TQuery.TQueryableBool&lt;T&gt;.Execute()') | Execute TQuery SQL boolean command and returns true or false.  |
| [ExecuteAsync()](TQueryableBool_T__ExecuteAsync() 'Dapper.TQuery.TQueryableBool&lt;T&gt;.ExecuteAsync()') | Execute TQuery SQL boolean command asynchronously using Task, and returns true or false.  |
  
<a name='Dapper_TQuery_TQueryableCreate_T_'></a>
## TQueryableCreate&lt;T&gt; Class
An [TQueryableCreate&lt;T&gt;](Home#Dapper_TQuery_TQueryableCreate_T_ 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instanse which will be used for all 'Create/Modify/Delete Table' method extensions.
```csharp
public class TQueryableCreate<T> : Dapper.TQuery.TQueryExecute<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableCreate_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryableCreate_T__T 'Dapper.TQuery.TQueryableCreate&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; [Dapper.TQuery.TQueryExecute&lt;](Home#Dapper_TQuery_TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;')[T](Home#Dapper_TQuery_TQueryableCreate_T__T 'Dapper.TQuery.TQueryableCreate&lt;T&gt;.T')[&gt;](Home#Dapper_TQuery_TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;') &#129106; TQueryableCreate&lt;T&gt;  
  
<a name='Dapper_TQuery_TQueryableDelete_T_'></a>
## TQueryableDelete&lt;T&gt; Class
An [TQueryableDelete&lt;T&gt;](Home#Dapper_TQuery_TQueryableDelete_T_ 'Dapper.TQuery.TQueryableDelete&lt;T&gt;') instanse which will be used for the 'Delete' method extensions.
```csharp
public class TQueryableDelete<T> : Dapper.TQuery.TQueryExecute<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableDelete_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryableDelete_T__T 'Dapper.TQuery.TQueryableDelete&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; [Dapper.TQuery.TQueryExecute&lt;](Home#Dapper_TQuery_TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;')[T](Home#Dapper_TQuery_TQueryableDelete_T__T 'Dapper.TQuery.TQueryableDelete&lt;T&gt;.T')[&gt;](Home#Dapper_TQuery_TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;') &#129106; TQueryableDelete&lt;T&gt;  
  
<a name='Dapper_TQuery_TQueryableExtended_T_'></a>
## TQueryableExtended&lt;T&gt; Class
An [TQueryableExtended&lt;T&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse which will be used to query and/or modify the Database with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.
```csharp
public class TQueryableExtended<T> : Dapper.TQuery.TQueryGet<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableExtended_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryableExtended_T__T 'Dapper.TQuery.TQueryableExtended&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; [Dapper.TQuery.TQueryGet&lt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;')[T](Home#Dapper_TQuery_TQueryableExtended_T__T 'Dapper.TQuery.TQueryableExtended&lt;T&gt;.T')[&gt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;') &#129106; TQueryableExtended&lt;T&gt;  
  
<a name='Dapper_TQuery_TQueryableOrder_T_'></a>
## TQueryableOrder&lt;T&gt; Class
An [TQueryableOrder&lt;T&gt;](Home#Dapper_TQuery_TQueryableOrder_T_ 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') instanse which will be used for the 'Order' method extensions.
```csharp
public class TQueryableOrder<T> : Dapper.TQuery.TQueryGet<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableOrder_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryableOrder_T__T 'Dapper.TQuery.TQueryableOrder&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; [Dapper.TQuery.TQueryGet&lt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;')[T](Home#Dapper_TQuery_TQueryableOrder_T__T 'Dapper.TQuery.TQueryableOrder&lt;T&gt;.T')[&gt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;') &#129106; TQueryableOrder&lt;T&gt;  
  
<a name='Dapper_TQuery_TQueryableSelect_T_'></a>
## TQueryableSelect&lt;T&gt; Class
An [TQueryableSelect&lt;T&gt;](Home#Dapper_TQuery_TQueryableSelect_T_ 'Dapper.TQuery.TQueryableSelect&lt;T&gt;') instanse which will be used for the 'Select' method extensions.
```csharp
public class TQueryableSelect<T> : Dapper.TQuery.TQueryGet<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableSelect_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryableSelect_T__T 'Dapper.TQuery.TQueryableSelect&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; [Dapper.TQuery.TQueryGet&lt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;')[T](Home#Dapper_TQuery_TQueryableSelect_T__T 'Dapper.TQuery.TQueryableSelect&lt;T&gt;.T')[&gt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;') &#129106; TQueryableSelect&lt;T&gt;  
  
<a name='Dapper_TQuery_TQueryableUpdate_T_'></a>
## TQueryableUpdate&lt;T&gt; Class
An [TQueryableUpdate&lt;T&gt;](Home#Dapper_TQuery_TQueryableUpdate_T_ 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;') instanse which will be used for the 'Update' method extensions.
```csharp
public class TQueryableUpdate<T> : Dapper.TQuery.TQueryExecute<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableUpdate_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryableUpdate_T__T 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; [Dapper.TQuery.TQueryExecute&lt;](Home#Dapper_TQuery_TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;')[T](Home#Dapper_TQuery_TQueryableUpdate_T__T 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;.T')[&gt;](Home#Dapper_TQuery_TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;') &#129106; TQueryableUpdate&lt;T&gt;  
  
<a name='Dapper_TQuery_TQueryCrudExtensions'></a>
## TQueryCrudExtensions Class
Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.
```csharp
public static class TQueryCrudExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryCrudExtensions  

| Methods | |
| :--- | :--- |
| [Delete&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryCrudExtensions_Delete_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Deletes all records of the TQuery recordset on the database table.    |
| [Delete&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string)](TQueryCrudExtensions_Delete_Table_(TQueryable_Table__Table_string) 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string)') | Deletes an entity from table.  |
| [Delete&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryCrudExtensions_Delete_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Deletes all records of the TQuery recordset on the database table.    |
| [DeleteList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](TQueryCrudExtensions_DeleteList_Table_(TQueryable_Table__List_Table__string) 'Dapper.TQuery.TQueryCrudExtensions.DeleteList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Deletes a list of entities from table.  |
| [Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long, string)](TQueryCrudExtensions_Find_Table_(TQueryable_Table__long_string) 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long, string)') | Returns a single entity by a single id from table. Id must be marked with [Key] attribute.  |
| [Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long[], string)](TQueryCrudExtensions_Find_Table_(TQueryable_Table__long___string) 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long[], string)') | Returns a list of entities from table by a list of given ids. Id must be marked with [Key] attribute.  |
| [GetAll&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryCrudExtensions_GetAll_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Returns a list of all entities from table.  |
| [Insert&lt;Table&gt;(TQueryable&lt;Table&gt;, Table)](TQueryCrudExtensions_Insert_Table_(TQueryable_Table__Table) 'Dapper.TQuery.TQueryCrudExtensions.Insert&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table)') | Inserts an entity into table.  |
| [InsertAndReturnId&lt;Table&gt;(TQueryable&lt;Table&gt;, Table)](TQueryCrudExtensions_InsertAndReturnId_Table_(TQueryable_Table__Table) 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table)') | Inserts an entity into table and returns identity id.  |
| [InsertList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;)](TQueryCrudExtensions_InsertList_Table_(TQueryable_Table__List_Table_) 'Dapper.TQuery.TQueryCrudExtensions.InsertList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;)') | Inserts a list of entities into table.  |
| [InsertListAndReturnIds&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](TQueryCrudExtensions_InsertListAndReturnIds_Table_(TQueryable_Table__List_Table__string) 'Dapper.TQuery.TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Inserts a list of entities into table and returns a list of identity ids.  |
| [Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;)](TQueryCrudExtensions_Update_Table_(TQueryable_Table__Expression_Func_Table_Table__) 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;)') | Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).    |
| [Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string)](TQueryCrudExtensions_Update_Table_(TQueryable_Table__Table_string) 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string)') | Updates an entity in table.  |
| [Update&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;)](TQueryCrudExtensions_Update_Table_(TQueryableExtended_Table__Expression_Func_Table_Table__) 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;)') | Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).    |
| [UpdateList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](TQueryCrudExtensions_UpdateList_Table_(TQueryable_Table__List_Table__string) 'Dapper.TQuery.TQueryCrudExtensions.UpdateList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Updates a list of entities in table.  |
  
<a name='Dapper_TQuery_TQueryDatabase'></a>
## TQueryDatabase Class
An [TQueryDatabase](Home#Dapper_TQuery_TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to handle with all tables at once on the Database with Dapper.TQuery method extensions.
<br/>Like create/drop all tables, get all table defenitions and compare with the code tables, and more.
```csharp
public class TQueryDatabase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryDatabase  

| Methods | |
| :--- | :--- |
| [Execute()](TQueryDatabase_Execute() 'Dapper.TQuery.TQueryDatabase.Execute()') | Execute TQuery SQL command.  |
| [ExecuteAsync()](TQueryDatabase_ExecuteAsync() 'Dapper.TQuery.TQueryDatabase.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task.  |
  
<a name='Dapper_TQuery_TQueryDatabaseExtended'></a>
## TQueryDatabaseExtended Class
An [TQueryDatabase](Home#Dapper_TQuery_TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to handle with all tables at once on the Database with Dapper.TQuery method extensions, with some advanced options of the TQuery library, to read/modify the generated SQL command, and more.
```csharp
public class TQueryDatabaseExtended
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryDatabaseExtended  

| Methods | |
| :--- | :--- |
| [Execute()](TQueryDatabaseExtended_Execute() 'Dapper.TQuery.TQueryDatabaseExtended.Execute()') | Execute TQuery SQL command.  |
| [ExecuteAsync()](TQueryDatabaseExtended_ExecuteAsync() 'Dapper.TQuery.TQueryDatabaseExtended.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task.  |
  
<a name='Dapper_TQuery_TQueryExecute_T_'></a>
## TQueryExecute&lt;T&gt; Class
```csharp
public abstract class TQueryExecute<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryExecute_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryExecute_T__T 'Dapper.TQuery.TQueryExecute&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryExecute&lt;T&gt;  

Derived  
&#8627; [TQueryableCreate&lt;T&gt;](Home#Dapper_TQuery_TQueryableCreate_T_ 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
&#8627; [TQueryableDelete&lt;T&gt;](Home#Dapper_TQuery_TQueryableDelete_T_ 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')  
&#8627; [TQueryableUpdate&lt;T&gt;](Home#Dapper_TQuery_TQueryableUpdate_T_ 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [Execute()](TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') | Execute TQuery SQL command.  |
| [ExecuteAsync()](TQueryExecute_T__ExecuteAsync() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task.  |
| [ToSqlString()](TQueryExecute_T__ToSqlString() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/> To modify the Sql command manually, use the TQueryExtended method, and then use the ModifySqlString or ReplaceInSqlString method.  |
  
<a name='Dapper_TQuery_TQueryGet_T_'></a>
## TQueryGet&lt;T&gt; Class
```csharp
public abstract class TQueryGet<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryGet_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](Home#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryGet&lt;T&gt;  

Derived  
&#8627; [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')  
&#8627; [TQueryableExtended&lt;T&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
&#8627; [TQueryableOrder&lt;T&gt;](Home#Dapper_TQuery_TQueryableOrder_T_ 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
&#8627; [TQueryableSelect&lt;T&gt;](Home#Dapper_TQuery_TQueryableSelect_T_ 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [AsEnumerable()](TQueryGet_T__AsEnumerable() 'Dapper.TQuery.TQueryGet&lt;T&gt;.AsEnumerable()') | Executes a query, returning an IEnumerable object with the data typed as T.  |
| [ToList()](TQueryGet_T__ToList() 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToList()') | Executes a query, returning an List object with the data typed as T.  |
| [ToListAsync()](TQueryGet_T__ToListAsync() 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToListAsync()') | Execute a query asynchronously using Task, returning an List object with the data typed as T.  |
| [ToSqlString()](TQueryGet_T__ToSqlString() 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/> To modify the Sql command manually, use the TQueryExtended method, and then use the [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_Table_(TQueryableExtended_Table__string) 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') method.  |
  
<a name='Dapper_TQuery_TQueryLinqExtensions'></a>
## TQueryLinqExtensions Class
Use [Dapper](https://www.nuget.org/packages/Dapper/ 'https://www.nuget.org/packages/Dapper/') with most of [Linq](https://docs.microsoft.com/en-us/dotnet/api/system.linq 'https://docs.microsoft.com/en-us/dotnet/api/system.linq') methods as an
[System.Linq.IQueryable](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records. [Dapper.NET and IQueryable
            issue](https://stackoverflow.com/q/27563096/6509536 'https://stackoverflow.com/q/27563096/6509536').
```csharp
public static class TQueryLinqExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryLinqExtensions  

| Methods | |
| :--- | :--- |
| [All&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_All_Table_(TQueryable_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.All&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Determines whether all records of a TQuery recordset satisfy a condition.  |
| [All&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_All_Table_(TQueryableExtended_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.All&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Determines whether all records of a TQuery recordset satisfy a condition.  |
| [Any&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryLinqExtensions_Any_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Determines whether a TQuery recordset contains any records.  |
| [Any&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_Any_Table_(TQueryable_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Determines whether any record of a TQuery recordset satisfy a condition.  |
| [Any&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryLinqExtensions_Any_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Determines whether a TQuery recordset contains any records.  |
| [Any&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_Any_Table_(TQueryableExtended_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Determines whether any record of a TQuery recordset satisfy a condition.  |
| [Bottom&lt;Table&gt;(TQueryable&lt;Table&gt;, int)](TQueryLinqExtensions_Bottom_Table_(TQueryable_Table__int) 'Dapper.TQuery.TQueryLinqExtensions.Bottom&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int)') | Returns a specified number of contiguous records from the end of a TQuery recordset.  |
| [First&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryLinqExtensions_First_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset.  |
| [First&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_First_Table_(TQueryable_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition.  |
| [First&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryLinqExtensions_First_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset.  |
| [First&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_First_Table_(TQueryableExtended_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition.  |
| [FirstOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryLinqExtensions_FirstOrDefault_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.   |
| [FirstOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_FirstOrDefault_Table_(TQueryable_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found.   |
| [FirstOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryLinqExtensions_FirstOrDefault_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.   |
| [FirstOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_FirstOrDefault_Table_(TQueryableExtended_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found.   |
| [Join&lt;TOuter,TInner,TKey,TResult&gt;(TQueryable&lt;TOuter&gt;, TQueryable&lt;TInner&gt;, Expression&lt;Func&lt;TOuter,TKey&gt;&gt;, Expression&lt;Func&lt;TInner,TKey&gt;&gt;, Expression&lt;Func&lt;TOuter,TInner,TResult&gt;&gt;, JoinType)](TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(TQueryable_TOuter__TQueryable_TInner__Expression_Func_TOuter_TKey___Expression_Func_TInner_TKey___Expression_Func_TOuter_TInner_TResult___JoinType) 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType)') | Correlates the records of two TQuery recordsets based on matching keys.  |
| [OrderBy&lt;Table,TKey&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;)](TQueryLinqExtensions_OrderBy_Table_TKey_(TQueryable_Table__Expression_Func_Table_TKey__) 'Dapper.TQuery.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;)') | Sorts the records of a TQuery recordset in ascending order according to a key.  |
| [OrderByDescending&lt;Table,TKey&gt;(TQueryable&lt;Table&gt;, Func&lt;Table,TKey&gt;)](TQueryLinqExtensions_OrderByDescending_Table_TKey_(TQueryable_Table__Func_Table_TKey_) 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;)') | Sorts the records of a TQuery recordset in descending order according to a key.  |
| [Select&lt;Table,TResult&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,TResult&gt;&gt;)](TQueryLinqExtensions_Select_Table_TResult_(TQueryable_Table__Expression_Func_Table_TResult__) 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;)') | Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.  |
| [Select&lt;Table,TResult&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TResult&gt;&gt;)](TQueryLinqExtensions_Select_Table_TResult_(TQueryableOrder_Table__Expression_Func_Table_TResult__) 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;)') | Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.  |
| [Single&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryLinqExtensions_Single_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record.   |
| [Single&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_Single_Table_(TQueryable_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Returning the only record of the TQuery recordset that satisfies a specified condition, and throws an exception if there is not exactly one record that satisfies the predicate function.   |
| [Single&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryLinqExtensions_Single_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record.   |
| [Single&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_Single_Table_(TQueryableExtended_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Returning the only record of the TQuery recordset that satisfies a specified condition, and throws an exception if there is not exactly one record that satisfies the predicate function.   |
| [SingleOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryLinqExtensions_SingleOrDefault_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record.   |
| [SingleOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_SingleOrDefault_Table_(TQueryable_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Returning the only record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found, and throws an exception if there is not exactly one record that satisfies the predicate function.   |
| [SingleOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryLinqExtensions_SingleOrDefault_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record.   |
| [SingleOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_SingleOrDefault_Table_(TQueryableExtended_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Returning the only record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found, and throws an exception if there is not exactly one record that satisfies the predicate function.   |
| [Skip&lt;Table&gt;(TQueryable&lt;Table&gt;, int)](TQueryLinqExtensions_Skip_Table_(TQueryable_Table__int) 'Dapper.TQuery.TQueryLinqExtensions.Skip&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int)') | Bypasses a specified number of records in a TQuery recordset and then returns the remaining records.  |
| [Take&lt;Table&gt;(TQueryable&lt;Table&gt;, int)](TQueryLinqExtensions_Take_Table_(TQueryable_Table__int) 'Dapper.TQuery.TQueryLinqExtensions.Take&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int)') | Returns a specified number of contiguous records from the start of a TQuery recordset.  |
| [ThenBy&lt;Table,TKey&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;)](TQueryLinqExtensions_ThenBy_Table_TKey_(TQueryableOrder_Table__Expression_Func_Table_TKey__) 'Dapper.TQuery.TQueryLinqExtensions.ThenBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;)') | Performs a subsequent ordering of a TQuery recordset in ascending order according to a key.  |
| [ThenByDescending&lt;Table,TKey&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;)](TQueryLinqExtensions_ThenByDescending_Table_TKey_(TQueryableOrder_Table__Expression_Func_Table_TKey__) 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;)') | Performs a subsequent ordering of a TQuery recordset in descending order according to a key.  |
| [Top&lt;Table&gt;(TQueryable&lt;Table&gt;, int)](TQueryLinqExtensions_Top_Table_(TQueryable_Table__int) 'Dapper.TQuery.TQueryLinqExtensions.Top&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int)') | Returns a specified number of contiguous records from the start of a TQuery recordset.  |
| [Where&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;)](TQueryLinqExtensions_Where_Table_(TQueryable_Table__Expression_Func_Table_bool__) 'Dapper.TQuery.TQueryLinqExtensions.Where&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;)') | Filters a TQuery recordset based on a predicate.  |
  
<a name='Dapper_TQuery_TQueryStartExtensions'></a>
## TQueryStartExtensions Class
The start point of using this library.
<br/>
Initialize a new [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse, to query and/or modify the table with TQuery method extensions.
Or [TQueryableExtended&lt;T&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse, for more advanced options.
<br/>
Initialize a new [TQueryDatabase](Home#Dapper_TQuery_TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse, to modify the Database table defenitions with TQuery method extensions.
Or [TQueryDatabaseExtended](Home#Dapper_TQuery_TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') instanse, for more advanced options.
```csharp
public static class TQueryStartExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryStartExtensions  

| Methods | |
| :--- | :--- |
| [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_Table_(TQueryableExtended_Table__string) 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') | Modifies manually the TQuery SQL command with any given string.<br/> |
| [ReplaceInSqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string, string)](TQueryStartExtensions_ReplaceInSqlString_Table_(TQueryableExtended_Table__string_string) 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string, string)') | Replaces parts of the TQuery SQL command.<br/> Use this method to replace any part of the SQL string according to the Database language.  |
| [TQuery&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQuery_Table_(SqlConnection_SqlDialect) 'Dapper.TQuery.TQueryStartExtensions.TQuery&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  |
| [TQueryDb&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDb_Table_(SqlConnection_SqlDialect) 'Dapper.TQuery.TQueryStartExtensions.TQueryDb&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](Home#Dapper_TQuery_TQueryDatabase 'Dapper.TQuery.TQueryDatabase') class.  |
| [TQueryDbExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDbExtended_Table_(SqlConnection_SqlDialect) 'Dapper.TQuery.TQueryStartExtensions.TQueryDbExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](Home#Dapper_TQuery_TQueryDatabase 'Dapper.TQuery.TQueryDatabase') class.  |
| [TQueryExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_SqlDialect) 'Dapper.TQuery.TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryableExtended&lt;T&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  |
  
<a name='Dapper_TQuery_TQueryTableExtensions'></a>
## TQueryTableExtensions Class
Handle table defenitions, create/modify/delete tables based on the code table classes, and compare between server database and code tables, and more.
<br/>Use Code First feature, or/and modify the database from the code, with just one or two lines of code.
```csharp
public static class TQueryTableExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryTableExtensions  

| Methods | |
| :--- | :--- |
| [CreateAllTables(TQueryDatabase)](TQueryTableExtensions_CreateAllTables(TQueryDatabase) 'Dapper.TQuery.TQueryTableExtensions.CreateAllTables(Dapper.TQuery.TQueryDatabase)') | Creates all Tables on the server database, based on the code classes with [Table] attribute. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [CreateAllTables(TQueryDatabaseExtended)](TQueryTableExtensions_CreateAllTables(TQueryDatabaseExtended) 'Dapper.TQuery.TQueryTableExtensions.CreateAllTables(Dapper.TQuery.TQueryDatabaseExtended)') | Creates all Tables on the server database, based on the code classes with [Table] attribute. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [CreateAllTablesIfNotExists(TQueryDatabase)](TQueryTableExtensions_CreateAllTablesIfNotExists(TQueryDatabase) 'Dapper.TQuery.TQueryTableExtensions.CreateAllTablesIfNotExists(Dapper.TQuery.TQueryDatabase)') | Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [CreateAllTablesIfNotExists(TQueryDatabaseExtended)](TQueryTableExtensions_CreateAllTablesIfNotExists(TQueryDatabaseExtended) 'Dapper.TQuery.TQueryTableExtensions.CreateAllTablesIfNotExists(Dapper.TQuery.TQueryDatabaseExtended)') | Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [CreateTable&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryTableExtensions_CreateTable_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryTableExtensions.CreateTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Creates a Table on the server database, based on the code table properties. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [CreateTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryTableExtensions_CreateTable_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryTableExtensions.CreateTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Creates a Table on the server database, based on the code table properties. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [CreateTableIfNotExists&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryTableExtensions_CreateTableIfNotExists_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Creates a Table on the server database if not exists, based on the code table properties. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [CreateTableIfNotExists&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryTableExtensions_CreateTableIfNotExists_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Creates a Table on the server database if not exists, based on the code table properties. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [DropAllTables(TQueryDatabase)](TQueryTableExtensions_DropAllTables(TQueryDatabase) 'Dapper.TQuery.TQueryTableExtensions.DropAllTables(Dapper.TQuery.TQueryDatabase)') | Removes all Tables on the server database, based on the code classes with [Table] attribute.  |
| [DropAllTables(TQueryDatabaseExtended)](TQueryTableExtensions_DropAllTables(TQueryDatabaseExtended) 'Dapper.TQuery.TQueryTableExtensions.DropAllTables(Dapper.TQuery.TQueryDatabaseExtended)') | Removes all Tables on the server database, based on the code classes with [Table] attribute.  |
| [DropTable&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryTableExtensions_DropTable_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryTableExtensions.DropTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Removes a Table from the server database.  |
| [DropTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryTableExtensions_DropTable_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryTableExtensions.DropTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Removes a Table from the server database.  |
| [DropTableIfExists&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryTableExtensions_DropTableIfExists_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Removes a Table from the server database if exists.  |
| [DropTableIfExists&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryTableExtensions_DropTableIfExists_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Removes a Table from the server database if exists.  |
| [GetAllServerDbTablesType(TQueryDatabase)](TQueryTableExtensions_GetAllServerDbTablesType(TQueryDatabase) 'Dapper.TQuery.TQueryTableExtensions.GetAllServerDbTablesType(Dapper.TQuery.TQueryDatabase)') | Returns a list of all table defenitions from the server database.  |
| [GetDiffServerDbToCodeDb(TQueryDatabase)](TQueryTableExtensions_GetDiffServerDbToCodeDb(TQueryDatabase) 'Dapper.TQuery.TQueryTableExtensions.GetDiffServerDbToCodeDb(Dapper.TQuery.TQueryDatabase)') | Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.  |
| [GetDiffServerTableToCodeTable&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryTableExtensions.GetDiffServerTableToCodeTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Compares the server table and the code class with that table name, checks each field and their properties.  |
| [IsEqualServerDbToCodeDb(TQueryDatabase)](TQueryTableExtensions_IsEqualServerDbToCodeDb(TQueryDatabase) 'Dapper.TQuery.TQueryTableExtensions.IsEqualServerDbToCodeDb(Dapper.TQuery.TQueryDatabase)') | Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.  |
| [ModifyTable&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryTableExtensions_ModifyTable_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryTableExtensions.ModifyTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties.  Available modifications: Add field, Remove field, Change field datatype.   |
| [ModifyTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryTableExtensions_ModifyTable_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryTableExtensions.ModifyTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties.  Available modifications: Add field, Remove field, Change field datatype.   |
| [OverrideTable&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryTableExtensions_OverrideTable_Table_(TQueryable_Table_) 'Dapper.TQuery.TQueryTableExtensions.OverrideTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Overrides a Table on the server database, based on the code table properties.  Caution! This action will DELETE the current table on the Server with all the records, and then create a new blank Table with the current code properties. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
| [OverrideTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryTableExtensions_OverrideTable_Table_(TQueryableExtended_Table_) 'Dapper.TQuery.TQueryTableExtensions.OverrideTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Overrides a Table on the server database, based on the code table properties.  Caution! This action will DELETE the current table on the Server with all the records, and then create a new blank Table with the current code properties. Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  |
  
<a name='Dapper_TQuery_TQueryTableExtensions_CompareDb'></a>
## TQueryTableExtensions.CompareDb Class
An object that contains comperasion information between code table fields, properties, and server database table defenitions. 
```csharp
public class TQueryTableExtensions.CompareDb
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CompareDb  
### Properties
<a name='Dapper_TQuery_TQueryTableExtensions_CompareDb_CodeField'></a>
## TQueryTableExtensions.CompareDb.CodeField Property
Field name on code class
```csharp
public string CodeField { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='Dapper_TQuery_TQueryTableExtensions_CompareDb_CodeType'></a>
## TQueryTableExtensions.CompareDb.CodeType Property
Field type on code class
```csharp
public System.Type CodeType { get; set; }
```
#### Property Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')
  
<a name='Dapper_TQuery_TQueryTableExtensions_CompareDb_Description'></a>
## TQueryTableExtensions.CompareDb.Description Property
Description of difference if any.
```csharp
public string Description { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='Dapper_TQuery_TQueryTableExtensions_CompareDb_ServerField'></a>
## TQueryTableExtensions.CompareDb.ServerField Property
Field name on server
```csharp
public string ServerField { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='Dapper_TQuery_TQueryTableExtensions_CompareDb_ServerType'></a>
## TQueryTableExtensions.CompareDb.ServerType Property
Field type on server
```csharp
public System.Type ServerType { get; set; }
```
#### Property Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')
  
<a name='Dapper_TQuery_TQueryTableExtensions_CompareDb_TableName'></a>
## TQueryTableExtensions.CompareDb.TableName Property
Table name
```csharp
public string TableName { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
  
### Enums
<a name='Dapper_TQuery_JoinType'></a>
## JoinType Enum
SQL Join Type enumeration
```csharp
public enum JoinType

```
#### Fields
<a name='Dapper_TQuery_JoinType_FullJoin'></a>
`FullJoin` 3  
FULL (OUTER) JOIN: Returns all records when there is a match in either left or right table
  
<a name='Dapper_TQuery_JoinType_InnerJoin'></a>
`InnerJoin` 0  
(INNER) JOIN: Returns records that have matching values in both tables
  
<a name='Dapper_TQuery_JoinType_LeftJoin'></a>
`LeftJoin` 1  
LEFT (OUTER) JOIN: Returns all records from the left table, and the matched records from the right table
  
<a name='Dapper_TQuery_JoinType_RightJoin'></a>
`RightJoin` 2  
RIGHT (OUTER) JOIN: Returns all records from the right table, and the matched records from the left table
  
  
<a name='Dapper_TQuery_SqlDialect'></a>
## SqlDialect Enum
SQL dialect enumeration
```csharp
public enum SqlDialect

```
#### Fields
<a name='Dapper_TQuery_SqlDialect_MySql'></a>
`MySql` 1  
MySql
  
<a name='Dapper_TQuery_SqlDialect_Oracle'></a>
`Oracle` 2  
Oracle
  
<a name='Dapper_TQuery_SqlDialect_PostgreSql'></a>
`PostgreSql` 4  
PostgreSql
  
<a name='Dapper_TQuery_SqlDialect_SQLite'></a>
`SQLite` 3  
SQLite
  
<a name='Dapper_TQuery_SqlDialect_SqlServer'></a>
`SqlServer` 0  
MS SQL Server
  
  
  
