#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryStartExtensions](TQueryStartExtensions 'DbEasyConnect.TQueryStartExtensions')
## TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(DbEcExtended&lt;Table&gt;, string, string) Method
Replaces parts of the TQuery SQL command.<br/>
Use this method to replace any part of the SQL string according to the Database language.
```csharp
public static DbEasyConnect.DbEcExtended<Table> ReplaceInSqlString<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery, string oldValue, string newValue);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string_string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string_string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryStartExtensions_ReplaceInSqlString_CVTApwTP6ReCwA5UH99rFQ#Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string_string)_Table 'DbEasyConnect.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string, string).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the queryable table to apply the predicate to.
  
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string_string)_oldValue'></a>
`oldValue` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Old value
  
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string_string)_newValue'></a>
`newValue` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
New value
  
#### Returns
[DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryStartExtensions_ReplaceInSqlString_CVTApwTP6ReCwA5UH99rFQ#Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string_string)_Table 'DbEasyConnect.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string, string).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') instanse with the updated SQL command.
