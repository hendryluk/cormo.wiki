# Getting Started
## Nuget:
```
Install-Package Cormo.Data.EntityFramework
```

## Ready to use
```csharp
public class Product
{
   public string Name {get; set;}
}
[RestController]
public class ProductsController
{
  [Inject] IDataSet<Product> _products;

  [Route("product"), HttpPost]
  public void AddProduct(string name)
  {
     _products.Add(new Product {Name = name});
  }
}
```

## Transactions
```csharp
[Transactional]
public void AddProduct(string name)
{
  /* ... */
}
```

## Audit
```csharp
public class Person
{
   public string Name {get; set;}

   [CreatedDate]
   public DateTime CreatedAt {get; set;}
   [CreatedBy]
   public FooUser CreatedBy {get; set;}
   [LastModifiedDate]
   public DateTime LastModifiedAt {get; set;}
   [LastModifiedBy]
   public FooUser LastModifiedBy {get; set;}
}

public class LoginProducer
{
   [Producer, Auditor] FooUser GetCurrentUser()
   {
       /* return current user, e.g. from identity, Cormo.Security, or session? */
   }
}
```