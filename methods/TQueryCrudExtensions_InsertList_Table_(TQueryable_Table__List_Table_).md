#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](Home#Dapper_TQuery_TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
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
`tQuery` [Dapper.TQuery.TQueryable&lt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions_InsertList_Table_(TQueryable_Table__List_Table_)#Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;).Table')[&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the insert command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions_InsertList_Table_(TQueryable_Table__List_Table_)#Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_TQueryable_Table__System_Collections_Generic_List_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.InsertList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to insert.
  
