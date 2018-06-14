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
`copy constructor`，也属于构造函数，它的任务也是创建一个对象，所以前面讨论的 `default ctor` 的一些特性在 `copy ctor` 上也能体现。原型：
```c++
CAnimal & CAnimal(CAnimal &);
CAnimal & CAnimal(const CAnimal &);
CAnimal & CAnimal(const CAnimal &, int = 0);
CAnimal & CAnimal(volatile CAnimal &);
CAnimal & CAnimal(const volatile CAnimal &);
```
> 如果还有其它参数，必须有默认值，正如 `int = 0`。

有三种情况，会以一个 `object` 的内容作为另一个 `class object` 的初值：

1. 对一个 `object` 做显式初始化操作
    ```c++
    class CAnimal {};
    CAnimal cat_a;
    CAnimal cat_b(cat_a);
    CAnimal cat_b = cat_a;
    ```
2. `object` 被当作实参传递给某个函数
    ```c++
    extern void barking(CAnimal animal);
    CAnimal cat;
    barking(cat);
    ```
3. 函数传回一个 `class object`
    ```c++
    CAnimal barking() {
        CAnimal cat;
        // ...
        return cat;
    }
    ```

## `bitwise copy semantics` (位逐次拷贝)

`C++ Standard` 把 `copy ctor` 区分为 `trivial` 和 `non-trivial`。只有 `non-trivial` 的实例才会被合成于程序中。决定一个 `copy ctor` 是否为 `trivial` 的标准在于 `class` 是否展现出 `bitwise copy semantics`。

**什么时候一个 `class` 不展现出 `bitwise copy semantics` 呢？**

1. 当 `class` 内含一个 `member object`，而后者的 `class` 声明有一个 `copy ctor` （不论是被 `class` 设计者显式地声明；或是被编译器合成）时。
2. 当 `class` 继承自一个 `base class`，而后者存在一个 `copy ctor` （不论是被 `class` 设计者显式地声明；或是被编译器合成）时。
3. 当 `class` 声明了一个或多个 `virtual function` 时。
4. 当 `class` 派生自一个继承链，其中有一个或多个 `virtual base class` 时。

> 这时编译器就需要合成一个 `copy ctor`。
> 一个 `class object` 以另一个同类的 `object` 作为初值，都可以直接靠 `bitwise copy semantics` 完成。

## `default memberwise initialization`

被编译器合成出来的 `copy ctor`，其内部是以 `default memberwise initialization` 手法完成拷贝工作的。也就是把每一个内建的或派生的 `data member` （例如：指针、数组 ......）的值，从某个 `object` 拷贝一份到另一个 `object` 身上。不过它并不会拷贝其中的 `member class object`，而是以递归的方式施行 `memberwise initialization`。

> 在被编译器合成出来的 `copy ctor` 中，如整数、指针、数组等等 `non-class members` 都会被正确复制。同时它有责任调用 基类 和 `member class objects` 的 `copy ctor` （如果存在的话）。

## 显式定义 `copy constructor`

前面讨论的都是由编译器隐式合成一个 `copy ctor` 的情况（`to be or not to be !!!`，要看 `class` 是否呈现出 `bitwise copy semantics`）。当程序员显式定义了一个 `copy ctor` 时，情况又有些不一样了。

**程序员的责任**

* 通过成员初始化列表调用基类的 `copy ctor` （假装它是一个子类）。
* 显式拷贝 `member class objects`。
* 显式拷贝 `non-static data member` （如：整数、指针、数组 ......）。

**编译器的责任**

* 存在 `virtual function` 时，一个 `virtual function table` (`vtbl`) 会被编译器产生出来，存放 `class` 的 `virtual functions` 的地址。
* 存在 `virtual function` 时，在每一个 `class object` 中，一个额外的 `pointer member` (`vptr`) 会被编译器合成出来，内含相关的 `class vtbl` 的地址。

如果在继承类中显式定义了一个 `copy ctor`，则必须通过成员初始化列表指定基类的 `copy ctor`，否则将调用基类的 `default ctor`，如果基类不存在 `default ctor`，则编译错误。如果基类没有显式定义 `copy ctor`，也没有关系，编译器可以很好的完成继承类中基类的拷贝工作（有可能会合成一个基类的 `copy ctor`，也可能不会合成）。

