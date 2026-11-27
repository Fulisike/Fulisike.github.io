# Modern CPP

一整个 TODO

注：这里面不止于 modern cpp，还有一些 cpp 学习的 extra 内容哦

[cppreference](https://en.cppreference.com/)

## auto decltype

字面意思：

auto - 自动（识别类型）

decltype - 推导类型

语法：

```cpp
auto;
decltype(auto);
```

<center>以上仅为直观理解</center>

<center>全文基于笔者个人理解</center>

## default delete

字面意思：

default - （显示地）默认（编译器去创建构造函数）

delete - （显示地）删除（编译器默认创建对应的构造函数这一行为）

语法：

```cpp
struct A
{
	int x;
	A() = default;
	A(int t) = delete;
	//...
}
```

另外，这一部分涉及到构造函数，因此一并学习了 C++11 及以后可用的各种构造函数：

1. 默认构造函数
2. 拷贝构造函数
3. 拷贝赋值运算符
4. 移动构造函数
5. 移动赋值运算符

## final override

字面意思：

final - 终止（继承、重写等）（并非 C++ 保留关键字）

override - （显示地）重写（虚函数等）

virtual - （用于定义）虚函数（的关键字）

语法：

```cpp
struct A
{
	virtual void func1() {}
	virtual void func2() final { return; }
	void func3() { cout << "func3" << endl; }
}

struct B final : A
{
	void func1() override { cout << "B::func1" << endl; }
	// 不能够对 A 的 func2 进行重写
}

struct C // 不能继承 B，或者更准确地，B 不能被继承
{

}
```

## 后置函数返回值类型

语法：

```cpp
auto func(double a, double b) -> int
{
	return a + b;
}
```

这种，最直接的用处在于模板函数或 lambda 函数，给这些函数定义时，可以通过这种语法让编译器能够自动推导返回值类型，当然也可以像上面这个示例一样，强制把 double 转换成 int 返回，此时也就是和 `int func(double, double)` 的写法的效果一样

那么总结常见场景如下：

1. 正常作为语法使用，使得写出来和比如 Rust 的语法长得比较像
2. 使得一些没办法直接由 auto 而推导模板函数返回值类型的编译器能够推导出来
3. 强制指定 lambda 函数的返回值类型

还可以这样写：

```cpp
decltype(auto) func(...) { ... }
```

另外的写法有待探索

## 右值引用

与之强相关的主题有：**移动语义**

语法：

```cpp
A &&a = A();
```

可见，这个 `a` 接收的是一个临时（匿名）对象，如果它是变量，那么就是一切照常的进行下去，并且 `a` 将是一个左值，但是这个地方用的是 `&&`，是一个“右值引用”，这个 `a` 是左值，“是一个引用（别名）”，但是引用的不是另外一个左值而是一个右值，这个右值不在内存中拥有地址，因此有：

```cpp
A *ptr = nullptr;
&a == ptr; // true
```

然而这样做就可以将这个临时对象保存下来，使其免于直接被销毁，还能对其进行修改等操作

**特别注意此处没有对 `a` 调用构造函数，`a` 存在的作用准确来说只是：延长临时对象的生命周期**

那左值引用就做不到这一点（延长生命周期）了吗？不是的，它也可以通过加 `const` 修饰来做到，但是加了修饰之后，就没办法再对它进行修改等操作了

（但是它存在在哪里呢？即便它不拥有地址，它肯定也存在于内存中的某个地方，有着属于自己的标识，或许和正常的引用类似？有待探索）

## 移动语义

存在的目的：为了更好的管理资源，避免（通常仅仅为了在不同对象间传递数据而造成的）冗余的资源分配和释放，提升性能

首先，当使用临时对象时，资源往往被直接转移（机理是什么？有待探索）

然后，把函数返回值用于初始化时，函数返回值是一个右值，那么会进入移动构造函数

以前没有移动构造函数的时候，就用拷贝构造函数，如果拷贝构造函数实现的是深拷贝，那么函数返回其内部声明的局部变量也可以

但如果是浅拷贝，则有可能出问题（究竟是什么条件下会出问题呢？比如指针拷贝过去之后，指向的对象在函数外部不可用？因为如果是局部变量的话，函数结束之后会被销毁，调用了析构函数导致返回过去浅拷贝之后这些资源不可用；那么还有哪些情形呢？有待探索）

再者，移动语义（此处尤其指 `std::move()` 的使用）所针对的是对象占有的资源而不是对象本身，使用比如移动构造函数会构造出全新的对象而**转移**被移动的对象占有的资源，转移给新的正在被构造的对象

**（虽然有默认？有吗？）移动构造函数需要程序员实现，并且实际的性能提升也直接受到实现的精细程度的影响，一般来说移动构造函数需要完成三个步骤：**

1. 释放（正在被构造的新对象占有的）旧资源
2. 转移资源（直接交付，无关深浅拷贝）
3. 让原对象（被移动的对象）的指针失效（完成移动操作，这之后原对象不占有原来的资源）

如果一个对象不占有动态资源，那么移动语义和直接赋值之间差别就不明显了

## enum

传统枚举（C++11 以前）的缺点：

1. 枚举是全局的，容易冲突
2. 判断相等只在值层面

新枚举：**枚举类（型）**

语法：

```cpp
enum class Color
{
	RED,
	GREEN,
	BLUE,
	ORANGE
};
```

通过枚举类的类名，实现作用域的隔离

由此还有一系列优点（说不说得上是“优点”呢？其实这些都是要保证上的，无论是编译器把关还是程序员自行把关，还是任何时候...）：

1. 作用域限定，且某种程度上要求明确写出如 `Color::ORANGE`，可读性亦增强
2. 类型安全，不同枚举类的值之间无法比较
3. 类型检查，默认范围枚举类型的值不可隐式转换

那就是说要求显示类型转换，显式类型转换需要这样写：

```cpp
Color color = Color::ORANGE;
static_cast<int>(color);
static_cast<T>(a);
// 表示将枚举 a 显式类型转换为 类型 T
```

4. 可以自定义底层类型，控制内存布局

```cpp
enum class ENUM : short
{
	first,
	second,
	third,
	forth
};
```

## constexpr

字面意思：

不修饰 - 运行时变量

const - 运行时常量

constexpr - 编译期变量

作用：

使得该变量的值在编译器就计算而确定下来，使其能够用于定义数组大小等

对函数加上 `constexpr` 修饰，使其能够在编译期计算的场景下被调用

总的目的可以是把一些简易计算前置到编译期完成，提升程序运行效率

编译期断言：

static_assert

与编译期计算配套，assert 报出编译错误（而不是运行时错误）

一条语句想要进行编译期计算，其用到的所有语句都要能够进行编译期计算，在（编译期计算）需要进行函数调用的情况下尤其要注意（否则其实也会报编译错误，甚至过不了编译）

## 支线：用模板递归计算

可以这样写，用模板实现递归计算：

```cpp
template<int N>
struct Sum
{
	static constexpr int value = Sum<N - 1> + N;
};

template<>
struct Sum<1>
{
	static constexpr int value = 1;
};
```

（真是好神奇...

## literal type

是字面值类型：

std::array

char *

不是字面值类型：

std::string

<center>以上仅为示例中出现的类型，具体标准库中的类型是否为字面值可查</center>

可以自定义字面值类型，并对其应用编译期计算

1. 自定义类型中用到了非字面值类型，则自定义类型为非字面值类型
2. 否则，编译器生成的默认构造函数可以认为有 `constexpr` 修饰，使自定义类型为字面值类型
3. 自定义构造函数需要加 `constexpr` 修饰，否则自定义类型将不成为字面值类型
4. 成员函数也均需要加 `constexpr` 修饰，否则自定义类型将不成为字面值类型

（然而，有时**编译器**会进行优化，使得一些语句实际上并没有进行编译期计算，但是如果对变量用 `constexpr` 修饰，那么这个初始化的计算就会被强制前置到编译期进行）

当然，这样“加 `constexpr` 修饰”也增加了代码可读性，让人一看就知道这是在定义一个字面值类型

不过，现在这些文字还是学习 C++11 的阶段中写下的，到后面（C++17 等）可以定义更复杂的字面值类型，进行更复杂的编译期计算

## 列表初始化

一切初始化均可以用**大括号括起列表**的形式进行

优点：

1. 统一风格
2. 窄化类型检查
3. 提高简洁性（内置 `std::initializer_list`）
4. 避免初始化语法陷阱（与函数混淆）

## 委托构造函数

意义：

1. 写自定义构造函数的时候，可能会出现某些构造函数对某些成员变量的初始化逻辑一致，可以在其中一些构造函数中直接调用另一些构造函数完成初始化，然而若是直接像调用函数一样写类似于 `Account(id_, name, 0);` 这样的语句，那么这个构造函数将（会通过内部机制达到）创建一个临时对象（的效果），而不是继续构造当前对象
2. 未来若需要修改初始化值，避免了多处大幅修改，提高可维护性

（虽然但是，如果把初始化封装为类的一个成员函数，在构造函数的 body 中统一地调用它也不是不行，构造函数在进入 body 前，当前对象的成员变量都已经构造好了，然而这么做可能降低性能）

**构造函数负责初始化对象而非创建对象**

那为什么会说“降低性能”呢？是因为构造函数期待在初始化列表完成成员变量的初始化，这将更快且更正确，初始化列表的行为不同于赋值操作，前者能做到初始化常量成员变量与引用类型成员，且对于自定义类型的成员变量，直接调用对应的构造函数而非创建临时对象再赋值，且在一些涉及继承的情况下，必须要按照相应的语法规定使用初始化列表

语法：

```cpp
class Account
{
public:
	Account(string id_)
		: Account(id_, "momo") // 接下来不能有另外的对成员变量的初始化
		// 避免重复初始化或产生歧义
		{}
	
	Account(string id_, string name_) : Account(id_, name_, 0) {}
	Account(string id_, string name_, int coin_)
		: id {id_}, name {name_}, coin {std::to_string(coin_) + "yuan"} {}
}
```

## 支线：C++ 类与继承机制

[原文由 Gemini 生成](https://gemini.google.com/share/2f7b66188420)

您好！恭喜您通过了挑战。利用这个机会深入学习 C++ 的 `protected` 关键字和继承机制是非常明智的。

我们将以上面的堆（Heap）代码作为例子来讲解。

-----

### 🔑 `protected` 关键字与 C++ 继承

在 C++ 中，访问权限（`public`, `private`, `protected`）是继承机制的核心。

#### 1\. 访问修饰符速览

| 关键字 | 含义 | 类内访问 (Own Class) | 派生类访问 (Derived Class) | 外部访问 (Outside Class) |
| :---: | :---: | :---: | :---: | :---: |
| `private` | **私有的** | ✅ 是 | ❌ 否 | ❌ 否 |
| `protected` | **受保护的** | ✅ 是 | ✅ 是 | ❌ 否 |
| `public` | **公有的** | ✅ 是 | ✅ 是 | ✅ 是 |

#### 2\. `protected` 详解

`protected` 关键字存在的目的就是为了解决 **“希望子类能访问，但不希望外界访问”** 的需求。

##### 场景：父类与子类协作

在您提供的堆代码中，`Heap` 是基类，`Heap_greater` 是派生类。

  * **`private` 的局限性：**
    在您最初的代码中，`Heap` 类的堆数组 `h` 和大小 `size` 是 `private` 的。

    ```cpp
    class Heap {
    private:
        int h[N], size; // private
        // ...
    };
    ```

    这意味着，尽管 `Heap_greater` 继承自 `Heap`，它也**无法直接访问** `Heap::h` 和 `Heap::size`。这迫使您在 `Heap_greater` 中重新定义了它们（导致了编译和逻辑错误）。

  * **`protected` 的优势：**
    如果您将 `h` 和 `size` 声明为 `protected`：

    ```cpp
    class Heap {
    protected: // <-- 变为 protected
        int h[N], size;
        // ...
    public:
        // ...
    };
    ```

    1.  **在 `Heap` 类内部：** 仍然可以像以前一样访问 `h` 和 `size`。
    2.  **在 `Heap_greater` 类内部：** 现在可以直接使用 `h` 和 `size`，就像它们是 `Heap_greater` 自己的成员一样。
    3.  **在 `main` 函数中：** 无法通过 `p.h` 或 `q.h` 访问它们（仍然保持私密性）。

##### **总结：**

使用 `protected`，我们允许派生类在实现其特有功能时（如 `Heap_greater` 重新实现 `up/down` 逻辑）访问基类的内部数据结构，同时保证这些数据对外部用户是隐藏的，维护了良好的封装性。

-----

#### 3\. C++ 继承类型 (public/protected/private)

除了成员的访问修饰符 (`private`/`protected`/`public`)，C++ 的继承本身也有三种类型：

| 继承方式 (Access Specifier) | 含义 | 父类成员在子类中的访问权限 |
| :---: | :---: | :---: |
| `public` 继承 | **接口继承** | **`public`** $\rightarrow$ **`public`**<br>**`protected`** $\rightarrow$ **`protected`**<br>**`private`** $\rightarrow$ 仍为 `private` (不可访问) |
| `protected` 继承 | **受保护继承** | **`public`** $\rightarrow$ **`protected`**<br>**`protected`** $\rightarrow$ **`protected`**<br>**`private`** $\rightarrow$ 仍为 `private` (不可访问) |
| `private` 继承 | **实现继承** | **`public`** $\rightarrow$ **`private`**<br>**`protected`** $\rightarrow$ **`private`**<br>**`private`** $\rightarrow$ 仍为 `private` (不可访问) |

**您使用的就是最常见的 `public` 继承：**

```cpp
class Heap_greater : public Heap { // <-- public 继承
    // ...
};
```

`public` 继承表示 `Heap_greater` **是**一个 `Heap`（is-a 关系），它保留了父类成员原有的访问权限（除了 `private` 成员永远不可访问）。这样，外部代码可以通过 `Heap_greater` 的对象调用继承来的 `public` 方法。

-----

### 🛠️ 基于 `protected` 和 `virtual` 的修正代码

下面是使用 `protected` 和 **`virtual`** 关键字修正后的代码，它允许 `Heap_greater` 重用 `Heap` 的公有方法，但改变私有逻辑：

```cpp
#include <iostream>
using namespace std;

const int N = 100005;

// 1. 成员 h 和 size 变为 protected
// 2. 排序逻辑 up 和 down 变为 protected virtual
class Heap {
protected:
    int h[N];
    int size;

    // 默认（Min-Heap）的排序逻辑
    virtual void up(int x) { 
        while (x > 1 && h[x] < h[x/2]) {
            swap(h[x], h[x/2]);
            x /= 2;
        }
    }
    virtual void down(int x) {
        while (x * 2 <= size) {
            int t = x * 2;
            if (t + 1 <= size && h[t + 1] < h[t]) t++;
            if (h[x] <= h[t]) break;
            swap(h[x], h[t]);
            x = t;
        }
    }
public:
    Heap() : size(0) {} // 初始化 size
    
    // 公有方法保持不变，它们会自动调用子类重写的 up/down
    void insert(int x) {
        h[++size] = x;
        up(size); 
    }
    int top() {
        if (size == 0) return -1; // 添加边界检查
        return h[1];
    }
    int pop() {
        if (size == 0) return -1; // 添加边界检查
        int x = h[1];
        h[1] = h[size--];
        down(1);
        return x;
    }
    int getSize() const { // 避免与成员变量重名，使用 getSize
        return size;
    }
};

// Heap_greater 不需要重新定义 h 和 size
class Heap_greater: public Heap {
protected:
    // 重写（Override）Max-Heap 的 up 逻辑
    void up(int x) override { 
        while (x > 1 && h[x] > h[x/2]) { // 仅改变比较符号
            swap(h[x], h[x/2]);
            x /= 2;
        }
    }
    // 重写（Override）Max-Heap 的 down 逻辑
    void down(int x) override { 
        while (x * 2 <= size) {
            int t = x * 2;
            if (t + 1 <= size && h[t + 1] > h[t]) t++; // 仅改变比较符号
            if (h[x] >= h[t]) break; // 仅改变比较符号
            swap(h[x], h[t]);
            x = t;
        }
    }
public:
    Heap_greater() : Heap() {}
};

Heap p; // Min-Heap
Heap_greater q; // Max-Heap 
// ... main 函数逻辑不变，现在可以正确工作了
```

#### 总结

通过使用 `protected`，我们创建了一个灵活的基类结构，允许派生类共享数据（`h`, `size`）但不暴露给外部。结合 **`virtual` 函数**和继承，我们实现了 **多态性**，使得 `Heap_greater` 可以在调用继承来的 `insert` 或 `pop` 时，自动执行自己定制的 `up` 和 `down` 逻辑，从而实现了两种不同类型的堆。

现在您对 `protected` 关键字和继承机制有什么更深入的疑问吗？