#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](Home#Dapper_TQuery_TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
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
`tQuery` [Dapper.TQuery.TQueryable&lt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions_InsertAndReturnId_Table_(TQueryable_Table__Table)#Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')[&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the insert command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_entity'></a>
`entity` [Table](TQueryCrudExtensions_InsertAndReturnId_Table_(TQueryable_Table__Table)#Dapper_TQuery_TQueryCrudExtensions_InsertAndReturnId_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')  
An single entity to insert.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Identity id of the new inserted record.
