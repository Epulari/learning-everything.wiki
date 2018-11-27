# 第一章 块级绑定
　　1、在JS中，变量实际创建的位置取决于你如何声明它，而ES6提供了额外选择以便你能够更轻易地控制变量的作用域。  
　　2、var声明与变量提升：使用var关键字声明的变量，无论其实际声明位置在何处，都会被视为声明于所在函数的顶部，如果声明不在任意函数内，则视为在全局作用域的顶部。这就是所谓的变量提升(hoisting)。  
　　下面的例子中，JS引擎对第一个函数进行了变量调整，最后变成了第二个函数：value变量的声明被提升到了顶部，而初始化工作则保留在原处，这意味着在函数内value变量都是可访问的，它的值为undefined，因为它并没有被初始化。  
```
function getValue(condition) {
    if (condition) {
        var value = "a";
    } else {
    }
    console.log(value);
}
getValue(false); //undefined

function getValue(condition) {
    var value;
    if (condition) {
        value = "a";
    } else {
    }
    console.log(value);
}
```
　　3、块级声明：让所声明的变量在指定块的作用域外无法被访问。块级作用域又被称为词法作用域。在一个函数内部或一个代码块（由一对花括号包裹）内部被创建。  
　　4、let声明：基本可以用let来代替var进行变量声明，但会将变量的作用域限制在当前代码块中。且如果一个标识符已经在代码内部被定义，那么在此代码块内使用同一个标识符进行let声明就会抛出错误。如果在嵌套的作用域内使用let声明则不会抛出错误。  
```
function getValue(condition) {
    if (condition) {
        let value = "a";
    } else {
    }
    console.log(value);
}
getValue(false); //console.log(value)处报错
```
　　5、常量(constant)声明：const。块级声明。所有的const变量都需要在声明时进行初始化，并且在被设置完成后就不能再被改变。但如果常量是一个对象，可以修改它包含的值。不能用const声明在同一个作用域内已有的变量。  
```
const person = {
    name: "N"
};

//正常运行：修改对象的成员
person.name = "G";

//抛出错误：为对象自身赋值，会改变变量绑定
person = {
    name: "G"
};
```
　　6、块级绑定的独特表现：暂时性死区、循环中的块级绑定。  
　　7、暂时性死区(temporal dead zone, TDZ)：使用let或const声明的变量，在到达之前都是无法访问的，视图访问会导致一个引用错误。这是JS社区的叫法，它并未在ECMAScript规范中被明确命名，但常被用于描述let或const声明的变量为何在声明之前无法被访问。当JS引擎检视接下来的代码块并发现变量生命时，它会在面对var的情况下将声明提升到函数或全局作用域的顶部，而面对let或const时会将声明放在暂时性死区。任何在暂时性死区内访问变量的企图都会导致“运行时”错误(runtime error)。只有执行到变量的声明语句时，该变量才会从暂时性死区内被移除并可以安全使用。  
```
console.log(typeof value);
var value = "a"; //undefined

console.log(typeof value);
let value = "a"; //error:value is not defined

console.log(typeof value);
const value = "a"; //error:value is not defined
```
　　8、循环中的块级绑定：开发者最需要使用变量的块级作用域的场景，或许是在for循环内，也就是想让一次性的循环计数器仅能在循环内部使用。  
　　事实上，下面两个例子中，let声明在早期的实现中并没有这种循环内部的行为，它是后来才在规范中特别定义的，它与不提升变量声明的特征没有必然联系。  
```
for (var i = 0; i < 10; i++) {
}
console.log(i); //10

for (let i = 0; i < 10; i++) {
}
console.log(i); //error: i is not defined

//例1：输出0-9
var funcs = [];
//错误写法：闭包导致未达到需求
for (var i = 0; i < 10; i++) {
    funcs.push(function() {
         console.log(i);
    });
}
funcs.forEach(function(func) {
    func(); //10 10 10 10 10 10 10 10 10 10
});
//正确写法
//使用立即调用表达式(IIFEs)
for(var i = 0; i < 10; i++) {
    funcs.push((function(num) {
        return function() {
            console.log(num);
        }
    }(i)));
}
//使用let声明
for(let i = 0; i < 10; i++) {
    funcs.push(function() {
         console.log(i);
    })
}
funcs.forEach(function(func) {
    func(); //0 1 2 3 4 5 6 7 8 9
});

//例2：输出对象的属性
var funcs = [],
    object = {
        a: true,
        b: true,
        c: true
    };
//错误写法：闭包导致未达到需求
for (var key in object) {
    funcs.push(function() {
         console.log(key);
    });
}
funcs.forEach(function(func) {
    func(); //c c c
});
//正确写法
//使用立即调用表达式(IIFEs)
for(var key in object) {
    funcs.push((function(item) {
        return function() {
            console.log(item);
        }
    }(key)));
}
//使用let声明
for (let key in object) {
    funcs.push(function() {
         console.log(key);
    });
}
funcs.forEach(function(func) {
    func(); //a b c
});
```
　　9、循环中的常量声明：ES6规范没有明确禁止在循环中使用const声明，但它会根据循环方式的不同而有不同行为。const能够在for-in与for-of循环内工作。  
```
//在第一次执行i++时报错：试图更改常量的值
for (const i = 0; i < 10; i++) //error: Assignment to constant variable

//不会报错：循环为每次迭代创建了一个新的变量绑定，而不是试图修改已绑定的变量的值
for (const key in object)
```
　　10、全局块绑定：挡在全局作用域上使用var时，它会创建一个新的全局变量，并成为全局对象的一个熟悉。这意味着使用var可能会无意覆盖一个已有的全局属性。而在全局作用域上使用let或const，虽然在全局作用域上会创建新的绑定，但不会有任何属性被添加到全局对象上，这意味着不能使用let或const来覆盖一个全局变量，只能将其屏蔽。  
　　下面例子中的let声明或const声明都创建了一个a的绑定，并屏蔽了全局的a。这表示window.a与a是不同的，因此全局作用域没有被污染。  
　　当不想在全局对象上创建属性时，这种特性会让let与const在全局作用域中更安全。而若想让代码能从全局对象中被访问，你仍然需要使用var。在浏览器中跨越帧或窗口去访问代码时，这种做法非常普遍。  
```
var a = "b";
console.log(a); //b
var a = "c";
console.log(a); //c
console.log(window.a == a); //true
console.log(window.a === a); //true

let a = "b";
console.log(window.a == a); //false
console.log(window.a === a); //false
console.log("a" in window); //false
let a = "c"; //error: Identifier 'a' has already been declared

const a = "a";
console.log(window.a == a); //false
console.log(window.a === a); //false
console.log("a" in window); //false
const a = "aa"; //error: Identifier 'a' has already been declared
```
　　11、块级绑定新的最佳实践：在默认情况下使用const，并且只在知道变量值需要被更改的情况下才使用let。其理论依据是大部分变量在初始化之后都不应该被修改，因为预期外的改动时bug的源头之一。  

# 第二章 字符串与正则表达式
　　1、在JS中，变量实际创建的位置取决于你如何声明它，而ES6提供了额外选择以便你能够更轻易地控制变量的作用域。  
```
```
　　22、函数是出于创建新对象的目的而定义的。  
```
```
　　23、个函数，只不过该函数是出于创建新对象的目的而定义的。  
```
```
　　22、函数是出于创建新对象的目的而定义的。  
```
```
　　23、个函数，只不过该函数是出于创建新对象的目的而定义的。  
```
```
　　22、函数是出于创建新对象的目的而定义的。  
```
```
　　23、个函数，只不过该函数是出于创建新对象的目的而定义的。  
```
```
　　22、函数是出于创建新对象的目的而定义的。  
```
```
　　23、个函数，只不过该函数是出于创建新对象的目的而定义的。  
```
```
　　22、函数是出于创建新对象的目的而定义的。  
```
```
　　23、个函数，只不过该函数是出于创建新对象的目的而定义的。  
```
```
　　22、函数是出于创建新对象的目的而定义的。  
```
```
　　23、个函数，只不过该函数是出于创建新对象的目的而定义的。  
```
```

