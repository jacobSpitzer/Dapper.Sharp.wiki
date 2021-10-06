#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](fZ7uhO0WoqwdKuNygBA5Og.md 'Dapper.TQuery.TQueryCrudExtensions')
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
`tQuery` [Dapper.TQuery.TQueryable&lt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](CoABZHF4CXN0_O39_8TZBw.md#Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.Insert&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')[&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the insert command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_entity'></a>
`entity` [Table](CoABZHF4CXN0_O39_8TZBw.md#Dapper_TQuery_TQueryCrudExtensions_Insert_Table_(Dapper_TQuery_TQueryable_Table__Table)_Table 'Dapper.TQuery.TQueryCrudExtensions.Insert&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table).Table')  
An single entity to insert.  
  
