#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Creates a Table on the server database if not exists, based on the code table properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static void CreateTableIfNotExists<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions_CreateTableIfNotExists_U6MQPWiXRRZlsnvpBbOrQQ.md#Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Create Table command.  
  