# 第三章 函数
　　1、ES6中的参数默认值：实用了初始化形式，以便在参数未被正式传递进来时使用。下面ES6的例子中，ES6认为arg0参数是必须的，而拥有默认值的另外两个是可选的。  
```
//ES5创建带有参数默认值的函数：方法一
//缺陷：当有效值是0(假)时也会被替换为10
function func(arg0, arg1, arg2) {
    arg1 = arg1 || 10;
    arg2 = arg2 || function() {};
}
//ES5创建带有参数默认值的函数：方法二
function func(arg0, arg1, arg2) {
    arg1 = (typeof arg1 !== "undefined") ? arg1 : 10;
    arg2 = (typeof arg2 !== "undefined") ? arg2 : function() {};
}

//ES6初始化参数
function func(arg0, arg1 = 10, arg2 = function() {}) {
    //coding
}
```
　　2、参数默认值影响arguments对象：不论运行在哪种模式下，参数默认值的存在都触发了arguments对象与具名参数的分离。  
```
//ES5：非严格模式，arguments对象会反映出具名参数的变换
function func(a, b) {
    console.log(a === arguments[0]); //true
    console.log(b === arguments[1]); //true
    a = "abc";
    b = "bc";
    console.log(a === arguments[0]); //true
    console.log(b === arguments[1]); //true
    console.log(arguments[0]); //abc
    console.log(arguments[1]); //bc
}

//ES5：严格模式，arguments对象不会反映出具名参数的变换
"use strict";
function func(a, b) {
    console.log(a === arguments[0]); //true
    console.log(b === arguments[1]); //true
    a = "abc";
    b = "bc";
    console.log(a === arguments[0]); //false
    console.log(b === arguments[1]); //false
    console.log(arguments[0]); //a
    console.log(arguments[1]); //b
}

//ES6：两种模式，arguments对象不会反映出具名参数的变换
function func(a, b="bc") { //传入1个参数则arguments的长度为1，传入2个则为2...
    console.log(a === arguments[0]); //true
    console.log(b === arguments[1]); //true
    a = "abc";
    b = "cd";
    console.log(a === arguments[0]); //false
    console.log(b === arguments[1]); //false
    console.log(arguments[0]); //a
    console.log(arguments[1]); //b
}
func("a", "b");
```
　　3、参数默认值表达式：默认值不要求一定是基本类型的值。并且当函数第一次执行时，参数的绑定被加入了特定参数的暂时性死区（类似于let声明的行为）。  
```
//例1
let value = 5;
function getValue() {
    return value++;
}
//参数是函数：注意getValue()的括号
function add(a, b = getValue()) {
    return a + b;
}
console.log(add(1, 1)); //2
console.log(add(1)); //6
console.log(add(1)); //7


//例2：后面的参数由前面的提供，前面的参数不能由后面提供
function add(a, b = a) {
    return a + b;
}
console.log(add(1, 2)); //3
console.log(add(1)); //2


//例3：
function getValue(value) {
    return value + 5;
}
function add(a, b = getValue(a)) {
    return a + b;
}
console.log(add(1, 1)); //2
console.log(add(1)); //7

//参数默认值的暂时性死区：
//在例2中调用add(1)可表示为：
let b = a;
let a = 1;
//在例3中调用add(1)可表示为：
let a = 1;
let b = getValue(a);
```
　　4、剩余参数(rest parameter)：由三个点(...)与一个紧跟着的具名参数指定，它是包含传递给函数的其余参数的一个数组。一个函数只能有一个剩余参数，并且它必须被放在最后。剩余参数不能在对面字面量的setter属性中使用，因为对象字面量的setter被限定只能使用单个参数，而剩余参数按照定义时不限制参数数量的。  
```
function func(a) {
    console.log(arguments.length); //3
}

function func(a, ...keys) {
    //arguments对象总能正确反映被传入函数的参数，而无视剩余参数的使用
    console.log(arguments.length); //3
    console.log(keys.length); //2
}
func(1, 2, 3);

let object = {
    //语法错误：不能在setter中使用剩余参数
    set name(...value) {
        //coding
    }
};
```
　　5、函数构造器的增强能力：Function构造器允许动态创建一个新函数。  
```
var add = new Function("a", "b", "return a + b");
console.log(add(1, 1)); //2

var add = new Function("...args", "return args[0] + args[1]");
console.log(add(1, 1)); //2
```
　　6、扩展运算符：允许将一个数组分割，并将各个项作为分离的参数传给函数。它是大部分场景中apply()方法的合适替代品。  
```
//比较数组内元素的大小
let values = [1, 2, 3];
Math.max.apply(Math, values); //ES5
Math.max(...values); //ES6

Math.max(...values, 0); //当有负数时返回0
```
　　7、ES6的名称属性：ES6中所有函数都有适当的name属性值。匿名函数的名称属性在 FireFox与Edge不被支持，值为空字符串，而Chrome在51.0版本开始提供了该特性。使用bind()创建的函数会在名称属性值之前带有"bound"前缀；使用Function构造器创建的函数，其名称属性会有"anonymous"前缀。  
　　函数的name属性值未必会关联到同名变量。name属性是为了在调试时获得有用的相关信息，所以不能用name属性值去获取对函数的引用。  
　　下面例子中的"get firstName"是getter函数，同样，setter函数也带有set前缀，如上面4里面的函数。这两种函数都必须用Object.getOwnPropertyDescriptor()来检索。  
```
function func1() {}
console.log(func1.name); //func1

var func2 = function() {};
console.log(func2.name); //func2

var func3 = function func4() {};
console.log(func3.name); //func4

var person = {
    get firstName() { //getter函数
        return "N"
    },
    sayName: function() {
        console.log(this.name);
    }
}
console.log(person.sayName.name); //sayName
var descriptor = Object.getOwnPropertyDescriptor(person, "firstName");
console.log(descriptor.get.name); //get firstName

var func5 = function() {};
console.log(func5.bind().name); //bound func5

console.log(new Function().name); //anonymous
```
　　8、函数的双重用途：在ES5中，函数根据是否使用new来调用而有双重用途。当使用new时，函数内部的this是一个新对象，并作为函数的返回值。JS为函数提供了两个不同的内部方法：[[Call]]和[[Construct]]。当函数未使用new进行调用时，[[Call]]方法会被执行，运行的是代码中显示的函数体；当函数使用new进行调试时，[[Construct]]方法会被执行，负责创建一个被称为新目标的新的对象，并且使用该新目标作为this去执行函数体。拥有[[Construct]]方法的函数被称为构造器。  
```
//ES5
function Person(name) {
    this.name = name;
}
//使用new时，函数内部的this是一个新对象，并作为函数的返回值
var person = new Person("N");
var notPerson = Person("N");
console.log(person); //Person { name: 'N' }
console.log(notPerson); //undefined

//在ES5中判断函数如何被调用
function Person(name) {
    //使用instanceof判断函数是不是使用new来调用(即作为构造器)
    if (this instanceof Person) {
        this.name = name;
        console.log(this.name);
    } else {
        console.log("not");
    }
}
var person = new Person("N"); //N
var notPerson = Person("N"); //not
//使用instanceof方法不可靠：在不适用new的情况下this仍然可能是Person的实例
//person作为第一个参数，则意味着将Person内部的this设置为了person
var notPerson = Person.call(person, "N"); //N
```
　　ES6引入了new.target元属性解决上面的问题。元属性指“非对象”（例如new）上的一个属性，并提供关联到它的目标的附加信息。在函数之外使用new.target会有语法错误。  
```
//检查new.target是否被定义而判断是否通过new调用
function Person(name) {
    if (typeof new.target !== "undefined") {
        this.name = name;
        console.log(this.name);
    } else {
        console.log("not");
    }
}
var person = new Person("N"); //N
var notPerson = Person.call(person, "N"); //not

//检查new.target是否被使用特定构造器进行调用
function Person(name) {
    if (new.target === Person) {
        this.name = name;
        console.log(this.name);
    } else {
        console.log("not");
    }
}
function AnotherPerson(name) {
    Person.call(this, name);
}
var person = new Person("N"); //N
var notPerson = new AnotherPerson("N"); //not
```
　　9、块级函数：在ES3及之前，在代码块中声明函数（即块级函数）严格来说是一个语法错误，但所有的浏览器却都支持该语法，但有轻微差异，所以在代码块中最好使用函数表达式而非声明函数因此，ES5的严格模式为块级函数引入了一个错误，而ES6则将其视为块级声明。。  
```
"use strict";
if (true) {
    //function 块级函数，作用域提升
    //严格模式提升到块级顶部，非严格模式提升到所在函数或全局环境顶部
    console.log(typeof func);
    //在ES5中会报错，ES6不会
    function func() {}
}
console.log(typeof func); //undefined 非严格模式下为function
```
　　10、在JS中this绑定是发生错误的常见根源之一。  
　　11、箭头函数(arrow function)：箭头函数有name属性，并且遵循与其他函数相同的规则。与传统JS函数的不同：  
　　(1) 没有this/super/arguments，也没有new.target绑定：this/super/arguments/函数内部的new.target的值由所在的、最靠近的非箭头函数来决定。  
　　(2) 不能被使用new调用：箭头函数没有[[Construct]]方法，因此不能被用为构造函数，使用new调用箭头会抛出错误。  
　　(3) 没有原型：既然不能使用new，则也不需要原型，也就是没有prototype属性。  
　　(4) 不能更改this：this的值在函数内部不能被修改，在函数的整个生命周期内其值会保持不变。  
　　(5) 没有arguments对象：既然箭头函数没有arguments绑定，则必须依赖于具名参数或剩余参数来访问函数的参数。  
　　(6) 不允许重复的具名参数：无论是否是在严格模式下；而相对来说，传统函数只有在严格模式下才禁止这种重复。  
　　12、箭头函数语法：根据要完成的目标而有多种变体。所有变体都以函数参数为开头，紧跟着是箭头，然后是函数体。参数与函数体都根据实际使用有不同的形式。  
```
//1个参数：箭头函数与传统函数
var func1 = value => value;
var func1 = function(value) {
    return value;
};

//2个参数：箭头函数与传统函数
var func2 = (num1, num2) => num1 + num2;
var func2 = function(num1, num2) {
    return num1 + num2;
};

//0个参数：箭头函数与传统函数
var func3 = () => "N";
var func3 = function() {
    return "N";
};

//多个语句：箭头函数与传统函数
var func4 = () => {
    var a = "a";
    return a; //必须明确定义一个返回值
};
var func4 = function() {
    var a = "a";
    return a;
};

//空函数：箭头函数与传统函数
var func5 = () => {};
var func5 = function() {};

//返回一个对象字面量，必须包裹在圆括号内
var func6 = id => ({id: id, name: "N"});
var func6 = function(id) {
    return {
        id: id,
        name: "N"
    };
};
```
　　13、创建立即调用函数表达式(immediately-invoked function expression, IIFE)：定义一个匿名函数并在未保存引用的情况下立即调用它。它对于创建一个作用域并隔离在程序其他部分外非常有用。  
　　下面分别以传统模式和箭头模式展示：IIFE被用于创建一个包含getName()方法的对象，该方法使用name参数作为返回值有效地让name称为所返回对象的一个私有成员。需要注意，在匿名函数中，括号近包裹了箭头函数的定义，并未包裹("Epu")，这有别于传统函数时的方式：括号既可以连函数定义与参数调用一起包裹，也可以只用于包裹函数定义。  
```
let person = function(name) {
    return {
        getName: function() {
            return name;
        }
    };
}("Epu");

let person = ((name) => {
    return {
        getName: function() {
            return name;
        }
    };
})("Epu");

console.log(person.getName()); //Epu


//传统函数
(function() {
    //coding
})();
(function() {
    //coding
})();

//箭头函数
(() => {
    //coding
})();
```
　　14、匿名函数没有this绑定：箭头函数没有this绑定，则箭头函数内部的this值只能通过查找作用域链来确定。如果箭头函数被包含在一个非箭头函数内，那么this值就会与该函数的相等；否则this值就是全局对象。因此也不能使用call()、apply()、bind()方法来改变this值。  
```
var pageHandler = {
    id: "123",
    init: function() {
        document.addEventListener("click", function(event) {
            this.doSomething(event.type); //this指向了document
        }, false);
    },
    doSomething: function(type) {
        console.log("Handling" + type + "for" + this.id);
    }
};

var pageHandler = {
    id: "123",
    init: function() {
        document.addEventListener("click", (function(event) {
            this.doSomething(event.type); //this指向了PageHandler
        }).bind(this), false); //bind改变this指向
    },
    doSomething: function(type) {
        console.log("Handling" + type + "for" + this.id);
    }
};

var pageHandler = {
    id: "123",
    init: function() {
        document.addEventListener("click", event => this.doSomething(event.type), false); //this指向了PageHandler
    },
    doSomething: function(type) {
        console.log("Handling" + type + "for" + this.id);
    }
};
```
　　15、箭头函数与数组：能使用回调函数的数组方法（如sort()/map()/reduce()）等都能使用箭头函数，将看似复杂的需求转换为简单的代码。  
```
var result = arr.sort(function(a, b) {
    return a - b;
    });

var result = arr.sort((a, b) => a - b);
```
　　16、箭头函数与arguments绑定：箭头函数没有自己的arguments对象，但仍能访问包含它的函数的arguments对象。无论此后箭头函数在 何处执行，该对象都是可用的。  
```
function func1() {
    return () => arguments[0];
}
console.log(func1(1)()); //1
```
　　17、识别箭头函数：箭头函数依然属于函数，并能被识别。可以对箭头函数使用call()/apply()/bind()，但其this绑定不会受影响。  
```
var sum = (a, b) => a + b;
console.log(typeof sum); //function
console.log(sum instanceof Function); //true

console.log(sum.call(null, 1, 2)); //3
console.log(sum.apply(null, [1, 2])); //3
var boundSum = sum.bind(null, 1, 2);
console.log(boundSum()); //3
```
　　18、尾调用优化：尾调用(tail call)指调用函数的语句时另一个函数的最后语句。  
　　ES5中实现尾调用：一个新的栈帧(stack frame)被创建并推到调用栈上，用于表示该次函数调用。这意味着之前每个栈帧都被保留在内存中，当调用栈太大时会出问题。  
　　ES6中实现尾调用：非严格模式不变。严格模式下力图为特定尾调用减少调用栈的大小。满足以下三个条件时，尾调用优化会清除当前栈帧并再次利用它：尾调用不能引用当前栈帧中的变量（则该函数不能是闭包），进行尾调用的函数在尾调用返回结果后不能做额外操作，尾调用的结果作为当前函数的返回值。  
```
"use strict";
function func1() {
    return func(); //被优化
}
function func2() {
    func(); //未被优化：缺少return
}
function func3() {
    return 1 + func(); //未被优化：在返回后还要执行加法
}
function func4() {
    var result = func(); //未被优化：调用并不在尾部
    return result;
}
function func5() {
    var num = 1,
        func = () => num;
    return func(); //未被优化：此函数是闭包
}
```
　　19、控制尾调用优化：在实践中，尾调用优化在后台进行，所以不必考虑太多，除非要尽力优化一个函数。尾调用优化主要用例是递归函数，而且在其中的优化具有最大效果，尤其是被应用到计算复杂度很高的函数时。  
```
"use strict";
//如果n是一个大数字，则栈大小会增长，可能导致堆栈溢出
function factorial(n) {
    if (n <= 1) {
        return 1;
    } else {
        return n * factorial(n - 1); //未被优化：在返回之后还要执行乘法
    }
}

//p保存着前一次乘法的结果
function factorial(n, p = 1) {
    if (n <= 1) {
        return 1 * p;
    } else {
        let result = n * p;
        return factorial(n - 1, result); //被优化
    }
}
```
　　20、总结。  
　　在特定参数未被传入时，函数的默认参数允许更容易指定需要使用的值。  
　　剩余参数允许将余下的所有参数放入指定数组。  
　　扩展运算符是剩余参数的好伙伴，允许在调用函数时将数组解构为分离的参数。  
　　新增的name属性能帮你在调试与执行方面更容易地识别函数。  
　　ES6正式定义了块级函数的行为，因此在严格模式下它们不再是语法错误。  
　　在ES6中，函数的行为被[[Call]]与[[Construct]]方法所定义，前者对应普通的函数执行，后者对应使用new的调用。new.target元属性也能用于判断函数被调用时是否使用了new。  
　　箭头函数被设计用于替代匿名函数表达式，它拥有更简洁的语法、词法级的this绑定，并且没有arguments对象，此外，不能修改this绑定，因此不能被用作构造器。  
　　尾调用优化允许某些函数的调用被优化，以保持更小的调用栈、使用更少的内存，并防止堆栈溢出。当能进行安全优化时，会由引擎自动应用。  

