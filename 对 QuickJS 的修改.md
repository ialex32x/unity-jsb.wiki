
```c
// quickjs.h
// 直接定义 CONFIG_VERSION (原makefile操作)

#ifndef CONFIG_VERSION
#define CONFIG_VERSION "2020-04-12"
#endif
```

```c
// quickjs.c
// 在不存在log2的情况下提供替代的 log2 

#if defined(JSB_DEF_LOG2)
static double log2(double v) { return log(v) / log(2.0); }
#endif
```

```c
// quickjs.c
// 添加 || defined(CONFIG_DISABLE_STACK_CHECK)

#if !defined(CONFIG_STACK_CHECK) || defined(CONFIG_DISABLE_STACK_CHECK)
/* no stack limitation */
static inline uint8_t *js_get_stack_pointer(void)
{
    return NULL;
}
```

```c
// quickjs.c
// make JS_GetActiveFunction extern

JSValueConst JS_GetActiveFunction(JSContext *ctx) { }
```

```c
// quickjs.c
// make js_string_compare extern 

/* return < 0, 0 or > 0 */
int js_string_compare(JSContext *ctx,
                             const JSString *p1, const JSString *p2)

```

```c
// quickjs.c
// add #elif defined(__ANDROID__)
// change to 'return 0;'

/* default memory allocation functions with memory limitation */
static inline size_t js_def_malloc_usable_size(void *ptr)
{
#if defined(__APPLE__)
    return malloc_size(ptr);
#elif defined(_WIN32)
    return _msize(ptr);
#elif defined(EMSCRIPTEN)
    return 0;
#elif defined(__ANDROID__)
    return 0;
#elif defined(__linux__)
    return malloc_usable_size(ptr);
#else
    /* change this to `return 0;` if compilation fails */
    return 0;
#endif
}
```

```c
#if defined(__APPLE__)
// https://stackoverflow.com/questions/5167269/clock-gettime-alternative-in-mac-os-x
// not best solution
#include <mach/mach_time.h>
#ifndef CLOCK_REALTIME
#define CLOCK_REALTIME 0
int clock_gettime(int clk_id, struct timespec *t){
    mach_timebase_info_data_t timebase;
    mach_timebase_info(&timebase);
    uint64_t time;
    time = mach_absolute_time();
    double nseconds = ((double)time * (double)timebase.numer)/((double)timebase.denom);
    double seconds = ((double)time * (double)timebase.numer)/((double)timebase.denom * 1e9);
    t->tv_sec = seconds;
    t->tv_nsec = nseconds;
    return 0;
}
#endif
#endif
```