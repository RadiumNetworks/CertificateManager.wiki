The CertificateServices class is used to keep the database interaction logic out of the component pages.

It is injected into the pages.

### 1. The most simple query for certificate entries using a join on the tables SAN and EKU is

```c#
public IQueryable<ExtendedEntry> GetCertificateEntries(AppDbContext context)
{
    return context.Entry
        .Include(e => e.SAN)
        .Include(e => e.EKU)
        .Select(e => new ExtendedEntry
        {
            RequestId = e.RequestId,
            CAConfig = e.CAConfig,
            SerialNumber = e.SerialNumber,
            RequestCommonName = e.RequestCommonName,
            RequestCountryRegion = e.RequestCountryRegion,
            RequestCity = e.RequestCity,
            RequestOrganization = e.RequestOrganization,
            RequestOrganizationUnit = e.RequestOrganizationUnit,
            RequestEMailAddress = e.RequestEmailAddress,
            Owner = e.Owner,
            Notes = e.Notes,
            SubjectAlternativeNames = string.Join(", ", e.SAN.Select(s => s.SubjectAlternativeName)),
            EKUNames = string.Join(", ", e.EKU.Select(s => s.Name))
        });
}
```

### 2. To filter just on columns from the Entry table we use the overloaded call on the function to build an expression tree

```c#
        //https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/expression-trees/
        public IQueryable<ExtendedEntry> GetCertificateEntries(AppDbContext context, int? requestId, DateTime? expirationDate, System.Collections.Hashtable filterht)
        {
            //Starting with a full query
            IQueryable<Entry> query = context.Entry
                .Include(e => e.SAN)
                .Include(e => e.EKU);

            var parameter = Expression.Parameter(typeof(Entry), "e");
            Expression? combinedFilter = null;

            //possible combination of multiple expressions
            Expression CombineAnd(Expression? existing, Expression addition)
                => existing == null ? addition : Expression.AndAlso(existing, addition);

            //filter for integer type
            if (requestId.HasValue)
            {
                var Property = Expression.Property(parameter, "RequestId");
                var Equals = Expression.Equal(Property, Expression.Constant(requestId.Value));
                combinedFilter = CombineAnd(combinedFilter, Equals);
            }

            //filter for datetime type
            if (expirationDate.HasValue)
            {
                var Property = Expression.Property(parameter, "CertificateExpirationDate");
                var NotNull = Expression.NotEqual(Property,Expression.Constant(null, typeof(DateTime?)));
                var Value = Expression.Property(Property, nameof(Nullable<DateTime>.Value));
                var LessOrEqual = Expression.LessThanOrEqual(Value,Expression.Constant(expirationDate.Value));
                combinedFilter = CombineAnd(combinedFilter, Expression.AndAlso(NotNull, LessOrEqual));
            }

            //multiple string filters are dynamically combined into a hashtable
            foreach (string key in filterht.Keys)
            {
                if (filterht[key] != null && filterht[key] != "")
                {
                    var Property = Expression.Property(parameter, key);
                    var NotNull = Expression.NotEqual(Property, Expression.Constant(null, typeof(string)));
                    var Contains = Expression.Call(
                        Property,
                        typeof(string).GetMethod(nameof(string.Contains), new[] { typeof(string) })!,
                        Expression.Constant(filterht[key].ToString()));
                    combinedFilter = CombineAnd(combinedFilter, Expression.AndAlso(NotNull, Contains));
                }
            }

            //apply the combined query using a lambda statement
            if (combinedFilter != null)
            {
                var lambda = Expression.Lambda<Func<Entry, bool>>(combinedFilter, parameter);
                query = query.Where(lambda);
            }

            //data is again projected into the view model
            return query.Select(e => new ExtendedEntry
            {
                RequestId = e.RequestId,
                CAConfig = e.CAConfig,
                SerialNumber = e.SerialNumber,
                RequestCommonName = e.RequestCommonName,
                RequestCountryRegion = e.RequestCountryRegion,
                RequestCity = e.RequestCity,
                RequestOrganization = e.RequestOrganization,
                RequestOrganizationUnit = e.RequestOrganizationUnit,
                RequestEMailAddress = e.RequestEmailAddress,
                Owner = e.Owner,
                Notes = e.Notes,
                SubjectAlternativeNames = string.Join(", ", e.SAN.Select(s => s.SubjectAlternativeName)),
                EKUNames = string.Join(", ", e.EKU.Select(s => s.Name))
            });
        }
```