# 第四章 扩展的对象功能
　　1、ES6注重于提高对象的效用，因为在JS中几乎所有的值都是某种类型的对象。  
　　2、对象类别：JS使用混合术语来描述能在标准中找到的对象，而不是那些由运行环境（如浏览器或Node.js）所添加的，并且ES6规范还明确定义了对象的每种类型。  
　　普通对象：拥有JS对象所有默认的内部行为。  
　　奇异对象：其内部行为在某些方面有别于默认行为。  
　　标准对象：在ES6中被定义的对象，如Array、Date等。标准对象可以是普通的，也可以是奇异的。  
　　内置对象：在脚本开始运行时由JS运行环境提供的对象。所有的标准对象都是内置对象。  
　　3、对象字面量：在之前版本中，对象字面量是“键/值对”的简单集合。。  
　　4、对象字面量语法的扩展-属性初始化器的速记法：当对象的一个属性名称与本地变量名相同时，可以简单书写名称而省略冒号与值。  
```
//ES5
function func(name, age) {
    return {
        name: name,
        age: age
    };
}
//ES6
function func(name, age) {
    return {
        name, //在周边查找同名变量，并将该变量的值赋给对象字面量的同名属性
        age
    };
}
```
　　5、对象字面量语法的扩展-方法简写：方法简写能使用super，非简写的方法不能使用。  
```
//ES5
var person = {
    name: "Epu",
    sayName: function() {
        console.log(this.name);
    }
};
//ES6
var person = {
    name: "Epu",
    sayName() {
        console.log(this.name);
    }
};
```
　　6、对象字面量语法的扩展-计算属性名：对象字面量的方括号表名该属性名需要计算，其结果是一个字符串，这意味着其中可以包含表达式。  
```
//ES6
var n = " name";
var person = {
    ["first" + n]: "Epu",
    ["last" + n]: "E"
};
console.log(person["first name"]); //Epu
console.log(person["last name"]); //E
```
　　7、JS的比较值的缺陷：一般使用相等(==)或全等(===)运算符。使用后者可以避免在比较时发生强制类型转换。但在全等下，+0与-0相等，而它们在JS引擎中有不同的表示；而NaN===NaN会返回false。  
　　8、Object.is()：为弥补上述两个缺陷而添加的方法，与全等只在这两个的比较结果上不同。接受两个参数，并在二者值相等时返回true，此时要求二者类型相同且值相等。  
```
console.log(+0 == -0); //true
console.log(+0 === -0); //true
console.log(Object.is(+0, -0)); //false

console.log(NaN == NaN); //false
console.log(NaN === NaN); //false
console.log(Object.is(NaN, NaN)); //true

console.log(1 == 1); //true
console.log(1 === 1); //true
console.log(Object.is(1, 1)); //true

console.log(1 == "1"); //true
console.log(1 === "1"); //false
console.log(Object.is(1, "1")); //false
```
　　9、混入（Mixin）是在JS中组合对象时最流行的模式。在一次混入中，一个对象会从另一个对象中接收属性与方法。  
```
function mixin(dest, src) {
    for (var key in src) {
        dest[key] = src[key]
    }
}
var person = {name: 'Epu', age: 18}
var obj = {}
mixin(obj, person)
console.log(obj) //{name: 'Epu', age: 18}
```
　　10、Object.assign()：完成minxin()函数的功能。接受一个接收者，任意数量的供应者，返回接收者。接收者会按照供应者在参数中的顺序来依次接收它们的属性，则在接收者中，第二个供应者的属性可能会覆盖第一个供应者的。但该方法并未在接收者上创建访问器属性，即使供应者拥有访问器属性，由于该方法使用赋值运算符，因此供应者的访问器属性会转变成接收者的数据属性。  
```
var receiver = {};
Object.assign(receiver,
    {
        type: "js",
        name: "file.js"
    },
    {
        type:"css"
    }
);
console.log(receiver.type); //css
console.log(receiver.name); //file.js

var receiver = {},
    supplier = {
        get name() {
            return "file.js"
        }
    };
Object.assign(receiver, supplier);
var descriptor = Object.getOwnPropertyDescriptor(receiver, "name");
console.log(descriptor.value); //file.js receiver.name作为数据属性而存在
console.log(descriptor.get); //undefined
```
　　11、重复的对象字面量属性：ES5的严格模式为重复的对象字面量属性引入了一个检查，若找到重复的属性名，就会抛出错误。ES6中移除了该检查，排在后面的属性的值成为该属性的实际值。  
```
"use strict";
var person = {
    name: "Ep",
    name: "Epu" //在ES5严格模式中语法错误，ES6不报错，为属于值
};
```
　　12、自有属性的枚举顺序：ES5没有定义对象属性的枚举顺序，而是留给了JS引擎厂商。ES6严格定义了对象自有属性在被枚举时返回的顺序。这对Object.getOwnPropertyNames()与Reflect.ownKeys如何返回属性造成了影响，还同样影响了Object.assign()处理属性的顺序。  
　　自有属性枚举时基本顺序为：所有的数字类型键，按升序排列；所有的字符串类型键，按被添加到对象的顺序排列；所有的符号类型键，按添加顺序排列。  
```
var obj = {
    b: 1,
    1: 1,
    a: 1,
    0: 1
};
obj.d = 1;
obj[2] = 1;
console.log(Object.getOwnPropertyNames(obj).join("")); //012bad
```
　　13、原型是在JS中进行继承的基础。  
　　14、更强大的原型-修改对象的原型：  
　　一般来说，对象的原型会在通过构造器或Object.create()方法创建该对象时被指定。到ES5为止，JS编程最重要的假定之一就是对象的原型在初始化完成后会保持不变。ES5中使用Object.getPrototypeOf()方法来从任意指定对象中获取其原型，但仍缺少在初始化后更改对象原型的标准方法。  
　　ES6通过添加Object.setPrototypeOf()方法而允许修改任意指定对象的原型。两个参数：需要被修改原型的对象、将会成为前者原型的对象。  
```
let a = {
    func() {
        return "a";
    }
};
let b = {
    func() {
        return "b";
    }
};
//原型为a
let c = Object.create(a);
console.log(c.func()); //a
console.log(Object.getPrototypeOf(c) === a); //true
//将原型设置为b
Object.setPrototypeOf(c, b);
console.log(c.func()); //b
console.log(Object.getPrototypeOf(c) === a); //false
console.log(Object.getPrototypeOf(c) === b); //true
```
　　15、更强大的原型-使用super引用的简单原型访问：super引用的引入让对象原型上的功能调用变得更容易。super是指向当前对象的原型的一个指针，实际上就是Object.getPrototypeOf(this)的值。使用super引用可以调用对象原型上的任何方法，只要这个引用是位于简写的方法之内。当使用多级继承时，super引用就非常强大，因为这种情况下Object.getPrototypeOf()不再适用于所有场景。  
　　下面例子中c上的func()调用了对象上的同名方法。Object.getPrototypeOf()方法确保了能调用正确的原型，并在其返回结果上附加了一个字符串；附加的call(this)能确保正确设置原型方法内部的this值。而在下面的多级继承中，若c使用的是Object.getPrototypeOf()，则会因超出最大调用堆栈大小而报错，this值为d,d原型为c,这样c.func().call()调用导致进程反复进行递归调用直至堆栈错误；若是super.func()，则正常输出为a, hi!，因为super引用并非动态，因而它总是能指向正确的对象，即本例中super.func()总是指向a.func()。  
```
let a = {
    func() {
        return "a";
    }
};
let b = {
    func() {
        return "b";
    }
};
let c = {
    func() {
        //return Object.getPrototypeOf(this).func.call(this) + ", hi!";
        return super.func() + ", hi!";
    }
    //语法错误：引用必须在简写方法之内
    func: function() {
        return super.func() + ", hi!";
    }
};
//原型为a
Object.setPrototypeOf(c, a);
console.log(c.func()); //a, hi!
console.log(Object.getPrototypeOf(c) === a); //true
//将原型设置为b
Object.setPrototypeOf(c, b);
console.log(c.func()); //b, hi!
console.log(Object.getPrototypeOf(c) === b); //true

//多级继承
let d = Object.create(c);
console.log(d.func()); //报错 或 a, hi!
```
　　16、更强大的原型-正式的“方法”定义：方法是一个拥有[[HomeObject]]内部属性的函数，此内部属性指向该方法所属的对象。  
　　func1()被直接赋给了一个对象，它的[[HomeObject]]属性值就是a；func2()函数没有被指定[[HomeObject]]属性，因为它在被创建时并没有赋给一个对象。大多数情况下，这种差异并不重要，但使用super时就不同了。  
　　任何对super的引用都会使用[[HomeObject]]属性来判断要做什么，首先是在[[HomeObject]]上调用Object.getPrototypeOf()来获取对原型的引用；其次，在该原型上查找同名函数；最后，创建this绑定并调用该方法。  
```
let a = {
    //方法
    func() {
        return "a";
    }
};
//不是方法
function func2() {
    return "b";
}
let c = {
    func() {
         return super.func() + ", hi!";
    }
};
//原型为a
Object.setPrototypeOf(c, a);
//c.func()的[[HomeObject]]值是c，c的原型式a，因此super.func()等价于a.func.call(this)
console.log(c.func()); //a, hi!
```
　　17、总结：对象时JS编程的中心。  
　　ES6为对象字面量做的改进：速记法属性定义能够更轻易地将作用域内的变量赋值给对象的同名属性；需计算属性名允许将非字面量的值指定为属性的名称；方法简写使得在对象字面量中定义方法时能省略冒号和function关键字，从而减少输入的字符数；舍弃了对象字面量中重复属性名的检查，则可以在一个对象字面量中书写两个同名属性，而不会抛出错误。  
　　Object.assign()方法使得一次性更改单个对象的多个属性变得更加容易，这在使用混入模式时非常有用。  
　　Object.is()方法对任何值都会执行严格相等比较，当在处理特殊的JS值时，它成为了===的安全替代品。  
　　对象自有属性的枚举顺序在ES6中被明确定义了，在枚举属性时，数字类型的键总是会首先出现，并按升序排列，此后是字符串类型的键，最后是符号类型的键，后两者分别按添加顺序排列。  
　　Object.setPrototypeOf()方法能够在对象已被创建后更改它的原型。  
　　用super关键字来调用对象原型上的方法，所调用的方法会被设置好其内部的this绑定，以自动使用该this值来进行工作。  

