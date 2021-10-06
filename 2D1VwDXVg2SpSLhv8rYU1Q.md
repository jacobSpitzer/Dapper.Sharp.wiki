#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery')
## JoinType Enum
SQL Join Type enumeration  
```csharp
public enum JoinType

```
#### Fields
<a name='Dapper_TQuery_JoinType_FullJoin'></a>
`FullJoin` 3  
FULL (OUTER) JOIN: Returns all records when there is a match in either left or right table  
  
<a name='Dapper_TQuery_JoinType_InnerJoin'></a>
`InnerJoin` 0  
(INNER) JOIN: Returns records that have matching values in both tables  
  
<a name='Dapper_TQuery_JoinType_LeftJoin'></a>
`LeftJoin` 1  
LEFT (OUTER) JOIN: Returns all records from the left table, and the matched records from the right table  
  
<a name='Dapper_TQuery_JoinType_RightJoin'></a>
`RightJoin` 2  
RIGHT (OUTER) JOIN: Returns all records from the right table, and the matched records from the left table  
  
