#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryCrudExtensions Class
Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.  
```csharp
public static class TQueryCrudExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryCrudExtensions  

| Methods | |
| :--- | :--- |
| [Delete&lt;Table&gt;(TQueryable&lt;Table&gt;)](c8MVlXRzZnbp1la_GR5r3Q.md 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Deletes all records of the TQuery recordset on the database table.  <br/> |
| [Delete&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string)](f1KYhsuWvInzF7QfWTSa_g.md 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string)') | Deletes an entity from table.<br/> |
| [Delete&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](tOGos8mchZKUAXyi9lN85Q.md 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Deletes all records of the TQuery recordset on the database table.  <br/> |
| [DeleteList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](JYPBZEU+fJiKbsmgsa+55g.md 'Dapper.TQuery.TQueryCrudExtensions.DeleteList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Deletes a list of entities from table.<br/> |
| [Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long, string)](VtWpRU4u9f4BU4FQdsMGSQ.md 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long, string)') | Returns a single entity by a single id from table.<br/>Id must be marked with [Key] attribute.<br/> |
| [Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long[], string)](E+jZAnYohMBLaRnVAeMysQ.md 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long[], string)') | Returns a list of entities from table by a list of given ids.<br/>Id must be marked with [Key] attribute.<br/> |
| [GetAll&lt;Table&gt;(TQueryable&lt;Table&gt;)](Hx+Gc0xpuAzx0WU+2D1pgg.md 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Returns a list of all entities from table.<br/> |
| [Insert&lt;Table&gt;(TQueryable&lt;Table&gt;, Table)](CoABZHF4CXN0_O39_8TZBw.md 'Dapper.TQuery.TQueryCrudExtensions.Insert&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table)') | Inserts an entity into table.<br/> |
| [InsertAndReturnId&lt;Table&gt;(TQueryable&lt;Table&gt;, Table)](HpxaDhNHaBk56m7UNlnRVA.md 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table)') | Inserts an entity into table and returns identity id.<br/> |
| [InsertList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;)](0hNKJ8HLyHXYXWRJblCD1Q.md 'Dapper.TQuery.TQueryCrudExtensions.InsertList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;)') | Inserts a list of entities into table.<br/> |
| [InsertListAndReturnIds&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](q_tRbiB9s8+xcMpSip9UxQ.md 'Dapper.TQuery.TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Inserts a list of entities into table and returns a list of identity ids.<br/> |
| [Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;)](MMlny54ZnKx8yi2uhWw_iw.md 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;)') | Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).  <br/> |
| [Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string)](SIykhQKQpb7CtXSLtcz+Dw.md 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string)') | Updates an entity in table.<br/> |
| [Update&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;)](8ptvJeu7jTSFfxPme7rmVA.md 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;)') | Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).  <br/> |
| [UpdateList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](zEcO5exNzgtu2yAybII8ig.md 'Dapper.TQuery.TQueryCrudExtensions.UpdateList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Updates a list of entities in table.<br/> |
