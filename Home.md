在这个项目中，为 Entity 添加 Component 的操作没有像其他类似的 generic 项目中那样给 Component 里面包裹一个 value 的形式：
```csharp
public class ComponentData : IComponent 
{
    public IComponentData Data;
}

```
这样做好处是在 replace 和 add 的函数中可以直接传递指定类型的参数，可以少不少的代码
但这样做有个致命缺点：性能

`Entitas.IComponent` 在内部有对象池实现，所以我每次创建 Component 都是调用 `Entity.CreateComponent<T>(int index)` 函数，这正是 Entitas 有高性能表现的最重要原因

如果像上面那样包裹一个 data，让每次创建都传入一个 data 类，这个 data 类就没有对象池实现，会非常耗费性能  
哪怕自己对 data 实现了对象池，访问 data 时要多跳转一次指针，比较耗费性能，也重复实现了同样的逻辑