# JavaScript 学习笔记（二）

> 进阶篇：函数、函数的调用与定义、变量作用域与解构赋值、方法（`this` 与 `apply`/`call`）。

## 目录

- [一、函数](#一函数)
- [二、函数的调用与定义](#二函数的调用与定义)
- [三、变量作用域与解构赋值](#三变量作用域与解构赋值)
- [四、方法](#四方法)

## 一、函数

### 1. 函数是“头等公民”

基本上所有的高级语言都支持函数，JavaScript 也不例外。JavaScript 的函数不但是“头等公民”，而且可以像变量一样使用，具有非常强大的抽象能力。

例如：有了函数，我们就不再每次写 `s = 3.14 * x * x`，而是写成更有意义的函数调用 `s = area_of_circle(x)`，而函数 `area_of_circle` 本身只需要写一次，就可以多次调用。

### 2. 抽象

抽象是数学中非常常见的概念。举个例子：计算数列的和，比如 1 + 2 + 3 + … + 100，写起来十分不方便，于是数学家发明了求和符号 ∑，可以把 1 + 2 + 3 + … + 100 记作：

$$\sum_{n=1}^{100} n$$

## 二、函数的调用与定义

### 1. function 声明

在 JavaScript 中，定义函数的方式如下：

```js
function abs(x) {
  if (x >= 0) {
    return x;
  } else {
    return -x;
  }
}
```

上述 `abs()` 函数的定义如下：

- `function` 指出这是一个函数定义；
- `abs` 是函数的名称；
- `(x)` 括号内列出函数的参数，多个参数以 `,` 分隔；
- `{ ... }` 之间的代码是函数体，可以包含若干语句，甚至可以没有任何语句。

请注意，函数体内部的语句在执行时，一旦执行到 `return` 时，函数就执行完毕，并将结果返回。因此，函数内部通过条件判断和循环可以实现非常复杂的逻辑。

如果没有 `return` 语句，函数执行完毕后也会返回结果，只是结果为 `undefined`。

### 2. 函数表达式

由于 JavaScript 的函数也是一个对象，上述定义的 `abs()` 函数实际上是一个函数对象，而函数名 `abs` 可以视为指向该函数的变量。因此，第二种定义函数的方式如下：

```js
let abs = function (x) {
  if (x >= 0) {
    return x;
  } else {
    return -x;
  }
};
```

在这种方式下，`function (x) { ... }` 是一个匿名函数，它没有函数名。但是，这个匿名函数赋值给了变量 `abs`，所以通过变量 `abs` 就可以调用该函数。

上述两种定义完全等价，注意第二种方式按照完整语法需要在函数体末尾加一个 `;`，表示赋值语句结束。

### 3. 调用函数时的参数

调用函数时，按顺序传入参数即可。由于 JavaScript 允许传入任意个参数而不影响调用，因此传入的参数比定义的参数多也没有问题，虽然函数内部并不需要这些参数：

```js
abs(10, 'blablabla');              // 返回 10
abs(-9, 'haha', 'hehe', null);     // 返回 9
```

传入的参数比定义的少也没有问题：

```js
abs();  // 返回 NaN
```

此时 `abs(x)` 函数的参数 `x` 将收到 `undefined`，计算结果为 `NaN`。

### 4. arguments

JavaScript 还有一个免费赠送的关键字 `arguments`，它只在函数内部起作用，并且永远指向当前函数的调用者传入的所有参数。`arguments` 类似 Array 但它不是一个 Array。

利用 `arguments`，可以获得调用者传入的所有参数。也就是说，即使函数不定义任何参数，还是可以拿到参数的值：

```js
function abs() {
  if (arguments.length === 0) {
    return 0;
  }
  let x = arguments[0];
  return x >= 0 ? x : -x;
}

abs();      // 0
abs(10);    // 10
abs(-9);    // 9
```

实际上 `arguments` 最常用于判断传入参数的个数。

### 5. rest 参数

```js
function foo(a, b, ...rest) {
  console.log('a = ' + a);
  console.log('b = ' + b);
  console.log(rest);
}

foo(1, 2, 3, 4, 5);
// 结果:
// a = 1
// b = 2
// Array [ 3, 4, 5 ]

foo(1);
// 结果:
// a = 1
// b = undefined
// Array []
```

rest 参数只能写在最后，前面用 `...` 标识。从运行结果可知，传入的参数先绑定 `a`、`b`，多余的参数以数组形式交给变量 `rest`，所以不再需要 `arguments` 我们就获取了全部参数。

如果传入的参数连正常定义的参数都没填满，也不要紧，rest 参数会接收一个空数组（注意不是 `undefined`）。

## 三、变量作用域与解构赋值

### 1. 函数作用域

在 JavaScript 中，用 `var` 声明的变量实际上是有作用域的。

- 如果一个变量在函数体内部声明，则该变量的作用域为整个函数体，在函数体外不可引用该变量。
- 如果两个不同的函数各自声明了同一个变量，那么该变量只在各自的函数体内起作用。换句话说，不同函数内部的同名变量互相独立，互不影响。
- 由于 JavaScript 的函数可以嵌套，此时，内部函数可以访问外部函数定义的变量，反过来则不行。

这说明 JavaScript 的函数在查找变量时从自身函数定义开始，从“内”向“外”查找。如果内部函数定义了与外部函数重名的变量，则内部函数的变量将“屏蔽”外部函数的变量。

### 2. 变量提升

JavaScript 的函数定义有个特点，它会先扫描整个函数体的语句，把所有用 `var` 声明的变量“提升”到函数顶部：

```js
function foo() {
  var x = 'Hello, ' + y;
  console.log(x);
  var y = 'Bob';
}
foo();
```

虽然是 strict 模式，但语句 `var x = 'Hello, ' + y;` 并不报错，原因是变量 `y` 在稍后声明了。但是 `console.log` 显示 `Hello, undefined`，说明变量 `y` 的值为 `undefined`。这正是因为 JavaScript 引擎自动提升了变量 `y` 的声明，但不会提升变量 `y` 的赋值。

由于 JavaScript 的这一怪异的“特性”，我们在函数内部定义变量时，请严格遵守“在函数内部首先声明所有变量”这一规则。最常见的做法是用一个 `var` 声明函数内部用到的所有变量。

如果不需要兼容低版本浏览器，完全可以用 `let` 代替 `var` 来声明变量。建议使用 `let` 声明变量，避免 `var` 声明变量时带来的隐患。

### 3. 全局作用域

不在任何函数内定义的变量就具有全局作用域。实际上，JavaScript 默认有一个全局对象 `window`，全局作用域的变量实际上被绑定到 `window` 的一个属性：

```js
var course = 'Learn JavaScript';
console.log(course);         // 'Learn JavaScript'
console.log(window.course);  // 'Learn JavaScript'
```

由于函数定义有两种方式，以变量方式 `var foo = function () {}` 定义的函数实际上也是一个全局变量，因此顶层函数的定义也被视为一个全局变量，并绑定到 `window` 对象。

进一步大胆地猜测，我们每次直接调用的 `alert()` 函数其实也是 `window` 的一个变量。

这说明 JavaScript 实际上只有一个全局作用域。任何变量（函数也视为变量），如果没有在当前函数作用域中找到，就会继续往上查找，最后如果在全局作用域中也没有找到，则报 `ReferenceError` 错误。

因此，直接访问全局变量 `course` 和访问 `window.course` 是完全一样的。

### 4. 名字空间

全局变量会绑定到 `window` 上，不同的 JavaScript 文件如果使用了相同的全局变量，或者定义了相同名字的顶层函数，都会造成命名冲突，并且很难被发现。

减少冲突的一个方法是把自己的所有变量和函数全部绑定到一个全局变量中：

```js
// 唯一的全局变量 MYAPP:
let MYAPP = {};

// 其他变量:
MYAPP.name = 'myapp';
MYAPP.version = 1.0;

// 其他函数:
MYAPP.foo = function () {
  return 'foo';
};
```

把自己的代码全部放入唯一的名字空间 `MYAPP` 中，会大大减少全局变量冲突的可能。

### 5. 局部作用域与 let

由于 JavaScript 的变量作用域实际上是函数内部，我们在 for 循环等语句块中是无法定义具有局部作用域的变量的。

为了解决块级作用域，ES6 引入了新的关键字 `let`，用 `let` 替代 `var` 可以声明一个块级作用域的变量：

```js
function foo() {
  let sum = 0;
  for (let i = 0; i < 100; i++) {
    sum += i;
  }
  // SyntaxError:
  i += 1;
}
```

### 6. 常量 const

ES6 标准引入了新的关键字 `const` 来定义常量，`const` 与 `let` 都具有块级作用域：

```js
const PI = 3.14;
PI = 3;    // 某些浏览器不报错，但是无效果！
PI;        // 3.14
```

### 7. 解构赋值

从 ES6 开始，JavaScript 引入了解构赋值，可以同时对一组变量进行赋值。

```js
// 如果浏览器支持解构赋值就不会报错:
let [x, y, z] = ['hello', 'JavaScript', 'ES6'];
// x, y, z 分别被赋值为数组对应元素:
console.log(`x = ${x}, y = ${y}, z = ${z}`);
```

注意，对数组元素进行解构赋值时，多个变量要用 `[...]` 括起来。

解构赋值还可以忽略某些元素：

```js
let [, , z] = ['hello', 'JavaScript', 'ES6'];  // 忽略前两个元素，只对 z 赋值第三个元素
z;  // 'ES6'
```

如果需要从一个对象中取出若干属性，也可以使用解构赋值，便于快速获取对象的指定属性。

对一个对象进行解构赋值时，同样可以直接对嵌套的对象属性进行赋值，只要保证对应的层次是一致的。

使用解构赋值对对象属性进行赋值时，如果对应的属性不存在，变量将被赋值为 `undefined`，这和引用一个不存在的属性获得 `undefined` 是一致的。

解构赋值还可以使用默认值，这样就避免了不存在的属性返回 `undefined` 的问题：

```js
let person = {
  name: '小明',
  age: 20,
  gender: 'male',
  passport: 'G-12345678'
};

// 如果 person 对象没有 single 属性，默认赋值为 true:
let {name, single = true} = person;
name;    // '小明'
single;  // true
```

有些时候，如果变量已经被声明了，再次赋值的时候，正确的写法也会报语法错误：

```js
// 声明变量:
let x, y;
// 解构赋值:
{x, y} = { name: '小明', x: 100, y: 200};  // 语法错误: Uncaught SyntaxError: Unexpected token =
```

这是因为 JavaScript 引擎把 `{` 开头的语句当作了块处理，于是 `=` 不再合法。解决方法是用小括号括起来：

```js
({x, y} = { name: '小明', x: 100, y: 200});
```

### 8. 使用场景

解构赋值在很多时候可以大大简化代码。例如，交换两个变量 x 和 y 的值，可以这么写，不再需要临时变量：

```js
let x = 1, y = 2;
[x, y] = [y, x];
```

快速获取当前页面的域名和路径：

```js
let {hostname: domain, pathname: path} = location;
```

## 四、方法

### 1. 方法的定义

在一个对象中绑定函数，称为这个对象的方法。

如果我们给 `xiaoming` 绑定一个函数，就可以做更多的事情。比如，写个 `age()` 方法，返回 `xiaoming` 的年龄：

```js
let xiaoming = {
  name: '小明',
  birth: 1990,
  age: function () {
    let y = new Date().getFullYear();
    return y - this.birth;
  }
};

xiaoming.age;    // function xiaoming.age()
xiaoming.age();  // 今年调用是 25，明年调用就变成 26 了
```

绑定到对象上的函数称为方法，和普通函数也没啥区别，但是它在内部使用了一个 `this` 关键字。

### 2. this 指向

在一个方法内部，`this` 是一个特殊变量，它始终指向当前对象，也就是 `xiaoming` 这个变量。所以 `this.birth` 可以拿到 `xiaoming` 的 `birth` 属性。

JavaScript 的函数内部如果调用了 `this`，那么这个 `this` 到底指向谁？答案是：视情况而定。

- 如果以对象的方法形式调用，比如 `xiaoming.age()`，该函数的 `this` 指向被调用的对象，也就是 `xiaoming`，这是符合我们预期的。
- 如果单独调用函数，比如 `getAge()`，此时该函数的 `this` 指向全局对象，也就是 `window`。

`this` 指针只在 `age` 方法的函数内指向 `xiaoming`，在函数内部定义的函数，`this` 又指向 `undefined` 了（在非 strict 模式下，它重新指向全局对象 `window`）。

修复的办法也不是没有，我们用一个 `that` 变量首先捕获 `this`：

```js
'use strict';

let xiaoming = {
  name: '小明',
  birth: 1990,
  age: function () {
    let that = this;  // 在方法内部一开始就捕获 this
    function getAgeFromBirth() {
      let y = new Date().getFullYear();
      return y - that.birth;  // 用 that 而不是 this
    }
    return getAgeFromBirth();
  }
};

xiaoming.age();  // 25
```

用 `let that = this;`，你就可以放心地在方法内部定义其他函数，而不是把所有语句都堆到一个方法中。

### 3. apply 与 call

虽然在一个独立的函数调用中，根据是否是 strict 模式，`this` 指向 `undefined` 或 `window`，不过我们仍然可以控制 `this` 的指向。

要指定函数的 `this` 指向哪个对象，可以用函数本身的 `apply` 方法，它接收两个参数：第一个参数就是需要绑定的 `this` 变量，第二个参数是 Array，表示函数本身的参数。

另一个与 `apply()` 类似的方法是 `call()`，唯一区别是：

- `apply()` 把参数打包成 Array 再传入；
- `call()` 把参数按顺序传入。

比如调用 `Math.max(3, 5, 4)`，分别用 `apply()` 和 `call()` 实现如下：

```js
Math.max.apply(null, [3, 5, 4]);  // 5
Math.max.call(null, 3, 5, 4);     // 5
```

对普通函数调用，我们通常把 `this` 绑定为 `null`。

---

> 原文在本节编号 4 处中断，后续内容缺失。