# 第五章 解构：更方便的数据访问
　　1、对象与数组的字面量在JS中是最常用的两种表示法。  
　　2、解构（destructuring）：将一个数据结构分解为更小的部分的过程。  
　　3、对象解构：当使用结构来配合var/let/const来声明变量时，必须提供初始化器（即等号右边的值）。  
　　必须使用圆括号包裹解构赋值语句，因为暴露的花括号会被解析为代码块语句，而块语句不允许在赋值操作符（即等号）左侧出现。圆括号标示了里面的花括号并不是块语句，而应该被解释为表达式，从而允许完成赋值操作。  
　　解构赋值表达式的值为表达式右侧（在=之后）的值。也就是说在任何期望有个值的位置都可以使用解构赋值表达式。  
　　当结构赋值表达式的右侧（=后面的表达式）的计算结果为null或undefined时，会抛出错误。因为任何读取null或undefined的企图都会导致“运行时”错误(runtime error)。  
```
let a = {
    type: "t",
    name: "n"
};
let {ty, na} = a;
console.log(ty); //undefined a内没有ty属性
console.log(na); //undefined a内没有na属性
//解构用于变量声明
let {type, name} = a; //既声明本地变量，又读取对象的相应属性值
console.log(type); //t
console.log(name); //n

//解构用于改变值
let type = "ty",
    name = "na";
({type, name} = a);
console.log(type); //t
console.log(name); //n

//解构用于表示传递的参数
let a = {
    type: "t",
    name: "n"
},
    type = "ty",
    name = "na";
function func() {
    console.log(arguments[0]); //{ type: 't', name: 'n' }
}
func({type, name} = a)
```
　　4、对象解构默认值：使用解构赋值语句时，如果所指定的本地变量在对象中没有找到同名属性，则该变量被赋值为undefined，如上面例子ty和na。可以选择性地定义一个默认值，以便在指定属性不存在时使用该值。  
```
let a = {
    type: "t"
};
let {type, name = "n", value} = a; //当a中不存在name属性，就将n赋值给name
console.log(type); //t
console.log(name); //n
console.log(value); //undefined
```
　　5、对象解构赋值时使用不同的名称。  
```
let a = {
    type: "t",
    name: "n"
},
    {type: localType, name: localName, value="v"} = a; //左边是对象内属性，右边是定义变量名
console.log(localType); //t
console.log(localName); //n
console.log(value); //v
```
　　6、嵌套的对象解构：使用类似于对象字面量的语法，可以深入到嵌套的对象结构中去提取想要的数据。  
　　每当有一个冒号在解构模式中出现，就意味着冒号之前的标识符代表需要检查的位置，而冒号右侧则是赋值的目标。当冒号右侧存在花括号时，表示目标被嵌套在对象的更深一层中。  
```
let a = {
    type: "t",
    name: "n",
    loc: {
        start: {
            line: 1,
            colum: 2
        },
        end: {
            line: 3,
            colum: 4
        }
    }
};
let {loc: {start}} = a;
console.log(loc); //error loc is not defined
console.log(start.line); //1
console.log(start.colum); //2

let {loc: {start: sta}} = a;
console.log(sta); //{ line: 1, colum: 2 }
```
　　7、数组解构：解构作用在数组内部的位置上，而不是作用在对象的具名属性上。  
　　在使用var/let/const进行数组解构时，必须提供初始化器。在赋值表达式中使用数组解构，不必将表达式包含在圆括号内。  
　　若等号右侧的计算结果为null或undefined，那么数组解构赋值表达式也会抛出错误。  
```
let arr = ["a", "b", "c"],
    second = "bb";
//解构声明并赋值
let [first, , third] = arr;
//解构赋值
[, second,] = arr;
console.log(first); //a
console.log(second); //b
console.log(third); //c
```
　　8、数组解构赋值用于互换两个变量的值。  
```
//ES5中互换值
let a = 1,
    b = 2,
    temp;
temp = a;
a = b;
b = temp;

let a = 1,
    b = 2;
[a, b] = [b, a];
```
　　9、数组解构默认值：当指定位置的项不存在、或其值为undefined，那么该默认值就会被使用。  
```
let arr = ["a", "b", "c"],
    [first, second = "se",, fourth] = arr;
console.log(second); //b
console.log(fourth); //undefined
```
　　10、嵌套的数组解构。  
```
let arr = ["a", ["b", "c"], "d"],
    [first, [,second],, fourth = "e"] = arr;
console.log(first); //a
console.log(second); //c
console.log(fourth); //e
```
　　11、数组解构的剩余项(rest items)：可以用来克隆数组。剩余项必须是数组解构模式中最后的部分，之后不能再有逗号，否则就是语法错误。  
```
let arr = ["a", "b", "c", "d"],
    [first, ...rest] = arr;
console.log(first); //a
console.log(rest.length); //3
console.log(rest[0]); //b

//克隆数组的方法
let arr = ["a", "b", "c", "d"];
//concat()：合并两个数组。不使用任何参数来调用此方法就会获得原数组的克隆品
let cloned1 = arr.concat();
console.log(cloned1); //[ 'a', 'b', 'c', 'd' ]
//使用剩余项的语法来克隆数组
let [...cloned2] = arr;
console.log(cloned2); //[ 'a', 'b', 'c', 'd' ]
```
　　12、混合解构：对象与数组解构能被用在一起，以创建更复杂的解构表达式。在对象与数组混合而成的结构中，这样做能够准确提取其中想要的信息片段。对于从JSON配置结构中抽取数据来说，这种方法尤其有用，因为它不需要探索整个结构。  
```
let node = {
    type: "Ide",
    name: "foo",
    loc: {
        start: {
            line: 1,
            colum: 2
        },
        end: {
            line: 3,
            colum: 4
        }
    },
    range: ["a", "d"]
};

let {
    loc: {start}, //loc和range只是对应于node对象中属性的位置
    range: [startIndex]
} = node;
console.log(start.line); //1
console.log(startIndex); //a
```
　　13、参数解构：函数接收大量可选参数时。参数解构拥有上面所有的其他解构方式的能力。可以在其中使用默认参数、混合解构，或使用与属性不同的变量名。默认情况下调用函数时未给参数解构传值会抛出错误。因此最好的方式是提供一个空对象作为其默认值。  
```
//ES5函数接收大量可选参数的方法：options
//这种方法无法仅通过查看函数定义就判断出函数所期望的输入，必须阅读函数体的代码
function func(a, b, options) {
    options = options || {};
    let c = options.c;
        d = options.d;
        e = options.e;
}
//ES6函数接收大量可选参数的方法：参数解构
//默认情况下调用函数时未给参数解构传值会抛出错误
function func(a, b, {c, d, e}) {
    //coding
}
//提供空对象作为默认值，防止上面错误
function func(a, b, {c, d, e} = {}) {
    //coding
}
//为参数解构提供可解构的默认值:避免检查指定属性是否已被传入，以便在未传入时使用正确的值
function func(a, b,
    {
        c = false,
        d = "/",
        e = new Date(Date.now() + 360000000)
    } = {}
) {
    //coding
}

func("aaa", "bbb", {
    c: "ccc",
    d: "ddd"
});
func("aaa", "bbb");
```
　　14、总结：  
　　对象解构模式允许从对象中进行提取，而数组模式则能用于数组。  
　　对象与数组解构都能在属性或项未定义时为其提供默认值；在赋值表达式右侧的值为null或undefined时，两种模式都会抛出错误。  
　　使用var/let/const的解构声明来创建变量，就必须提供初始化器。解构赋值能替代其他赋值，并且允许把值解构到对象属性或已存在的变量上。  
　　参数解构使用解构语法作为函数的参数，让“选项”(options)对象更加透明。实际感兴趣的数据可以与具名参数一并列出。解构的参数可以是对象模式、数组模式或混合模式，并且能使用它们的所有特性。  

