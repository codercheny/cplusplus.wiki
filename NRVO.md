# `NRVO` 和 `RVO`

`named return value optimization` 具名返回值优化。
`return value optimization` 返回值优化。

*   `NRVO` 如今被视为标准 `C++` 编译器的一个义不容辞的优化操作；
*   `NRVO` 的本质是优化悼拷贝构造函数；
*   `RVO` 的作用是消除函数返回时产生的临时对象；

# 饱受争议

*   优化由编译器完成，是否真的完成，并不十分清楚；
*   一旦函数变得比较复杂，优化也就变得比较难以施行；
*   优化由编译器完成，无法预测程序的真实执行情况；

# 副作用

`NRVO` 会抑制 `copy constructor` 的调用。

# `RVO` 伪代码

```c++
X bar()
{
    X xx;
    // ... 处理xx
    return xx;
}

// RVO
void bar(X &__result)
{
    X xx; // defalut construct 被调用

    // ... 处理xx
 
    // 调用拷贝构造函数
    __result.X::X(xx);
    return;
}
```

`bar()` 的伪代码：
```c++
X temp; // 定义而不构造
(bar(temp), temp);
```

`X x = bar()` 的伪代码：
```c++
X x; // 定义而不构造
bar(x);
```
> 省略了一次将函数返回值复制到临时对象的过程。

# `NRVO` 伪代码

```c++
X bar()
{
    X xx;
    // ... 处理xx
    return xx;
}

// NRVO
void bar(X &__result)
{
    // defalut construct 被调用
    // C++伪码
    __result.X::X();
 
    // ... 直接处理__result
    // 没有调用拷贝构造函数
    return;
}
```

# 代码分析

`VC2010` 中打开 `NRVO` 的方式：【属性】->【配置属性】->【C/C++】->【优化】->【/O2】

>   没有 `explicity copy constructor`，`NRVO` 也会作用；

```c++
#include <iostream>
#include <time.h>
#include <string.h>

#if !defined(__GNUC__)
#   include <windows.h>
#else
unsigned long GetTickCount() {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec * 1000 + ts.tv_nsec / 1000000;
}
#endif

using std::cout;
using std::endl;

class Test {
    friend Test function1(int);
    friend Test function2(int);
public:
    Test() { memset(array, 0, sizeof(array)); }
    ~Test() {}
private:
    int array[100];
};
 
Test function1(int val) {
    Test local;
    local.array[0]  = val;
    local.array[99] = val;
    return local;
}
 
Test function2(int val) {
    Test local, local2;
    local.array[0]  = val;
    local.array[99] = val;
    if (val < 0) return local2;
    return local; // return 不同的对象，编译器傻眼了，不执行 NRVO
}
 
int main()
{
    Test * array = new Test[100];
    unsigned long start;
 
    // function1
    start = GetTickCount();
    for (int loop = 0; loop < 1000000; ++loop)
        array[loop % 100] = function1(loop);
 
    cout << "function1 with NRVO. Used time: " << GetTickCount() - start << "ms" << endl;
 
    // function2
    start = GetTickCount();
    for (int loop = 0; loop < 1000000; ++loop)
        array[loop % 100] = function2(loop);
 
    cout << "function2 without NRVO. Used time: " << GetTickCount() - start << "ms" << endl;

    delete[] array;
    return 0;
}
```

**打开优化**

编译命令 `windows` `cl /O2 nrvo.cpp` ；`linux` `g++ nrvo.cpp` ，执行结果：

```
function1 with NRVO. Used time: 31ms
function2 without NRVO. Used time: 93ms
```

**关闭优化**

编译命令 `windows` `cl nrvo.cpp` ；`linux` `g++ -fno-elide-constructors nrvo.cpp`，执行结果：

```
function1 with NRVO. Used time: 78ms
function2 without NRVO. Used time: 94ms
```

# 验证对象的构造与析构

```c++
#include <iostream>
#include <string.h>
#if !defined(__GNUC__)
#   define __PRETTY_FUNCTION__ __FUNCSIG__
#endif

using std::cout;
using std::endl;

class Test {
    friend Test function(int);
public:
    Test() { 
        cout << __PRETTY_FUNCTION__ << endl; 
    }
    ~Test() { 
        cout << __PRETTY_FUNCTION__ << endl; 
    }
    Test(const Test & t) { 
        memcpy(this, &t, sizeof(Test));
        cout << __PRETTY_FUNCTION__ << endl; 
    }
private:
    int array[100];
};
 
Test function(int val) {
    Test local;
    local.array[0]  = val;
    local.array[99] = val;
    return local;
}

int main()
{
    //! 分情况讨论
    return 0;
}
```

## 情况一

```c++
Test t = function(2);
```

**关闭优化 `cl nrvo.cpp`**

```
class Test __cdecl function(int)
__thiscall Test::Test(void)
__thiscall Test::Test(const class Test &)
__thiscall Test::~Test(void)
__thiscall Test::~Test(void)
```

>  `vc` 编译器默认会通过 `RVO`（返回值优化）优化掉函数 `function` 返回的临时对象。`g++` 编译器在关闭优化的情况下，`function` 返回的临时对象会被如实创建，验证指令：`g++ -fno-elide-constructors nrvo.cpp` 。

**打开优化 `cl /O2 nrvo.cpp`**

```
class Test __cdecl function(int)
__thiscall Test::Test(void)
__thiscall Test::~Test(void)
```

## 情况二

```c++
Test t;
t = foo1(2);
```

**关闭优化 `cl nrvo.cpp`**

```
__thiscall Test::Test(void)
class Test __cdecl function(int)
__thiscall Test::Test(void)
__thiscall Test::Test(const class Test &)
__thiscall Test::~Test(void)
__thiscall Test::~Test(void)
__thiscall Test::~Test(void)
```

**打开优化 `cl /O2 nrvo.cpp`**

```
__thiscall Test::Test(void)
class Test __cdecl function(int)
__thiscall Test::Test(void)
__thiscall Test::~Test(void)
__thiscall Test::~Test(void)
```

## 情况三

定义 `copy assignment constructor` ：

```c++
Test & operator =(const Test & t) {
	memcpy(this, &t, sizeof(Test));
    cout << __PRETTY_FUNCTION__ << endl; 
    return *this;
}
```

```
Test t;
t = foo1(2);
```

**关闭优化 `cl nrvo.cpp`**

```
__thiscall Test::Test(void)
class Test __cdecl function(int)
__thiscall Test::Test(void)
__thiscall Test::Test(const class Test &)
__thiscall Test::~Test(void)
class Test &__thiscall Test::operator =(const class Test &)
__thiscall Test::~Test(void)
__thiscall Test::~Test(void)
```

**打开优化 `cl /O2 nrvo.cpp`**

```
__thiscall Test::Test(void)
class Test __cdecl function(int)
__thiscall Test::Test(void)
class Test &__thiscall Test::operator =(const class Test &)
__thiscall Test::~Test(void)
__thiscall Test::~Test(void)
```

>   定义 `copy assignment constructor` 并不会影响到 `NRVO` ，并且它不会创建对象。