> 对于 `member class object` 也同样适用。

## 示例代码

```c++

//! os : Linux Mint 18.3 Sylvia
//! compiler : g++ (Ubuntu 5.4.0-6ubuntu1~16.04.9) 5.4.0 20160609
//! author : cheny(cheny@meizu.com)
//! date : 2018年 06月 07日 星期四 14:11:55 CST

#include <iostream>
#include <string>

#if !defined(__GNUC__)
#   define __PRETTY_FUNCTION__ __FUNCSIG__
#endif

using std::cout;
using std::endl;

class CAnimal {
public:
    CAnimal() : m_age(0) { cout << __PRETTY_FUNCTION__ << endl; }
    CAnimal(std::string name, int age) : m_name(name), m_age(age) 
    { cout << __PRETTY_FUNCTION__ << endl; }
    //CAnimal(const CAnimal &) { cout << __PRETTY_FUNCTION__ << endl; }

private:
    friend std::ostream & operator<<(std::ostream & o, CAnimal & obj);

public:
    std::string m_name;
    int m_age;
};

std::ostream & operator<<(std::ostream & o, CAnimal & obj) {
    return o << obj.m_name << "'s age is " << obj.m_age;
}

class CElephant : public CAnimal {
public:
    CElephant() { cout << __PRETTY_FUNCTION__ << endl; }
    CElephant(std::string name, int age) : CAnimal(name, age) { cout << __PRETTY_FUNCTION__ << endl; }
    // 就算 CAnimal 没有显式定义 copy ctor，这里依然可以显式指定基类的初始化方式 CAnimal(obj)，并且可以完美完成基类的拷贝工作。
    // 如果不显式指定 CAnimal(obj)，则会调用 CAnimal 的 default ctor 对基类进行初始化。
    CElephant(const CElephant & obj) : CAnimal(obj) { cout << __PRETTY_FUNCTION__ << endl; }
};

class CFeeder {
public:
    CFeeder() : m_elephant("null", 0) { cout << __PRETTY_FUNCTION__ << endl; }
    CFeeder(std::string name, int age) : m_elephant(name, age) { cout << __PRETTY_FUNCTION__ << endl; }
    // 需要显式指定 CElephant 的 copy ctor 初始化 m_elephant，否则会调用 CElephant 的 default ctor 对 m_elephant 进行初始化。
    // 如果不显式定义此 CFeeder 的 copy ctor，编译器也会合成一个，并会调用 CElephant 的 copy ctor。
    CFeeder(const CFeeder & obj) : m_elephant(obj.m_elephant) 
    { cout << __PRETTY_FUNCTION__ << endl; }

public:
    void print() { cout << m_elephant << endl; }

private:
    CElephant m_elephant;
};

int main()
{
    cout << "create feeder_a >>" << endl;
    CFeeder feeder_a("ruby", 3);
    feeder_a.print();

    cout << "create feeder_b >>" << endl;
    CFeeder feeder_b = feeder_a;   
    feeder_b.print();

    return 0;
}
```

执行结果：
```c++
create feeder_a >>
CAnimal::CAnimal(std::__cxx11::string, int)
CElephant::CElephant(std::__cxx11::string, int)
CFeeder::CFeeder(std::__cxx11::string, int)
ruby's age is 3
create feeder_b >>
CElephant::CElephant(const CElephant&)
CFeeder::CFeeder(const CFeeder&)
ruby's age is 3
```

## `return value optimization` (`RVO`)


## `named return value optimization` (`NRVO`)


# 赋值操作符
`copy assignment operator`，它不是一个构造函数，而是一个重载操作符，原型：
```++
CAnimal & operator=(const CAnimal &);
```
> `copy assignment operator` 不属于 `ctor`，所以它并不负责创建并初始化对象。只是让程序员可以人为控制对象的复制过程。

当我们以一个 `class object` **指定** （另一种是初始化，即 `copy ctor`）给另一个 `class object` 时，我们有三种选择：