# 第六章 符号与符号属性
　　1、JS已有的基本类型：字符串、数值、布尔类型、null、undefined。ES6引入了一种新的基本类型：符号(Symbol)-非字符串类型的属性名。  
　　2、创建符号值：符号没有字面量形式。可以使用全局Symbol函数创建一个符号值。由于符号是基本类型的值，因此可以使用typeof运算符来判断一个变量是否为符号。  
```
//创建符号类型的a变量，并将之作为对象b的一个属性
//每次访问该属性都要使用这个符号值
let a = Symbol(),
    b = {};
b[a] = "aaa";
console.log(b[a]); //aaa

//判断一个变量是否为符号
console.log(typeof a); //symbol
```
　　3、符号值是基本类型的值，因此调用new Symbol()会抛出错误；可以通过new Object(yourSymbol)来创建一个符号实例，但尚不清楚这能有什么作用。  
```
//创建符号类型的a变量，并将之作为对象b的一个属性
//每次访问该属性都要使用这个符号值
let a = Symbol(),
    b = {};
b[a] = "aaa";
console.log(b[a]); //aaa
```
　　4、symbol函数可以接受一个额外的参数用于描述符号值，该描述并不能用来访问对应属性，但能用于调试。  
```
let a = Symbol("a a"),
    b = {};
b[a] = "aaa";
console.log("a a" in b); //false
console.log(b[a]); //aaa
console.log(a); //Symbol(a a)
```
　　5、使用符号值：可以在任意能使用“需计算属性名”的场合使用符号。上面的例子展示了符号的方括号用法，在对象的“需计算字面量属性名”中也可以使用符号，还可以在Object.defineProperty()或Object.defineProperties()中调用它。  
```
let firstName = Symbol("first name");

//使用一个需计算字面量属性
//该属性使用getOwnPropertyDescriptor查看时显示为可枚举(enumerable:true)
//但无法用for-in循环遍历，也不会显示在Object.keys()的结果中
let person = {
    [firstName]: "Epu"
};
//让该属性变为只读
Object.defineProperty(person, firstName, {writable: false});

//创建只读的符号类型属性lastName
//使用“需计算字面量属性”方式将其作为第二个调用参数的一部分
let lastName = Symbol("last name");
Object.defineProperties(person, {
    [lastName]: {
        value: "E",
        writable: false
    }
});

console.log(person[firstName]); //Epu
console.log(person[lastName]); //E
```
　　6、共享符号值：Symbol.for()。接受单个字符串类型的参数，作为目标符号值的标识符，同时此参数也会成为该符号的描述信息。使用Symbol.keyFor()方法在全局符号注册表中根据符号值检索出对应的键值。全局符号注册表类似于全局作用域，是一个共享环境，这意味着应当假设某些值是否已存在于其中；在使用第三方组件时，为符号的键值使用命名空间能够减少命名冲突的可能性。  
　　下面例子中，使用Symbol.for()时，它会先搜索全局符号注册表，看是否存在键值为“uid”的符号值，若是，则返回新符号值，若否，则创建新符号值并将该键值记录到全局符号注册表中，然后返回这个新的符号值。  
```
//调用Symbol.for()创建符号值
let uid = Symbol.for("uid"),
    object = {
        [uid]: "123"
    };
console.log(uid); //Symbol(uid)
console.log(object[uid]); //123

//调用Symbol.for()从全局符号注册表中检索“uid”
let uid2 = Symbol.for("uid");
console.log(uid2); //Symbol(uid)
console.log(object[uid]); //123
console.log(uid === uid2); //true

//Symbol.keyFor()检索对应键值
let uid = Symbol.for("uid");
console.log(uid); //Symbol(uid)
console.log(Symbol.keyFor(uid)); //uid

let uid2 = Symbol.for("uid");
console.log(uid2); //Symbol(uid)
console.log(Symbol.keyFor(uid2)); //uid

let uid3 = Symbol("uid");
console.log(uid3); //Symbol(uid)
console.log(Symbol.keyFor(uid3)); //undefined
```
　　7、符号值的转换：符号类型在进行转换时非常不灵活，因为类型缺乏与符号值的合理等价，尤其是符号值无法被转换为字符串值或数值。上面例子中使用console.log()来展示符号值的输出实际上是自动调用了符号的String()方法来产生输出，String()方法调用了toString()来获取符号的字符串描述信息，但若直接将符号转换为字符串，则会引发错误。  
```
let uid = Symbol.for("uid");

console.log(uid); //Symbol(uid)
console.log(String(uid)); //Symbol(uid)
console.log(uid.toString()); //Symbol(uid)

//符号不能转换为字符串或数值
console.log(uid + ""); //error: Cannot convert a Symbol value to a string
console.log(uid / 1); //error: Cannot convert a Symbol value to a number
//所有符号值在逻辑运算中被认为等价于true
console.log(uid && true); //true
```
　　8、检索符号属性：Object.getOwnPropertySymbols()方法检索对象的符号类型属性，返回一个数组，其中包含了对象自有属性名中的符号值。  
　　所有对象初始情况下都不包含任何自有符号类型属性，但对象可以从它们的原型上继承符号类型属性。  
　　Object.keys()和Object.getOwnPropertyNames()方法可以检索对象的所有属性名称，前者返回所有可枚举属性名称，后者返回所有属性名称而无视其是否可枚举。为了保持他们的功能不发生变化，因而不能返回符号类型的属性。  
```
let uid = Symbol.for("uid");
    object = {
        [uid]: "123"
    },
    symbols = Object.getOwnPropertySymbols(object);
console.log(symbols.length); //1
console.log(symbols[0]); //Symbol(uid)
console.log(object[symbols[0]]); //123
```
　　9、使用知名符号暴露内部方法：“知名符号”代表JS中一些公共行为，这些公共行为此前被认为只能是内部操作。每一个知名符号都对应全局Symbol对象的一个属性。  
　　Symbol.hasInstance：供instanceof运算符使用的一个方法，用于判断对象继承关系。  
　　Symbol.isConcatSpreadable：一个布尔类型值，在集合对象作为参数传递给Array.prototype.concat()方法时，指示是否要将该集合的元素扁平化。  
　　Symbol.iterator：返回迭代器的一个方法。  
　　Symbol.match：供String.prototype.match()函数使用的一个方法，用于比较字符串。  
　　Symbol.replace：供String.prototype.replace()函数使用的一个方法，用于替换子字符串。  
　　Symbol.search：供String.prototype.search()函数使用的一个方法，用于定位子字符串。  
　　Symbol.species：用于产生派生对象的构造器。  
　　Symbol.split：供String.prototype.split()函数使用的一个方法，用于分割字符串。  
　　Symbol.toPrimitive：返回对象所对应的基本类型值的一个方法。  
　　Symbol.toStringTag：供String.prototype.toString()函数使用的一个方法，用于创建对象的描述信息。  
　　Symbol.unscopables：一个对象，该对象的属性指示了哪些属性名不允许被包含在with语句中。  
　　重写知名符号所定义的方法，会把一个普通对象改变成奇异对象，因为它改变了一个默认的内部行为。这并不会对代码造成实际影响，它只是改变了规范所描述的对象特征。  
　　10、Symbol.hasInstance属性：每个函数都具有一个Symbol.hasInstance方法，用于判断指定对象是否为本函数的一个实例。这个方法定义在Function.prototype上，因此所有函数都继承了面对instanceof运算符时的默认行为。Symbol.hasInstance属性自身是不可写入、不可配置、不可枚举的，从而保证它不会被错误地重写。  
　　Symbol.hasInstance方法只接受单个参数，即需要检测的值。如果该值是本函数的一个实例，则返回true。  
```
let arr = [];
//这两句代码等价
console.log(arr instanceof Array); //true
console.log(Array[Symbol.hasInstance](arr)); //true

//任何对象都不会被判断为一个函数的实例
//硬编码方式让函数的Symbol.hasInstance方法始终返回false
function MyObject() {
    //...
}
Object.defineProperty(MyObject, Symbol.hasInstance, {
    value: function(v) {
        return false;
    }
});
let obj = new MyObject();
console.log(obj instanceof MyObject); //false

//基于各种条件来决定一个值是否应当被判断为某个类的实例
function SpecialNumber() {
    //...
}
Object.defineProperty(SpecialNumber, Symbol.hasInstance, {
    value: function(v) {
        //只要目标对象在1到100内就返回true
        return (v instanceof Number) && (v >= 1 && v <=100);
    }
});
let zero = new Number(0),
    two = new Number(2);
console.log(zero instanceof SpecialNumber); //false
console.log(two instanceof SpecialNumber); //true 满足判断条件，即使two与SpecialNumber之间不存在直接的定义关联
```
　　11、Symbol.isConcatSpreadable：concat()方法用于将两个数组连接到一起。Symbol.isConcatSpreadable是一个布尔类型的属性。它表示目标对象拥有长度属性与数值类型的键、并且数值类型键所对应的属性值在参与concat()调用时需要被分离为个体。默认情况下，它并不会作为任意常规对象的属性。它只出现在特定类型的对象上，用来标示该对象在作为concat()参数时应当如何工作，从而有效改变对象的默认行为。可以用它来定义任意类型的对象，让该对象在参与concat()调用时能够表现得像数组一样。  
```
//Symbol.isConcatSpreadable设置为true，对象添加到数组时被分离
let collection = {
    0: "hello",
    1: "world",
    length: 2,
    [Symbol.isConcatSpreadable]: true
};
let messages = ["Hi"].concat(collection);
console.log(messages.length); //3
console.log(messages); //[ 'Hi', 'hello', 'world' ]

//Symbol.isConcatSpreadable设置为false，避免对象被分离
let collection2 = {
    0: "hello",
    1: "world",
    length: 2,
    [Symbol.isConcatSpreadable]: false
};
let messages2 = ["Hi"].concat(collection2);
console.log(messages2.length); //2
console.log(messages2); //['Hi', { '0': 'hello', '1': 'world', length: 2, [Symbol(Symbol.isConcatSpreadable)]: false }]
```
　　12、Symbol.match、Symbol.replace、Symbol.search、Symbol.split：  
　　match(regex)：判断指定字符串是否与一个正则表达式相匹配；  
　　replace(regex, replacement)：对正则表达式的匹配结果进行替换；  
　　search(regex)：在字符串内对正则表达式的匹配结果进行定位；  
　　split(regex)：使用正则表达式将字符串分割为数组。  
　　在ES5及之前，这些与正则表达式交互的方法的实现细节是对开发者隐藏的，使得开发者无法将自定义对象模拟成正则表达式（并将它们传递给字符串的这些方法）。ES6定义了四个符号以及对应的方法，将原生行为外包到内置的RegExp对象上。  
　　这4个符号表示可以将正则表达式作为字符串对应方法的第一个参数传入，Symbol.match对应match()，Symbol.replace对应replace()，Symbol.search对应search()，Symbol.split对应split()。这些符号属性被定义在RegExp.prototype上作为默认实现，以供对应的字符串方法使用。  
　　Symbol.match：接受一个字符串参数，返回一个包含匹配结果的数组；若匹配失败，返回null；  
　　Symbol.replace：接受一个字符串参数与一个替换用的字符串，返回替换后的结果字符串；  
　　Symbol.search：接受一个字符串参数，返回匹配结果的数值索引；匹配失败返回-1；  
　　Symbol.split：接受一个字符串参数，返回一个用匹配值分割而成的字符串数组。  
　　在对象上定义这些属性，允许创建能够进行模式匹配的对象，而无需使用正则表达式，并且允许在任何需要正则表达式的方法中使用该对象。  
　　13、Symbol.toPrimitive：JS经常在使用特定运算符(如==)的时候视图进行隐式转换，以便将对象转换为基本类型值。ES6通过Symbol.toPrimitive方法将到底转换为什么基本类型值暴露出来以便让对应方法可以被修改。  
　　Symbol.toPrimitive方法被定义在所有常规类型的原型上，规定了在对象被转换为基本类型值的时候会发生什么。当需要转换时，Symbol.toPrimitive会被调用，并按规范传入一个提示性的字符串参数。该参数有3种可能：当参数值为"number"时，Symbol.toPrimitive应当返回一个数值；当参数值为"string"时，应当返回一个字符串；当参数值为"default"时，对返回值类型没有特别要求。  
　　对于大部分常规对象，“数值模式”依次会有下述行为：  
　　1.调用valueOf()方法，如果方法返回值是一个基本类型值，那么返回它；  
　　2.否则，调用toString()方法，如果方法返回值是一个基本类型值，那么返回它；  
　　3.否则，抛出一个错误。  
　　对于大部分常规对象，“字符串模式”依次会有下述行为：  
　　1.调用toString()方法，如果方法返回值是一个基本类型值，那么返回它；  
　　2.否则，调用valueOf()方法，如果方法返回值是一个基本类型值，那么返回它；  
　　3.否则，抛出一个错误。  
　　在多数情况下，常规对象的默认模式都等价于数值模式（只有Date类型例外，它默认使用字符串模式）。通过定义Symbol.toPrimitive方法，可以重写这些默认的转换行为。  
　　“默认模式”只在使用==运算符、+运算符、或者传递单一参数给Date构造器的时候被使用，而大部分运算符都使用字符串模式或是数值模式。  
```
function Temperature(degrees) {
    this.degrees = degrees;
}
//使用Symbol.toPrimitive属性并将一个函数赋值给它，重写默认的转换行为
Temperature.prototype[Symbol.toPrimitive] = function(hint) {
    switch (hint) {
        case "string": //字符串模式: 返回的值附带Unicode温度符号
            return this.degrees + "\u00b0";
        case "number": //数值模式: 返回温度数值
            return this.degrees;
        case "default": //默认模式: 返回的值附带字符串"degrees"
            return this.degrees + " degrees";
    }
};
let freezing = new Temperature(32);
console.log(freezing + "!"); //32 degrees! +运算符使用"default"触发默认模式
console.log(freezing / 2); //16 /运算符使用"number"触发了数值模式
console.log(String(freezing)); //32° String()函数使用了"string"触发了字符串模式
```
　　14、Symbol.toStringTag：  
　　JS最有趣的课题之一是在多个不同的全局执行环境中使用，这种情况会在浏览器页面包含内联帧(iframe)的时候出现，此时页面与内联帧均拥有各自的全局执行环境。大多数情况下使用一些轻量级的转换操作就可以在不同的运行环境间传递数据。然而当想要识别目标对象到底是什么类型的时候，此时该对象已经在环境之间经历了传递。该问题的典型例子是从内联帧向容器页面传递数组，或者反过来。  
　　内联帧与包含它的容器页面分别拥有一个不同的“域”，以作为JS的运行环境，每个“域”都拥有各自的全局作用域以及各自的全局对象拷贝。无论哪个“域”创建的数组都是正规的数组，但当它跨域进行传递时，使用instanceof Array进行检测却会得到false的结果，因为该数组是由另外一个“域”的数组构造器创建的，有别于当前“域”的数组构造器。面对这个问题，开发者迅速找到了识别数组的一个办法，他们发现通过调用常规的toString()方法，就会得到一个可预期的字符串结果。因此，很多JS库都包含了如下函数：  
```
//在任何浏览器中都能准确识别数组
function isArray(value) {
    return Object.prototype.toString.call(value) === "[object Array]";
}
console.log(isArray([])); //true
```
　　在上面函数中，在数组对象上调用toString()方法没什么用，因为它会返回由数组元素拼接成的字符串；然而若在Object.prototype上调用toString()方法，却能达到目的：返回值会包含名为[[Class]]的内部定义名称。开发者可以在对象上使用这个方法，以获知JS引擎将该对象判断为什么类型。  
　　基于这种行为的不变性，可以用其来区别原生对象与开发者自建对象，其中最重要的范例就是ES5的JSON对象。在浏览器开始实现JSON全局对象之后，区分全局JSON对象是JS运行环境自带的、还是由库文件引入的，就变得非常必要：  
```
//区分全局JSON对象是JS运行环境自带的，还是由库文件引入的
function supportsNativeJSON() {
    return typeof JSON !== "undefined" &&
        Object.prototype.toString.call(JSON) === "[object JSON]";
}
```
　　Object.prototype的特性允许开发者跨越内联帧边界去识别数组，而使用相同方式可以辨别JSON对象是否为原生的。非原生JSON对象会返回[object Object]，而原生JSON对象会返回[object JSON]。这类方法也成为了识别原生对象的事实标准。  
　　ES6通过Symbol.toString重定义了相关行为，该符号代表了所有对象的一个属性，定义了Object.prototype.toString.call()被调用时应当返回什么值。  
```
let arr = [];
console.log(Object.prototype.toString.call(arr)); //[object Array]

let obj = {};
console.log(Object.prototype.toString.call(obj)); //[object Object]


function Person(name) {
    this.name = name;
}
console.log(Object.prototype.toString.call(Person)); //[object Function]

//在自设对象上定义Symbol.toStringTag的值
Person.prototype[Symbol.toStringTag] = "Person";
let me = new Person("Epu");

//由于Person的原型继承了Object.prototype.toString()方法
//Symbol.toStringTag的返回值在调用me.toString()时也会被使用
console.log(me.toString()); //[object Person]
console.log(Object.prototype.toString.call(me)); //[object Person]

//在对象上定义自己的toString()方法，让它有不同的返回值
//而不影响Object.prototype.toString.call()方法
Person.prototype.toString = function() {
    return this.name;
}
console.log(me.toString()); //Epu
console.log(Object.prototype.toString.call(me)); //[object Person]

Person.prototype[Symbol.toStringTag] = "Array";
console.log(Object.prototype.toString.call(me)); //[object Array]

Array.prototype[Symbol.toStringTag] = "Person";
console.log(Object.prototype.toString.call(arr)); //[object Person]
```
　　除非进行了特殊指定，否则所有对象都会从Object.prototype继承Symbol.toStringTag属性，其默认的属性值是字符串"Object"。而从上面代码的倒数第二组两句可以明确Object.prototype.toString()不再是用于识别对象类型的可靠方法。从上面代码的最后一组语句可以知道它也可以改变原生对象的字符串标签。  
　　15、Symbol.unscopables：  
　　with语句时JS语言中最有争议的部分之一。它原本被设计用于减少重复代码的输入，但由于它让代码变得更难理解、有负面性能影响、易出错，因此遭受到了全面批评。最终，with语句再严格模式下被禁用了，而此限制同样影响了类与模块，因为它们无需指定就会自动工作在严格模式下。  
```
let values = [1, 2, 3],
    colors = ["red", "green", "blue"],
    color = "black";
with(colors) {
    push(color);
    push(...values);
}
console.log(colors); //[ 'red', 'green', 'blue', 'black', 1, 2, 3 ]
```
　　在ES6中，为数组添加了一个values方法，这意味着在ES6的环境中，with语句内部的values并不会指向局部变量values，而是会指向数组的values方法，从而会破坏代码的意图。这就是Symbol.unscopables符号出现的理由。  
　　Symbol.unscopables符号在Array.prototype上使用，以指定哪些属性不允许在with语句内被绑定。Symbol.unscopables属性是一个对象，当提供该属性时，它的键就是用于忽略with语句绑定的标识符，键值为true代表屏蔽绑定。  
```
//Symbol.unscopables属性在ES6中的默认值
Array.prototype[Symbol.unscopables] = Object.assign(Object.create(null), {
    copyWithin: true,
    entries: true,
    fill: true,
    find: true,
    findIndex: true,
    keys: true,
    values: true
});
cons
```
　　Symbol.unscopables对象使用Object.create(null)创建，因此没有原型，并包含了ES6数组所有的新方法。在with语句内并不会对这些方法进行绑定，因此旧代码可以继续工作而不会出现问题。  
　　一般来说，不需要在自定义的对象上设置Symbol.unscopables属性，除非使用了with语句并修改了代码库中已有的对象。  
　　16、总结：  
　　符号是JS新引入的基本类型值，它用于创建不可枚举的属性，并且这些属性在不引用符号的情况下是无法访问的。  
　　虽然符号类型的属性不是真正的私有属性，但它们难以被无意修改，因此在需要提供保护以防止开发者改动的场合中，它们非常合适。  
　　为符号提供描述信息可以更容易地辨识它们的值。全局符号注册表允许使用相同的描述信息，以便在不同的代码段中共享符号值，这样相同的符号值就可以在不同位置用于相同目的。  
　　Object.keys()或Object.getOwnPropertyNames()不会返回符号值，因此ES6新增了一个Object.getOwnPropertySymbols()方法，允许检索符号类型的对象属性。而依然可以使用Object.defineProperty()与Object.defineProperties()方法对符号类型的属性进行修改。  
　　“知名符号”使用了全局符号常量为常规对象定义了一些功能，而这些功能原先仅限于内部使用。这些符号按规范使用Symbol.的前缀，允许开发者通过多种方式去修改常规对象的行为。  

