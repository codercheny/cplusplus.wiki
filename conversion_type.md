# `static_cast`
```c++
static_cast<type>(expression)
```

`static_cast` 在编译期间完成类型转换。

> 基本上拥有与旧式 `C` 转型具有相同的威力与意义，以及相同的限制（例如：不能将 `struct` 转换成 `int`）。`static_cast` 不能转换掉 `expression` 的 `const`、`volitale`、或者 `__unaligned` 属性。

## 规则

1. 编译器隐式执行任何类型转换都可以由 `static_cast` 显式完成
2. 用于基本数据类型之间的转换
3. `void*` 转换成其他类型的指针（不安全）
4. 在无关类的指针上（不在同一类型链上）的转换，有安全性的提升（编译器会给出 `error`）。
5. 用于类层次结构中基类和子类之间指针或引用的转换。进行上行转换（把子类的指针或引用转换成基类）是安全的；进行下行转换（把基类指针或引用转换成子类指针或引用）时，由于没有动态类型检查，所以是不安全的。

## 代码分析

```c++
#include <iostream>
#include <string>

using namespace std;

class CAnimal {
public:
    virtual void output() { cout << "i am a animal" << endl; } 
};
class CRaccoon : public CAnimal {
public:
    virtual void output() { cout << "i am a raccoon" << endl; } 
    std::string m_name;
};
class CAirplane {};
```

规则应用如下：

```c++
CAnimal * animal = new CAnimal;
// 基类指针向派生类转换的 **下行转换** 是不安全的。
CRaccoon * raccoon = static_cast<CRaccoon *>(animal); // unsafe! rule 5
raccoon->m_name = "i am a beautiful raccoon"; // error! exception
delete animal, animal = NULL;
```
```c++
CRaccoon * raccoon = new CRaccoon;
// 派生类指针向基类的 **上行转换** 是安全的。
CAnimal * animal = static_cast<CAnimal *>(raccoon); // safe! rule 5
animal->output(); // output: i am a raccoon
delete raccoon, raccoon = NULL;
```
```c++
void * vp = new CAnimal;
CAnimal * animal_a = static_cast<CAnimal *>(vp); // rule 3
animal_a->output(); // output: i am a animal
CAirplane * airplane = static_cast<CAirplane *>(animal_a); // error! rule 4
delete animal_a;
```


# `reinterpret_cast`

```c++
reinterpret_cast<type>(expression)
```

说明：
- 这个转换是最不安全的，两个没有任何关系的类指针，都可以用其实现转换；
- 操作符修改了操作数的类型，但仅仅是重新解释了给出对象的比特模型而没有进行二进制转换；

```c++
class ClassA {};
class ClassB {};
ClassA * classa = new ClassA;
ClassB * classb = reinterpret_cast<ClassB *>(classa); // correct!
int    * pnn = new int;
double * pdb = reinterpret_cast<double *>(pnn); // correct!
```

> 在进行计算以后，`pdb` 包含无用值，这是因为 `reinterpret_cast` 仅仅是复制 `pnn` 的比特位到 `pdb`，没有进行二进制转换。

`reinterpret_cast` 是为了映射一个完全不同类型的意思，这个关键词在我们需要把类型映射回原有类型时用到它。`reinterpret_cast` 主要是将数据从一种类型转换为另一种类型。所谓“通常为操作数的位模式提供较低层的重新解释”，也就是说将数据以二进制存在形式的重新解释，比如：

```c++
int nTemp;
char * pTemp = "This is an example.";
nTemp = reinterpret_cast<int>(pTemp);
```

> 此时结果，nTemp与pTemp的值是完全相同的，`reinterpret_cast` 的作用是将指针 `pTemp` 的值以二进制（位模式）的方式被解释为整型，并赋给 `nTemp`。`nTemp` 也是指针，整型指针，一个明显的现象是在转换前后没有数位损失。


## `dynamic_cast`
```c++
dynamic_cast<type>(expression)
```

`dynamic_cast` 会在程序运行期间借助 `RTTI` 进行类型转换，这就要求基类必须包含虚函数。

`dynamic_cast` 确保类指针的转换是合适完整的，它有两个重要的约束条件：

1. 要求 `type` 为指针或引用（`or with void*`）；
2. 下行转换时要求基类是 **多态** 的（基类中包含至少一个虚函数）。

> 可以识别出不安全的下行转换，但并不抛出异常，而是将转换的结果设置成 `NULL`（空指针）：

```c++
#include <iostream>
#include <string>

using namespace std;

class CAnimal {
public:
    virtual void output() { cout << "i am a animal" << endl; } 
};
class CRaccoon : public CAnimal {
public:
    virtual void output() { cout << "i am a raccoon" << endl; } 
    std::string m_name;
};
class CAirplane {};

int main() {
    CAnimal * animal_a = new CAnimal;
    CAnimal * animal_b = new CRaccoon;
    CRaccoon * raccoon = NULL;

    raccoon = dynamic_cast<CRaccoon *>(animal_a);
    if (NULL == raccoon)
        cout<< "Null pointer on first type-cast" << endl;

    raccoon = dynamic_cast<CRaccoon *>(animal_b);
    if (NULL == raccoon)
        cout<< "Null pointer on second type-cast" << endl;

    delete animal_a;
    delete animal_b;
}
```

输出：

```
Null pointer on first type-cast
```

**说明**

1. 第一个转换是不安全的，因为指向对象的本质是父类，“指鹿为马”或指向不存在的空间很可能发生；
2. 第二个转换是安全的，因为指向对象的本质是子类，转换的结果使子类指针指向子类，天经地义；


# `const_cast`
```c++
const_cast<type>(expression)
```

> `const_cast` 最常见的用途就是将某个对象的常量性去除掉。

这个转换并不转换原常量本身：

```c++
// const_cast
#include <iostream>
using namespace std;
 
void print(char * str) {
    cout << str << endl;
}
 
int main() {
    const char * sample_c = "sample text";
    char * sample = const_cast<char *> (sample_c) ;
    print(sample);
    return 0;
}
```
 

# 总结

- C风格转换是“万能的转换”，但需要程序员把握转换的安全性，编译器无能为力；
- `static_cast` 最接近于C风格转换，但在无关类指针转换时，编译器会报错，提升了安全性；
- `dynamic_cast` 要求转换类型必须是指针或引用，且在下行转换时要求基类是多态的，如果发现下行转换不安全，`dynamic_cast`返回一个 `null指针`；
- `reinterpret_cast` 可以对无关类指针进行转换，甚至可以直接将整型值转成指针，这种转换是底层的，有较强的平台依赖性，可移植性差；
- `const_cast` 可以将常量转成非常量，但不会破坏原常量的const属性，只是返回一个去掉const的变量；
