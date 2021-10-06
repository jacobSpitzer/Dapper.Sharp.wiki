#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[Evaluator](F5PP+eUoSVoGA0PVrXXcSw.md 'Dapper.TQuery.Evaluator')
## Evaluator.PartialEval(Expression, Func&lt;Expression,bool&gt;) Method
Performs evaluation and replacement of independent sub-trees  
```csharp
public static System.Linq.Expressions.Expression PartialEval(System.Linq.Expressions.Expression expression, System.Func<System.Linq.Expressions.Expression,bool> fnCanBeEvaluated);
```
#### Parameters
<a name='Dapper_TQuery_Evaluator_PartialEval(System_Linq_Expressions_Expression_System_Func_System_Linq_Expressions_Expression_bool_)_expression'></a>
`expression` [System.Linq.Expressions.Expression](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression')  
The root of the expression tree.
  
<a name='Dapper_TQuery_Evaluator_PartialEval(System_Linq_Expressions_Expression_System_Func_System_Linq_Expressions_Expression_bool_)_fnCanBeEvaluated'></a>
`fnCanBeEvaluated` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Linq.Expressions.Expression](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A function that decides whether a given expression node can be part of the local function.
  
#### Returns
[System.Linq.Expressions.Expression](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression')  
A new tree with sub-trees evaluated and replaced.
