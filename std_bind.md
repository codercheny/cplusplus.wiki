# std::bind

`bind` 的思想实际上是一种延迟计算的思想，将可调用对象保存起来，然后在需要的时候再调用。而且这种绑定是非常灵活的，不论是普通函数、函数对象、还是成员函数都可以绑定，而且其参数可以支持占位符，比如你可以这样绑定一个二元函数 `auto f = bind(&func, _1, _2);` ，调用的时候通过 `f(1,2)` 实现调用。


## 第一种情况

用来将用户提供的需要一个参数的函数转换成不需要参数的函数对象。绑定的值（在这个例子中是 `123`）存储在函数对象内并且会被自动传递给用户指定的函数。

```c++
int my_handler(int count) {
    std::cout << count << std::endl;
}
```

```c++
auto f = std::bind(my_handler, 123);
f(); // output: 123
```

![bind_1](images/bind_1.png)


## 第二种情况

参数绑定也可以用于将类成员函数转换成零参数的函数对象。非静态成员函数需要一个隐式的 `this` 参数，这意味着需要绑定一个合适的类实例指针到这个函数对象。

```c++
class session {
public:
    void handler() {
        std::cout << "handler session" << std::endl;
    }

    void bind() {
        auto f = std::bind(&session::handler, this);
        f(); // output: handler session
    }
};
```

![bind_2](images/bind_2.png)


## 第三种情况

隐式的 `this` 指针也可以显式地传递给需要一个参数的函数对象。

```c++
auto f = std::bind(&session::handler, std::placeholders::_1);
session s;
f(&s); // output: handler session
```

![bind_3](images/bind_3.png)


## 第四种情况

函数对象经常同时使用提前绑定的参数和调用时才提供的参数，这个可以实现成员函数的调用。

```c++
class error_code {};

class session {
public:
    void handler(error_code ec) {
        std::cout << "handler session error_code" << std::endl;
    }

    void bind() {
        auto f = std::bind(&session::handler, this, std::placeholders::_1);
        error_code ec;
        f(ec); // output: handler session error_code
    }
};
```

> `std::bind` 不能绑定重载函数。

![bind_4](images/bind_4.png)


## 第五种情况

使用非成员函数。

```c++
class error_code {}; 
std::ostream & operator<<(std::ostream & o, error_code &) {
    return o << " error_code ";
}

int my_handler(int count, error_code ec, size_t length) {
    std::cout << count << ec << length << std::endl;
}
```

```c++
auto f = std::bind(my_handler, 123, std::placeholders::_1, std::placeholders::_2);
error_code ec;
size_t length = 24;
f(ec, length); // 123 error_code 24
```

![bind_5](images/bind_5.png)


## 第六种情况

有些时候函数对象被调用时会提供多余的参数，而这些参数是目标函数不需要的。bind 会自动忽略这些多余的参数。

```c++
class error_code {}; 
std::ostream & operator<<(std::ostream & o, error_code &) {
    return o << " error_code ";
}

int my_handler(int count, error_code ec) {
    std::cout << count << ec << std::endl;
}
```

```c++
auto f = std::bind(my_handler, 123, std::placeholders::_1);
error_code ec;
size_t length = 24;
f(ec, length); // 123 error_code
```

![bind_6](images/bind_6.png)


## 第七种情况

这些多余的参数不需要一定在函数对象签名的最后。

```c++
class error_code {}; 
std::ostream & operator<<(std::ostream & o, error_code &) {
    return o << " error_code ";
}

int my_handler(int count, size_t length) {
    std::cout << count << " " << length << std::endl;
}
```

```c++
auto f = std::bind(my_handler, 123, std::placeholders::_2);
error_code ec;
size_t length = 24;
f(ec, length); // 123 24
```

![bind_7](images/bind_7.png)


## 第八种情况

允许重新组织函数对象的参数顺序。

```c++
class error_code {}; 
std::ostream & operator<<(std::ostream & o, error_code &) {
    return o << " error_code ";
}

int my_handler(size_t length, int count, error_code ec) {
    std::cout << length << " " << count << ec << std::endl;
}
```

```c++
auto f = std::bind(my_handler, std::placeholders::_2, 123, std::placeholders::_1);
error_code ec;
size_t length = 24;
f(ec, length); // 24 123 error_code 
```

![bind_8](images/bind_8.png)


