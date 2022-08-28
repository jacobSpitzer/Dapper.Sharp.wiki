#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.Insert&lt;Table&gt;(DbEc&lt;Table&gt;, Table) Method
Inserts an entity into table.
```csharp
public static void Insert<Table>(this DbEasyConnect.DbEc<Table> tQuery, Table entity);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_DbEc_Table__Table)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_DbEc_Table__Table)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_Insert_CoABZHF4CXN0_O39_8TZBw#Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_DbEc_Table__Table)_Table 'DbEasyConnect.TQueryCrudExtensions.Insert&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, Table).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the insert command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_DbEc_Table__Table)_entity'></a>
`entity` [Table](TQueryCrudExtensions_Insert_CoABZHF4CXN0_O39_8TZBw#Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_DbEc_Table__Table)_Table 'DbEasyConnect.TQueryCrudExtensions.Insert&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, Table).Table')  
An single entity to insert.
  
