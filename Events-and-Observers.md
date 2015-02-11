Reference: https://docs.jboss.org/weld/reference/latest/en-US/html/events.html

### Example
```csharp
// This component triggers an event
public class Foo
{
  [Inject] Events<LoggedIn> _loggedInEvents;

  public void Login(User user)
  {
      _loggedInEvents.Trigger(new LoggedIn(user));
  }
}

// This component receives the event
public class Bar
{
  public void OnLoggedIn([Observes] LoggedIn evt, MyOtherInjectableComponent stuff)
  {
     /* handles */
  }
}
```

### Qualifiers support
Injection:
```csharp
[Inject, Admin] Events<LoggedIn> _loggedInEvents;
```
Observer:
```csharp
public void OnLoggedIn([Observes, Admin] LoggedIn evt, MyOtherInjectableComponent stuff) { }
```

### Generics
This should also supports generics and constraints resolutions. As an example:
```csharp
public void OnCreated<T>([Observes] EntityCreated<T> evt, Repository<T> repo) 
    where T: IAuditable
{
   /* handles */
}
```