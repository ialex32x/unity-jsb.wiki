
```c
// quickjs.c

// 1: 
// 在不存在log2的情况下提供替代的 log2 
#if defined(JSB_DEF_LOG2)
static double log2(double v) { return log(v) / log(2.0); }
#endif

// 2:
// make JS_GetActiveFunction extern
JSValueConst JS_GetActiveFunction(JSContext *ctx) { }

```
