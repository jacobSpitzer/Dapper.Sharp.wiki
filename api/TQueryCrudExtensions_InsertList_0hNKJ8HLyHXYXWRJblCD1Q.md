#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.InsertList&lt;Table&gt;(DbEc&lt;Table&gt;, List&lt;Table&gt;) Method
Inserts a list of entities into table.
```csharp
public static void InsertList<Table>(this DbEasyConnect.DbEc<Table> tQuery, System.Collections.Generic.List<Table> entities);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_InsertList_0hNKJ8HLyHXYXWRJblCD1Q#Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table_)_Table 'DbEasyConnect.TQueryCrudExtensions.InsertList&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the insert command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table_)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions_InsertList_0hNKJ8HLyHXYXWRJblCD1Q#Dapper_TQuery_TQueryCrudExtensions_InsertList_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table_)_Table 'DbEasyConnect.TQueryCrudExtensions.InsertList&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to insert.
  