# 第七章 Set与Map
　　1、Set是不包含重复值的列表，一般只在Set中检查某个值的存在；Map是键与相对应的值的集合，Map中的每个项都存储了两块数据，通过指定所需读取的键即可检索对应的值，Map常被用作缓存，存储数据以便此后快速检索。  
　　2、ES5中的Set与Map：使用对象属性来模拟，如下面的代码，在代码中，set变量时一个原型为null的对象，确保在此对象上没有继承属性。使用对象的 属性作为需要检查的唯一值在ES5中是很常见的方法。当一个属性被添加到set对象时，它的值也被设为true，因此条件判断语句就可以简单地判断出该值是否存在。  
```
let set = Object.create(null);
set.foo = true;
//检查属性的存在性
if(set.foo) {
    //coding
}
```
　　使用对象模拟Set与模拟Map之间唯一真正的区别是所存储的值。下面代码将对象作为Map使用：  
```
let map = Object.create(null);
map.foo = "bar";
//提取一个值
let value = map.foo;
console.log(value); //bar
```
　　3、ES5中模拟存在的问题：一旦接触到对象属性的局限性，这种方式就会遇到更多麻烦。例如，由于对象属性的类型必须为字符串，就必须保证任意两个键不能被转换成相同的字符串。  
　　在下面的例子中，map[5]与mpa["5"]实际上引用了同一个属性，如果想将数值与字符串都作为键来使用，就会引起问题。而在使用对象作为键上，map[key1]与map[key2]也引用了同一个值，由于对象的属性只能是字符串，key1与key2对象就都被转换为字符串；又因为对象默认的字符串类型表达形式是"[object object]"，key1与key2就被转换为了同一个字符串。  
　　将对象转换为默认的字符串表现形式，使得对象很难被当做Map的键来使用，此问题同样存在于将对象作为Set来使用的尝试上。  
```
let map = Object.create(null),
    key1 = {},
    key2 = {};
map[key1] = "foo1";
map[5] = "foo2"
console.log(map[key2]); //foo1
console.log(map["5"]); //foo2
```
　　当键的值为假值时，Map也遇到了自身的特殊问题。在需要布尔值的位置，任何假值都会被自动转换为false。  
```
let map = Object.create(null);
map.count = 1;
//是想检查"count"属性的存在性，还是想检查非零值？
//count为1是为真，if内代码被执行
//count值为0或属性不存在，if内代码不会被执行
if (map.count) {
    //...
}
```
　　4、ES6中的Set：无重复值的有序列表。Set允许对它包含的数据进行快速访问，从而增加了一个追踪离散值的更有效方式。  
　　5、创建Set并添加项目：Set使用new Set()来创建，调用add()方法就能向Set中添加项目，size属性可以查看包含的项的个数。Set不会使用强制类型来判断值是否重复，而对于重复的项，它在内部会使用Object.is()方法来判断两个值是否相等，唯一的例外是+0与-0在Set中被判断为是相等的。  
　　Set构造器实际上可以接收任意可迭代对象作为参数，Map同样。Set构造器会使用迭代器来提取参数中的值。  
　　可以使用has()方法来测试某个值是否存在于Set中；使用delete()方法来移除单个值；调用clear()方法来将所有值从Set中移除。  
```
let set = new Set();
set.add(5);
set.add("5");
console.log(set.size); //2
set.add("5"); //重复，该调用被忽略
console.log(set.size); //2

//对象在Set中不会被转换为字符串
//所以在Set内部被认为是不同的项
let key1 = {},
    key2 = {};
set.add(key1);
set.add(key2);
console.log(set.size); //4
//被转换成字符串后都会等于"[object Object]"
let str1 = key1.toString(),
    str2 = key2.toString();
set.add(str1);
set.add(str2);
console.log(set.size); //5

let set1 = new Set([1, 2, 3, 4, 4, 4]);
console.log(set1.size); //4 重复的4被忽略了

//判断值是否存在
console.log(set1.has(4)); //true
console.log(set1.has(5)); //false

//删除单个值
set1.delete(4);
console.log(set1.size); //3
console.log(set1); //Set { 1, 2, 3 }
set1.delete(5); //5不存在，但也不报错
console.log(set1.size); //3
console.log(set1); //Set { 1, 2, 3 }

//清空Set
set1.clear();
console.log(set1.size); //0
console.log(set1); //Set {}
```
　　6、Set上的forEach()方法：参数：Set中下个位置的值、与第一个参数相同的值、目标Set自身。虽然Set能非常好地追踪值，并且forEach()可以按顺序处理每一项，但却无法像数组那样用索引来直接访问某个值。如果想要这么做，最好的选择是将Set转换为数组。  
```
let set = new Set([1, 2]);
//key与value总是相同的，ownerSet也始终等于set。
set.forEach(function(value, key, ownerSet) {
    console.log(key + " " + value); //1 1    2 2
    console.log(ownerSet === set); //true    true
});

//在回调函数中使用this，可以将其作为第二个参数
let processor = {
    output(value) {
        console.log(value);
    },
    process(dataSet) {
        dataSet.forEach(function(value) {
            this.output(value);
        }, this);
    }
};
processor.process(set); //1     2

//使用箭头函数而无需传入第二个参数
//箭头函数读取了包含它的process()函数的this值
let processor = {
    output(value) {
        console.log(value);
    },
    process(dataSet) {
        dataSet.forEach((value) => this.output(value));
    }
};
processor.process(set); //1     2
```
　　7、将Set转换为数组：将扩展运算符用于可迭代对象，如Set，将之转换为数组。  
```
//使用扩展运算符将Set转换为数组
let set = new Set([1, 2, 3, 3, 3, 4, 5]),
    array = [...set];

console.log(array); //[ 1, 2, 3, 4, 5 ]
console.log(set); //Set { 1, 2, 3, 4, 5 }

//当已存在一个数组，使用Set创建一个无重复值的新数组
function eliminateDuplicates(items) {
    return [...new Set(items)];
}
let numbers = [1, 2, 3, 3, 3, 4, 5],
    noDuplicates = eliminateDuplicates(numbers);
console.log(noDuplicates); //[ 1, 2, 3, 4, 5 ]
```
　　8、Weak Set：由于Set类型存储对象引用的方式，它也可以被称为Strong Set。对象存储在Set的一个实例中时，实际上相当于把对象存储在变量中。只要对于Set实例的引用仍然存在，所存储的对象就无法被垃圾回收机制回收，从而无法释放内存。如下：  
```
let set = new Set(),
    key = {},
    key2 = {};
set.add(key);
set.add(key2);
console.log(set.has(key)); //true
console.log(set.has(key2)) //true

key = null; //取消原始引用
console.log(set.has(key)); //false
console.log(set.has(key2)); //true

key = [...set][0]; //重新获得原始引用
console.log(key); //{}
```
　　ES6包含了Weak Set，该类型只允许存储对象弱引用，而不能存储基本类型的值。对象的弱引用在它自己成为该对象的唯一引用时，不会阻止垃圾回收。  
　　9、创建Weak Set：使用WeakSet构造器创建，包含add()方法、has()方法、delete()方法。但WeakSet构造器不接受基本类型的值，而Set可以。  
```
let set = new WeakSet(),
    key = {};
set.add(key);
console.log(set.has(key)); //true
set.delete(key);
console.log(set.has(key)); //false

let key1 = {},
    key2 = {},
    set2 = new WeakSet([key1, key2]);
console.log(set2.has(key1)); //true
console.log(set2.has(key2)); //true

set2.add(2); //error Invalid value used in weak set
```
　　10、Weak Set与正规Set之间最大的区别是对象的弱引用。  
```
let set = new WeakSet(),
    key = {},
    key2 = {};
set.add(key);
set.add(key2);
console.log(set.has(key)); //true
console.log(set.has(key2)) //true

key = null; //取消原始引用
console.log(set.has(key)); //false
console.log(set.has(key2)); //true

key = [...set][0]; //重新获得原始引用 error set is not iterable
console.log(key);
```
　　其他的差异：  
　　1.对于WeakSet的实例，若调用add()方法时传入了非对象的参数，就会抛出错误（has()或delete()则会在传入了非对象的参数时返回false）；  
　　2.Weak Set不可迭代，因此不能被用在for-of循环中；  
　　3.Weak Set无法暴露出任何迭代器（例如keys()与values()方法），因此没有任何编程手段可用于判断Weak Set的内容；  
　　4.Weak Set没有forEach()方法；  
　　5.Weak Set没有size属性。  
　　Weak Set看起来功能有限，而这对于正确管理内存是必要的。一般来说，若只想追踪对象的引用，应当使用Weak Set而不是正规Set。  
　　11、ES6的Map：Set提供了处理值列表的新方式，但如果需要给这些值添加额外信息，就需要使用Map类型。ES6的Map类型是键值对的有序列表，而键和值都可以是任意类型。键的比较使用是Object.is()，因此可以将5与"5"同时作为键，因为它们类型不同。这与使用对象属性作为键的方式（用对象模拟Map）截然不同，因为对象的属性会被强制转换为字符串。  
　　可以调用set()方法并给它传递一个键与一个关联的值，来给Map添加项；此后使用键名来调用get()方法便能提取对应的值。对于不存在与Map中的键返回undefined。它还可以将对象作为键，这也是从前使用对象来创建Map的变体方法所无法做到的。  
```
let map = new Map(),
    key1 = {},
    key2 = {name: "Epu"};
map.set("title", "t");
map.set("year", 2018);
map.set(key1, 5);
map.set(key2, "n");
console.log(map.get("title")); //t
console.log(map.get("year")); //2018
console.log(map.get("name")); //undefined
console.log(map.get(key1)); //5
console.log(map.get(key2)); //n
```
　　12、Map的方法：Map与Set共享了几个方法，允许使用相似的方式来与Map及Set进行交互。都存在的方法：has(key)、delete(key)、clear()；都存在的属性：size。  
```
let map = new Map();
map.set("name", "Epu");
map.set("age", 18);

console.log(map); //Map { 'name' => 'Epu', 'age' => 18 }
console.log(map.size); //2

console.log(map.has("name")); //true
console.log(map.get("name")); //Epu

map.delete("name");
console.log(map); //Map { 'age' => 18 }
console.log(map.size); //1
console.log(map.has("name")); //false
console.log(map.get("name")); //undefined

map.clear();
console.log(map); //Map {}
console.log(map.size); //0
console.log(map.has("name")); //false
console.log(map.get("name")); //undefined
console.log(map.has("age")); //false
console.log(map.get("age")); //undefined
```
　　13、Map的初始化：将键和值分别作为数组的项放入数组中，再将这个数组放入另一个数组中，将这个数组传递给Map构造器。虽然这样的数组嵌套看起来很怪，但这对于准确表示键来说是必要的：因为键允许是任意数据类型，将键存储在数组中，是确保它们在被添加到Map之前不会被强制转换为其它类型的唯一方法。  
```
let map = new Map([["name", "Epu"], ["age", 18]]);
console.log(map); //Map { 'name' => 'Epu', 'age' => 18 }
```
　　14、Map上的forEach方法：参数：Map中下个位置的值、该值所对应的键、目标Map自身。  
```
let map = new Map([["name", "Epu"], ["age", 18]]);
map.forEach(function(value, key, ownerMap) {
    console.log(key + " " + value); //name Epu      age 18
    console.log(ownerMap === map); //true      true
});

//在回调函数中使用this，可以将其作为第二个参数
let processor = {
    output(value) {
        console.log(value);
    },
    process(dataSet) {
        dataSet.forEach(function(value) {
            this.output(value);
        }, this);
    }
};
processor.process(map); //Epu     18

//使用箭头函数而无需传入第二个参数
//箭头函数读取了包含它的process()函数的this值
let processor = {
    output(value) {
        console.log(value);
    },
    process(dataSet) {
        dataSet.forEach(value => this.output(value));
    }
};
processor.process(map); //Epu     18
```
　　15、Weak Map：所引用的方式。在Weak Map中，所有的键都必须是对象（尝试使用非对象的键会抛出错误），而且这些对象都是弱引用，不会干扰垃圾回收。当Weak Map中的键在Weak Map之外不存在引用时，该键值会被移除。  
　　Weak Map的最佳用武之地就是在浏览器中创建一个关联到特定DOM元素的对象。例如，某些用在网页上的JS库会维护一个自定义对象，用于引用该库所使用的每一个DOM元素，并且其映射关系会存储在内部的对象缓存中。但是如果DOM元素已经不存在网页中了，库元素需要移除此元素的关联对象，否则就是对DOM的无效引用，从而造成内存泄漏。而使用Weak Map来追踪DOM元素，依然允许将自定义对象关联到每个DOM元素，而此对象所关联的DOM元素不存在时，它就会在Weak Map中被自动销毁。在Weak Map中，键才是弱引用，而值不是。  
　　16、使用Week Map：ES6中的WeakMap类型是键值对的无序列表，其中键必须是非空的对象，值则允许是任意类型。但类似于Weak Set，Weak Map也没有size属性，因此没有任何办法可以确认它是否为空。  
```
let map = new WeakMap(),
    element = document.querySelector(".element");
map.set(element, "Original");
let value = map.get(element);
console.log(value); //Original
//移除元素
element.parentNode.removeChild(element);
//将引用它的变量设置为null后，对应的数据也会在Weak Map中被移除
element = null;
```
　　17、Weak Map的初始化：将一个由数组构成的数组传递给WeakMap构造器。  
```
let key1 = {},
    key2 = {},
    map = new WeakMap([[key1, "Epu"], [key2, 18]]);
console.log(map.has(key1)); //true
console.log(map.get(key1)); //Epu
console.log(map.has(key2)); //true
console.log(map.get(key2)); //18
```
　　18、Weak Map的方法：它只有两个附加方法能用来与键值对交互：has()和delete()方法。clear()方法不存在，这是因为没有必要对键进行枚举，并且枚举Weak Map也是不可能的，这与Weak Set相同。  
　　19、对象的私有数据：Weak Map的另一个实际应用是在对象实例中存储私有数据。在ES6中对象的所有属性都是公开的，因此若想让数据对于对象自身可访问、而在其他条件下不可访问，那么久需要使用一些方法。  
　　使用下划线是表示私有属性的公有约定，这表明一个成员应当被认为是私有的，不应该从对象实例外进行修改。在下面例子中，_name是私有属性，只允许用getName()来访问this._name，而不允许修改_name的值。然而，并没有办法阻止任何人写入_name属性，所以它依然能够被有意或无意地改写。  
```
function Person(name) {
    this._name = name;
}
Person.prototype.getName = function() {
    return thise._name;
};
```
　　在ES5中能够创建几乎真正私有的数据，只要在创建对象时使用类似下面的模式：  
　　此例用IIFE包裹了Person的定义，其中含有两个私有属性：privateData和privateId。privateData对象存储了每个实例的私有信息，而privateId被用于为每个实例产生一个唯一ID。当Person构造器被调用时，一个不可枚举、不可配置、不可写入的_id属性就被添加了。接下来在privateData对象中建立了与实例ID对应的一个入口，其中存储着name的值。随后在getName()函数中，就能使用this._id作为privateData的键来提取该值。由于privateData无法从IIFE外部进行访问，实际的数据就是安全的，尽管this._id在privateData对象上依然是公开暴露的。  
　　此方式的最大问题在于privateData中的数据永不会消失，因为在对象实例被销毁时没有有任何方法可以获知该数据，privateData对象就将永远包含多余的数据。  
```
var Person = (function() {
    var privateData = {},
        privateId = 0;

    function Person(name) {
        Object.defineProperty(this, "_id", {value: privateId++});
        privateData[this._id] = {
            name: name
        };
    }

    Person.prototype.getName = function() {
        return privateData[this._id].name;
    };

    return Person;
}());
```
　　而上面的问题可以换用Weak Map来解决了：由于Person对象的实例本身能被作为键来使用，于是也就无须再记录单独的ID。当Person构造器被调用时，将this作为键在Weak Map上建立了一个入口，而包含私有信息的对象成为了对应的值，其中只存放了name属性。通过将this传递给privateData.get()方法，以获取值对象并访问其name属性，getName()函数就能提取私有信息。这种技术让私有信息能够保持私有状态，并且当与之关联的对象实例被销毁时，私有信息也会被同时销毁。  
```
let Person = (function() {
    let privateData new WeakMap();

    function Person(name) {
        privateData.set(this, {name: name});
    }

    Person.prototype.getName = function() {
        return privateData.get(this).name;
    };

    return Person;
});
```
　　20、Weak Map的用于与局限性：当决定使用Weak Map还是正规Map时，首要考虑因素在于是否只想使用对象类型的键。如果打算这样做，最好的选择就是Weak Map。因为它能确保额外数据在不再可用后被销毁，从而能优化内存使用并规避内存泄漏。  
　　Weak Map只为它们的内容提供了很小的可见度，因此不能使用forEach()方法、size属性或clear()方法来管理其中的项。如果要使用这些，那么正规Map是更好的选择，只是一定要确保留意内存的使用。当然，如果想使用非对象的键，那么正规Map是唯一选择。  
　　21、总结：  
　　Set 是无重复值的有序列表。根据Object.is()方法来判断其中的值不相等，以保证无重复。Set会自动移除重复的值，因此你可以使用它来过滤数组中的重复值并返回结果。Set并不是数组的子类型，所以你无法随机访问其中的值。但你可以使用has()方法来判断某个值是否存在于Set中，或通过size属性来查看其中有多少个值。Set类型还拥有forEach()方法，用于处理每个值。    
　　Weak Set 是只能包含对象的特殊 Set。其中的对象使用弱引用来存储，意味着当Weak Set中的项是某个对象的仅存引用时，它不会屏蔽垃圾回收。由于内存管理的复杂性，Weak Set的内容不能被检查，因此最好将 Weak Set 仅用于追踪需要被归组在一起的对象。  
　　Map是有序的键值对，其中的键允许是任何类型。与Set相似，通过调用Object.is()方法 来判断重复的键，这意味着能将数值5与字符串"5"作为两个相对独立的键。使用set()方法能将任何类型的值关联到某个键上，并且该值此后能用get()方法提取出来。Map也拥有一个size属性与一个forEach()方法，让项目访问更容易。  
　　Weak Map是只能包含对象类型的键的特殊Map。与Weak Set相似，键的对象引用是弱引用，因此当它是某个对象的仅存引用时，也不会屏蔽垃圾回收。当键被回收之后，所关联的值也同时从Weak Map中被移除。对于和对象相关联的附加信息来说，若要在访问它们的代码之外对其进行生命周期管理（也就是说，当在对象外部移除对象的引用时，要求其私有数据也能一并被销毁），则Weak Map在内存管理方面的特性让它们成为了唯一合适的选择。  

