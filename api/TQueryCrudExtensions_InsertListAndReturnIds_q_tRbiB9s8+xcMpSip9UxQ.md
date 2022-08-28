#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(DbEc&lt;Table&gt;, List&lt;Table&gt;, string) Method
Inserts a list of entities into table and returns a list of identity ids.
```csharp
public static System.Collections.Generic.IEnumerable<int> InsertListAndReturnIds<Table>(this DbEasyConnect.DbEc<Table> tQuery, System.Collections.Generic.List<Table> entities, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_InsertListAndReturnIds_q_tRbiB9s8+xcMpSip9UxQ#Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_Table 'DbEasyConnect.TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the insert command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_entities'></a>
`entities` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Table](TQueryCrudExtensions_InsertListAndReturnIds_q_tRbiB9s8+xcMpSip9UxQ#Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_Table 'DbEasyConnect.TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of entities to insert.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_InsertListAndReturnIds_Table_(Dapper_TQuery_DbEc_Table__System_Collections_Generic_List_Table__string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column that contains the Key/Id that will be used to return
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
List of identity ids of the new inserted records.
