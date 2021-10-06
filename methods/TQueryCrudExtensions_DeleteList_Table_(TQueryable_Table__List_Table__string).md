#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](Home#Dapper_TQuery_TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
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
`tQuery` [Dapper.TQuery.TQueryable&lt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions_DeleteList_Table_(TQueryable_Table__List_Table__string)#Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.DeleteList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the delete command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions_DeleteList_Table_(TQueryable_Table__List_Table__string)#Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_Table 'Dapper.TQuery.TQueryCrudExtensions.DeleteList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to delete.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table__string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column that contains the Key/Id that will be used to recognize the record to delete
  
