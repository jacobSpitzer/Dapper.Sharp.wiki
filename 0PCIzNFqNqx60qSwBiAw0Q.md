#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](kJCAWyK18vS6AbJYP2iqew.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.First&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset.  
```csharp
public static Table First<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](0PCIzNFqNqx60qSwBiAw0Q.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;').  
  
#### Returns
[Table](0PCIzNFqNqx60qSwBiAw0Q.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')  
The first record in the TQuery recordset.  
