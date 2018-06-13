# 默认构造函数
`default constructor`，即：含有默认参数值或者不带参数的构造函数，原型：
```c++
CAnimal::CAnimal();
CAnimal::CAnimal(int age = 1);
```

**`default constructor` 在需要的时候会被编译器产生出来**。被谁需要？ a. 被编译器需要（编译器的责任）；b. 被程序需要（程序员的责任）。

对于 `class X`，如果没有任何 `user-declared constructor`，那么会有一个 `default constructor` 在以下几种情况下被隐式合成出来：

1. 当 `class` 内含一个 `member object`，而后者的 `class` 声明有一个 `default constructor` （不论是被 `class` 设计者显式地声明；或是被编译器合成）时。
2. 当 `class` 继承自一个 `base class`，而后者存在一个 `default constructor` （不论是被 `class` 设计者显式地声明；或是被编译器合成）时。
3. 当 `class` 声明了一个或多个 `virtual function` 时。
4. 当 `class` 派生自一个继承链，其中有一个或多个 `virtual base class` 时。

> 这个合成操作只有在 `constructor` 真正需要被调用时才会发生，被合成出来的 `constructor` 只执行编译器所需的行动。

如果 `class A` 内含一个或一个以上的 `member class objects`，那么 `class A` 的每一个 `constructor` 必须调用每一个 `member classes` 的 `default constructor`（未指定其构造方式时）。编译器会扩张已存在的 `constructor`，在其中安插一些代码，使得 `user code` 被执行之前，先按 `member objects ` 的 **声明顺序** 来调用其必要的 `default constructor`。这些代码被安插在 `explicit user code` 之前。

```c++
//! os : Linux Mint 18.3 Sylvia
//! compiler : g++ (Ubuntu 5.4.0-6ubuntu1~16.04.9) 5.4.0 20160609
//! author : cheny(cheny@meizu.com)
//! date : 2018年 06月 11日 星期一 14:14:34 CST

#include <iostream>
#include <string>

using std::cout;
using std::endl;

class Cat {
public:
    Cat() { cout << __PRETTY_FUNCTION__ << endl; }
};
class Dog {
public:
    Dog() { cout << __PRETTY_FUNCTION__ << endl; }
};
class Snake {
public:
    Snake() { cout << __PRETTY_FUNCTION__ << endl; }
    Snake(bool danger) : m_danger(danger) { cout << __PRETTY_FUNCTION__ << endl; }
private:
    bool m_danger;
};

class Zoo {
public:
    Zoo() : m_snake(true) { cout << "explicit user code" << endl; }
private:
    Cat m_cat;
    Snake m_snake;
    Dog m_dog;
};

int main(int argc, char **argv)
{
    Zoo zoo;
}
```

执行结果：
```
Cat::Cat()
Snake::Snake(bool) // 通过初始化列表指定 Snake 的构造方式
Dog::Dog()
explicit user code
```

如果类设计者提供多个 `constructor`，但其中都没有 `default constructor` 呢？编译器会扩张现有的每一个 `constructor` ，将“用以调用所有必要的 `default constructor`”的程序代码加进去。它不会合成一个新的 `default constructor` 。如果同时存在着带有 `default constructor` 的 `member class object` ，那些 `default constructor` 也会被调用（在所有 `base class constructor` 都被调用之后）。

在合成的 `default constructor` 中，只有 `base class subojects` 和 `member class objects` 会被初始化。所有其它的 `non-static data member` 都不会被初始化（因为这是程序员的责任）。

**注意** 

任何一个用户明确定义的构造函数，如果不显式指定基类的构造方式，则一律使用基类的默认构造函数。如果基类没有默认构造函数，或者没有子类可访问的默认构造函数，则会编译错误。

> 通过成员初始化列表 `member initialization list` 指定基类的构造方式。

**编译器的责任**

* 调用 基类 和 `member class objects` 的 `default constructor` （未指定构造方式时）。
* 存在 `virtual function` 时，一个 `virtual function table` (`vtbl`) 会被编译器产生出来，存放 `class` 的 `virtual functions` 的地址。
* 存在 `virtual function` 时，在每一个 `class object` 中，一个额外的 `pointer member` (`vptr`) 会被编译器合成出来，内含相关的 `class vtbl` 的地址。

**程序员的责任**

* 初始化 `non-static data member` （如：整数、指针、数组 ......）。


# 拷贝构造函数
`copy constructor`，原型：
```c++
CAnimal & CAnimal(const CAnimal &);
```


# 赋值操作符
`copy assignment operator`，原型：
```++
CAnimal & operator=(const CAnimal &);
```

> 实际上 `copy assignment operator` 不属于 `constructor`，但其特性与 `constructor` 有很多相似之后。

