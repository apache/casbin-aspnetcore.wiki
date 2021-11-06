1. Check the interfaces change:
- IEnforcerProvider
```csharp
public interface IEnforcerProvider
{
    // Before
    public Enforcer? GetEnforcer();
    // Now
    public IEnforcer? GetEnforcer();
}
```
- ICasbinModelProvider
```csharp
public interface ICasbinModelProvider
{
    // Before
    public Enforcer? GetEnforcer();
    // Now
    public IModel? GetModel();
}
```