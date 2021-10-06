#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryCrudExtensions Class
Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.  
```csharp
public static class TQueryCrudExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryCrudExtensions  
### Methods
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryCrudExtensions.Delete&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Deletes all records of the TQuery recordset on the database table.    
```csharp
public static int Delete<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the update command.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records deleted successfully.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)'></a>
## TQueryCrudExtensions.Delete&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string) Method
Deletes an entity from table.  
```csharp
public static void Delete<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, Table entity, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the delete command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_entity'></a>
`entity` [Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string).Table')  
An single entity to delete.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryCrudExtensions.Delete&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Deletes all records of the TQuery recordset on the database table.    
```csharp
public static Dapper.TQuery.TQueryableDelete<Table> Delete<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the update command.  
  
#### Returns
[Dapper.TQuery.TQueryableDelete&lt;](TQueryableDelete_T_.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableDelete_T_.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')  
An [TQueryableDelete&lt;T&gt;](TQueryableDelete_T_.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;') instance, which the SQL command will delete records in the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will return the number of records deleted successfully.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)'></a>
## TQueryCrudExtensions.DeleteList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string) Method
Deletes a list of entities from table.  
```csharp
public static void DeleteList<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Collections.Generic.List<Table> entities, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.DeleteList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the delete command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.DeleteList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to delete.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column that contains the Key/Id that will be used to recognize the record to delete
  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)'></a>
## TQueryCrudExtensions.Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long, string) Method
Returns a single entity by a single id from table.  
Id must be marked with [Key] attribute.  
```csharp
public static Table Find<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, long id, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long, string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;').
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_id'></a>
`id` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
Id of the entity to get, must be marked with [Key] attribute
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
#### Returns
[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long, string).Table')  
The record in TQuery recordset with the given id, or NULL if id not found.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)'></a>
## TQueryCrudExtensions.Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long[], string) Method
Returns a list of entities from table by a list of given ids.  
Id must be marked with [Key] attribute.  
```csharp
public static System.Collections.Generic.IEnumerable<Table> Find<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, long[] ids, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long[], string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;').
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_ids'></a>
`ids` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Id of the entity to get, must be marked with [Key] attribute
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long[], string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The records in TQuery recordset with the given ids, or NULL if no id was found.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryCrudExtensions.GetAll&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Returns a list of all entities from table.  
```csharp
public static System.Collections.Generic.IEnumerable<Table> GetAll<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;').
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All records in TQuery table.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)'></a>
## TQueryCrudExtensions.Insert&lt;Table&gt;(TQueryable&lt;Table&gt;, Table) Method
Inserts an entity into table.  
```csharp
public static void Insert<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, Table entity);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.Insert&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the insert command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_entity'></a>
`entity` [Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.Insert&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')  
An single entity to insert.  
  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)'></a>
## TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(TQueryable&lt;Table&gt;, Table) Method
Inserts an entity into table and returns identity id.  
```csharp
public static int InsertAndReturnId<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, Table entity);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the insert command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_entity'></a>
`entity` [Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')  
An single entity to insert.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Identity id of the new inserted record.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)'></a>
## TQueryCrudExtensions.InsertList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;) Method
Inserts a list of entities into table.  
```csharp
public static void InsertList<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Collections.Generic.List<Table> entities);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the insert command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to insert.  
  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)'></a>
## TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string) Method
Inserts a list of entities into table and returns a list of identity ids.  
```csharp
public static System.Collections.Generic.IEnumerable<int> InsertListAndReturnIds<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Collections.Generic.List<Table> entities, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the insert command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to insert.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column that contains the Key/Id that will be used to return
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
List of identity ids of the new inserted records.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)'></a>
## TQueryCrudExtensions.Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;) Method
Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).    
```csharp
public static int Update<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,Table>> expression);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the update command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_expression'></a>
`expression` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
The columns to be updated with their new value assignment.  
Example: TQuery<Sample>().Update(x => new Sample { MyProperty = x.MyInteger + 5, MyString = null, MyBool = true, MyOtherString = "something" })  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records updated successfully.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__Table_string)'></a>
## TQueryCrudExtensions.Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string) Method
Updates an entity in table.  
```csharp
public static void Update<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, Table entity, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the update command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_entity'></a>
`entity` [Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string).Table')  
An single entity to update.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)'></a>
## TQueryCrudExtensions.Update&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;) Method
Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).    
```csharp
public static Dapper.TQuery.TQueryableUpdate<Table> Update<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,Table>> assignment);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the update command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_assignment'></a>
`assignment` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
The columns to be updated with their new value assignment.  
Example: TQuery<Sample>().Update(x => new Sample { MyProperty = x.MyInteger + 5, MyString = null, MyBool = true, MyOtherString = "something" })  
  
#### Returns
[Dapper.TQuery.TQueryableUpdate&lt;](TQueryableUpdate_T_.md 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](TQueryableUpdate_T_.md 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;')  
An [TQueryableUpdate&lt;T&gt;](TQueryableUpdate_T_.md 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;') instance, which the SQL command will update records in the database, and [Execute()](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will return the number of records updated successfully.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_UpdateList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)'></a>
## TQueryCrudExtensions.UpdateList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string) Method
Updates a list of entities in table.  
```csharp
public static void UpdateList<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Collections.Generic.List<Table> entities, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_UpdateList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_UpdateList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_UpdateList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.UpdateList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the update command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_UpdateList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions.md#Dapper_TQuery_TQueryCrudExtensions_UpdateList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.UpdateList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to update.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_UpdateList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column that contains the Key/Id that will be used to recognize the record to update
  
  
