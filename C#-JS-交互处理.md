
# ref/out 参数的处理
```cs
static void foo(out int x, out in y) 
{
  x = 1; y = 2;
}
```

```js
let { x, y } = foo();
assert(x == 1);
```

# Delegate 的处理
```cs

```
