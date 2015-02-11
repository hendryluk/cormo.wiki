Ref: https://docs.jboss.org/weld/reference/latest/en-US/html/scopescontexts.html

There are a number of built-in scopes defined in the CDI specs. Cormo have implemented a handful of them:
- Pseudo-scopes:
  * [Dependent]
  * [Singleton]
- Normal-scope
  * [RequestScoped]. Cormo.Web currently provides the only implementation, which attaches this scope against Http request context. Cormo.Messaging will also provide an implementation which attaches this scope with each message.
  * [SessionScoped]. Cormo.Web currently provides the only implementation, which attaches this scope against Http session. Como.Messaging will also provide an implementation which attaches the scope within the context of an EIP flow (e.g. with ESB or Spring Integration)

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