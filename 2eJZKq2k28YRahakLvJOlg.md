#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](fZ8txw2z7H9ep7lKDHvHrg.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Removes a Table from the server database if exists.  
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> DropTableIfExists<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](2eJZKq2k28YRahakLvJOlg.md#Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Drop Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](9R8_zrF13CJ9Fu4079np7A.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](2eJZKq2k28YRahakLvJOlg.md#Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](9R8_zrF13CJ9Fu4079np7A.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](9R8_zrF13CJ9Fu4079np7A.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will remove the Table from the database, and [Execute()](PQ4i5OTZ4Nbao8vVoMtnPw.md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Drop Table command.  
