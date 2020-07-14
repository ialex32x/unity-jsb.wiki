
# ref/out 参数的处理
带 ref/out 参数的 C# 函数映射到 JS 函数时, 非out参数为 JS 传入参数, ref/out参数将于原返回值一起作为 JS object 返回.
```cs
static void foo(out int x, int y, out int z, ref int w) 
{
  x = 1;
  z = y;
  w = w + x;
}
```

```js
// 对应 d.ts
// function foo(y: number, w: number): { x: number, z: number, w: number}

let { x, z, w } = foo(1, 2); // foo(y = 1, w = 2);
assert(x == 1);
// 或者 
let o = foo(1, 2);
print(o.x);
```

# Delegate 交互
```cs

```

# Event 交互
event 字段会在 JS 生成对应的 on/off 操作对象
```cs
class Foo {
  event Action onEvent;
  static event Action onStaticEvent;
}
```
```ts
let foo = new Foo();
foo.onEvent.on(() => print("invoke"));

function handler() {
  print("invoke");
}
Foo.onStaticEvent.on(handler);  // 监听事件
Foo.onStaticEvent.off(handler); // 解除监听
```

# Nullable<T> 处理
* 可空类型对应 ```jsb.Nullable<T>``` (实际等价于非空类型声明)