1. 什么也不做，由编译器实施默认行为
2. 提供一个 `explicit copy assignment operator`
3. 显式地拒绝这个指定操作（将 `copy assignment operator` 声明为 `private`，并且不提供其定义）

一个 `class` 对于默认的 `copy assignment operator`，在以下情况，不会表现出 `bitwise copy semantics`：

1. 当 `class` 内含一个 `member object`，而其 `class` 有一个 `copy assignment operator` 时。
2. 当 `class` 的基类有一个 `copy assignment operator` 时。
3. 当 `class` 声明了任何 `virtual functions` 时。
4. 当 `class` 继承自一个 `virtual base class` 时。

> `C++ Standard` ：`copy assignment operator` 并不表示 `bitwise copy semantics` 是 `non-trivial`。所以它与 `copy constructor` 并没有什么关联性，它们可以单独存在，而不必声明另一个。

编译器隐式合成的 `copy assignment operator`，其行为与 `copy ctor` 类似，如调用基类的和 `member class objects` 的 `copy assignment operator`，能很好的完成 `object` 的复制工作，而程序员显式定义的 `copy assignment operator` 的行为与 `copy ctor` 就有些不一致了。它与 `copy ctor` 的不同点就是：

1. `copy assignment operator` 缺乏一个 `member assignment list`
2. `copy assignment operator` 不会默认调用基类和 `member class objects` 的 `default ctor`，因为它不是一个构造函数
3. `copy assignment operator` 被显式定义之后，必须显式调用基类的 `operator=`，除非你不需要复制基类的数据
4. `copy assignment operator` 被显式定义之后，必须显式复制 `data members`，除非你不需要复制 `data members` 的数据

## 示例代码一

对编译器隐式合成的 `copy assignment operator` 的行为进行说明（`CAnimal`）。

```c++
//! os : Linux Mint 18.3 Sylvia
//! compiler : g++ (Ubuntu 5.4.0-6ubuntu1~16.04.9) 5.4.0 20160609
//! author : cheny(cheny@meizu.com)
//! date : 2018年 06月 07日 星期四 14:11:55 CST

#include <iostream>
#include <string>

#if !defined(__GNUC__)
#   define __PRETTY_FUNCTION__ __FUNCSIG__
#endif

using std::cout;
using std::endl;

class CAnimal {
public:
    CAnimal(std::string name, int age) : m_name(name), m_age(age) 
    { cout << __PRETTY_FUNCTION__ << endl; }
    // 注意：没有定义，编译器会隐式合成一个
    //CAnimal & operator=(const CAnimal &) { cout << __PRETTY_FUNCTION__ << endl; }

private:
    friend std::ostream & operator<<(std::ostream & o, CAnimal & obj);

public:
    std::string m_name;
    int m_age;
};

std::ostream & operator<<(std::ostream & o, CAnimal & obj) {
    return o << obj.m_name << "'s age is " << obj.m_age;
}

class CElephant : public CAnimal {
public:
    CElephant(std::string name, int age) : CAnimal(name, age) { cout << __PRETTY_FUNCTION__ << endl; }
    CElephant & operator=(const CElephant & obj) { 
        cout << __PRETTY_FUNCTION__ << endl; 
        // 就算 CAnimal 没有显式定义 operator=，这里依然可以显式调用基类的 operator=，并且可以完美完成基类的复制工作。
        // 必须显式调用基类的 operator=
        this->CAnimal::operator=(obj);
        return *this;
    }
};

int main()
{
    CElephant elephant_a("ruby", 1);
    CElephant elephant_b("andi", 2);
    cout << elephant_b << endl;

    elephant_b = elephant_a;
    cout << elephant_b << endl;

    return 0;
}
```

执行结果：
```
CAnimal::CAnimal(std::__cxx11::string, int)
CElephant::CElephant(std::__cxx11::string, int)
CAnimal::CAnimal(std::__cxx11::string, int)
CElephant::CElephant(std::__cxx11::string, int)
andi's age is 2
CElephant& CElephant::operator=(const CElephant&)
ruby's age is 1
```

## 示例代码二

对不同点`3`和不同点`4`进行说明。

