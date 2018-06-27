# 定义一个类模板

```c++
template <class type> class class-name {
    // 类的主体
};
```

* 模板参数可以是一个，也可以是多个，可以是类型参数，也可以是非类型参数；
* 类型参数由关键字 `class` 或 `typename` 及其后面的标识符构成；
* 非类型参数由一个普通参数构成，代表模板定义中的一个常量；


## 规则

非类型参数由一个普通参数构成，代表模板定义中的一个常量：

```c++
template<class type, int width> class CGraphics {};
```

如果在全局域中声明了与模板参数同名的变量，则该变量被隐藏：

```c++
typedef string type;
template <class type, int width>
class Graphics {
    type node; // node 不是 string 类型
    typedef double type; // error: 成员名不能与模板参数 type 同名
};
```

同一个模板参数名在模板参数表中只能出现一次：

```c++
// error: 重复使用名为type的参数
template<class type, class type>
class CRect;
```

在不同的类模板或声明中，模板参数名可以被重复使用：

```c++
// ok: 参数名 type 在不同模板间可以重复使用
template <class type> class CRound {};
```

在类模板的前向声明和定义中，模板参数的名字可以不同：

```c++
// 所有三个 Image 声明都引用同一个类模板的声明
template <class T> class Image;
template <class U> class Image;

// 模板的真正定义
template <class Type>
class Image { 
    // 模板定义中只能引用名字Type，不能引用名字T和U 
};
```

类模板中可以有缺省实参，顺序是先右后左：

```c++
template <class type, int size=1024> class CImage {};

// error，size 没有默认参数
template <class type=double, int size> class CImage {}；
```

类模板名可以被用作一个类型指示符，当一个类模板名被用作另外一个模板定义中的类型指示符时，必须指定完整的实参表：

```c++
template <class type>
class CGraphics {
    CGraphics * next; // 在类模板自己的定义中不需指定完整模板参数表
};

template <class type>
void show(CGraphics<type> &g) {
    CGraphics<type> * pg = &g; // 必须指定完整的模板参数表
}
```
 

# 类模板实例化

定义：从通用的类模板中生成类的过程称为模板实例化。

类模板什么时候被实例化？

- 当使用了类模板实例的名字，并且上下文环境要求存在类的定义时；
- 对象类型是一个类模板实例，当对象被定义时，此点被称作类的实例化点；
- 一个指针或引用指向一个类模板实例，当检查这个指针或引用所指的对象时；

```c++
template <class type>
class CGraphics;

void function(CGraphics<char>); // 仅是一个函数声明，不需实例化

class Rect {
　　CGraphics<double> & rsd; // 声明一个类模板引用，不需实例化
　　CGraphics<int> si; // si是一个CGraphics类型的对象，需要实例化类模板
}

int main() {
　　CGraphics<char> * sc;// 仅声明一个类模板指针，不需实例化

    // 需要实例化，因为传递给函数 function 的是一个 CGraphics<int> 对象。
　　function(*sc); 

    // 需要实例化，因为 sizeof 会计算 CGraphics<string> 对象的大小，
    // 为了计算大小，编译器必须根据类模板定义产生该类型。
　　int iobj = sizeof(CGraphics<string>); 
}
```
 

# 非类型参数的模板实参

- 绑定给非类型参数的表达式必须是一个 **常量表达式**
- 从模板实参到非类型模板参数的类型之间允许进行一些转换，包括左值转换、限定修饰转换、提升、整值转换
- 可以被用于非类型模板参数的模板实参的种类有一些限制

```c++
template<int* ptr> class CGraphics{};

const int size = 1024;
CGraphics<&size> bp1; // error: 从const int*－>int*是错误的。

CGraphics<0> bp2; //error: 不能通过隐式转换把0转换成指针值

int arr[10];
CGraphics<arr> gp; // ok
```

```c++
template<class Type, int size> class CRect{};

const double db = 3.1415;
CRect<double, db> fa1; // error: 不能将const double转换成int.

unsigned int fasize = 255;
CRect<std::string, fasize> fa2; // error: 非类型参数的实参必须是常量表达式，将 unsigned 改为 const 就正确。
```
 

# 类模板的成员函数

- 类模板的成员函数可以在类模板的定义中定义（inline函数）；
- 可以在类模板定义之外定义（此时成员函数定义前面必须加上template以及模板参数）
- 类模板成员函数本身也是一个模板；
- 类模板被实例化时类模板成员函数并不自动被实例化，只是当其被调用或取地址才被实例化；

```c++
template <class type>
Class CGraphics {
    void output();
};

// 在类模板定义之外
template <class type> 
void CGraphics<type>::output() {}
```


# 类模板的静态数据成员

- 静态数据成员的定义必须出现在类模板定义之外；
- 类模板的静态数据成员本身就是一个模板（它的定义不会引起内存被分配，只有对其实例化才会分配内存；
- 当程序使用静态数据成员时，它被实例化，每个静态成员实例都与一个类模板实例相对应；
- 静态成员的实例引用要通过一个类模板实例；

**与任意其他成员函数一样，`static` 成员函数只有在程序中使用时才进行实例化。** **`static` 数据成员也只有在程序中使用时才进行实例化。**

```c++
template <class type> class CGraphics {
    static CGraphics * next;
    static const type item;
};

template <class type>
CGraphics<type> * CGraphics<type>::next = NULL;

template <class type>
const type CGraphics<type>::item = NULL;
```

```c++
template <class type> class Foo {
public:
    static std::size_t count() { return ctr; }
private:
    static std::size_t ctr;
};

template <class type>
std::size_t Foo<type>::ctr = 0; // define and initialize ctr
```

`Foo` 类的每个实例化有自己的 `static` 成员：

```c++
Foo<int> f1, f2, f3; // 共享 static 成员
Foo<string> fs;      // 拥有另一份 static 成员
size_t ct = Foo<int>::count();
ct = f1.count();     // ok, use Foo<int>::count
ct = f2.count();     // ok, use Foo<int>::count
ct = Foo::count();   // error
```


# 类模板的嵌套类型

- 在类模板中允许再引入模板，因此类模板的嵌套类也是一个模板，它可以使用外围类模板的模板参数；
- 当外围类模板被实例化时，它不会自动被实例化，只有当上下文需要它的完整类类型时，它才会被实例化；
- 公有嵌套类型可以被用在类定义之外，它的名字前必须加上类模板实例的名字；

```c++
template <class type> class CGraphics {
public:
    template <class T> class CRect {
        void output(type a, T b);
    };

    CRect rect;
};

// 成员模板被定义在类模板定义之外（要跟上完整模板形参）
template<class type> 
template<class T>
void CGraphics<type>::CRect<T>::output(type a, T b) {} 

// 引用公有嵌套类型必须加上类模板实例名字
CGraphics<int>::CRect<double> nodedouble; 
CGraphics<int>::CRect<string> nodestring;
```
