# `std::function`

原型：

```c++
template< class R, class... Args >
class function<R(Args...)>;
```
> `R` 是返回值类型，`Args` 是函数的参数类型。它的作用是将函数对象化，进一步深化以数据为中心（封装）的面相对象思想。

## `std::function` 是用来干嘛的？

`std::function` 是一种通用的函数包装器，它的实例能存储、复制及调用任何可调用 (`Callable`) 目标——函数、`lambda` 表达式、`bind` 表达式或其他函数对象，还有指向成员函数指针和指向数据成员指针。

存储的可调用对象被称为 `std::function` 的目标。若 `std::function` 不含目标，则称它为空。调用空 `std::function` 的目标导致抛出 `std::bad_function_call` 异常。

`std::function` 对象是对 `C++` 中现有的可调用实体的一种类型安全的包装（我们知道像函数指针这类可调用实体，是类型不安全的）。它可以对 `C++` 中各种可调用实体进行封装，形成一个新的可调用的 `std::function` 对象，这样我们就可以像传递普通对象一样传递可调用实体，从而解决类型安全的问题。


> `std::function` 对象最大的用处就是实现函数回调，但需要注意，它不能被用来检查相等或者不相等，但是可以与 `NULL` 进行比较。

## 实例化

实例化一个 `std::function` 对象：

```c++
std::function<void ()> f1;
std::function<int (int, int)> f2;
```


## 使用方法

```c++
#include <iostream>
#include <functional>

typedef std::function<int (int)> Functional;

int FunctionTest(int type) {
    return type;
}

auto lambda = [](int type)->int{ return type; };

class Functor {
public:
    int operator()(int type) {
        return type;
    }
};

class CFunction {
public:
    int gettype(int type) { return type; }
    static int obtaintype(int type) { return type; }
};

int main()
{
    Functional functional = FunctionTest;
    int result = functional(10);
    std::cout << "function: " << result << std::endl;

    Functional funclambda = lambda;
    result = funclambda(20);
    std::cout << "lambda: " << result << std::endl;

    Functor functor;
    Functional funcfunctor = functor;
    result = functor(30);
    std::cout << "functor: " << result << std::endl;

    CFunction classfunc;
    Functional funcmember = std::bind(&CFunction::gettype, classfunc, std::placeholders::_1);
    result = funcmember(40);
    std::cout << "class member: " << result << std::endl;

    Functional funcstatic = CFunction::obtaintype;
    result = funcstatic(50);
    std::cout << "class static: " << result << std::endl;
}
```


## 为什么要使用 `std::function` ？

`std::function` 实现了一套类型消除机制，可以统一处理不同的函数对象类型。以前我们使用函数指针来完成这些；现在我们可以使用更安全的 `std::function` 来完成。

### 代码分析

```c++
#include <iostream>
#include <map>
#include <functional>

// 普通函数
int add (int x, int y) { return x + y; }

// lambda 表达式
auto mod = [](int x, int y)->int{ return x % y; };

// 仿函数
class divide {
public:
    int operator()(int x, int y) { return x / y; }
};

int main()
{
    std::map<char, int (*)(int, int)> arithmetic;
    arithmetic.insert({'+', add});
    arithmetic.insert({'%', mod});
    //function.cpp:22:38: error: no matching function for call to ‘std::map<char, int (*)(int, int)>::insert(<brace-enclosed initializer list>)’
    //         arithmetic.insert({'/', divide()});
    //arithmetic.insert({'/', divide()});

    std::map<char, std::function<int (int, int)>> arithmetic_func = 
    {
        { '+', add },
        { '*', [](int x, int y)->int{ return x * y; } },
        { '/', divide() }, // divide() 创建了一个对象
        { '%', mod },
    };

    try {
        std::cout << "add(+) " << arithmetic_func['+'](4, 2) << std::endl;
        std::cout << "mod(%) " << arithmetic_func['%'](4, 2) << std::endl;
        std::cout << "multiply(*) " << arithmetic_func['*'](4, 2) << std::endl;
        std::cout << "divide(/) " << arithmetic_func['/'](4, 2) << std::endl;
        std::cout << "minus(-) " << arithmetic_func['-'](4, 2) << std::endl;
    } catch (std::bad_function_call & e) { 
        std::cout << e.what() << std::endl; 
    }
}
```
