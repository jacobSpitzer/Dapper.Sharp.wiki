#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.DeleteList&lt;Table&gt;(DbEc&lt;Table&gt;, List&lt;Table&gt;, string) Method
Deletes a list of entities from table.
```csharp
public static void DeleteList<Table>(this DbEasyConnect.DbEc<Table> tQuery, System.Collections.Generic.List<Table> entities, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_DeleteList_JYPBZEU+fJiKbsmgsa+55g#Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_Table 'DbEasyConnect.TQueryCrudExtensions.DeleteList&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the delete command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions_DeleteList_JYPBZEU+fJiKbsmgsa+55g#Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_Table 'DbEasyConnect.TQueryCrudExtensions.DeleteList&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to delete.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_DeleteList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column that contains the Key/Id that will be used to recognize the record to delete
  
