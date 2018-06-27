# 什么是模板？

将程序和算法从逻辑功能上进行抽象，实现类型参数化。

性质：

1. 可以只声明，而不定义；
2. 同一模板的声明和定义中，模板形参的名字不必相同；
3. 在函数模板内部完成的操作限制了可用于实例化该函数的类型；
4. 类模板的每次实例化都会产生一个独立的类类型；

> 如果需要将同一种算法用于不同类型的函数，可使用模板。

## 函数模板

```c++
template <class type> ret-type func-name(parameter list)
{
   // 函数的主体
}
```

## 类模板

```c++
template <class type> class class-name {
    // 类的主体
};
```


# 什么是泛型编程？

所谓泛型编程：就是以独立于任何特定类型的方式编写代码。

> 模板是泛型编程的基础。

多态性：

1. 面向对象编程所依赖的多态性称为 **运行时多态性**；
2. 泛型编程所依赖的多态性称为 **编译时多态性** 或 **参数式多态性**；

**为什么会有泛型编程？**

`C++` 是一门强类型语言，所以无法做到像动态语言（`python` ）那样子，编写一段通用的逻辑，可以把任意类型的变量传进去处理。泛型编程弥补了这个缺点，通过把通用逻辑设计为模板，摆脱了类型的限制，提供了继承机制以外的另一种抽象机制，极大地提升了代码的可重用性。

> 注意：模板定义本身不参与编译，而是编译器根据模板的用户使用模板时提供的类型参数生成代码，再进行编译，这一过程被称为模板实例化。用户提供不同的类型参数，就会实例化出不同的代码。


# 模板的实例化

模板只是一个蓝图，它本身不是类或函数，编译器用模板产生指定的类或函数的特定类型版本，产生模板特定类型实例的过程称为实例化。

使用函数模板时，编译器会推断哪个模板实参绑定到模板形参，一旦编译器确定了实际的模板实参，这称它实例化了函数模板的一个实例。

## 显式实例化
```c++
template class [类模板名]<实际类型列表>;
```
```c++
template [函数返回类型] [函数模板名]<实际类型列表>(函数参数列表);
```

> `template` 告诉编译器生成特定版本。无需给该函数或类重新编写实体，它只是个声明。

## 隐式实例化

类模板隐式实例化指的是在使用模板类时才将模板实例化。


# 模板特化

模板特化(`explicit specialization`) 并不是说实例化一个模板，而是说对于某个特定的类型，需要对模板进行具体化，即特殊处理。

> 1. 如果有多个原型，优先顺序：非模板版本 > 特化版本 > 模板版本
> 2. 特化版本必须在模板版本之后声明

```c++
#include <iostream>
#include <string.h>

// 函数模板
template <class type> 
type mymax(type t1, type t2) {
    std::cout << "template function" << std::endl;
    return t1 < t2 ? t2 : t1;
}

// 函数模板的特化
// mymax 后面的 <const char *> 可以省略
template <> // 告诉编译器这是一个特化版本
const char * mymax<const char *>(const char * t1, const char * t2) {
    std::cout << "explicit specialization function" << std::endl;
    return strcmp(t1, t2) < 0 ? t2 : t1;
}

// 类模板
template <class T> class stack {};
// 类模板的特化
template <> // 告诉编译器这是一个特化版本
class stack<bool> {};
 
int main()
{
    mymax(5, 10);            // 使用模板版本
    mymax('a', 'z');         // 使用模板版本
    mymax("hello", "world"); // 使用特化版本
 
    return 0;
}
```

> `template <>` 告诉编译器这是一个特化版本。


# 模板的偏特化

模板的偏特化是指需要根据模板的某些但不是全部的参数进行特化。

两种解释：

1. 提供另一份模板定义式，而其本身仍为 `templatized`；
2. 针对模板参数更进一步的条件限制所设计出来的一个特化版本；

> 函数模板不允许偏特化，因为偏特化的功能可以通过函数的重载完成。
 
```c++
// 类模板及其偏特化版本
template <class T, class Allocator> class vector {};
template <class Allocator> class vector<bool, Allocator> {};

// 类模板及其偏特化版本
template <class T> class array {};
template <class T> class array<T *> {};
 
// 函数模板
template <class T> void function(T);
// 函数模板的重载
template <class T> void function(T *);
```


# 类模板的成员函数的特化

```c++
template <class type> class CResolveArray {
public:
    void invoke() {}
};

void CResolveArray<wchar_t>::invoke() {}
void CResolveArray<char>::invoke() {}
```


# 类的成员函数模板的特化

```c++
class CResolveArray {
public:
    template <class type> void invoke() {}
};

template<> void CResolveArray::invoke<wchar_t>() {}
template<> void CResolveArray::invoke<char>() {}
```


# 内嵌型别


```c++
template <class T>
struct MyIter {
    typedef T value_type;
    type * ptr;
};
 
template <class type>
typename type::value_type func(type iter) { return *iter; }
```

> `func()` 的返回型别必须加上关键字 `typename`，因为 `T` 是一个 `template` 参数，在它被编译器实例化之前，编译器对 `T` 一无所知，另言之，编译器并不知道此时的 `MyIter<T>::value_type` 代表的是一个型别或是一个 `member` 或是一个 `function`，关键词 `typename` 告诉编译器这是一个型别。


# 返回值类型也是参数

当一个模板函数的返回值类型需要用另外模板参数表示时，你无法利用实参推断获取全部的类型参数，这时有两种解决办法。

## 方法一

返回值类型与参数类型完全无关，那么就需要显示的指定返回值类型，其他的类型交给实参推断。

```c++
template <class T1, class T2, class T3>
T1 sum(T2 v2, T3 v3) {
    return static_cast<T1>(v2 + v3);
}

auto ret = sum<long>(1L, 23); //指定T1, T2和T3交由编译器来推断

template <class T1, class T2, class T3>
T3 sum_alternative(T1 v1, T2 v2) {
    return static_cast<T1>(v1 + v2);
}

auto ret = sum_alternative<long>(1L, 23); // error，只能从左向右逐一指定
auto ret = sum_alternative<long, int, long>(1L, 23); // ok, 谁叫你把最后一个 T3 作为返回类型的呢？
```

## 方法二

返回值类型可以从参数类型中获得，那么把函数写成尾置返回类型的形式，就可以愉快的使用实参推断了。

```c++
template <class Iter>
auto sum(Iter beg, Iter end) -> decltype(*beg) {
    decltype(*beg) ret = *beg;
    for (Iter it = beg + 1; it != end; it++) {
        ret  = ret + *it;
    }
    return ret;
}

std::vector<int> v = {1, 2, 3, 4};
auto s = sum(v.begin(), v.end()); // s = 10
```

> `decltype` 类型说明符生成指定表达式的类型。`decltype(expression)`。在此过程中，编译器分析表达式并得到它的类型，却不实际计算表达式的值。

