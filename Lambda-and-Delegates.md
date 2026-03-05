Dynamic Lambda functions in expression tree's

The first 2 statements can be changed / selected in code depending on the situation in the code <br/>
The method Multiply is only one of many possible methods <br/>
https://learn.microsoft.com/de-de/dotnet/api/system.linq.expressions.expression.greaterthan?view=net-8.0 <br/>
For more complex queries even dynamic calls to static method with variable parameters can be included using the call method <br/>
https://learn.microsoft.com/de-de/dotnet/api/system.linq.expressions.expression.call?view=net-10.0

```c#
//Definition of parameter type
ParameterExpression paramX = Expression.Parameter(typeof(int), "x");

//Expression to multiply the parameter with a constant number
BinaryExpression body = Expression.Multiply(paramX, Expression.Constant(2));

//Creating the lambda function
Expression<Func<int, int>> lambda = Expression.Lambda<Func<int, int>>(body, paramX);

//Here the "static" part is the declaration of the in/out parameter types that cannot be represented by variables,
// which leads to additional lines in the code

//compiling the lambda function
Func<int, int> compiled = lambda.Compile();

```

Func<int,int> is a delegate that uses an int value as input and an int value as output (last parameter)<br/>
https://learn.microsoft.com/de-de/dotnet/api/system.func-2?view=net-10.0<br/>
other used delegates in the code are action<....> or predicate<....><br/>
https://learn.microsoft.com/de-de/dotnet/api/system.action?view=net-10.0<br/>
https://learn.microsoft.com/de-de/dotnet/api/system.predicate-1?view=net-10.0