#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(DbEcExtended&lt;Table&gt;) Method
Creates a Table on the server database if not exists, based on the code table properties.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.
```csharp
public static DbEasyConnect.DbEcCreate<Table> CreateTableIfNotExists<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_DbEcExtended_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryTableExtensions_CreateTableIfNotExists_p65htqrS8npPk16jfYpmDw#Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') to perform the Create Table command.
  
#### Returns
[DbEasyConnect.DbEcCreate&lt;](DbEcCreate_T_ 'DbEasyConnect.DbEcCreate&lt;T&gt;')[Table](TQueryTableExtensions_CreateTableIfNotExists_p65htqrS8npPk16jfYpmDw#Dapper_TQuery_TQueryTableExtensions_CreateTableIfNotExists_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryTableExtensions.CreateTableIfNotExists&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcCreate_T_ 'DbEasyConnect.DbEcCreate&lt;T&gt;')  
An [DbEcCreate&lt;T&gt;](DbEcCreate_T_ 'DbEasyConnect.DbEcCreate&lt;T&gt;') instance, which the SQL command will Create the Table in the database, and [Execute()](TQueryExecute_T__Execute() 'DbEasyConnect.TQueryExecute&lt;T&gt;.Execute()') will execute the Create Table command.
