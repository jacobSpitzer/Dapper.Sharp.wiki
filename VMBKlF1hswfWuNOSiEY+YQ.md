#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](kJCAWyK18vS6AbJYP2iqew.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.Skip&lt;Table&gt;(TQueryable&lt;Table&gt;, int) Method
Bypasses a specified number of records in a TQuery recordset and then returns the remaining records.  
```csharp
public static Dapper.TQuery.TQueryable<Table> Skip<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, int count);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](VMBKlF1hswfWuNOSiEY+YQ.md#Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Skip&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records to skip before returning the remaining records.
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](VMBKlF1hswfWuNOSiEY+YQ.md#Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Skip&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains records that occur after the specified   
            index in the TQuery recordset.
