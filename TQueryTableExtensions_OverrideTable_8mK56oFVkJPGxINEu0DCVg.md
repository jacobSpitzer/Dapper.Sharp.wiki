#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.OverrideTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Overrides a Table on the server database, based on the code table properties.   
Caution! This action will DELETE the current table on the Server with all the records, and then create a new blank Table with the current code properties.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> OverrideTable<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions_OverrideTable_8mK56oFVkJPGxINEu0DCVg.md#Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.OverrideTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Override Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions_OverrideTable_8mK56oFVkJPGxINEu0DCVg.md#Dapper_TQuery_TQueryTableExtensions_OverrideTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.OverrideTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will Override the Table in the database, and [Execute()](TQueryExecute_T__Execute().md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Override Table command.  