# 第八章 迭代器与生成器
　　1、许多编程语言都将迭代数据的方式从使用for循环编程使用迭代器对象，因为for循环需要初始化变量以便追踪集合内的位置，而迭代器则以编程方式返回集合中的下一项。迭代器使操作集合变得更简单。当新的数组方法与新的集合类型(如Set、Map)结合时，迭代器就是高效处理数据的关键。新增的for-of也与它协同工作，扩展运算符(...)也使用了它，它甚至能够让异步操作更易完成。  
　　2、迭代器：是被设计专用于迭代的对象，带有特定接口。所有迭代器对象都拥有next()方法，会返回一个结果对象。该结果对象有两个属性：对应下一个值的value，以及一个布尔类型的done，其值为true时表示没有更多值可供使用。迭代器持有一个指向集合位置的内部指针，每当调用了next()方法，迭代器就会返回相应的下一个值。  
　　当在最后一个值返回后再调用next()，返回的done属性值会是true，并且value属性值会是迭代器自身的返回值(return value，即使用return语句明确返回的值)。该“返回值”不是原数据集的一部分，却成为相关数据的最后一个片段，或在迭代器未提供返回值的时候使用undefined。迭代器自身的返回值类似于函数的返回值，是向调用者返回信息的最后手段。  
```
//在ES5中创建迭代器
function createIterator(items) {
    var i = 0;
    return {
        next: function() {
            var done = (i >= items.length);
            var value = !done ? items[i++]: undefined;
            return {
                done: done,
                value: value
            };
        }
    };
}
var iterator = createIterator([0, 1, 2]);
console.log(iterator.next()); //{ done: false, value: 0 }
console.log(iterator.next()); //{ done: false, value: 1 }
console.log(iterator.next()); //{ done: false, value: 2 }
console.log(iterator.next()); //{ done: true, value: undefined } 之后的所有调用
```
　　3、生成器(generator)：是能返回一个迭代器的函数。生成器函数由放在function关键字之后的一个星号(*)来表示，并能使用新的yield关键字。将星号紧跟在function关键字之后，或是在中间留出空格，都可以。因为生成器就是函数，因此能被用于所有可用函数的位置。   
　　yield关键字是ES6新增的，指定了迭代器在被next()方法调用时应当按顺序返回的值。生成器会在每个yield语句后停止执行。yield关键字可以和值或是表达式一起使用，因此可以通过生成器给迭代器添加项目，而不是机械化地将项目一个个列出，如下面第二个代码块。yield关键字只能用在生成器内部，用于其他位置都是语法错误，即使在生成器内部的函数中也不行。   
```
//生成器
function *createIterator() {
    yield 1;
    yield 2;
    yield 3;
}
//生成器能像正规函数那样被调用，但会返回一个迭代器
let iterator = createIterator();
console.log(iterator.next().value); //1
console.log(iterator.next()); //{ value: 2, done: false }
console.log(iterator.next().value); //3
console.log(iterator.next()); //{ value: undefined, done: true } 之后的所有调用
console.log(iterator.next().value); //undefined

//生成器函数声明
function *createIterator2(items) {
    for(let i = 0, len = items.length; i < len; i++) {
        yield items[i];
    }
}
let iterator = createIterator2([1, 2, 3]);
console.log(iterator.next()); //{ value: 1, done: false }
console.log(iterator.next()); //{ value: 2, done: false }
console.log(iterator.next()); //{ value: 3, done: false }
console.log(iterator.next()); //{ value: undefined, done: true } 之后的所有调用
```
　　4、生成器函数表达式：可以使用函数表达式来创建生成器，只要在function关键字与圆括号之间使用一个星号(*)即可。  
```
//生成器函数表达式
let createIterator2 = function *(items) {
    for(let i = 0, len = items.length; i < len; i++) {
        yield items[i];
    }
}
```
　　5、生成器对象方法：生成器就是函数，因此可以被添加到对象中。  
```
var object1 = {
    createIterator: function *(items) {
        for(let i = 0, len = items.length; i < len; i++) {
            yield items[i];
        }
    }
};
let iterator1 = object1.createIterator2([1, 2, 3]);

var object2 = {
    *createIterator(items) {
        for(let i = 0, len = items.length; i < len; i++) {
            yield items[i];
        }
    }
};
let iterator2 = object2.createIterator([1, 2, 3]);
```
　　6、可迭代对象与for-of循环：可迭代对象(iterable)是包含Symbol.iterator属性的对象。Symbol.iterator知名符号定义了为指定对象返回迭代器的函数。在ES6中，所有的集合对象（数组、Set与Map）以及字符串都是可迭代对象，因此它们都被指定了默认的迭代器。可迭代对象被设计用于 与ES新增的for-of循环配合使用。  
　　生成器创建的所有迭代器都是可迭代对象，因为生成器默认就会为Symbol.iterator属性赋值。  
　　for-of循环在循环每次执行时会调用可迭代对象的next()方法，并将结果对象的value值存储在一个变量上。循环过程会持续到结果对象的done属性变成true为止。如果只是简单地迭代数组或集合的值，那么使用for-of循环而不是for循环就是个好主意。  
　　在不可迭代对象、null或undefined上使用for-of语句，会抛出错误。  
　　在下面代码中，for-of循环首先调用了values数组的Symbol.iterator方法（JS引擎后台），获取了一个迭代器。接下来iterator.next()被调用，迭代器结果对象的value属性被读出并放入了num变量。num变量的值开始为1，接下来是2，最后是3。当结果对象的done变成true，循环就退出了，因此num绝不会被赋值undefined。  
```
let values = [1, 2, 3];
for(let num of values) {
    console.log(num); //1 2 3
}
```
　　7、访问默认迭代器：使用Symbol.iterator访问对象上的默认迭代器。既然Symbol.iterator指定了默认迭代器，就可以用它来检测一个对象是否能进行迭代。下面的isIterable()函数仅仅查看对象是否存在一个类型位函数的默认迭代器。for-of循环在执行之前会做类似的检查。  
```
//使用Symbol.iterator来访问对象上的默认迭代器
let values = [1, 2, 3],
    iterator = values[Symbol.iterator]();
console.log(iterator.next()); //{ value: 1, done: false }

//检测一个对象是否能进行迭代
function isIterable(object) {
    return typeof object[Symbol.iterator] === "function";
}
console.log(isIterable(values)); //true
console.log(isIterable("hello")); //true
console.log(isIterable(new Map())); //true
console.log(isIterable(new Set())); //true
console.log(isIterable(new WeakMap())); //false
console.log(isIterable(new WeakSet())); //false
```
　　8、创建可迭代对象：自定义对象默认情况下不是可迭代对象，但可以创建一个包含生成器Symbol.iterator属性，让它们成为可迭代对象。  
```
let collection = { //依靠this.items的默认迭代器来工作
    items: [],
    *[Symbol.iterator]() { //定义默认迭代器，用Symbol.iterator方法创建
        for (let item of this.items) { //迭代并返回值
            yield item;
        }
    }
};
collection.items.push(1);
collection.items.push(2);
collection.items.push(3);

for (let x of collection) {
    console.log(x); //1  2  3
}
```
　　9、内置的迭代器：只有当内置的迭代器无法满足需要时，才有必要创建自定义迭代器，这最常发生在定义自己的对象或类时，否则完全可以依靠内置的迭代器来完成工作。最常用的迭代器或许是集合上的迭代器。  
　　10、集合的迭代器：ES6有三种集合对象类型：数组、Map、Set。这三种类型都有如下迭代器：  
　　entries()：返回一个包含键值对的迭代器；在每次next()被调用时返回一个双项数组，此数组代表了集合中每个元素的键与值；对于数组来说，第一项是数值索引；对于Set，第一项也是值，因为它的值也会被视为键；对于Map，第一项是键。  
　　values()：返回一个包含集合中的值的迭代器。  
　　keys()：返回一个包含集合中的键的迭代器；对于数组来说，它只返回了数值类型的键，永不返回数组的其他自有属性；Set的键与值是相同的，因为它的keys()与values()返回了相同的迭代器；对于Map()，keys()迭代器返回了每个不重复的键。  
　　集合类型的默认迭代器：当for-of循环没有显式指定迭代器时，每种集合类型都有一个默认的迭代器供循环使用。values()方法是数组与Set的默认迭代器，而entries()方法是Map的默认迭代器。  
　　Map默认迭代器的行为有助于在for-of循环中使用解构。使用这种方式，可以同时处理键与值。  
　　Weak Set和Weak Map并未拥有内置的迭代器，使用弱引用意味着无法获知这些集合内部到底有多少个值，同时意味着没有办法可以迭代这些值。  
```
let arr = [1, 2, 3],
    tracking = new Set([123, 456, 789]),
    data = new Map();

data.set("name", "Epu");
data.set("age", "18");

//entries()迭代器：返回一个包含键值对的迭代器
for (let entry of arr.entries()) {
    console.log(entry); //[ 0, 1 ] [ 1, 2 ] [ 2, 3 ]
}
for (let entry of tracking.entries()) {
    console.log(entry); //[ 123, 123 ] [ 456, 456 ] [ 789, 789 ]
}
for (let entry of data.entries()) {
    console.log(entry); //[ 'name', 'Epu' ] [ 'age', '18' ]
}

//values()迭代器：返回一个包含集合中的值的迭代器
for (let entry of arr.values()) {
    console.log(entry); //浏览器中：1  2  3
//sumbime text3中：error：
//arr.values(...) is not a function or its return value is not iterable
}
for (let entry of tracking.values()) {
    console.log(entry); //123  456  789
}
for (let entry of data.values()) {
    console.log(entry); //Epu  18
}

//keys()：返回一个包含集合中的键的迭代器
for (let entry of arr.keys()) {
    console.log(entry); //0  1  2
}
for (let entry of tracking.keys()) {
    console.log(entry); //123  456  789
}
for (let entry of data.keys()) {
    console.log(entry); //name  age
}

//默认迭代器
for (let entry of arr) { //values()迭代器
    console.log(entry); //1  2  3
}
for (let entry of tracking) { //keys()迭代器
    console.log(entry); //123  456  789
}
for (let entry of data) { //entries()迭代器
    console.log(entry); //[ 'name', 'Epu' ] [ 'age', '18' ]
}

//Map解构
for (let [key, value] of data) {
    console.log(key + "=" + value);
}
```
　　11、字符串的迭代器：ES5标准化了字符串的方括号表示法，用于访问其中的字符。但方括号表示法工作在码元而非字符上，因此它不能被用于正确访问双字节的字符。而字符串的默认迭代器就是解决字符串迭代问题的一种尝试。借助字符串默认迭代器能处理字符而不是码元。  
```
let str = "abcde";
for (let c of str) {
    console.log(c);
}
```
　　12、NodeList的迭代器：文档对象模型DOM具有一种NodeList类型用于表示页面文档中元素的集合。NodeList对象与数组都使用了length属性来标明项的数量，并且都使用方括号表示法来访问各个项。但从本质上来说，它们的行为是完全不同的。随着默认迭代器被附加到ES6，HTML规范规定了DOM的NodeList也包含一个默认迭代器。这意味着可以将  
```
```
　　13、  
```
```
　　14、  
```
```
　　15、  
```
```
　　4、  
```
```
　　5、  
```
```
　　6、  
```
```
　　1、  
```
```
　　2、  
```
```
　　3、  
```
```
　　4、  
```
```
　　5、  
```
```
　　6、  
```
```

