Ref: https://docs.jboss.org/weld/reference/latest/en-US/html/scopescontexts.html

There are a number of built-in scopes defined in the CDI specs. Cormo have implemented a handful of them:
- Pseudo-scopes:
  * [Dependent]
  * [Singleton]
- Normal-scope
  * [RequestScoped]. Cormo.Web is currently the only implementation, which attaches this scope against Http request context
  * [SessionScoped]. Cormo.Web is currently the only implementation, which attaches this scope against Http session

### Example:
```csharp
public interface IMyComponent {}

[RequestScoped]
public class MyComponent: IMyComponent
{
}

[Singleton]
public class MyService
{
  [Inject] IMyComponent _myComponent;
}
```

Notice that unlike most IoC frameworks in .NET, CDI spec (and therefore Cormo) specifically allows the dependencies between different scoped components, in this case a request-scoped MyComponent into a singleton MyService. At runtime, MyService will only receive a proxy of IMyComponent. Whenever MyService communicates with the IMyComponent proxy, Cormo will direct the call to the correct underlying reference of MyComponent depending on the current http-request in which the call is made.