The function is called from within a component page

```c#
public int? requestId = null;
public DateTime? expirationDate = null;
System.Collections.Hashtable filterht = new System.Collections.Hashtable();

filterht["RequestCommonName"] = SubjectFilter;
filterht["Owner"] = OwnerFilter;
filterht["CertificateTemplate"] = TemplateFilter;
filterht["CAConfig"] = CAOption;
filterht["RequestDisposition"] = 9;

...

private IQueryable<ExtendedEntry> entry => certificateService.GetCertificateEntries(context, requestId, expirationDate, filterht);
```

### 3. To filter on columns from the joined tables we use another overloaded call on the function to build an expression tree

```c#
public IQueryable<ExtendedEntry> GetCertificateEntries(AppDbContext context, string searchstring, string columnname, Type table)
{
    IQueryable<Entry> query = context.Entry
        .Include(e => e.SAN)
        .Include(e => e.EKU);

    var parameter = Expression.Parameter(typeof(Entry), "e");
    Expression? combinedFilter = null;

    Expression CombineAnd(Expression? existing, Expression addition)
        => existing == null ? addition : Expression.AndAlso(existing, addition);

    if (!string.IsNullOrEmpty(columnname) && table != null && !string.IsNullOrEmpty(searchstring))
    {
        //creating the inner predicate on an attribute in the joined table
        var Parameter = Expression.Parameter(table, "k");
        var Property = Expression.Property(Parameter, columnname);
        var NotNull = Expression.NotEqual(Property, Expression.Constant(null, typeof(string)));
        var Contains = Expression.Call(
            Property,
            typeof(string).GetMethod(nameof(string.Contains), new[] { typeof(string) })!,
            Expression.Constant(searchstring));
        var Predicate = Expression.AndAlso(NotNull, Contains);
        
        //Resolve specific Enumerable.Any method to check whether elements exist
        //https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.any?view=net-10.0
        var anyMethod = typeof(Enumerable)
            .GetMethods()
            .First(m => m.Name == nameof(Enumerable.Any) && m.GetParameters().Length == 2)
            .MakeGenericMethod(table);

        //create filter specific to table 
        //https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions
        var Collection = Expression.Property(parameter, table.Name);
        if(table.Name == "EKU")
        {

            var Lambda = Expression.Lambda<Func<EKU, bool>>(Predicate, Parameter);
            var anyCall = Expression.Call(anyMethod, Collection, Lambda);
            combinedFilter = CombineAnd(combinedFilter, anyCall);
        }
        else
        {
            var Lambda = Expression.Lambda<Func<SAN, bool>>(Predicate, Parameter);
            var anyCall = Expression.Call(anyMethod, Collection, Lambda);
            combinedFilter = CombineAnd(combinedFilter, anyCall);
        }

    }

    if (combinedFilter != null)
    {
        var lambda = Expression.Lambda<Func<Entry, bool>>(combinedFilter, parameter);
        query = query.Where(lambda);
    }

    return query.Select(e => new ExtendedEntry
    {
        RequestId = e.RequestId,
        CAConfig = e.CAConfig,
        SerialNumber = e.SerialNumber,
        RequestCommonName = e.RequestCommonName,
        RequestCountryRegion = e.RequestCountryRegion,
        RequestCity = e.RequestCity,
        RequestOrganization = e.RequestOrganization,
        RequestOrganizationUnit = e.RequestOrganizationUnit,
        RequestEMailAddress = e.RequestEmailAddress,
        Owner = e.Owner,
        Notes = e.Notes,
        SubjectAlternativeNames = string.Join(", ", e.SAN.Select(s => s.SubjectAlternativeName)),
        EKUNames = string.Join(", ", e.EKU.Select(s => s.Name))
    });

}
```

This functions can again be called from a component page 

```c#
//Filter to word code in name column of EKU table
private IQueryable<ExtendedEntry> entry => certificateService.GetCertificateEntries(context, "CODE", "name", typeof(EKU));

//Filter to wildcard char in SubjectAlternativeName column in SAN table
private IQueryable<ExtendedEntry> entry => certificateService.GetCertificateEntries(context, "*", "SubjectAlternativeName", typeof(SAN));
```