```c++
//! os : Linux Mint 18.3 Sylvia
//! compiler : g++ (Ubuntu 5.4.0-6ubuntu1~16.04.9) 5.4.0 20160609
//! author : cheny(cheny@meizu.com)
//! date : 2018年 06月 07日 星期四 14:11:55 CST

#include <iostream>
#include <string>

#if !defined(__GNUC__)
#   define __PRETTY_FUNCTION__ __FUNCSIG__
#endif

using std::cout;
using std::endl;

class CAnimal {
public:
    CAnimal(std::string name, int age) : m_name(name), m_age(age) 
    { cout << __PRETTY_FUNCTION__ << endl; }
    CAnimal & operator=(const CAnimal & obj) { 
        cout << __PRETTY_FUNCTION__ << endl; 
        // 显式声明 operator= 后，必须显式复制数据成员
        m_name = obj.m_name;
        m_age  = obj.m_age;
        return *this;
    }

private:
    friend std::ostream & operator<<(std::ostream & o, CAnimal & obj);

public:
    std::string m_name;
    int m_age;
};

std::ostream & operator<<(std::ostream & o, CAnimal & obj) {
    return o << obj.m_name << "'s age is " << obj.m_age;
}

class CElephant : public CAnimal {
public:
    CElephant(std::string name, int age) : CAnimal(name, age) { cout << __PRETTY_FUNCTION__ << endl; }
    CElephant & operator=(const CElephant & obj) { 
        cout << __PRETTY_FUNCTION__ << endl; 
        // 显式声明 operator= 后，必须显式调用基类的 operator=
        this->CAnimal::operator=(obj);
        return *this;
    }
};

class CFeeder {
public:
    CFeeder(std::string name, int age) : m_elephant(name, age) { cout << __PRETTY_FUNCTION__ << endl; }
    CFeeder & operator=(const CFeeder & obj) { 
        cout << __PRETTY_FUNCTION__ << endl; 
        // 必须显式调用 member object 的 operator=
        m_elephant.operator=(obj.m_elephant);
        return *this;
    }

public:
    void print() { cout << m_elephant << endl; }

private:
    CElephant m_elephant;
};

int main()
{
    CFeeder feeder_a("ruby", 1);
    CFeeder feeder_b("andi", 2);
    feeder_b.print();

    feeder_b = feeder_a;
    feeder_b.print();

    return 0;
}
```

执行结果：
```
CAnimal::CAnimal(std::__cxx11::string, int)
CElephant::CElephant(std::__cxx11::string, int)
CFeeder::CFeeder(std::__cxx11::string, int)
CAnimal::CAnimal(std::__cxx11::string, int)
CElephant::CElephant(std::__cxx11::string, int)
CFeeder::CFeeder(std::__cxx11::string, int)
andi's age is 2
CFeeder& CFeeder::operator=(const CFeeder&)
CElephant& CElephant::operator=(const CElephant&)
CAnimal& CAnimal::operator=(const CAnimal&)
ruby's age is 1
```

# 答疑解惑

### 问题一
在 `class` 的构造函数的成员初始化列表中，调用该 `class` 的一个虚函数，安全吗？

    答：安全！这是因为，编译器保证能够在 member initialization list 扩展之前，将 vptr 设定好。

### 问题二
在 `base class constructor` 中调用该 `class` 的虚函数，安全吗？

    答：安全！调用的是对应 base class 中有作用的虚函数（静态方式决意）。此时继承类还没有构造出来，vptr 指向的是 base class 的 vbtl，而 vbtl 中的内容对应于 base class 的虚函数条目。

### 问题三
在构造函数和析构函数中可以调用虚函数吗？

    答：可以，但不能表现出多态调用。派生类在构造基类时，vptr 是指向基类的 vbtl，所以此时调用的虚函数实属基类的虚函数，实际上编译器是采取静态方式决意此虚函数的调用的。析构函数的调用顺序相反，但原理是一致的，当进入 base class 的析构函数时，vptr 被重新指向 base class 的 vbtl，编译器也是静态决意虚函数的调用。
    避免在构造函数和析构函数中调用虚函数！！！这种设计简直就是反人类，也可能会产生意想不到的问题。


