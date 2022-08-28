#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.CreateTable&lt;Table&gt;(DbEc&lt;Table&gt;) Method
Creates a Table on the server database, based on the code table properties.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.
```csharp
public static void CreateTable<Table>(this DbEasyConnect.DbEc<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_DbEc_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_DbEc_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryTableExtensions_CreateTable_KAw0NUA5XgcnOifnF7qUHA#Dapper_TQuery_TQueryTableExtensions_CreateTable_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryTableExtensions.CreateTable&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the Create Table command.
  
