# 第一章 JavaScript简介
　　1、诞生于1995年，主要目的是处理以前由服务器端语言负责的一些输入验证操作。  
　　2、javascript之父：Brendan Eich（Netscape公司）。  
　　3、原名为LiveScript，为了赶上Java热的顺风车才改名。  
　　4、ECMAScript：基于js的新脚本语言。ECMA-262:ECMAScript的标准。  
　　5、Javascript的组成：核心ECMAScript、文档对象模型DOM、浏览器对象模型BOM。  
　　6、ECMAScript不包含输入输出定义，只是语言的基础，在此基础上可以构建更晚上的脚本语言。Web浏览器、Adobe Flash、Node是ECMAScript实现可能的宿主环境，宿主环境既提供基本的ECMAScript实现，又该语言的扩展，以便语言和环境之间对接交互。扩展如DOM，利用ECMAScript的核心类型和语法提供更多具体的功能，以便实现针对环境的操作。  
　　7、ECMA-262规定语言组成部分为：语法、类型、语句、关键字、保留字、操作符、对象。ECMAScript是对实现该标准规定的各个方面内容的语言的描述。Javascript实现了ECMAScript，Adobe ActionScript也实现了ECMAScript。第三版标志着ECMAScript成为了一门真正的编程语言。  
　　8、IE对ECMAScript兼容性：IE5第一版，IE5.5-IE7第三版，IE8第五版不完全兼容的实现，IE9+第五版。  
　　IE对DOM的支持：IE5一级最小限度，IE5.5-IE8一级最小限度几乎全部，IE9+一级二级三级。  
　　9、文档对象模型（Document Object Model, DOM）是针对XML但经过扩展用于HTML的应用程序编程接口（Application Programming Interface, API）。也即提供访问和操作网页内容的方法和接口。DOM把整个页面映射为一个多层节点结构。  
　　10、W3C（World Wide Web Consortium, 万维网联盟）：制定Web通信标准。  
　　11、使用浏览器对象模型（Browser Object Model, BOM）可以控制浏览器显示的页面以外的部分。也即是提供与浏览器交互的方法和接口。  

# 第二章 在HTML中使用JavaScript
　　1、&lt;script&gt;&lt;/script&gt;的属性：  
　　　　*async*：解析DOM的同时下载脚本，然后立即执行脚本。动态脚本默认为真。在HTML中直接写async，而在XHTML中要写为async="async"。  
　　　　*charset*：通过src属性指定的代码的字符集  
　　　　*defer*：解析DOM的同时下载脚本，DOM解析完成后执行脚本  
　　　　*src*：要引入的外部代码文件  
　　　　*type*：编写代码使用的脚本语言的内容内行（即MIME类型）。  
　　其中，type的值text/javascript和text/ecmascript已经不推荐使用，但前者一直在使用。服务器传送的其实是application/x-javascript，但html可能不会解析它。非IE可以用application/javascript和application/ecmascript。考虑到约定和兼容，目前type默认属性值依旧为text/javascript，因此可以不指定。  
　　2、async/defer:bool，前者指示浏览器是否在允许的情况下异步执行该脚本；后者被设定用来通知浏览器该脚本将在文档完成解析后，触发DOMContentLoaded事件前执行。都对内联脚本无作用（即没有src属性的脚步）。  
　　3、一般理解，XHTML是更严格的HTML，编写更加规范。  
　　4、在现实当中，延迟脚本defer并不一定会按照顺序执行，也不一定会在DOMContentLoaded事件触发前执行，因此最好只包含一个延迟脚本。  
　　5、HTML5中明确规定，不支持嵌入脚本的defer属性，它只适用于外部脚本。但IE4-IE7支持嵌入脚本的defer属性。  
　　6、HTML5中明确规定，不支持嵌入脚本的async属性，它只适用于外部脚本。它不保证脚本按照指定的先后顺序执行，但一定会在页面的load事件前执行，但DOMContentLoaded事件触发的前后都可能。  
　　7、ECMA-262规定语言组成部分为：语法、类型、语句、关键字、保留字、操作符、对象。ECMAScript是对实现该标准规定的各个方面内容的语言的描述。Javascript实现了ECMAScript，Adobe ActionScript也实现了ECMAScript。第三版标志着ECMAScript成为了一门真正的编程语言。  
　　8、IE对ECMAScript兼容性：IE5第一版，IE5.5-IE7第三版，IE8第五版不完全兼容的实现，IE9+第五版。  
IE对DOM的支持：IE5一级最小限度，IE5.5-IE8一级最小限度几乎全部，IE9+一级二级三级。  
　　9、文档对象模型（Document Object Model, DOM）是针对XML但经过扩展用于HTML的应用程序编程接口（Application Programming Interface, API）。也即提供访问和操作网页内容的方法和接口。DOM把整个页面映射为一个多层节点结构。  
　　10、W3C（World Wide Web Consortium, 万维网联盟）：制定Web通信标准。  
　　11、使用浏览器对象模型（Browser Object Model, BOM）可以控制浏览器显示的页面以外的部分。也即是提供与浏览器交互的方法和接口。  
　　12、XHTML：Extensible HyperText Markup Language，可扩展超文本标记语言，是将HTML作为XML的应用而重新定义的一个标准。  
　　13、避免在XHTML中出现JavaScript语法错误的方法有：  
　　　　1）用相应的HTML实体，如用&lt;代替小于号<；  
　　　　2）用Cdata片段来包含JavaScript代码。在XHTML(XML)中，CData片段是文档中的特殊区域，该区域可以包含不需要解析的任意格式的文本内容。如下：  
```
<script type="text/javascript">
    &lt;![CDATA[
        //javascript code
    ]]&gt;
</script>
```
　　14、用外部文件包含JavaScript代码：可维护、可缓存、适应未来（HTML和XHTML等的变化）。  
　　15、不支持JavaScript时页面显示：&lt;noscript&gt;元素。当浏览器不支持脚本或浏览器支持脚本但脚本被禁用时会显示该元素中的内容。

**思考：**  
　　1、async执行时间、执行顺序不确定，因此最好只用于与其他脚本无关的脚本。并不是所有浏览器都支持defer。  
　　2、script使用src属性指向外部域时存在安全隐患。  
　　3、由于浏览器会先解析完不使用defer属性的&lt;script&gt;元素中的代码，然后再解析后面的内容，所以一般应该把&lt;script&gt;元素放在页面最后，即主要内容后面，&lt;/body&gt;标签前面。  

# 第三章 基本概念
　　1、ECMAScript（对实现ECMA-262标准规定的各个方面内容的语言的描述。）的语法大量借鉴了C及其他类C语言（如Java和Perl）的语法。  
　　2、ECMAScript中的一切（变量、函数名和操作符）都区分大小写。  
　　3、标识符：变量、函数、属性的名字，或者函数的参数。第一个字符必须是一个字母、下划线（_）或一个美元符号（$），其他字符可以是字母、下划线、美元符号或数字。按照惯例其采用驼峰大小写格式myCar。不能把关键字、保留字、true、false、null用作标识符。  
　　4、ECMAScript使用C风格的注释，单行注释和块级别注释。块级注释中中间的星号不必须，只是为了提高注释的可读性。  
```
// 单行注释
/*
 * 这是一个
 * 多行（块级）注释
 */
```
　　5、ECMAScript5引入了严格模式（strict mode），为JavaScript定义了一种不同的解析与执行模式。在该模式下，ECMAScript3中的不确定行为将得到处理，某些不安全行为的操作会抛出错误，且不破坏ECMAScript3语法。下面严格模式的语句是一个编译指示，告诉JavaScript引擎切换到严格模式。支持严格模式的浏览器：IE10+、Firefox4+、Safari5.1+、Opera12+和Chrome。  
```
//在整个脚本中启用严格模式，在顶部添加代码
"user strict";
//指定函数在严格模式下执行
function doSomething() {
    "use strict";
    //函数体
}
```
　　6、关键字：ECMA-262描述的具有特定用途的字符，可用于表示控制语句的开始或结束，或用于执行特定操作等。关键字是语言保留的，不能用作标识符。  
break    do    instanceof   typeof    case    lese    new    var    catch    finally    return    void    continue    for    switch    while    debugger    function    this    with    default    if    throw    delete    in    try  
　　7、保留字：ECMA-262描述的另一组不能用作标识符的字符，目前没有特殊用途，但可能会在将来被用作关键字。  
　　ECMA-262第3版：  
abstract    enum    int    short    boolean    export    interface    static    byte    extends    long    super    char    final    native    synchronized    class    float    package    throws    const    goto    private    transient    debugger    implements    protected    volatile    double    import    public  
　　第5版非严格模式下只有：  
class    enum    extends    super    const    export    import  
　　第5版严格模式下还有：  
implements    package    public    interface    private    static    let    protected    yield    (eval    arguments)  
　　8、ECMAScript的变量是松散类型的，即可以用来保存任何类型的数据，也即每个变量仅仅是一个用于保存值的占位符而已。  
```
var a //没有分号，有效但不推荐

var a; //未初始化，保存值为undefined

var b = "b"; //不会把变量标记为字符串类型，就是给变量赋一个值而已
b = 100; //改变变量保存值的类型，有效但不推荐

function test() {
    var c = "c"; //局部变量
    d = "d"; //全局变量
}
test();
console.log(c); //错误，局部变量在函数退出后被销毁
console.log(d); //"d" ，省略var创建全局变量，但不推荐，严格模式下抛出ReferenceError错误

var e = "e";
    f = "f"; //初始化两个变量
```
　　9、ECMAScript有5种简单数据类型（基本数据类型）：Undefined、Null、Boolean、Number、String。1种复杂数据类型：Object，它本质上是由一组无序的名值对组成的。不支持创建自定义类型的机制。数据类型具有动态性。  
　　10、ECMAScript的语法大量借鉴了C及其他类C语言（如Java和Perl）的语法。  
　　11、typeof操作符：检测给定变量的数据类型。  

被操作值 | 返回值
---- | ----
未定义 | "undefined"
布尔值 | "boolean"
字符串 | "string"
数值 | "number"
对象或null | "object"
函数 | "function"
```
var message = "message";
console.log(typeof message); //"string"
console.log(typeof(message)); //"string"
console.log(typeof 95); //"number"
console.log(typeof null); //特殊值null被认为是一个空的引用对象
```
　　typeof是操作符，因此上面例子中的圆括号可以使用，但不是必需。  
　　注意：Safari5及之前的版本、Chrome7及之前的版本在对正则表达式调用typeof操作符时会返回"function"，而其他浏览器在这种情况下会返回"object"。  
　　12、Undefined和Null类型：这两个数据类型各自都只有一个值，前者是undefined，后者是null。  
　　在定义变量但还未真正赋值时，最好明确地让变量保存null值，这样不仅可以体现null 作为空对象指针的惯例，而且也有助于进一步区分null和undefined。  
```
var a; //声明变量a但未定义，默认赋值为undefined
// var b; //未声明变量b
console.log(a); //"undefined"
console.log(b); //报错
console.log(typeof a); //"undefined"
console.log(typeof b); //"undefined"

var c = null;
console.log(typeof c); //"object"
if(c != null) {
    //code
}

console.log(null == undefined); //true
console.log(null === undefined); //false
```
　　13、Boolean类型：true不一定等于1，false也不一定等于0。区分大小写。ECMAScript中所有值都与这两个Boolean值有等价的值。调用转型函数Boolean()可以将一个值转换其对应的Boolean值，返回结果取决于要转换的值的数据类型及其实际值。  

数据类型 | 转换为true的值 | 转换为false的值
---- | ----
Boolean | true | false
String | 任何非空字符串 | ""(空字符串)
Number | 任何非零数字值（包括无穷大） | 0和NaN
Object | 任何对象 | null
Undefined | n/a | undefined
 n/a或N/A，是not applicable的缩写，“不适用”。  
　　14、Number类型：整数和浮点数（双精度）。  
　　在进行算术计算时，八进制和十六进制值被转换为十进制值。  
　　浮点数的最高精度是17位小数，但计算精度远远不如整数，0.1+0.2≠0.3，因此不要测试特定的浮点数值。这是使用基于IEEE754数值的浮点计算的通病，并非只是ECMAScript。  
　　最小数值保存在Number.MIN_VALUE中，最大数值保存在Number.MIAX_VALUE，在大多数浏览器中分别为5e-324和1.7976931348623157e+308。超过值则输出为不能参与计算的(-)Infinity。使用isFinite()函数确定一个数值是否有穷。  
　　NaN叫非数值（Not a Number），是一个特殊的数值，表示本来要返回数值的操作数未返回数值而不抛出错误的情况。例如任何数值除以0本应抛出错误，但实际上返回NaN而不抛出错误，则不会影响其他代码执行。由于任何涉及NaN的操作都会返回NaN，则多步计算中间过程如果出现NaN则会导致问题。另外，NaN与包括其本身的任何值都不相等。使用isNaN()确定参数是否是或者能否转换为数值，是或能则返回false，该方法也可以用于对象。  
　　数值转换函数：Number()用于任何数据类型/parseInt()转换为整数/parseFloat()。  
```
console.log(25); //输出十进制：25
console.log(025); //前面加0，后面是八进制数字序列0-7，表示八进制，输出十进制值21
console.log(029); //前面加0，后面有9，不属于八进制数字序列，前导0被忽略，表示十进制，输出十进制值29
console.log(0x25); //前面加0x，后面是十六进制数字序列0-7和A-F，表示十六进制，输出十进制值37

var floatNum1 = 0.1; //浮点数必须包含小数点且气候必须至少有一位数字
var floatNum2 = 3.125e7; //31250000，科学计数法，e大小写都可
var floatNum3 = 3.125e-7; //0.0000003125

console.log(0.1 + 0.2); //0.30000000000000004
console.log(0.2 + 0.3); //0.5

console.log(isFinite(Number.MAX_VALUE)); //ture
console.log(isFinite(Number.MIN_VALUE)); //ture
console.log(isFinite(Number.MAX_VALUE + Number.MAX_VALUE)); //false
console.log(isFinite(Number.MAX_VALUE + Number.MIN_VALUE)); //ture

console.log(Number.POSITIVE_INFINITY); //Infinity
console.log(Number.NEGATIVE_INFINITY); //-Infinity

console.log(NaN == NaN); //false
console.log(isNaN(NaN)); //true，isNaN用于判断是不是NaN，当然就是它本身
console.log(isNaN(10)); //false，是数值
console.log(isNaN("10")); //false，能转换为10
console.log(isNaN("a")); //true，不能转换数值
console.log(isNaN(true)); //false，能转换为1
console.log(isNaN(false)); //false，能转换为0

console.log(Number(true)); //1
console.log(Number(false)); //0
console.log(Number(null)); //0
console.log(Number(undefined)); //NaN
console.log(Number("123")); //123
console.log(Number("011")); //11，忽略前导0
console.log(Number("1.1")); //1.1
console.log(Number("0xf")); //15，转换为对应的十进制
console.log(Number("")); //0
console.log(Number("abc")); //NaN

console.log(parseInt(true)); //NaN，从第一个非空格字符开始，只要不是数字字符或负号就返回NaN
console.log(parseInt("")); //NaN
console.log(parseInt("011")); //11，忽略前导0
console.log(parseInt("1.1")); //1
console.log(parseInt("0xf")); //15，转换为对应的十进制
console.log(parseInt("070")); //70，ECMAScript3认为是56（八进制），ECMAScript5认为是70（十进制），已不再具有解析八进制的能力
console.log(parseInt("123abc")); //123，从遇到的第一个数字字符开始，直到遇到一个非数字字符
console.log(parseInt("123abc456")); //123
console.log(parseInt("0xAF")); //175，
console.log(parseInt("AF", 16)); //175，指定16为第二个参数，表示前面的数值为十六进制
console.log(parseInt("AF")); //NaN
console.log(parseInt("70", 8)); //56，指定8为第二个参数，表示前面的数值为八进制
console.log(parseInt("10", 2)); //2，指定2为第二个参数，表示前面的数值为二进制

console.log(parseFloat("1.2.3")); //1.2，只有第一个小数点有效
console.log(parseFloat("3.1e3")); //3100
console.log(parseFloat("12abc1")); //12，从第一个字符开始解析直到遇到一个无效的浮点数字字符，且没有小数点或小数点后为0会解析为整数
console.log(parseFloat("0xAF")); //0，只解析十进制，由于十六进制的第二个字符为x是无效浮点数字字符，因此十六进制的所有数据被解析为0
```
　　15、String类型：零或多个16位Unicode字符组成的字符序列，即字符串。单引号与双引号表示完全相同。  
　　特殊字符字面量，也叫转义序列，用于表示非打印字符，或具有其他用途的字符：
```
\n  //换行
\t  //制表
\b  //空格
\r  //回车
\f  //换页
\\  //斜杠
\'  //单引号（'），在用单引号表示的字符串中使用，如'He said, \'hey.\''
\"  //双引号（"），在用双引号表示的字符串中使用，如"He said, \"hey.\""
\xnn  //以十六进制代码nn表示的一个字符（其中n为0-F），如\41表示“A”
\unnnn  //以十六进制代码nnnn表示的一个Unicode字符（其中n为0-F），如\u03a3表示希腊字符Σ
```
　　字符串是不可变的，对一个字符串a的内容修改的原理是：创建新字符串b，将修改后的内容赋给b，销毁a，将b设为a。  
　　把值转换为字符串的方位有.toString()方法和String()函数。  
```
var a = 11;
console.log(a.toString()); //"11"，默认十进制
console.log(a.toString(2)); //"1011"，二进制，toString()可以传递一个参数：输出数值的基数
console.log(a.toString(8)); //"13"，八进制
console.log(a.toString(10)); //"11"，十进制
console.log(a.toString(16)); //"b"，1十六进制

var b = true;
console.log(a.toString()); //"true"
console.log(String(b)); //"true"

var c = null;
console.log(c.toString()); //error
console.log(String(c)); //"null"

var d = undefined;
console.log(d.toString()); //error
console.log(String(d)); //"undefined"
```
　　16、Object类型：ECMAScript中的对象其实是一组数据和功能的集合。在ESMAScript中，Object类型是所有它的实例的基础，也即是Object类型所具有的任何属性和方法也同样存在于更具体的对象中。  
　　Object的每个实例具有下列属性和方法：  
　　(1) constructor: 保存着用于创建当前对象的函数。  
　　(2) hasOwnProperty(propertyName): 用于检查给定的属性在当前对象实例中（而不是在实例的原型中）是否存在。其中，作为参数的属性名（propertyName）必须以字符串形式指定（例如：o.hasOwnProperty("name")）。  
　　(3) isPrototypeOf(object): 用于检查传入的对象是否是传入对象的原型。  
　　(4) propertyIsEnumerable(propertyName): 用于检查给定的属性是否能够使用for-in语句来枚举，与hasOwnProperty()方法一样，作为参数的属性名必须以字符串形式指定。  
　　(5) toLocalString(): 返回对象的字符串表示，该字符串与执行环境的地区对应。  
　　(6) toString(): 返回对象的字符串表示，该字符串与执行环境的地区对应。  
　　(7) valueOf(): 返回对象的字符串、数值或布尔值表示。通常与toString()方法的返回值相同。  
　　在ECMAScript中Object是所有对象的基础，因此所有对象都具有这些基本的属性和方法。  
```
var a = new Object(); //创建自定义对象，如果不传参可以省略括号，但不推荐；对于该例子而言，构造函数就是Object()
```
　　17、操作符：算术操作符（如加号或减号）、位操作符、关系操作符和相等操作符。它们能够适用于字符串、数字值、布尔值、对象（相应操作符通常会调用对象的valueOf()和（或）toString()方法，以便取得可以操作的值）。  
　　18、一元操作符：只能操作一个值的操作符。最简单的操作符。主要用于基本的算术运算，也可以像下面例子中一样用于转换数据类型。  
```
//递增和递减操作符
var k = 10;
//以下计算都相互独立
++k; //前置递增操作符 k=11
--k; //前置递减操作符 k=9
k++; //后置递增操作符 k=10
k--; //后置递增操作符 k=10

var p = 10;
var q = 20;
//以下两个计算相互独立
//计算一：前置递增和递减操作与执行语句的优先级相等，语句从左至右被求值
var m1 = --p + q; //29
var m2 = p + q; //29 经过上面的运算后，b少1
//计算二：后置递增和递减操作是在包含它们的语句被求值之后执行的
var n1 = p-- + q; //30
var n2 = p + q; //29 经过上面的运算后，b少1

var a = "2";
var b = "z";
var c = false;
var d = 1.1;
var e = {
    valueOf: function() {
        return -1;
    }
};
a++; //3 包含有效数字字符的字符串，字符串变量变成数值变量，再执行加减1操作
b++; //NaN 不包含有效数字字符的字符串，字符串变量变成数值变量，将变量的值设置为NaN
c++; //1 布尔值转换为数值变量0或1再进行加减1操作
d++; //1.1
e++; //-1 对象变量变成数值变量，先调用对象的valueOf()方法以取得可供操作的值，然后执行操作；如果结果是NaN，则调用toString()方法再执行操作


//一元加和减操作符: 对数值不产生影响，非数值会进行转换
var f = 1;
var g = "01";
var h = "1.1";

a = +a; //2
b = +b; //NaN
c = +c; //0
d = +d; //1.1
e = +e; //-1
f = +f; //1
g = +g; //1
h = +h; //1.1
//一元操作符的主要作用：表示负数；非数值转换后再变为负数
a = -a; //-2
b = -b; //NaN
c = -c; //0
d = -d; //-1.1
e = -e; //1
f = -f; //-1
g = -g; //-1
h = -h; //-1.1
```
　　19、位操作符：ECMAScript中的所有数值都以IEEE-754 64位格式存储，但位操作符先将64位值转换为32位整数，然后执行操作，再将结果转换为64位，因此对开发人员来说，整个过程就像是只存在32位的整数一样。  
　　对于有符号的整数，32位中的前31位（从右往左）用于表示整数的值，第32位表示数值的符号：0表示整数，1表示负数，这个位叫符号位，它决定了其他位数值的格式。  
　　正数以纯二进制格式存储，31位中的每一位都表示2的幂。第一位（叫做位0）表示2<sup>0</sup>，第二位表示2<sup>1</sup>，以此类推，没有用到的位以0填充，即忽略不计。18的二进制表示为10010（前面有忽略的27个0）。  
　　负数以二进制补码格式存储。求-18的二进制码：  
(1) 求这个数值绝对值（18）的二进制码:  
0000 0000 0000 0000 0000 0000 0001 0010  
(2) 求二进制反码，即以0代替1，以1代替0：  
1111 1111 1111 1111 1111 1111 1110 1101  
(3) 得到的二进制加1即为结果：  
1111 1111 1111 1111 1111 1111 1110 1110  
　　在ECMAScript中以二进制字符串形式输出一个负数时，看到的结果其实是负数绝对值的二进制码前面加上一个负号。  
```
var num = -18;
console.log(num.toString(2)); //-10010
```
　　注意：在处理有符号整数时，不能访问位31，即符号位。默认情况下，ECMAScript中的所有整数都是符号整数。但依旧存在无符号整数，无符号整数只能是整数，它的第32位不再表示符号，因此其值可以更大。  
　　20、按位非NOT：用波浪线~表示，返回数值的反码，其本质为操作数的负值减1。  
```
var num = 10;
console.log(-num - 1); //-11
console.log(num.toString(2)); //1010，完整：28个0+1010

var num2 = ~num //28个1+0101
console.log(num2); //-11,本质为操作数的负值减1
console.log(num2.toString(2)); //-1011,在ECMAScript中以二进制字符串形式输出一个负数时，看到的结果其实是负数绝对值的二进制码前面加上一个负号
```
　　以下操作都有两个操作数。从本质上讲，它们都是将两个数值的每一位对齐，对相同位置的两个数执行对应操作。
　　按位与AND：&。与操作：都为1时为1，其它时候为0。  
　　按位或OR：|。或操作：都为0时为0，其它时候为1。  
　　按位异或XOR：^。异或操作：有一个1时为1，两个都为0或1时为0。  
```
var num1 = 10;
var num2 = 15;
console.log(num1.toString(2)); //1010
console.log(num2.toString(2)); //1111

var num = num1 & num2; //与操作
console.log(num); //10
console.log(num.toString(2)); //1010

var num = num1 | num2; //或操作
console.log(num); //15
console.log(num.toString(2)); //1111

var num = num1 ^ num2; //异或操作
console.log(num); //5
console.log(num.toString(2)); //0101
```
　　左移：<<。将数值的所有位向左移动指定位数，右侧多出的空位用0填充，不影响操作数的符号位。  
　　有符号位的右移：>>。保留符号位，将数值的其他位向右移动指定位数，符号位的右侧、原数值的左侧多出的空位用0填充。  
　　无符号位的右移：>>>。将数值的所有位向右移动指定位数，左侧多出的空位用0填充。正数的右移与有符号位的右移相同，而负数的无符号位右移后会变得很大。  
```
//左移 <<
var num1 = 10;
console.log(num1.toString(2)); //1010
var num2 = num1 << 5;
console.log(num2); //320
console.log(num2.toString(2)); //101000000
var num3 = -10
console.log(num3.toString(2)); //-1010
var num4 = num3 << 5;
console.log(num4); //-320
console.log(num4.toString(2)); //-101000000

//有符号位的右移 >>
var num1 = 320;
console.log(num1.toString(2)); //101000000
var num2 = num1 >> 5;
console.log(num2); //10
console.log(num2.toString(2)); //1010
var num3 = -320;
console.log(num3.toString(2)); //-101000000
var num4 = num3 >> 5;
console.log(num4); //-10
console.log(num4.toString(2)); //-1010

//无符号位的右移 >>>
var num1 = 320;
console.log(num1.toString(2)); //101000000
var num2 = num1 >>> 5;
console.log(num2); //10
console.log(num2.toString(2)); //1010
var num3 = -320;
console.log(num3.toString(2)); //-101000000
var num4 = num3 >>> 5;
console.log(num4); //134217718
console.log(num4.toString(2)); //111111111111111111111110110
```
　　21、布尔操作符：逻辑非、逻辑与、逻辑或。逻辑操作中的第一个操作数不能是未定义的值。  
　　逻辑非：！。应用于ECMAScript中的任何值。首先将它的操作数转换为一个布尔值，然后求反。因此求一个值的布尔值可以使用Boolean()转型函数，也可以使用两次逻辑非操作，这两种操作的结果相同。  
　　逻辑与：&&，有两个操作数。只要有一个为假则为假。如果有一个操作数不是布尔值，则不一定返回布尔值，具体看下面代码。逻辑与操作属于短路操作，即如果第一个操作数能够决定结果，则不会对第二个操作数求值。  
　　逻辑或：||，有两个操作数。只要有一个为真则为真。如果有一个操作数不是布尔值，则不一定返回布尔值，具体看下面代码。逻辑与或操作属于短路操作，即如果第一个操作数能够决定结果，则不会对第二个操作数求值。可以使用逻辑或来避免变量赋为null或undefined值。  

```
//逻辑非 !
//操作原则
console.log(!{name: 'Ep'}); //操作数是对象，返回false
console.log(!""); //操作数是空字符串，返回true
console.log(!"a"); //操作数是非空字符串，返回false
console.log(!0); //true
console.log(!2); //操作数是任意非0数值(包括Infinity)，返回false
console.log(!Infinity); //false
console.log(!null); //true
console.log(!NaN); //true
console.log(!undefined); //true
//求值对应的布尔值
console.log(!!NaN); //求NaN的布尔值，为false
console.log(!!undefined); //求undefined的布尔值，为false

//逻辑与 &&
console.log({name: 'Ep'} && 0); //0 如果第一个操作数是对象，则返回第二个操作数
console.log({name: 'Ep'} && ""); //返回空 如果第一个操作数是对象，则返回第二个操作数
console.log({name: 'Ep'} && "a"); //"a" 如果第一个操作数是对象，则返回第二个操作数
console.log(0 && {name: 'Ep'}); //0 如果第二个操作数是对象，则只有在第一个操作数的求值结果为true的情况下才会返回该对象
console.log(1 && {name: 'Ep'}); //{ name: 'Ep' } 如果第二个操作数是对象，则只有在第一个操作数的求值结果为true的情况下才会返回该对象
console.log({name: 'Ep'} && {name: 'Epu'}); //{ name: 'Epu' } 如果两个操作数都是对象，则返回第二个操作数
console.log(NaN && null); //如果有一个操作数是NaN，则返回NaN
console.log(null && undefined); //如果有一个操作数是null，则返回null
console.log(undefined && null); //如果有一个操作数是undefined，则返回undefined

//逻辑或 ||
console.log({name: 'Ep'} || 0); //{ name: 'Ep' } 如果第一个操作数是对象，则返回第一个操作数
console.log(0 || {name: 'Ep'}); //{ name: 'Ep' } 如果第一个操作数求值结果为false，则返回第二个操作数
console.log({name: 'Ep'} || {name: 'Epu'}); //{ name: 'Ep' } 如果两个操作数都是对象，则返回第一个操作数
console.log(null || null); //如果两个操作数都是null，则返回null
console.log(NaN || NaN); //如果两个操作数都是NaN，则返回NaN
console.log(undefined || undefined); //如果两个操作数都是undefined，则返回undefined
console.log(null || NaN); //null布尔值为false，如果第一个操作数求值结果为false，则返回第二个操作数
console.log(NaN || undefined); //NaN布尔值为false，如果第一个操作数求值结果为false，则返回第二个操作数
console.log(undefined || null); //undefined布尔值为false，如果第一个操作数求值结果为false，则返回第二个操作数
```
　　22、乘性操作符：乘法*、除法/、求模（余数）%。在操作数为非数值的情况下会使用Number()转型函数执行自动的类型转换，如空字符串被当作0。  
```
//乘法 *
console.log(Number.MAX_VALUE * 2); //Infinity 超出数值范围，返回Infinity或-Infinity
console.log(2 * NaN); //如果有一个操作数是NaN，则结果为NaN
console.log(Infinity * 0); //如果Infinity与0相乘，则结果为NaN
console.log(Infinity * 2); //如果Infinity与非0数值相乘，则结果为Infinity或-Infinity
console.log(Infinity * Infinity); //Infinity
console.log(5 * ""); //0 如果有一个操作数不是数值，则在后台调用Number()将其转换为数值，然后再应用上面的规则

//除法 /
console.log(Number.MAX_VALUE / 0.5); //Infinity 超出数值范围，返回Infinity或-Infinity
console.log(2 / NaN); //如果有一个操作数是NaN，则结果为NaN
console.log(Infinity / Infinity); //NaN
console.log(0 / 0); //NaN
console.log(5 / 0); //如果非零的有限数被零除，则结果为Infinity
console.log(Infinity / 2); //如果Infinity被非0数除，则结果为Infinity或-Infinity
console.log(5 / true); //5 如果有一个操作数不是数值，则在后台调用Number()将其转换为数值，然后再应用上面的规则

//求模 %
console.log(Infinity % 2); //Infinity 如果被除数是无穷大值而除数是有限大的值，则结果NaN
console.log(2 % 0); //如果被除数是有限大的值而除数是零，则结果为NaN
console.log(Infinity % Infinity); //NaN
console.log(2 % Infinity); //2 如果被除数是有限大的值而除数是无穷大的值，则结果是被除数
console.log(5 % true); //0 如果有一个操作数不是数值，则在后台调用Number()将其转换为数值，然后再应用上面的规则
```
　　23、加性操作符：加法操作符+，减法操作符-。  
```
//加法 +
console.log(NaN + 2); //NaN 如果有一个操作数是NaN，则结果NaN
console.log(Infinity + Infinity); //Infinity
console.log(-Infinity + (-Infinity)); //-Infinity
console.log(-Infinity + Infinity); //NaN
console.log(+0 + (+0)); //+0 +可省略
console.log(-0 + (-0)); //-0
console.log(-0 + (+0)); //+0 +可省略
console.log(-0 + 0); //0
console.log("a" + "b"); //ab 如果两个操作数都是字符串，则将两者拼接
console.log("a" + NaN); //aNaN 如果只有一个操作数是字符串，则调用toString()方法将其转换为相应字符串再拼接
console.log("a" + 10 + 5); //a105 每个加法是独立的，从左往右依次计算
console.log("a" + (10 + 5)); //a15 先计算括号内的

//减法 -
console.log(NaN - 2); //NaN 如果有一个操作数是NaN，则结果NaN
console.log(Infinity - Infinity); //NaN
console.log(-Infinity - (-Infinity)); //NaN
console.log(-Infinity - Infinity); //-Infinity
console.log(Infinity - (-Infinity)); //Infinity
console.log(+0 - (+0)); //+0 +省略
console.log(-0 - (-0)); //+0 +省略
console.log(-0 - (+0)); //-0
console.log(+0 - (-0)); //+0 +省略
console.log(2 - true); //1 如果有一个操作数是字符串、布尔值、null或undefined，则先在后台调用Number()函数将其转换为数值，然后根据前面规则执行计算
console.log("a" - "b"); //NaN 如果有一个操作数是字符串、布尔值、null或undefined，则先在后台调用Number()函数将其转换为数值，然后根据前面规则执行计算
console.log({name: 'Ep'} - 5); //NaN 如果有一个操作数是对象，则调用对象的valueOf()方法取得表示该对象的数值，如果没有valueOf()方法，则调用其toString()方法并将得到的字符串转换为数值，然后根据前面规则执行计算
```
　　24、关系操作符：小于<、大于>、小于等于<=、大于等于>=。返回布尔值。  
```
console.log("amn" > "bdc"); //false 如果两个操作数都是字符串，则依次比较两个字符串中对应位置的每个字符的字符编码值，左边a小于右边b
console.log("amn" > "abc"); //true 如果两个操作数都是字符串，则依次比较两个字符串中对应位置的每个字符的字符编码值，两边a相等，左边m大于右边b
console.log("abc" > "Bcd"); //true 如果两个操作数都是字符串，则依次比较两个字符串中对应位置的每个字符的字符编码值，大写字母的编码全都小于小写字母的编码

console.log("25" > "3"); //false 如果两个操作数都是字符串，则依次比较两个字符串中对应位置的每个字符的字符编码值，左边"2"的编码小于右边"3"的编码
console.log("25" > 3); //true 如果一个操作数是数值，则将另一个操作数转换为一个数值，然后进行数值比较

console.log(5 < "ab"); //false 如果一个操作数是数值，则将另一个操作数转换为一个数值，然后进行数值比较，"ab"被转换为NaN，任何操作数与NaN比较都为false
console.log(5 >= "ab"); //false 如果一个操作数是数值，则将另一个操作数转换为一个数值，然后进行数值比较，"ab"被转换为NaN，任何操作数与NaN比较都为false

console.log({name: 'Ep'} >= 5); //false 如果一个操作数是对象，则调用这个对象的valueOf()方法，如果没有该方法则调用toString()方法，然后使用前面的规则进行比较
console.log({name: 'Ep'} <= "ab"); //true 如果一个操作数是对象，则调用这个对象的valueOf()方法，如果没有该方法则调用toString()方法，然后使用前面的规则进行比较

console.log(true >= 0); //true 如果一个操作数是布尔值，则先将其转换为数值，然后进行比较
```
　　25、相等操作符：相等和不相等(==/!=)——先转换(强制转型)再比较，全等和不全等(===/!==)——仅比较不转换。  
```
console.log("amn" == 5); //false 如果一个操作数是字符串，另一个操作数是数值，先将字符串转换为数值再比较
console.log("5" == 5); //true 如果一个操作数是对象，另一个操作数不是，则调用对象的valueOf()方法，用得到的基本类型按照前面的规则进行比较
console.log("5" === 5); //false

console.log({name: 'Ep'} == 5); //false 如果一个操作数是对象，另一个操作数不是，则调用对象的valueOf()方法，用得到的基本类型按照前面的规则进行比较
console.log({name: 'Ep'} == {name: 'Ep'}); //false 如果两个操作数都是对象，则比较他们是不是同一个对象，即是否指向同一个对象，虽然此处两个对象内容相同，但其实是两个不同的对象

console.log(undefined == null); //true 这两者不会转换成其它任何值，它们是类似的值
console.log(undefined === null); //false 它们是不同类型的值

console.log(undefined == 0); //false
console.log(null == 0); //false

console.log(NaN == undefined); //false 只要有一个操作数是NaN，则相等操作返回false
console.log(NaN == null); //false 只要有一个操作数是NaN，则相等操作返回false
console.log(NaN == NaN); //false 只要有一个操作数是NaN，则相等操作返回false
console.log(NaN == "NaN"); //false 只要有一个操作数是NaN，则相等操作返回false
console.log(NaN == 5); //false 只要有一个操作数是NaN，则相等操作返回false

console.log(false == 0); //true
console.log(false === 0); //false

console.log(true == 1); //true
console.log(true === 1); //false

console.log(true == 2); //false 如果一个操作数是布尔值，则先将其转换为数值，然后进行比
```
　　26、条件操作符：ECMAScript中最灵活的一种操作符。  
```
//语法
variable = boolean_expression ? true_value : false_value;
//例子
var a = (num1 > num2) ? num1 : num2;
```
　　27、赋值操作符：=。  
```
//符号赋值操作：简化赋值操作，对性能无任何影响
var num = 1;
num += 2;
console.log(num); //3 加/赋值num = num + 2
num -= 1;
console.log(num); //2 减/赋值num = num - 1
num *= 20;
console.log(num); //40 乘/赋值num = num * 2
num /= 2;
console.log(num);// 20 除/赋值num = num / 2
num %= 3;
console.log(num);//2 模/赋值num = num % 2
num <<= 4;
console.log(num);//32 左移/赋值010-0100000 num = num << 4
num >>= 2;
console.log(num);//8 有右移符号/赋值0100000-01000 num = num >> 2
num >>>= 2;
console.log(num);//2 无右移符号/赋值01000-010 num = num >>>2
```
　　28、逗号操作符：在一条语句中执行多个操作。  
```
var num1 = 1, num2 = 2, num3; //逗号操作符多用于声明多个变量

var num = (0, 1, 2);
console.log(num); //2 逗号操作符用于赋值，其总返回表达式中的最后一项
```
　　29、语句：也称为控制流语句。定义了ECMAScript中的主要语法，通常使用一或多个关键字来完成给定任务。  
　　if语句。  
　　do-while语句：后测试循环语句，即只有在循环体中的代码执行后，才会测试出口条件，即循环体内的代码至少会被执行一次。  
　　while语句：前测试循环语句，即在循环体内的代码被执行前，就会对出口条件求值。  
　　for语句：前测试循环语句，具有在执行循环之前初始化变量和定义循环后要执行的代码的能力。使用while循环做不到的，使用for循环也做不到  
　　for-in语句：精准的迭代语句，可以用来枚举对象的属性。ECMAScript对象的属性没有顺序，因此输出的属性名的顺序是不可预测的。如果表示要迭代的对象的变量值为null或undefined，会抛出错误，在ECMAScript5中不再抛出错误，而是不执行循环体。因此在执行该语句之前建议检测对象的值。  
　　label语句：在代码中添加标签，以便将来使用。加标签的语句一般都与for语句等循环语句配合使用。  
　　break和continue语句：在循环中精确地控制代码的执行。break语句会立即退出循环，强制继续执行循环后的语句。continue语句会立即退出循环，从循环的顶部继续执行。  
　　with语句：将代码的作用域设置到一个特定的对象中。其目的主要是为了简化多次编写同一个对象的工作。严格模式下不允许使用。大量使用with语句会导致性能下降，同时会给调试代码造成困难，因此在开发大型应用程序时不建议使用with语句。  
　　switch语句：流控制语句。switch语句中可以使用任何数据类型，无论是字符串，还是对象都没有问题；每个case的值不一定是常量，可以是变量，甚至是表达式。switch语句在比较值时使用的是全等操作符，因此不会发生类型转换。  
```
//省略for循环的三个表达式，创建无限循环
for (;;) {
    //coding
}

//只给出控制表达式实际上就把for循环转换为了while循环
var i, count;
for (; i < count;) {
    //coding
}


//label语句的语法
label: statement

//start标签可以在将来由break或continue语句引用
start: for (var i = 0; i < count; i++) {
    alert(i);
}

//该循环正常执行应该是外部10次内部10次共100次
//内部循环中的break带了一个参数：要返回到的标签
//该标签的结果导致break语句不仅退出内部循环而且退出外部循环
//因此执行完break后该循环就结束了，返回的正好是i和j都是2时，即num为22
var num = 0;
outermost: //该label表示外部的for语句
for (var i = 0; i < 10; i++) {
    for (var j = 0; j < 10; j++) {
        if (i == 2 && j == 2) {
            break outermost;
        }
        num++;
    }
}
console.log(num); //22

//该循环正常执行应该是外部10次内部10次共100次
//内部循环中的continue带了一个参数：要返回到的标签
//该标签的结果导致continue语句退出内部循环而执行外部循环
//因此内部循环少执行了8次，则num为92
var num = 0;
outermost: //该label表示外部的for语句
for (var i = 0; i < 10; i++) {
    for (var j = 0; j < 10; j++) {
        if (i == 2 && j == 2) {
            continue outermost;
        }
        num++;
    }
}
console.log(num); //92


//with语句的语法
with (expression) statement;

//通常写法
var a = he.search.substring(1);
var b = he.hostname;
var c = he.href;
//使用with语句改写：使用with语句关联he对象
//在with语句的代码块内部，每个变量首先被认为是一个局部变量
//如果在局部环境中找不到该变量的定义，就会查询he对象中是否有同名的属性
//如果发现了同名属性，则以he对象属性的值作为变量的值
with(he) {
    var a = search.substring(1);
    var b = hostname;
    var c = href;
}


//swith语句
switch (i) {
    case 1:
        break;
    /*合并两种情形*/
    case 2:
    case 3:
        break;
    /*执行完当前条件的语句后继续执行下一条件的语句*/
    case 4:
        //coding
    case 5:
        break;
    default:
        break;
}
```
　　30、函数：函数对任何语言来说都是一个核心的概念。ECMAScript中的函数在定义时不必指定是否返回值，任何函数在任何时候都可以通过return语句后跟要返回的值来实现返回值，当return语句不带任何返回值时，函数在停止执行后将返回undefined值。严格模式下，不能把函数或者参数命名为eval或arguments，不能出现两个命名参数同名的情况。  
　　参数：ECMAScript中的参数在内部是用一个数组来表示的，函数接收到的始终是这个数组，而不关心数组中包含哪些参数。在函数体内部可以通过arguments对象来访问这个参数数组，从而获取传递给函数的每个参数。但是，arguments对象知识与数组类似，它并不是Array的实例。ECMAScript中的所有参数传递的都是值，不可能通过引用传递参数。  
　　没有重载：根据上面对参数的分析可以知道，ECMAScript函数没有签名，因此其参数是由包含零或多个值的数组来表示的，而没有函数签名，不能实现传统意义的重载。因此，如果定义了两个名字相同的函数，则该名字只属于后定义的函数。而通过检查传入函数中的参数的类型和数量并作出不同的反应，可以模仿方法的重载。  
```
function test(num1, num2) {
    arguments[1] = 10;
    console.log(num2); //10 前面重写第二个参数，num2的值也随之修改，arguments[i]和numi的内存空间是相互独立的，但它们的值是同步的
}
test(0, 1);
```

# 第四章 变量、作用域和内存问题
　　1、Javascript变量松散类型的本质，决定了它只是在特定时间用于保存特定值的一个名字而已。由于不存在定义某个变量必须要保存何种数据类型值的规则，变量的值及其数据类型可以在脚本的生命周期内改变。  
　　2、ECMAScript比那辆可能包含两种不同数据类型的值：基本类型值和引用类型值。基本类型值：指简单的数据段；引用类型值：指可能由多个值构成的对象。  
　　3、在将一个值赋给变量时，解析器必须确定这个值是基本类型值还是引用类型值。  
　　4、5种基本数据类型：Undefined、Null、Boolean、Number、String。它们是按值访问的，因为可以操作保存在变量中的实际的值。  
　　5、引用类型：其值是保存在内存中的对象。Javascript不允许直接访问内存中的位置，也就是说不能直接操作对象的内存空间。在操作对象时，实际上是在操作对象的引用而不是实际的对象。  
　　6、ECMAScript中所有函数的参数都是按值传递的。可以把函数的参数想象乘局部变量。  

特点 | 基本类型 | 引用类型
---- | ---- | ----
定义方式 | 创建变量并为该变量赋值 | 创建变量并为该变量赋值
占用空间 | 固定大小 | 不固定
保存位置 | 栈内存中 | 堆内存中
访问方式  | 保存在变量中的实际的值 | 对象的指针
能够动态添加属性 | 否 | 是
复制变量值 | 复制到新值中的副本为真实的值 | 复制到新值中的副本是指向对象的指针
修改复制后的变量 | 原值不变 | 原值改变
传递参数 | 按值传递 | 按值传递
传递参数 | 将值复制给局部变量 | 将值在内存中的地址复制给局部变量
修改函数内参数的值 | 原值不变 | 原值不变
修改函数内参数的属性的值 | 原值不变 | 原值改变

```
//复制变量
//复制对象并修改复制后的属性值
var obj1 = {name: 'Ep'};
console.log(obj1.name); //Ep 原属性值
var obj2 = obj1;
obj2.name = "Epu";
console.log(obj1.name); //Epu 修改复制后的值原值也改变了


//传递参数
//将对象作为函数参数并在函数内修改参数的属性值
function modifyObj(obj) {
    obj.name = "Epu"; //修改了该地址中的对象的属性的值
    return obj; //返回的是对象obj的地址
}
var obj1 = {name: 'Ep'};
var obj2 = modifyObj(obj1); //传递了obj1的地址
console.log(obj1.name); //Epu 函数内修改了obj1指向的对象的属性的值
console.log(obj2.name); //Epu obj2指向的是obj1指向的对象

//将对象作为函数参数并在函数内修改该对象
function modifyObj(obj) {
    obj.name = "Epu";
    console.log(obj.name); //Epu 修改该地址中的对象的属性的值
    obj = new Object(); //重新实例化obj，则obj指向了一个新的对象的地址
    obj.name = "Ep"; //设置新的对象的属性值 语句1
    console.log(obj.name); //Ep 输出新的对象的属性值 如果不要语句1，则该处输出undefined
    return obj; //返回新的对象的地址，如果不返回，则新的对象为局部对象，在函数执行完毕后立即被销毁
}
var obj1 = {name: 'Ep'};
var obj2 = modifyObj(obj1); //传递了obj1的地址
console.log(obj1.name); //Epu 函数内修改了obj1指向的对象的属性的值
console.log(obj2.name); //Ep obj2指向的是新的对象，则输出新的对象的属性值，如果不要语句1，则该处输出undefined
```
　　7、检测类型：typeof操作符用于确定一个变量是字符串、数值、布尔值还是undefined的最佳工具，而对于对象会null会都返回"object"。instanceof操作符用于判断变量具体是类型类型的对象。注意看下面对null的判断，都是false。  
```
//typeof
console.log(typeof 1); //number
console.log(typeof "a"); //string
console.log(typeof true); //boolean
console.log(typeof undefined); //undefined

console.log(typeof function(){}); //function

console.log(typeof null); //object
console.log(typeof {name: 'Ep'}); //object

//instanceof
console.log({} instanceof Object); //true {}是Object类型吗
console.log({} instanceof Array); //false {}是Array类型吗
console.log({} instanceof RegExp); //false {}是RegExp类型吗

console.log([] instanceof Object); //true []是Object类型吗
console.log([] instanceof Array); //true []是Array类型吗
console.log([] instanceof RegExp); //false []是RegExp类型吗

console.log(function(){} instanceof Object); //true function是Object类型吗
console.log(function(){} instanceof Array); //false function是Array类型吗
console.log(function(){} instanceof RegExp); //false function是RegExp类型吗

console.log(null instanceof Object); //false null是Object类型吗
console.log(null instanceof Array); //false null是Array类型吗
console.log(null instanceof RegExp); //false null是RegExp类型吗
```
　　8、执行环境：定义了变量或函数有权访问的其它数据，决定了它们各自的行为。其类型共两种：全局和局部(函数)。每个执行环境都有一个与之关联的变量对象(variable object)，环境中定义的所有变量和函数都保存在这个对象中。代码无法访问这个对象，解析器在处理数据时会在后台使用它。某个执行环境中的所有代码执行完毕后，该环境及其变量和函数定义全都被销毁。  
　　全局执行环境：最外围的执行环境。根据ECMAScript实现所在的宿主环境不同，表示执行环境的对象也不一样。在Web浏览器中，全局执行环境被认为是window对象，所有全局变量和函数都是作为window对象的属性和方法创建的。全局执行环境直到应用程序退出时被销毁，如关闭网页或者浏览器。  
　　每个函数都有自己的执行环境。当执行流进入一个函数时，函数的环境会被推入一个环境栈中，函数执行之后，栈将其环境弹出，把控制权返回给之前的执行环境。  
　　执行环境决定了变量的声明周期，以及哪一部分代码可以访问其中的变量。当代码在一个环境中执行时，会创建变量对象的一个作用域链(scope chain)。作用域链保证对执行环境有权访问的所有变量和函数的有序访问。作用域链的前端，始终都是当前执行的代码所在环境的变量对象。如果这个环境是函数，则将其活动对象(activation object)作为变量对象。活动对象在最开始时只包含一个变量，即arguments对象(这个对象在全局环境中不存在)。作用域链中的下一个变量对象来自包含(外部)环境，而再下一个变量对象则来自下一个包含环境，一直延续到全局环境。全局执行环境的变量对象始终都是作用域链中的最后一个对象。  
　　标识符解析时沿着作用域链一级一级地搜索标识符的过程。搜索过程始终从作用域链的前端开始，逐级向后回溯，直到找到标识符为止(如果找不到标识符，通常会导致错误发生)。  
　　8、延长作用域链：有些语句可以在作用域链的前端临时增加一个变量对象，该变量对象会在代码执行后被移除。try-catch语句的catch块；with语句。对catch语句来说会创建一个新的变量对象，其中包含的时被抛出的错误对象的声明。对witch语句来说，会将指定的对象添加到作用域链中。  
```
//with
function withF1() {
    var a = "u";
    var b = {name: 'Ep'};
    with(b) {
        var c = name + a;
    }
    console.log(c); //with语句内部定义了c，在with语句的执行环境内可以检测到
}
withF1();
console.log(c); //报错 with语句内部定义了c，在with语句的执行环境外不能检测到

function withF2() {
    var a = "u";
    var b = {name: 'Ep'};
    function withF3() {
        var c = b.name + a;
    }
    withF3();
    console.log(c); //报错 普通作用域链，外部检测不到内部的变量
}
withF2();
```
　　9、没有块级作用域：if语句、for语句等没有单独的执行环境，它们和上下文是相同的执行环境。使用var声明的变量会自动被添加到最接近的环境中。如果初始化变量时没有使用var声明，该变量会自动被添加到全局环境。在某个环境中为了读取或写入某个变量时，从作用域链的前端（当前环境）逐级向上查询匹配，直到全局环境的变量对象，在这个搜索过程中如果存在一个局部的变量的定义则自动停止搜索，因此如果局部环境和父环境存在同名标识符，则识别的是局部环境内的标识符；如果全局环境中也没有找到该标识符，则代表变量未声明。  
```
//没有块级作用域的具体体现：for语句没有单独的执行环境
for(var i = 0; i < 10; i++) {
    //coding
}
console.log(i); //10
```
　　10、垃圾收集：JavaScript具有自动垃圾收集机制，即执行环境会负责管理代码执行过程中使用的内存。原理：垃圾收集器会按照固定的时间间隔（或代码执行中预定的收集时间），周期性地找出不再继续使用的变量，然后释放其占用的内存。  
　　标记清除（mark-and-sweep）：JavaScript中最常用的垃圾收集方式。垃圾收集器在运行的时候回给存储在内存中的所有变量都加上标记（例如标记为“进入环境”），然后，去掉环境中的变量以及被环境中的变量引用的变量的标记；在此之后再被加上标记的变量将被视为准备删除的变量（例如标记为“离开环境”），因为环境中的变量已经无法访问到这些变量了；最后，垃圾收集器完成内存清除工作，销毁那就写带标记的值并回收它们所占用的内存空间。  
　　引用计数（reference counting）：不太常见的垃圾收集策略。其含义是跟踪记录每个值被引用的次数。  
　　IE浏览器的JavaScript引擎使用标记清除策略实现，但JavaScript访问的COM对象时基于引用计数策略的。因此，只要在IE中设计COM对象，就会存在循环引用的问题。IE9把BOM和DOM对象都转换成了真正的JavaScript对象。  
　　垃圾收集器是周期性运行的，如果变量分配的内存数量很可观，那么回收工作量是相当大的，因此确定垃圾收集的时间间隔是非常重要的。如IE7及以后版本：设置触发垃圾收集的变量分配、字面量和（或）数组元素的临界值被调整为动态修正。首先设置默认值，如果垃圾收集例程回收的内存分配量低于15%，则临界值加倍；如果例程回收了85%的内存分配量，则将各种临界值重置回默认值。  
```
//引用计数的循环引用
//标记清除：函数执行后，这两个对象都离开了作用域，回收两个对象
//引用计数：声明变量并将引用类型值(objA)赋给该变量，这个值(objA)引用次数从0变为1; 这个值又被赋给B的属性，引用次数变为2，因此永远不会为0，不会被清除，这个函数被调用次数越多，占用内存越大
function problem() {
    var objA = new Object();
    var objA = new Object();

    objA.someotheobject = objB;
    objB.anotherobject = objA;
}


//IE中使用COM对象导致的循环引用问题
//DOM元素(element)與原生JavaScript对象(myObject)之间创建了循环引用
//变量myObject有一个名为element的属性执行element对象
//变量element有一个属性名叫someObject回指myObject
//因此即使该DOM从页面中移除，它也永远不会被回收
var element = document.getElementById("ele");
var myObject = new Object();
myObject.element = element;
element.someObject = myObject;

//使用下面的代码消除前面例子中创建的循环引用
//将变量设置为null意味着切断变量与它以前引用的值直接的连接，当垃圾收集器下次运行时，就会删除这些值并回收它们占用的内存
myObject.element = null;
element.someObject = null;
```
　　11、管理内存：出于安全方面的考虑——防止运行JavaScript的网页耗尽全部系统内存而导致系统崩溃，JavaScript分配给Web浏览器的可用内存数量通常比分配给桌面应用程序的少。内存限制问题不仅会影响给变量分配内存，同时还会影响调用栈以及在一个线程中能够同时执行的语句数量。  
　　优化内存占用的最佳方式：为执行中的代码只保存必要的数据。一旦数据不再有用，将其设置为null来解除引用（dereferencing）以让值脱离执行环境，以便垃圾收集器下次运行时将其回收。这一做法适用于大多数全局变量和全局对象的属性，而拒不变量会在它们离开执行环境时自动被解除引用。  

# 第五章 引用类型
　　1、引用类型：引用类型的值（对象）时引用类型的一个实例。在ECMAScript中，引用类型是一种数据结构，用于将数据和功能组织在一起。引用类型有时候也被称为对象定义，因为它们描述的是一类对象所具有的属性和方法。虽然ECMAScript从技术上讲是一门面向对象的语言，但它不具备传统的面向对象语言所支持的类和接口等基本结构。因此虽然它也常被称为类，但不妥当，它们并不是相同的概念。  
```
//没有块级作用域的具体体现：for语句没有单独的执行环境
for(var i = 0; i < 10; i++) {
    //coding
}
console.log(i); //10


//创建Object引用类型的一个新实例，然后把该实例保存在变量obj中
//使用的构造函数是Object，它只为新对象定义了默认的属性和方法
var obj = new Object();
```
　　2、Object类型：ECMAScript中使用最多的一个类型。对于在应用程序中存储和传输数据而言，是非常理想的选择。创建Object实例的方法：使用new操作符后跟Object构造函数、使用对象字面量语法（这种方法实际上不会调用Object构造函数）。后者也是向函数传递大量可选参数的首选方式。访问对象属性的方法：点表示法、方括号表示法。通常使用点表示法，但属性名使用关键字或保留字、有空格的字符、导致语法错误的字符等时使用方括号表示法。  
　　Object是一个基础类型，所有其他类型都从Object继承了基本行为。  
```
//创建Object实例方法1：使用new操作符后跟Object构造函数
var obj1 = new Object();
//访问对象属性的方法：点表示法、方括号表示法
//有该属性名时改变属性值，没有改属性名时添加属性
obj1.a = "aa";
obj1["b"] = "bb";

//创建Object实例方法2：使用对象字面量语法
var obj2 = {
    name: "name", //一般定义属性名时是否加引号无所谓
    "this": "t", //使用关键字或者保留字作为属性名需要用引号
    "first name": "name"  //使用有空格的字符作为属性名需要用引号
};

//访问对象属性的方法：点表示法、方括号表示法
console.log(obj1["a"]); //aa
console.log(obj1.b); //bb
//属性名使用关键字或保留字、有空格的字符、导致语法错误的字符等时使用方括号表示法
console.log(obj2.this); //t this是关键字，最好使用方括号表示法
console.log(obj2["first name"]); //name
//console.log(obj2.first name); //报错
```
　　3、所有对象都具有toLocaleString()、toString()、valueOf()方法。  
　　4、Array类型：创建数组的方法：使用Array构造函数（可以省略new操作符）、使用数组字面量表示法。  

性质 | ECMAScript | C/C++/JAVA/C#
---- | ---- | ----
存储方式 | 有序列表 | 有序列表
一个数组中每项数据的类型 | 可以不同 | 一定相同
大小 | 动态调整 | 定义时就需要固定
```
//使用Array构造函数创建数组
var a = new Array();
//常见长度为10的数组
var b = new Array(10);
//创建包含2个字符串的数组
var c = new Array("he", "she");
//可以省略new操作符
var d = Array();

//使用数组字面量表示法
var f = ["a", "b"];

//方括号表示法
console.log(f[0]); //获取数组f的第一个元素，其索引值为0
f[1] = "c"; //修改数组f的第二个元素值，其索引值为1
f[2] = "d"; //为数组f添加第三个值，其索引值为2
console.log(f); //[ 'a', 'c', 'd' ]
```
　　5、检测数组：instanceof操作符。该操作符假定只有一个全局执行环境。如果网页中包含多个框架，则实际上存在两个以上不同的全局执行环境，从而存在两个以上不同版本的Array构造函数。如果从一个框架向另一个框架传入一个数组，那么传入的数组与在第二个框架中原生创建的数组分别具有各自不同的构造函数。ECMAScript5中新增Array.isArray()方法用于最终确定某个值到底是不是数组，而不管它在哪个全局执行环境中创建。支持该方法的浏览器：IE9+、Firefox4+、Safari5+、Opera10.5+、Chrome。  
```
//数组f
console.log(f instanceof Array); //true
console.log(Array.isArray(f)); //true
//字符串f
console.log("f" instanceof Array); //false
console.log(Array.isArray("f")); //false
```
　　6、数组转换方法：toString()、valueOf()、toLocaleString()方法。如果数组中的某一项值为null或undefined，则该值在这四种方法返回的结果中以空字符串表示。  
```
console.log(f.toString()); //a,b 返回由数组中每个值的字符串形式拼接而成的一个以逗号分隔的字符串
console.log(f.valueOf()); //[ 'a', 'b' ] 返回的还是数组
console.log(f.toLocaleString()); //a,b 返回由数组中每个值的字符串形式拼接而成的一个以逗号分隔的字符串

console.log(f.join("||")); //a||b 返回的字符串是以其他分隔符来分隔每个字符，参数为作为分隔符的字符串
```
　　7、数组栈方法：使用push()和pop()方法实现类栈行为。前者可以接收任意数量的参数，把它们逐个加到数组末尾，返回修改后的数组长度；后者不能接收参数，移除数组末尾一项并返回该项。它们都改变数组长度。  
　　8、数组队列方法：使用push()和shift()方法实现类队列方法。后者不接收参数，移除数组中的第一个项并返回该项，改变数组长度。  
```
console.log(f.push("c")); //3
console.log(f.pop("c")); //c
console.log(f.shift("c")); //a
```
　　9、数组重排序方法：反转数组项的顺序：reverse()。按字符串升序排列数组项（数字也会被转换为字符串）：sort()方法。它们的返回值都是排序后的数组。  
```
var a = [1, 5, 10, 15];
console.log(a.sort()); //[ 1, 10, 15, 5 ] 按字符串升序排列数组项
console.log(a.sort(compare1)); //[ 1, 5, 10, 15 ]
//这个比较函数可以适用于大多数数据类型，只要将其作为参数传给sort()方法即可
function compare1(val1, val2) {
    if (val1 < val2) {
        return -1; //不应该交换两个数，返回负数
    } else if (val1 > val2) {
        return 1; //应该交换两个数，返回正数
    } else {
        return 0; //相等则返回0
    }
}
console.log(a.sort(compare2)); //[ 1, 5, 10, 15 ]
//对于数值类型或其valueOf()方法会返回数值类型的对象类型，使用这个函数更简单
function compare2(val1, val2) {
    return val1 - val2;
}
```
　　10、数组操作方法：复制数组或创建新数组：concat()、基于数组部分项创建新数组slice()、删除或插入项splice()。  
```
//concat(): 返回复制的数组或构建的新数组
console.log(a.concat()); //[ 1, 5, 10, 15 ]
console.log(a.concat([2, 3])); //[ 1, 5, 10, 15, 2, 3 ]
console.log(a.concat("ww", "mm")); //[ 1, 5, 10, 15, 'ww', 'mm' ]

//slice(): 基于当前数组中的一个或多个项创建一个新数组
console.log(a.slice(2)); //[ 10, 15 ] 返回该位置到末尾所有项
console.log(a.slice(2, 3)); //[ 10 ] 返回起始位置和结束位置中间项，包括起始，不包括结束，不影响原数组

//splice(): 删除数组项或插入项，改变原数组，返回删除的项，当只插入不删除时则返回空数组
var a = [1, 5, 10, 15];
console.log(a.splice(1, 2)); //[ 5, 10 ] 参数：起始位置(要删除的第一项的位置)、要删除的项数
console.log(a); //[ 1, 15 ] 改变原数组
var a = [1, 5, 10, 15];
console.log(a.splice(2, 0, "ww", "mm")); //[] 参数：起始位置、0(要删除的项数)、要插入的项(从第三个参数开始，后面所有的参数都是要插入的项)
console.log(a); //[ 1, 5, 'ww', 'mm', 10, 15 ] 改变原数组
var a = [1, 5, 10, 15];
console.log(a.splice(2, 2, "ww", "mm", "kk")); //[ 10, 15 ] 参数：起始位置、要删除的项数、要插入的项(从第三个参数开始，后面所有的参数都是要插入的项)
console.log(a); //[ 1, 5, 'ww', 'mm', 'kk' ] 改变原数组
```
　　11、数组位置方法：indexOf()和lastIndexOf()。都接收两个参数：要查找的项和（可选的）表示查找起点位置的索引。前者从数组起始3向后查找，后者从数组末尾向前查找。在进行比较时，使用的是全等操作符。  
```
var a = [1, 5, 10, 15];
console.log(a.indexOf("1")); //-1 参数：要查找的项
console.log(a.indexOf(10)); //2 参数：要查找的项
console.log(a.indexOf(10, 1)); //2  参数：要查找的项、查找起点位置的索引
console.log(a.indexOf(10, 3)); //-1  参数：要查找的项、查找起点位置的索引
console.log(a.lastIndexOf("1")); //-1  参数：要查找的项
console.log(a.lastIndexOf(10)); //2  参数：要查找的项
console.log(a.lastIndexOf(10, 2)); //2  参数：要查找的项、查找起点位置的索引
console.log(a.lastIndexOf(10, 1)); //-1  参数：要查找的项、查找起点位置的索引
```
　　12、数组迭代方法：every()、some()、filter()、map()、forEach()。  
```
//方法的参数：每一项上运行的函数、（可选）运行该函数的作用域对象——影响this的值
//函数的参数：数组项的值、该项在数组中的位置、数组对象本身

//every(): 对数组中的每一项运行给定函数，如果每项都返回true，则返回true
//用于查询数组中的项是否满足某个条件
var _every = a.every(function(item, index, a) {
    return (item > 8);
});
console.log(_every); //false

//some(): 对数组中的每一项运行给定函数，只要有一项返回true，则返回true
//用于查询数组中的项是否满足某个条件
var _some = a.some(function(item, index, a) {
    return (item > 8);
});
console.log(_some); //true

//filter(): 对数组中的每一项运行给定函数，返回该函数会返回true的项生成的数组
//利用指定的函数确定是否在返回的数组中包含某一项
var _filter = a.filter(function(item, index, a) {
    return (item > 8);
});
console.log(_filter); //[ 10, 15 ]

//map(): 对数组中的每一项运行给定函数，返回每次函数调用的结果组成的数组
//用于对数组某一项进行相同操作，适合创建包含的项与另一个数组一一对应的数组
var _map = a.map(function(item, index, a) {
    return (item > 8);
});
console.log(_map); //[ false, false, true, true ]

//forEach(): 对数组中的每一项运行给定函数，没有返回值
//本质上与for循环迭代数组一样
var _forEach = a.forEach(function(item, index, a) {
    //coding
});
```
　　13、数组归并方法：reduce()和reduceRight()。迭代数组的所有项，然后构建一个最终返回的值。前者从数组第一项开始逐个遍历到最后，后者从数组末尾开始向前遍历到第一项。  
```
//方法的参数：一个在每一项上调用的函数、（可选）作为归并基础的初始值
//函数的参数：前一个值、当前值、项的索引、数组对象，这个函数返回的任何值都会作为第一个参数自动传给下一项
var a = [1, 5, 10, 15];
//第一次执行：prev: 1, cur: 5 从第二个元素开始
var _reduce = a.reduce(function(prev, cur, index, array) {
    return prev + cur;
})
console.log(_reduce); //31
//第一次执行：prev: 15, cur: 10 从倒数第二个元素开始
var _reduceR = a.reduceRight(function(prev, cur, index, array) {
    return prev + cur;
})
console.log(_reduceR); //31
```
　　14、Date类型：在早期Java中的java.util.Date类基础上构建的。使用UTC(Coordinated Universal Time，国际协调时间)1970年1月1日午夜（零时）开始经过的毫秒数来保存日期，因而其保存的日期能够精确到1970年1月1日之前或之后的285616年。  
　　调用Date构造函数而不传参，新创建的对象自动获得当前日期的时间。  
　　15、根据特定的日期和时间创建日期对象，必须传入表示该日期的毫秒数（即从UTC时间1970年1月1日午夜起至该日期止经过的毫秒数）。Date.parse()和Date.UTC()方法能够简化这一计算过程。前者接收一个表示日期的字符串参数并返回相应日期的毫秒数或NaN，参数格式不定，通常因地区而异。在Date构造函数中传递表示日期的字符串，后台也会调用该方法。后者的参数是年份、以0开始的月份、天数、以0开始的小时数、分钟、秒及毫秒数，前两个参数必需，省略天数则假设为1，省略其他参数则假设为0。  
```
//parse()方法
//本地时间是指：参数的时间本地时间，而输出的是零时区的对应时间
new Date(Date.parse("2018/9/5")); //2018-09-04T16:00:00.000Z 参数：yy/mm/dd 本地时区 输出本地时间需要加8小时的毫秒数28800000
new Date(Date.parse("2018/9/5") + 28800000); //2018-09-05T00:00:00.000Z
new Date(Date.parse("9/5/2018")); //2018-09-04T16:00:00.000Z 参数：mm/dd/yy 本地时区 输出本地时间需要加8小时的毫秒数28800000
new Date(Date.parse("September 5, 2018")); //2018-09-04T16:00:00.000Z 本地时区 参数：月(英文,可以用缩写) 日,年
new Date(Date.parse("Wednesday September 5 2018 8:20:00 GMT")); //2018-09-05T08:20:00.000Z GMT时区 参数：星期(可选) 月 日 年 时:分:秒 时区(可选)
new Date(Date.parse("Wednesday September 5 2018 8:20:00 UTC")); //2018-09-05T08:20:00.000Z UTC时间 参数：星期(可选) 月 日 年 时:分:秒 时区(可选)
new Date(Date.parse("Wednesday September 5 2018 8:20:00")); //2018-09-05T08:20:00.000Z GMT时区 参数：星期(可选) 月 日 年 时:分:秒 时区(可选)
new Date(Date.parse("2018-09-05T08:20:00")); //2018-09-05T00:20:00.000Z 本地时区 参数：yy-mm-ddThh:ss:min
//不要parse()方法而直接将parse的参数写在Date构造函数中，后台会调用parse()方法，输出结果相同

//UTC()方法
//不要UTC()方法而直接将UTC的参数写在Date构造函数中，后台会调用UTC()方法，但输出时间从GMT时区变为了本地时区
new Date(Date.UTC(2018, 8, 5, 8, 20)); //2018-09-05T08:20:00.000Z GMT时区 参数：年 以0开始的月份 天数 以0开始的小时数 分钟 秒 毫秒(前两者必须，其他可选)
new Date(2018, 8, 5, 08, 20) //2018-09-05T00:20:00.000Z 本地时区
```
　　16、Date.now()方法：返回调用这个方法时的日期和时间的毫秒数。在函数开始和结尾时分别调用这个方法可以计算函数运行的时间。在构造函数的new操作符前添加+操作符也可以达到同样的目的。  
```
console.log(Date.now());
console.log(+new Date());
```
　　17、继承的方法：toString()方法返回带有时区信息的日期和时间，其中时间一般以军用时间（小时范围为0-23）表示。toLocaleString()方法按照与浏览器设置的时区相适应的格式返回日期和格式，具体格式因浏览器而异。这两者的差别仅在调试代码时比较有用，而在显示日期和时间时没有什么价值。valueOf()返回日期的毫秒表示，可以用来比较日期值（先到来的日期的毫秒数小于后到来的日期的毫秒数）。  
```
console.log(new Date(Date.parse("2018/9/5"))); //2018-09-04T16:00:00.000Z
console.log(new Date(Date.parse("2018/9/5")).toString()); //Wed Sep 05 2018 00:00:00 GMT+0800 (中国标准时间)
console.log(new Date(Date.parse("2018/9/5")).toLocaleString()); //2018-9-5 00:00:00
console.log(new Date(Date.parse("2018/9/5")).valueOf()); //1536076800000

console.log(new Date(Date.UTC(2018, 8, 5, 8, 20))); //2018-09-05T08:20:00.000Z GMT时区
console.log(new Date(Date.UTC(2018, 8, 5, 8, 20)).toString()); //Wed Sep 05 2018 16:20:00 GMT+0800 (中国标准时间)
console.log(new Date(Date.UTC(2018, 8, 5, 8, 20)).toLocaleString()); //2018-9-5 16:20:00
console.log(new Date(Date.UTC(2018, 8, 5, 8, 20)).valueOf()); //1536135600000
```
　　18、日期格式化方法：toDateString(): 星期 月 日 年。toTimeString(): 时:分:秒 时区。toLocaleDateString(): 年-月-日。toLocaleTimeString(): 时:分:秒。toUTCString(): 星期, 日 月 年 时:分:秒 时区，还有等价的toGMTString()方法，但不推荐使用。这些字符串格式方法的输出也会因浏览器而异，因此没有哪种方法能够用来在用户界面显示一致的日期信息。  
```
console.log(new Date(Date.parse("2018/9/5")).toDateString()); //Wed Sep 05 2018
console.log(new Date(Date.parse("2018/9/5")).toTimeString()); //00:00:00 GMT+0800 (中国标准时间)
console.log(new Date(Date.parse("2018/9/5")).toLocaleDateString()); //2018-9-5
console.log(new Date(Date.parse("2018/9/5")).toLocaleTimeString()); //00:00:00
console.log(new Date(Date.parse("2018/9/5")).toUTCString()); //Tue, 04 Sep 2018 16:00:00 GMT
console.log(new Date(Date.parse("2018/9/5")).valueOf()); //1536076800000
```
　　19、日期/时间组件方法：UTC日期指的是在没有时区偏差的情况下(将日期转换为GMT时间)的日期值。  
```
var _date = new Date(Date.parse("2018/9/5"));
console.log(_date); //2018-09-04T16:00:00.000Z

console.log(_date.getTime()); //1536076800000 返回表示日期的毫秒数，与valueOf()方法返回值相同
_date.setTime(1536076900000); //以毫秒数设置日期，会改变整个日期
console.log(_date); //2018-09-04T16:01:40.000Z

console.log(_date.getFullYear()); //2018
console.log(_date.getUTCFullYear()); //2018
_date.setFullYear(2017); //参数必需是4位数字
console.log(_date); //2017-09-04T16:01:40.000Z
_date.setUTCFullYear(2017); //参数必需是4位数字
console.log(_date); //2017-09-04T16:01:40.000Z

console.log(_date.getMonth()); //8 月份为0-11
console.log(_date.getUTCMonth()); //8 月份为0-11
_date.setMonth(7); //值必需大于等于0，超过11则增加年份
console.log(_date); //2017-08-04T16:01:40.000Z
_date.setUTCMonth(7); //值必需大于等于0，超过11则增加年份
console.log(_date); //2017-08-04T16:01:40.000Z

console.log(_date.getDate()); //5 天数1-31
console.log(_date.getUTCDate()); //4
_date.setDate(4); //值必需大于等于1，超过该月中应有的天数则增加月份
console.log(_date); //2017-08-03T16:01:40.000Z
_date.setUTCDate(3); //值必需大于等于1，超过该月中应有的天数则增加月份
console.log(_date); //2017-08-03T16:01:40.000Z

console.log(_date.getDay()); //5 返回星期几，0表示星期日，6表示星期六 ？？
console.log(_date.getUTCDay()); //4 返回星期几，0表示星期日，6表示星期六

console.log(_date.getHours()); //0 小时数0-23
console.log(_date.getUTCHours()); //16 小时数0-23
_date.setHours(8); //值必需大于等于0，超过23则增加天数
console.log(_date); //2017-08-04T00:01:40.000Z
_date.setUTCHours(8); //值必需大于等于0，超过23则增加天数
console.log(_date); //2017-08-04T08:01:40.000Z

console.log(_date.getMinutes()); //1 分钟数0-59
console.log(_date.getUTCMinutes()); //1 分钟数0-59
_date.setMinutes(30); //值必需大于等于0，超过59则增加小时数
console.log(_date); //2017-08-04T08:30:40.000Z
_date.setUTCMinutes(30); //值必需大于等于0，超过59则增加小时数
console.log(_date); //2017-08-04T08:30:40.000Z

console.log(_date.getSeconds()); //40 秒数0-23
console.log(_date.getUTCSeconds()); //40 秒数0-23
_date.setSeconds(70); //值必需大于等于0，超过59则增加分钟数
console.log(_date); //2017-08-04T08:31:10.000Z
_date.setUTCSeconds(70); //值必需大于等于0，超过59则增加小时数
console.log(_date); //2017-08-04T08:31:10.000Z

console.log(_date.getTimezoneOffset()); //-480 返回本地时间与UTC时间相差的分钟数，在某地进入夏令时时值有变化

//以下代码报错 ？？
console.log(_date.getMilliSeconds()); //毫秒数
console.log(_date.getUTCMilliSeconds()); //毫秒数
_date.setMilliSeconds();
console.log(_date);
_date.setUTCMilliSeconds();
console.log(_date);
```
　　20、RegExp类型：ECMAScript通过RegExp类型来支正则表达式。  
　　正则表达式的匹配模式支持下列3个标志：  
(1) g: 全局(global)模式，即模式将被应用于所有字符串；  
(2) i: 不区分大小写(case-insensitive)模式；  
(3) m: 多行(multiline)模式，即在达一行文本末尾时还会继续查找下一行中是否存在与模式匹配的项。  
　　模式中使用的所有元字符都必须转义。元字符包括：( [ { \\ ^ $ | ) ? * + . ] }。（两个反斜杠的第一个是转义符，用于看本文档生成的内容，与实际内容无关）  
　　创建正则表达式的方式有两种：字面量形式、构造函数。在构造函数中，在某些情况下需要对字符串进行双重转义，所有元字符都必须双重转义。  
```
//pattern部分可以是任何正则表达式，可包含字符类、限定符、分组、向前查找、引用
//每个正则表达式都可带一个或多个flags，用以表明正则表达式的行为
var expression = / pattern / flags;

//匹配第一个"bat"或"cat"，不区分大小写
var pattern1 = / [bc]at/i //字面量形式
var pattern2 = new RegExp("[bc]at", "i"); //构造函数 参数：要匹配的字符串模式 可选的标志字符串

var re = null, i;
for (var i = 0; i < 10; i++) {
    re = /cat/g; //在ECMAScript3中，多次循环的re共享同一个RegExp实例，因而下一次的执行是在上一次的基础上的；在ECMAScript5中，每次循环都创建新的实例
}
for (var i = 0; i < 10; i++) {
    re = new RegExp("cat", "g"); //在ECMAScript3和ECMAScript5中，每次循环都创建新的实例
}
```
　　21、RegExp实例属性：布尔值global，表示是否设置了g标志；布尔值ignoreCase表示是否设置了i标志；整数lastIndex表示开始搜索下一个匹配项的字符位置，从0算起；布尔值multiline表示是否设置了m标志；正则表达式的字符串表示，source，按照字面量形式而非传入构造函数中的字符串模式返回。  
```
console.log(pattern1.global); //false
console.log(pattern1.ignoreCase); //true
console.log(pattern1.multiline); //false
console.log(pattern1.lastIndex); //0
console.log(pattern1.source); //[bc]at

var text = "cat, bat, sat, fat";
var a = /.at/i;
var b = /.at/g;
```
　　22、RegExp实例方法：捕获组exec()：一个参数：要应用模式的字符串。返回包含第一个匹配项信息的数组或null。返回的数组是Array实例，并额外包含表示匹配现在字符串中的位置的index属性和表示应用正则表达式的字符串的input属性。对该方法而言，即使在模式中设置了全局标志，它每次也只会返回一个匹配项。不设置全局标志，在同一个字符串上多次调用方法将始终返回第一个匹配项的信息，lastIndex值不变；设置全局标志，每次调用方法都会在字符串中继续查找新匹配项，lastIndex值不变在每次调用方法后都会增加。检测字符串是否与模式匹配test()：一个字符串参数。模式与参数匹配则返回true，否则返回false。只想知道目标字符串是否与某个模式匹配、但不需要知道其文本内容，只想知道输入是否有效等则使用此方法。toLocaleString()和toString()方法返回正则表达式的字面量，与创建正则表达式的方式无关。valueOf()方法返回正则表达式本身。  
```
var _exec1 = a.exec(text);
console.log(_exec1.index); //0
console.log(_exec1[0]); //cat
console.log(a.lastIndex); //0
var _exec2 = b.exec(text);
console.log(_exec2.index); //0
console.log(_exec2[0]); //cat
console.log(b.lastIndex); //3
console.log(_exec2.index); //0
console.log(_exec2[0]); //cat
console.log(b.lastIndex); //3

console.log(a.test("cat")); //0

console.log(a.toString()); ///.at/i
console.log(a.toLocaleString()); ///.at/i
console.log(a.valueOf()); ///.at/i
```
　　23、RegExp构造函数属性：最近一次要匹配的字符串input(\$_)，最近一次的匹配项lastMatch(\$&)，最近一次匹配的捕获组(\$+)，input字符串中lastMatch之前的文本leftContext(\$`)，是否所有表达式都使用多行模式multiline(\$*),input字符串中lastMatch之后的文本rightContext(\$')。它们使用于作用域中的所有正则表达式，并且基于所执行的最近一次正则表达式操作而变化。括号内的是短属性名，（反斜杠是转义符，用于看本文档生成的内容，与实际内容无关），但由于大多不是有效的ECMAScript标识符，因此需要通过方括号语法来访问它们。使用这些属性可以从exec()或test()执行的操作中提取出更具体的信息。但并不是所有浏览器都支持它们。除这几个属性外，还有多达9个用于存储捕获组的构造函数属性，访问语法是RegExp.$1，1可以换成2-9，分别用于存储第一到第九个匹配的捕获组，在调用exec()或test()方法时，这些属性会被自动填充。  
```
//创建一个模式：匹配任何一个字符后跟hort，而且把第一个字符放在了一个捕获组中
var text = "this has been a short summer";
var pattern = /(.)hort/g;
if (pattern.test(text)) {
    console.log(RegExp.input); //this has been a short summer
    console.log(RegExp.leftContext); //this has been a 注意最后还有一个空格
    console.log(RegExp.rightContext); // summer 注意最前面有一个空格
    console.log(RegExp.lastMatch); //short
    console.log(RegExp.lastParen); //s
    console.log(RegExp.multiline); //undefined
}
if (pattern.test(text)) {
    console.log(RegExp.$); //this has been a short summer
    console.log(RegExp["$`"]); //this has been a 注意最后还有一个空格
    console.log(RegExp["$'"]); // summer 注意最前面有一个空格
    console.log(RegExp["$&"]); //short
    console.log(RegExp["$+"]); //s
    console.log(RegExp["$*"]); //undefined
}
var pattern = /(..)or(.)/g;
if (pattern.test(text)) {
    console.log(RegExp.$1); //sh
    console.log(RegExp.$2); //t
    console.log(RegExp.$9); //  空
}
```
　　24、模式的局限性（不支持的特性）：匹配字符串开始和结尾的\A和\Z锚、向后查找（lookbehind）、并集和交集、原子组（atomic grouping）、Unicode支持（单个字符除外，如\uFFF）、命名的捕获组、s（single，单行）和x（free-spacing，无间隔）匹配模式、条件匹配、正则表达式注释。  
　　25、Function类型：实际上是对象。每个函数都是Function类型的实例，而且都与其他引用类型一样具有属性和方法。函数名实际上是一个指向函数对象的指针，不会与某个函数绑定。因此一个值是函数的变量，也可以被复制变量值给其他变量，即一个函数可能会有多个名字。  
```
//函数声明语法定义函数
//率先解析函数声明，并使其在执行任何代码之前可用（可以访问）
function func1(num1, num2) {
    return num1 + num2;
}
//函数表达式定义函数
//等到解析器执行到它所在的代码行，才会真正被解释执行
var func2 = function(num1, num2) {
    return num1 + num2;
};
//Function构造函数定义函数，不建议使用
//解析两次代码：第一次解析常规ECMAScript代码，第二次解析传入构造函数中的字符串
var func3 = new Function("num1", "num2", "return num1 + num2");

var func4 = func1;
console.log(func4(10, 10)); //20
func1 = null; //切断func1与函数的联系
console.log(func4(10, 10)); //20 即使func1与函数无关了，但func4也还是指向函数
```
　　26、没有重载：在书3.7.2，文档chapter3的30中简单提到了没有重载的概念。上面讲到，Function的本质是对象，因而将函数名想象为指针，那么，当定义了一个变量，变量指向一个函数，而对这个变量再次声明一个同名函数，那么这个变量就指向这个新的同名函数，而与旧的函数无关了。前面也提到过如果模拟函数重载：定义一个没有明确指定参数的函数，获取函数内置参数arguments的长度或内容，使用switch语句或者if语句进入对应的条件。  
　　函数本身也可以作为值来使用，因此它不仅可以像传递参数一样把一个函数传递给另一个函数（即访问函数的指针而不执行函数，必须去掉函数名后面的括号），也可以将一个函数作为另一个函数的结果返回。  
```
//参数：一个属性名，根据这个属性名来进行排序
function createComparisonFunction(propertyName) {
    return function(object1, object2) { //匿名函数传给sort()方法，参数为要比较的值
        var value1 = object1[propertyName];
        var value2 = object2[propertyName];

        if(value1 < value2) {
            return -1;
        } else if (value1 > value2) {
            return 1;
        } else {
            return 0;
        }
    };
}

var data = [{name: "Z", age: 18}, {name: "N", age: 19}];
data.sort(createComparisonFunction("name"));
console.log(data); //[ { name: 'N', age: 19 }, { name: 'Z', age: 18 } ]
data.sort(createComparisonFunction("age"));
console.log(data); //[ { name: 'Z', age: 18 }, { name: 'N', age: 19 } ]
```
　　27、在函数内部，有两个特殊的对象：arguments和this。还有另一个属性caller。
　　arguments在前面提到过，它是一个类数组对象，包含着传入函数中的所有参数，它还有一个名叫callee的属性，这是一个指针，指向拥有这个arguments对象的函数。在使用递归方法写函数时，返回值为函数，这时arguments.callee()就可以代替函数名，因而当函数名修改后不用再修改函数内容。严格模式下会报错。  
```
//递归方法定义阶乘函数
function factorial1(num) {
    if (num <= 1) {
        return 1;
    } else {
        return num * factorial1(num - 1)
    }
}
function factorial2(num) {
    if (num <= 1) {
        return 1;
    } else {
        //callee指向拥有这个arguments对象的函数，此处arguments.callee()即本函数factorial2
        //如果重新定义这个函数(即不叫factorial2)，也不需要修改内容，而正常完成递归调用
        return num * arguments.callee(num - 1);
    }
}
```
　　this引用的是函数据以执行的环境对象，如当在网页的全局作用域中调用函数时，this对象引用的就是window。  
```
function sayColor() { //在全局作用域中定义函数
    console.log(this.color);
}

color = "red"; //在全局作用域中定义color
sayColor(); //red 在全局作用域中调用函数，this引用全局对象，如果是浏览器，全局对象为window，this.color即为window.color

var obj = {color: "blue"}; //在obj这个对象中定义color
obj.sayColor = sayColor; //将函数赋给对象obj
obj.sayColor(); //blue 在obj作用域中调用函数，this引用obj对象，this.color即为obj.color
```
　　caller：函数对象的属性，保存着调用当前函数的函数的引用。如果是在全局作用域中调用当前函数，值为null。arguments.caller始终返回undefined，而在严格模式下报错。严格模式下也不能为caller属性赋值。在严格模式下这样设置是为了加强这门语言的安全性，这样第三方代码就不能在相同的环境里窥视其他代码了。  
```
function a(arg) {
    b();
}
function b() {
        //console.log(b.caller); //[Function: a]
        console.log(arguments.callee.caller); //[Function: a]
        console.log(arguments.caller); //undefined
    }
a();
```
　　28、函数的属性和方法：属性length和prototype、非继承而来的方法apply()和call()、新定义的bind()方法。  
　　length: 函数希望接收的命名参数的个数，即定义函数时的参数个数。  
```
console.log(a.length); //1
console.log(b.length); //0
```
　　prototype：保存ECMAScript中的引用类型的所有实例方法的真正所在。在创建自定义引用类型及实现继承时，其作用极为重要。且在ECMAScript5中，proto属性不可枚举，因此使用for-in无法发现。  
　　apply()和call()：在特定的作用域中调用函数，实际上等于设置函数体内this对象的值。apply()接收两个参数：在其中运行函数的作用域、参数数组。第二个参数可以是Array的实例，也可以是arguments对象。call()方法接收的参数：this值、参数1、参数2...，在使用call()方法时，传递给函数的参数必须逐个列举出来。实际上，它们真正的用武之地是扩充函数赖以运行的作用域，这样，对象就不需要与方法有任何的耦合关系。  
```
function sum(num1, num2) {
    return num1 + num2;
}
function applySum1(num1, num2) {
    //传入this值作为this值, 全局作用域中调用函数, 则浏览器中this是window对象
    return sum.apply(this, arguments); //传入arguments对象
}
function applySum2(num1, num2) {
    return sum.apply(this, [num1, num2]); //传入数组
}
console.log(applySum1(1, 2)); //3
console.log(applySum1(1, 2)); //3

function callSum1(num1, num2) {
    return sum.call(this, arguments); //传入arguments对象
}
function callSum2(num1, num2) {
    return sum.call(this, [num1, num2]); //传入数组
}
function callSum3(num1, num2) {
    return sum.call(this, num1, num2); //传入每个参数
}
console.log(callSum1(1, 2)); //[object Arguments]undefined
console.log(callSum2(1, 2)); //1,2undefined
console.log(callSum3(1, 2)); //3

function sayColor() { //在全局作用域中定义函数
    console.log(this.color);
}
color = "red"; //在全局作用域中定义colorsayColor，在浏览器中则是window中定义
var obj = {color: "blue"}; //在obj这个对象中定义color
sayColor.apply(this); //red
sayColor.apply(obj); //blue
sayColor.call(this); //red
sayColor.call(obj); //blue
```
　　bind(): 创建一个函数的实例，其this值会被绑定到传给bind()函数的值。  
```
var objC = sayColor.bind(obj);
objC(); //blue 在全局作用域中调用该函数，返回的依旧是obj作用域的结果
```
　　toString()、toLocaleString()、valueOf()：因浏览器不同而返回不同格式的函数代码。  
　　29、基本包装类型：为了便于操作基本类型值，ECMAScript还提供了3个特殊的引用类型：Boolean/Number/String。实际上，当我们定义一各基本类型值时，后台会创建一个对应的基本包装类型的对象，从而让我们能够调用一些方法来操作这些数据，但这个对象只存在于创建基本类型值的瞬间，然后立刻被销毁，因此我们不能为基本类型值添加属性和方法。  
```
//在这句代码执行的瞬间实际上是str = new String("string text"),但当执行后面的代码时，这个对象被销毁
var str = "string text";
```
　　可以显示地调用Boolean/Number/String来创建基本包装类型的对象，但这种做法很容易让人分不清自己在处理基本类型还是引用类型的值，因此只有在绝对必要时才这样做。  
　　30、Boolean类型的实例重写了valueOf()方法，返回基本类型值true或false；重写了toString()方法，返回字符串"true"和"false"。  
```
var val = false;
console.log(val);  //false
console.log(typeof val); //boolean
console.log(val instanceof Boolean); //false
console.log(val instanceof Object); //false
console.log(val && true); //false
console.log(true && val); //false

var boolVal = Boolean(val); //转型函数
console.log(boolVal); //false
console.log(typeof boolVal); //boolean
console.log(boolVal instanceof Boolean); //false
console.log(boolVal instanceof Object); //false
console.log(boolVal && true); //false
console.log(true && boolVal); //false

var objVal = new Boolean(val); //构造函数
console.log(objVal); //[Boolean: false]
console.log(typeof objVal); //object
console.log(objVal instanceof Boolean); //true
console.log(objVal instanceof Object); //true
console.log(objVal && true); //true 布尔表达式中所有对象都会被转换为true
console.log(true && objVal); //[Boolean: false]
```
　　31、Number类型的实例重写了valueOf()方法，返回对象表示的基本类型的数值；重写了toString()和toLocaleString()方法，返回字符串形式的数值。  
　　除了继承的方法外，Number类型还提供了一些用于将数值格式化为字符串的方法：toFixed()、toExponential()和toPrecision()。  
```
var num = 10;

//toString()返回字符串：参数(可选)：几进制
console.log(num.toString()); //10
console.log(num.toString(2)); //1010
console.log(num.toString(8)); //12
console.log(num.toString(10)); //10
console.log(num.toString(16)); //a

//toFixed()按指定的小数位返回数值的字符串表示：参数：小数位数
console.log(num.toFixed(2)); //10.00
console.log(10.005.toFixed(2)); //10.01 不同浏览器舍入规则不同

//toExponential()格式化数值，返回以指数表示法表示的数值的字符串形式：参数(可选)：指定输出结果中的小数位数
console.log(num.toExponential()); //1e+1
console.log(num.toExponential(2)); //1.00e+1

//toPrecision()得到数值的最合适的表示格式：参数：数值的所有数字的位数（不包含指数部分）
console.log(num.toPrecision()); //10
console.log(num.toPrecision(1)); //1e+1
console.log(num.toPrecision(3)); //10.0

```
　　直接实例化Number类型及显示创建Boolean对象：在使用typeof和instanceof操作符测试基本类型数值与引用类型数值时，得到的结果完全不同。  
```
var val = 0;
console.log(val);  //0
console.log(typeof val); //number
console.log(val instanceof Number); //false
console.log(val instanceof Object); //false
console.log(val && true); //0
console.log(true && val); //0

var numVal = Number(val); //转型函数
console.log(numVal); //0
console.log(typeof numVal); //number
console.log(numVal instanceof Number); //false
console.log(numVal instanceof Object); //false
console.log(numVal && true); //0
console.log(true && numVal); //0

var objVal = new Number(val); //构造函数
console.log(objVal); //[Number: 0]
console.log(typeof objVal); //object
console.log(objVal instanceof Number); //true
console.log(objVal instanceof Object); //true
console.log(objVal && true); //true
console.log(true && objVal); //[Number: 0]
```
　　32、String类型：是字符串的对象包装类型。String对象的方法也可以在所有基本的字符串值中访问到。继承的valueOf()、toString()和toLocaleString()方法都返回对象所表示的基本字符串值。String类型的每个实例都有一个length属性，表示字符串中包含多少个字符，并且即使字符串中包含双字节字符（不是占一个字节的ASCII字符），每个字符也仍然算一个字符。  
　　33、字符方法：访问字符串中特定字符的方法：charAt()和charCodeAt()。参数：基于0的字符位置。其中，charAt()方法以单字符字符串的形式返回给定位置的哪个字符（ECMAScript中没有字符类型）。
```
var str = "hello";
console.log(str.charAt(1)); //e 字符串中位置1的字符
console.log(str.charCodeAt(1)); //101 字符串中位置1的字符编码
console.log(str[1]); //e 不是每种浏览器都支持该方法
```
　　34、基于子字符串创建新字符串的方法：slice()、substr()、substring()。参数：起始位置(含)，结束位置(不含)/返回的字符个数(substr)。如果第二个参数为空则输出到字符串结束。这些方法都不改变原字符串。  

序号 | 方法 | slice() | substr() | substring()
---- | ---- | ---- | ---- | ----
0 | 功能 | 基于子字符串创建新字符串 | 基于子字符串创建新字符串 | 基于子字符串创建新字符串
0.1 | 返回值 | 一个基本类型的子字符串值 | 一个基本类型的子字符串值 | 一个基本类型的子字符串值
0.2 | 对原数组的影响 | 不影响 | 不影响 | 不影响
0.3 | 参数1 | 起始位置(含) | 起始位置(含) | 起始位置(含)或结束位置(不含)
0.4 | 参数2 | 结束位置(不含) | 返回的字符个数 | 起始位置(含)或结束位置(不含)
1 | 有1个参数时输出值 | 起始位置(含)到字符串结束 | 起始位置(含)到字符串结束 | 起始位置(含)到字符串结束
2 | 有2个参数时输出值 | 根据参数输出 | 根据参数输出 | 根据参数输出
2.1 | 输出值起始位置 | 参数1 |  参数1 | 参数1和参数2中较小数
2.2 | 输出值结束位置 | 参数2 - 1 |  参数1 + 参数2 - 1 |  参数1和参数2中较大数 - 1
3 | 参数1为负数时被转换的值 | 参数1 + str.length | 参数1 + str.length | 0
4 | 参数2为负数时被转换的值 | 参数2 + str.length | 0 | 0
5 | 2个参数都为0 | 空字符串 | 空字符串 | 空字符串

```
var str = "helloya"; //length = 7
console.log(str.concat(" word", "!")); //helloya word!
console.log(str + " word" + "!"); //helloya word!

console.log(str.slice(1)); //elloya 参数：起始位置(含)  输出起始位置到结束
console.log(str.substr(1)); //elloya 参数：指定字符串的起始位置(含)  输出起始位置到结束
console.log(str.substring(1)); //elloya 参数：指定字符串的起始位置(含)  输出起始位置到结束

console.log(str.slice(1, 3)); //el 参数：起始位置(含)，结束位置(不含)，以第一个参数为开始位置，第二个参数为结束位置
console.log(str.substr(1, 3)); //ell 参数：起始位置(含)，返回的字符个数
console.log(str.substring(1, 3)); //el 参数：指定字符串的起始位置，结束位置(不含)，以较小数为开始位置，较大数为结束位置

console.log(str.slice(-1)); //a 参数值被转换为：参数+length，此处即为-1+7=6，输出该位置到结束
console.log(str.substr(-1)); //a 第一个参数值被转换为：参数+length，此处即为-1+7=6，输出该位置到结束
console.log(str.substring(-1)); //helloya 第一个参数被转换为0，输出该位置到结束，即返回全部字符串

console.log(str.slice(1, -3)); //ell 第二个参数值被转换为：参数+length，此处即为-3+7=4
console.log(str.substr(1, -3)); // 空字符串 第二个参数值被转换为0，即返回包含0个字符的字符串
console.log(str.substring(1, -3)); //h 第二个参数值被转换为0，以较小数为开始位置，较大数为结束位置，则等价于(0, 1)

console.log(str.slice(-1, -3)); // 空字符串 被转换为(-1+7, -3+7)=(6, 4)，开始位置大于结束位置，返回空字符串
console.log(str.substr(-1, -3)); // 空字符串 第二个参数值被转换为0，即返回包含0个字符的字符串，不用考虑第一个参数
console.log(str.substring(-1, -3)); // 空字符串 两个参数都被转换为0，则返回空字符串

console.log(str.slice(0, 0)); // 空字符串
console.log(str.substr(0, 0)); // 空字符串
console.log(str.substring(0, 0)); // 空字符串
```
　　35、字符串位置方法：从字符串中查找子字符串的方法：indexOf()和lastIndexOf()。返回字符串位置或-1。第一个参数是要查找的子字符串，第二个参数 是指定的开始搜索的位置(可选)。如果第二个参数在循环中依次递增，则可以找到字符串中所有匹配的子字符串。  
```
console.log(str.indexOf("l")); //2 字符"l"第一次出现的位置
console.log(str.lastIndexOf("l")); //3 字符"l"最后一次出现的位置
console.log(str.indexOf("l", 4)); //-1 从第4个位置开始向后搜索
console.log(str.lastIndexOf("l", 2)); //2 从第2个位置开始向前搜索

//找到字符串中所有匹配的子字符串
var index = str.indexOf("l"); //找到第一次出现字符的位置
var arr_index = [];
while(index > -1) { //最后一个次搜索结果是未找到该字符，返回-1，跳出循环
    arr_index.push(index);
    index = str.indexOf("l", index + 1); //这一次的搜索是从上一次的搜索结果的下一个字符位置开始的
}
console.log(arr_index); //[ 2, 3 ]
```
　　36、trim()方法：创建字符串的副本，删除前置及后缀的所有空格，然后返回结果，不改变原字符串。Firefox3.5+、Safari5+、Chrome8支持非标准的trimLeft()和trimRight()方法。  
```
var str = "   hel  lo   ";
console.log(str.trim()); //"hel  lo" 删除左右空格
console.log(str.trimLeft()); //"hel  lo   " 删除左空格
console.log(str.trimRight()); //"   hel  lo" 删除右空格
```
　　37、字符串大小写转换：toLowerCase()、toLocaleLowerCase()、toUpperCase()、toLocaleUpperCase()。其中，第一个和第三个方法是借鉴自Java的同名方法，是两个经典的方法；另外两个方法是针对特定地区的实现。对少数语言来说，会为Unicode大小写转换应用特殊规则，因此必须使用针对地区的方法来保证正确的转换。一般来说，在不知道自己的代码将在哪种语言环境中运行的情况下，还是使用针对地区的方法更稳妥一些。  
```
var str = "hello word";
console.log(str.toLowerCase()); //hello word
console.log(str.toLocaleLowerCase()); //hello word
console.log(str.toUpperCase()); //HELLO WORD
console.log(str.toLocaleUpperCase()); //HELLO WORD
var str = "HELLO WORD";
console.log(str.toLowerCase()); //hello word
console.log(str.toLocaleLowerCase()); //hello word
console.log(str.toUpperCase()); //HELLO WORD
console.log(str.toLocaleUpperCase()); //HELLO WORD
```
　　38、在字符串中匹配模式的方法：
　　match()：查找字符串位置。在字符串上调用这个方法，本质上与调用RegExp的exec()方法相同（见上文6.3），它只接受一个参数：一个正则表达式或一个RegExp对象。  
```
var text = "cat, bat, sat, fat";
var pattern = /.at/;
//与pattern.exec(text)相同
var matches = text.match(pattern);
console.log(matches.index); //0
console.log(matches[0]); //cat
console.log(pattern.lastIndex); //0
```
　　search()：查找字符串位置。参数唯一：一个正则表达式或一个RegExp对象。返回字符串中第一个匹配项的索引，如果没有找到则返回-1。始终从字符串开头向后查找。  
```
console.log(text.search(/at/)); //1
console.log(text.search("at")); //1
```
　　replace()：替换字符串。参数：一个正则表达式或一个RegExp对象（这个字符串不会被转换成正则表达式）、一个字符串或者一个函数。  
　　如果第一个参数是字符串，则只会替换第一个子字符串。如果想要替换所有子字符串，则只能提供一个正则表达式，且指定全局标志g。  
　　如果第二个参数是字符串，那么还可以使用一些特殊的字符序列，将正则表达式操作得到的值插入到结果字符串中。$$：$。$&：匹配整个模式的子字符串，与RegExp.lastMatch的值相同。$'：匹配的子字符串之前的子字符串，与RegExp.leftContext的值相同。$`：匹配的子字符串之后的子字符串，与RegExp.rightContext的值相同。$n：匹配第n个捕获组的子字符串，其中n等于0-9，如$1是匹配第一个捕获组的子字符串，如果正则表达式中没有定义捕获组，则使用空字符串。$nn：匹配第nn个捕获组的子字符串，其中nn等于01-99，如$01是匹配第一个捕获组的子字符串，如果正则表达式中没有定义捕获组，则使用空字符串。  
　　第二个参数还可以是一个函数。在只有一个匹配项（即与模式匹配的字符串）的情况下，会向这个函数传递3个参数：模式的匹配项、模式匹配项在字符串中的位置、原始字符串。在正则表达式中定义了多个捕获组的情况下，传递给函数的参数依次是：模式的匹配项、第一个捕获组的匹配项、第二个捕获组的匹配项……，但最后两个参数仍然分别是模式的匹配项在字符串中的位置和原始字符串。  
```
console.log(text.replace("at", "ond")); //cond, bat, sat, fat
console.log(text.replace(/at/, "ond")); //cond, bat, sat, fat
console.log(text.replace(/at/g, "ond")); //cond, bond, sond, fond

console.log(text.replace(/(.at)/g, "word ($1)")); //word (cat), word (bat), word (sat), word (fat)

function htmlEscape(text) {
    return text.replace(/[<>"&]/g, function(match, pos, originalText) {
        switch (match) {
            case "<":
                return "&lt;";
            case ">":
                return "&gt;";
            case "&":
                return "&amp;";
            case "\"":
                return "&quot;";
        }
    });
}
console.log(htmlEscape("<p class=\"greeting\">Hello world!</p>")); //&lt;p class=&quot;greeting&quot;&gt;Hello world!&lt;/p&gt;
```
　　split()：基于指定的分隔符将一个字符串分割成多个子字符串，并将结果放在一个数组中。分隔符可以是字符串，也可以是一个RegExp对象（这个方法不会将字符串看成正则表达式）。可选的第二个参数用于指定的大小，以便确保返回的数组不会超过既定大小。不同浏览器对参数中的正则表达式的支持不同。  
```
var color = "red, blue, green, yellow";
console.log(color.split(",")); //[ 'red', ' blue', ' green', ' yellow' ]
console.log(color.split(",", 2)); //[ 'red', ' blue' ]
console.log(color.split(/[^\,]+/)); //[ '', ',', ',', ',', '' ] 获取包含逗号字符的数组 首尾出现了空字符串是由于通过正则表达式指定的分隔符出现在了字符串的开头和末尾
```
　　 localeCompare()：比较两个字符串，并返回下列值中的一个：
如果字符串在字母表中应该排在字符串参数之前，则返回一个负数（大多数情况下是-1，具体的值要视实现而定）；  
如果字符串等于字符串参数，则返回0；
如果字符串在字母表中应该排在字符串参数之后，则返回一个正数（大多数情况下是1，具体的值同样要视实现而定）。
　　 实现所支持的地区（国家和语言）决定了localeCompare()方法的行为。例如，美国以英语作为ECMAScript实现的标准语言，因此localeCompare()就是区分大小写的，于是大写字母在字母表中排在小写字母前面就成了一项决定性的比较规则，但在其他地区可能不是这种情况。
```
var str = "y";
console.log(str.localeCompare("b")); //1
console.log(str.localeCompare("y")); //0
console.log(str.localeCompare("z")); //-1
```
　　fromCharCode()：接收一个或多个字符编码，然后把它们转换成一个字符串。它是String构造函数本身的静态方法。从本质上看，这个方法与实例方法charCodeAt()执行的是相反的操作。  
```
console.log(String.fromCharCode(104, 101, 108, 108, 111)); //hello
```
　　39.单体内置对象：由ECMAScript实现提供的、不依赖于宿主环境的对象，这些对象在ECMAScript程序执行之前就已经存在。即开发人员不必显示地实例化内置对象，因为它们已经实例化了。例如前面的Object、Array和String。除此之外，还有两个单体内置对象：Global和Math。  
　　40、Global对象：不属于任何其他对象的属性和方法，最终都是它的属性和方法。事实上，没有全局变量或全局函数，所有全局作用域中定义的属性和函数，都是Global对象的属性。例如，isNaN()、ifFinite()、parseInt()、parseFloat()。除此之外，它还包含其他一些方法。  
　　41、URI编码方法：encodeURI()和encodeURIComponent()方法可以对URI(Uniform Resource Identifiers，通用资源标识符)进行编码，以便发送给浏览器。有效的URI中不能包含如空格的某些字符，而这两个URI编码方法用特殊的UTF-8编码替换所有无效字符，从而让浏览器能够接受和理解。其中，encodeURI()主要用于整个URI（如http://www.wrox.com/illegal value.html），而encodeURIComponent()主要用于对URI中的某一段（如前面URI中的illegal value.htm）进行编码。主要区别在于：前者不会对本身属于URI的特殊字符进行编码，例如冒号、正斜杠、问号和井号；而encodeURIComponent()则会对它发现的任何非标准字符进行编码。  
```
var uri = "http://www.wrox.com/illegal value.html";
console.log(encodeURI(uri)); //http://www.wrox.com/illegal%20value.html 除了空格之外的字符其他都不变，空格被替换成了%20
console.log(encodeURIComponent(uri)); //http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.html 替换所有非字母数字字符

var uri = "http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.htm%23start";
console.log(decodeURI(uri)); //http%3A%2F%2Fwww.wrox.com%2Fillegal value.htm%23start 不对%23作处理是因为它表示的井字号#不是使用encodeURI()替换的
console.log(decodeURIComponent(uri)); //http://www.wrox.com/illegal value.htm#start 全部替换为原来的字符，但这个字符串并不是一个有效的URI
```
　　42、eval()：ECMAScript中最强大的方法。就像是一个完整的ECMAScript解析器。只接受一个参数，即要执行的ECMAScript(或JavaScript)字符串。当解析器发现代码中调用该方法时，它会将传入的参数当作实际的ECMAScript语句来解析，然后把结果插入到原位置。通过该方法执行的代码被认为是包含该次调用的执行环境的一部分，因此被执行的代码具有与该执行环境相同的作用域链，这意味着通过该方法执行的代码可以引用在包含环境中定义的变量。但严格模式下不可以访问定义在内部的变量，也不能为eval赋值。在执行用户输入数据的情况时，可能会存在代码注入（即恶意用户输入威胁站点或影城程序安全的代码）。  
```
eval("var a = 'hello';");
console.log(a); //a定义在eval()内，但外部依旧可以访问，但严格模式下报错
```
　　43、Global对象的属性：特殊值undefined、NaN/Infinity、所有原生引用类型的构造函数如Object和Function。且ECMAScript5明确禁止给三个特殊值赋值。  

属性 | 说明
---- | ----
undefined | 特殊值undefined
NaN | 特殊值NaN
Infinity | 特殊值Infinity
Object | 构造函数Object
Array | 构造函数Array
Function | 构造函数Function
Boolean | 构造函数Boolean
String | 构造函数String
Number | 构造函数Number
Date | 构造函数Date
RegExp | 构造函数RegExp
Error | 构造函数Error
EvalError | 构造函数EvalError
RangeError | 构造函数RangeError
ReferenceError | 构造函数ReferenceError
SyntaxError | 构造函数SyntaxError
TypeError | 构造函数TypeError
URIError | 构造函数URIError

　　44、window对象：ECMAScript没有明确指出如何直接访问Global对象，但Web浏览器都是将这个全局对象作为window对象的一部分加以实现的。因此在全局作用域中声明的所有变量和函数都成了window对象的属性。另一种取得Global对象的方法是使用下面的代码：代码创建了一个立即调用的函数表达式，返回this值，在没有明确指定this值的情况下，this值等于Global对象。像这样通过简单地返回this值来取得Global对象，在任何执行环境中都是可行的。  
```
var global = function() {
    return this;
}();
```
　　45、Match对象：保存数学公式和信息的公共位置。  
　　Match对象的属性：  

属性 | 说明
---- | ----
Math.E | 自然对数的底数，即常量e的值
Math.LN10 | 10的自然对数
Math.LN2 | 2的自然对数
Math.LOG2E | 以2为底e的对数
Math.LOG10E | 以10为底e的对数
Math.PI | π的值
Math.SQRT1_2 | 1/2的平方根(即2的平方根的倒数)
Math.SQRT2 | 2的平方根

```
//最大最小值
console.log(Math.min(1, 2, 3)); //1
console.log(Math.max(1, 2, 3)); //3
//查找数组中的最大最小值
console.log(Math.min.apply(Math, [1, 2, 3]));
console.log(Math.max.apply(Math, [1, 2, 3]));

//舍入方法
//向上舍入
console.log(Math.ceil(1.1)); //2
console.log(Math.ceil(1.5)); //2
console.log(Math.ceil(1.9)); //2
console.log(Math.ceil(-1.1)); //-1
console.log(Math.ceil(-1.5)); //-1
console.log(Math.ceil(-1.9)); //-1
//向下舍入
console.log(Math.floor(1.1)); //1
console.log(Math.floor(1.5)); //1
console.log(Math.floor(1.9)); //1
console.log(Math.floor(-1.1)); //-2
console.log(Math.floor(-1.5)); //-2
console.log(Math.floor(-1.9)); //-2
//四舍五入
console.log(Math.round(1.1)); //1
console.log(Math.round(1.5)); //2
console.log(Math.round(1.9)); //2
console.log(Math.round(-1.1)); //-1
console.log(Math.round(-1.5)); //-1
console.log(Math.round(-1.9)); //-2

//随机方法
//随机数：大于等于0小于1
Math.random();

//值 = Math.floor(Math.random() * 可能值的总数 + 第一个可能的值) 从某个整数范围内随机随机选择一个值
Math.floor(Math.random() * 10 + 1); //选择1到10之间的数值(总共10个可能的值:1-10共10个值, 第一个可能值是1)

//随机返回范围内的一个整数，参数：应该返回的最小值、最大值
function selectForm(lowerVal, upperVal) {
    var choices = upperVal - lowerVal + 1; //可能值的总数
    return Math.floor(Math.random() * choices + lowerVal);
}
selectForm(2, 10);

//随机取出数组中一个值
var arr = ["a", "b", "c", "d", "e"];
arr[selectForm(0, arr.length - 1)];
```

属性 | 说明
---- | ----
Math.abs(num) | 返回num的绝对值
Math.exp(num) | 返回Math.E的num次幂
Math.log(num) | 返回num的自然对数
Math.pow(num, power) | 返回num的power次幂
Math.sqrt(num) | 返回num平方根
Math.acos(x) | 返回x的反余弦值
Math.asin(x) | 返回x的反正弦值
Math.atan(x) | 返回x的反正切值
Math.atan2(y, x) | 返回y/x的反正切值
Math.cos(x, power) | 返回x的余弦值
Math.sin(x) | 返回x的正弦值
Math.tan(x) | 返回x的正切值

　　46、构造函数本身就是一个函数，只不过该函数是出于创建新对象的目的而定义的。  

# 第六章 面向对象的程序设计
　　0、变量以下划线_开头，用于表示只能通过对象方法访问的属性。
　　1、面向对象（Object-Oriented, OO）的语言有一个标志：有类的概念，且通过类可以创建任意多个具有相同属性和方法的对象。  
　　2、ECMAScript中有两种属性：数据属性和访问器属性。  
　　3、数据属性：包含一个数据值的位置，在这个位置可以读取和写入值。数据属性有4个描述其行为的特性。  
　　[[Configurable]]：表示能否通过delete删除属性从而重新定义属性，能否修改属性的特性，或者能否把属性修改为访问器属性。直接在对象上定义的属性的这个特性默认true。  
　　[[Enumerable]]：表示能否通过for-in循环返回属性。直接在对象上定义的属性的这个特性默认true。  
　　[[Writable]]：表示能否修改属性的值。直接在对象上定义的属性的这个特性默认true。    
　　[[Value]]：包含这个属性的数据值。读取属性值的时候，从这个位置读；写入属性值的时候，把新值保存在这个位置。这个特性的默认值为undefined。要修改属性默认的特性，必须使用Object.defineProperty()方法，接收三个参数：属性所在的对象、属性的名字、一个描述符对象。其中，描述符(descriptor)对象的属性必须是: configurable、enumerable、writable、value。设置其中的一个或多个值，可以修改对应的特性值。在调用该方法时，如果不指定前面三个属性，它们都默认是false。  
```
var obj1 = {
    name: "Epu" //为name属性指定的值为"Epu"，则前三个默认为true，而[[Vaule]]被设置为"Epu"
}
console.log(obj1.name); //Epu
delete obj1.name;
console.log(obj1.name); //undefined

var obj2 = {};
Object.defineProperty(obj2, "name", {
    configurable: false, //不能从对象中删除属性
    value: "Epu"
});
console.log(obj2.name); //Epu
delete obj2.name;
console.log(obj2.name); //Epu

//再次修改该属性：抛出错误
//可以多次调用该方法修改同一个属性
//但在把configurable特性设置为false后就会有限制了
Object.defineProperty(obj2, "name", {
    configurable: true,
    value: "Epu"
});
```
　　4、访问器属性：不包含数据值，包含一对儿getter和setter函数，但它们都不是必需的。读取访问器属性时，会调用getter函数，该函数负责返回有效的值；在写入访问器属性时，会调用setter函数并传入新值，该函数负责决定如何处理数据。访问器属性有4个特性，它们不能直接定义，必须使用Object.definedProperty()来定义。只指定getter意味着属性不能写，普通模式下尝试写入会被忽略，严格模式下会抛出错误；只指定setter情况相同。在不支持Object.defineProperty()方法的浏览器中不能修改[[Configurable]]和[[Enumerable]]。  
[[Configurable]]: 能否通过delete删除属性从而重新定义属性，能否修改属性的特性，或者能否把属性修改为数据属性。对于直接在对象上定义的属性，这个特性的默认值为true。  
[[Enumerable]]: 能否通过for-in循环返回属性。对于直接在对象上定义的属性，这个特性的默认值为true。  
[[Get]]: 在读取属性时调用的函数，默认值为undefined。  
[[Set]]: 在写入属性时调用的函数，默认值为undefined。  
```
var book = {
    _year: 2004,
    edition: 1
};

Object.defineProperty(book, "year", {
    get: function() {
        return this._year;
    },
    set: function(newValue) {
        if(newValue > 2004) {
            this._year = newValue;
            this.edition += newValue - 2004;
        }
    }
})

book.year = 2005;
console.log(book.edition); //2
console.log(book); //{ _year: 2005, edition: 2 } year是访问器属性，只能点出来，另外两个是数据属性
console.log(book.year); //2005
```
　　5、Object.defineProperties()：通过描述符一次定义多个属性。两个对象参数：第一个对象时要添加和修改其属性的对象，第二个对象的属性与第一个对象中国要添加或修改的属性一一对应。  
```
var book = {};
//定义两个数据属性和访问器属性，最终对象与上一节中相同，但这里的属性是在同一时间创建的
Object.defineProperties(book, {
    _year: {
        value: 2004
    },
    edition: {
        value: 1
    },
    year: {
        get: function() {
            return this._year;
        },
        set: function(newValue) {
            if(newValue > 2004) {
                this._year = newValue;
                this.edition += newValue - 2004;
            }
        }
    }
})

console.log(book.edition); //1
console.log(book); //{} 使用该方法，在不同浏览器里表现不同，最好是点出来
console.log(book.year); //2004
```
　　6、Object.getOwnProtyDescriptor()：获取给定属性的描述符。两个参数：属性所在的对象、要读取其描述符的属性名称。返回值是一个对象：如果是访问器属性，则对象属性有configurable、enumerable、get、set；如果是数据属性，则对象属性有configurable、enumerable、writable、value。在JavaScript中，可以针对包括DOM和BOM对象的任何对象使用该方法。  
```
//对于数据属性_year
var des = Object.getOwnPropertyDescriptor(book, "_year");
console.log(des.value); //2004 最初的值
console.log(des.configurable); //false 默认值
console.log(typeof des.get); //undefined 默认值
//对于访问器属性year
var des = Object.getOwnPropertyDescriptor(book, "year");
console.log(des.value); //undefined 默认值
console.log(des.enumerable); //false 默认值
console.log(typeof des.get); //function 指向getter函数的指针
```
　　7、工厂模式创建对象：软件工程领域一种广为人知的设计模式，它抽象了创建具体对象的过程。优化使用构造函数或对象字面量创建对象的缺点：使用同一个接口创建很多对象，产生大量的重复代码。  
```
function createObj(name, age) {
    var o = new Object();
    o.name = name;
    o.age = age;
    o.sayName = function() {
        console.log(this.name);
    };
    return o;
}

var obj1 = createObj("a", "1");
var obj2 = createObj("c", "1");
```
　　8、构造函数模式创建对象：。构造函数的函数名以大写字母开头，而非构造函数的函数名应以小写字母开头。  
```
//没有显示创建对象、将属性和方法赋给this对象、没有return语句
function CreateObj(name, age) {
    this.name = name;
    this.age = age;
    this.sayName = function() {
        console.log(this.name);
    };
}

var obj1 = new CreateObj("a", "1");
var obj2 = new CreateObj("c", "1");

console.log(obj1.constructor == CreateObj); //true 两个对象都有一个constructor(构造函数)属性，该属性指向CreateObj
console.log(obj1 instanceof CreateObj); //true CreateObj的实例
console.log(obj1 instanceof Object); //true Object的实例
```
　　9、构造函数与其他函数的唯一区别在于调用它们的方式不同。任何函数，只要通过new操作符来调用，就可以作为构造函数；不用new操作符就是普通函数。  
```
function CreateObj(name, age) {
    this.name = name;
    this.age = age;
    this.sayName = function() {
        console.log(this.name);
    };
}

//作为构造函数调用
var obj = new CreateObj("a", "1");
obj.sayName(); //a

//作为普通函数调用
CreateObj("b", "1");
sayName(); //b

//在另一个对象的作用域中调用
var o = new Object();
CreateObj.call(o, "c", "1");
o.sayName(); //c
```
　　10、构造函数的问题：每个方法都要在实例上重新创建一遍。上面实例化的obj1和obj2分别创建了一个sayName()的函数，它们虽然是同名的，但实际上并没有指向同一个Function实例，而是两个不同的Function实例。为了避免这种重复，并且this对象的存在使得根本不用再执行代码前就把函数绑定到对象上，可以将构造函数放到外部来解决该问题。  
　　但是，这种方法又带来了新的问题：在全局作用域中定义的函数sayName()实际上只能被某个对象调用，因而全局作用域有点儿名不副实；当构造函数中有个多个函数时，就需要像上面的sayName一样定义多个全局函数，那么它就不具备封装性了。  
```
console.log(obj1.sayName == obj2.sayName); //false 它们是不同的Function实例

function CreateObj(name, age) {
    this.name = name;
    this.age = age;
    this.sayName = sayName; //不执行函数时不能有括号
}

function sayName() {
    console.log(this.name);
};
```
　　11、原型模式：每个函数都有一个prototype(原型)属性，它是一个指针，指向一个对象，而这个对象时包含可以由特定类型的所有实例共享的属性和方法。使用原型对象将这些信息直接添加到其中，可以让所有对象实例共享它所包含的属性和方法，从而不必在构造函数中定义对象实例的信息。  
　　通过这种方法创建的所有属性和方法都是由实例共享的，因此obj1和obj2访问的是同一组属性和同一个sayName()函数。  
```
function CreateObj() {
}

CreateObj.prototype.name = "Ep";
CreateObj.prototype.age = "18";
CreateObj.prototype.sayName = function() {
    console.log(this.name);
}

var obj1 = new CreateObj();
var obj2 = new CreateObj();

console.log(obj1.sayName == obj2.sayName); //true
```
　　12、原型对象：只要创建了一个新函数，ECMAScript就会根据一组特定的规则为该函数创建一个prototype属性，这个属性指向函数的原型对象。在默认情况下，所有原型对象都会自动获得一个constructor(构造函数)属性，这个属性包含一个指向prototype属性所在函数的指针。通过这个构造函数，还可以继续为原型对象添加其他属性和方法。  
　　创建了自定义的构造函数后，其原型对象默认只会取得constructor属性；其他方法都是从Object继承而来。当调用构造函数创建一个新实例后，该实例内部将包含一个指针（内部属性），指向构造函数的原型对象。ECMA-262第五版中叫这个指针[[Prototype]]。  
　　在所有实现中都无法访问到[[Prototype]]，但可以通过isPrototypeOf()方法来确定。  
　　ECMAScript5增加了Object.getPrototypeOf()方法，返回[[Prototype]]的值。  
　　每当代码读取某个对象的某个属性时，都会执行一次搜索，目标是具有给定名字的属性。搜索首先从对象实例本身开始。如果在实例中找到了具有给定名字的属性，则具有该属性的值；如果没有找到，则继续搜索指针指向的原型对象，在原型对象中查找具有给定名字的属性。如果在原型对象中找到了这个属性，则返回该属性的值。  
```
console.log(CreateObj.prototype.isPrototypeOf(obj1)); //true obj1内部有一个指向CreateObj.prototype的指针，因此返回了true

console.log(Object.getPrototypeOf(obj1) == CreateObj.prototype); //true 确定方法返回的实际对象就是这个对象的原型
console.log(Object.getPrototypeOf(obj1).name); //Ep 获取原型对象中name属性的值
```
　　13、可以通过对象实例访问保存在原型中的值，但不能通过原型对象实例重写原型中的值。当为对象实例添加一个属性时，这个属性会阻止访问原型中的对应属性，但不会修改。使用delete操作符可以完全删除实例属性，从而能够重新访问原型中的属性。  
```
var obj1 = new CreateObj();
console.log(obj1.name); //Ep
console.log(obj1); //CreateObj {}

obj1.name = "Epu";
console.log(obj1.name); //Epu
console.log(Object.getPrototypeOf(obj1).name); //Ep
console.log(obj1); //CreateObj { name: 'Epu' }

delete obj1.name;
console.log(obj1.name); //Ep
console.log(obj1); //CreateObj {}
```
　　14、hasOwnProperty()：检测一个属性是存在于实例中，还是存在于原型中。从Object继承而来，只在给定属性存在于对象实例中时，才会返回true。要取得原型属性的描述符，必须在原型对象上调用前面提到的Object.getOwnPropertyDescriptor()方法。  
```
function CreateObj() {
}

CreateObj.prototype.name = "Ep";
CreateObj.prototype.age = "18";
CreateObj.prototype.sayName = function() {
    console.log(this.name);
}

var obj1 = new CreateObj();
console.log(obj1.hasOwnProperty("name")); //false 原型属性

obj1.name = "Epu";
console.log(obj1.name); //Epu
console.log(obj1.hasOwnProperty("name")); //true 实例属性

delete obj1.name;
console.log(obj1.name); //Ep
console.log(obj1.hasOwnProperty("name")); //false
```
　　15、in操作符：有两种方式使用in操作符：单独使用、在for-in循环中使用。  
　　16、原型与in操作符：在单独使用in操作符时，通常会在通过对象能够访问给定属性时返回true，无论该属性存在于实例中还是原型中。  
```
var obj1 = new CreateObj();
console.log("name" in obj1); //true

obj1.name = "Epu";
console.log("name" in obj1); //true
```
　　17、同时使用hasOwnProperty()方法和in操作符可以确定该属性是存在于对象中还是存在于原型中。前者返回false后者返回true则是原型中属性，两者返回true则是对象/实例中属性  
　　18、在for-in循环时，返回的是所有能够通过对象访问的、可枚举的(enumerated)属性，其中既包括存在于实例中的属性，也包括存在于原型中属性。即使屏蔽了原型中不可枚举属性（即将[[Enumerable]]标记为false的属性）的实例属性也会在for-in循环中返回，因为根据规定，所有开发人员定义的属性都是可枚举的——IE8及之前例外。  
　　19、Object.keys()方法：取得对象上所有可枚举的实例属性。一个参数参数：对象。返回一个包含所有可枚举属性的字符串数组。  
　　Object.getOwnPropertyNames()方法：得到所有实例属性，无论是否可枚举。  
```
console.log(Object.keys(CreateObj)); //[]
console.log(Object.keys(CreateObj.prototype)); //[ 'name', 'age', 'sayName' ]

console.log(Object.getOwnPropertyNames(CreateObj)); //[ 'length', 'name', 'arguments', 'caller', 'prototype' ]
console.log(Object.getOwnPropertyNames(CreateObj.prototype)); //[ 'constructor', 'name', 'age', 'sayName' ]

var obj1 = new CreateObj();
obj1.name = "Epu";
console.log(Object.keys(obj1)); //[ 'name' ]
console.log(Object.getOwnPropertyNames(obj1)); //[ 'name' ]
```
　　20、更简洁的原型语法：将CreateObj.prototype设置为等于一个以对象字面量形式创建的新对象。但此时constructor属性不再指向原来的CreateObj，因为此时本质上完全重写了默认的prototype对象，因此constructor属性也变成了新对象的constructor属性，它指向构造函数，而不是CreateObj函数，因此通过它也无法确定对象的类型。可像代码中那样设置它可以设置回适当的值。但这种方式会导致它的[[Enumerable]]特性被设置为true，然而由于默认情况下原生的constructor属性是不可枚举的，因此在兼容ECMAScript5的JavaScript引擎下，使用Object.defineProperty()方法重设。  
```
function CreateObj() {
}

CreateObj.prototype = {
    //constructor: CreateObj, //如果需要设置constructor属性值指向CreateObj函数的设置方法
    name: "Epu",
    age: 18,
    sayName: function() {
        console.log(this.name);
    }
};

var obj1 = new CreateObj();
console.log(obj1 instanceof Object); //true
console.log(obj1 instanceof CreateObj); //true
console.log(obj1.constructor == Object); //true 释放注释掉的constructor则为false
console.log(obj1.constructor == CreateObj); //false 释放注释掉的constructor则为true

//不要上面代码中的constructor，而这样写，但只适用于兼容ECMAScript5的JavaScript引擎
Object.defineProperty(CreateObj.prototype, "constructor", {
    enumerable: false,
    value: CreateObj
});
```
　　21、原型的动态性。  
```
function CreateObj() {
}

var obj1 = new CreateObj();

CreateObj.prototype = {
    name: "Epu",
    age: 18,
    sayName: function() {
        console.log(this.name);
    }
};

obj1.sayName(); //报错：obj1.sayName is not a function

var obj2 = new CreateObj();

CreateObj.prototype.sayAge = function() {
    console.log(this.age);
}

obj2.sayAge(); //18
```
　　22、实例中的指针仅指向原型，而不指向构造函数。  
　　23、原生对象的原型：所有原生的引用类型都是采用原型模式创建的。所有原生引用类型(Object、Array、String等)都在其构造函数的原型上定义了方法。因此，通过原生对象的原型，不仅可以取得所有默认方法的引用，还可以定义新方法。可以像修改自定义对象的原型一样修改原生对象的原型，因此可以随时添加方法。  
　　但不推荐在产品化的程序中修改原生对象的原型。如果因某个实现中缺少某个方法，就在原生对象的原型中添加这个方法，那么当在另一个支持该方法的实现中可能会导致命名冲突。另外还可能会意外地重写原生方法。  
　　24、原型对象问题：不能为构造函数传递参数，因而所有实例在默认情况下都将取得相同属性值；最大问题是由其共享的本性所导致的。  
　　原型中所有属性是被很多实例共享的，这种共享对于函数非常合适；对于包含属性值的属性一般，毕竟通过在实例上添加一个同名属性可以隐藏原型中的对应属性；但对于包含引用类型值的属性来说，存在很大问题。  
```
function CreateObj() {
}

CreateObj.prototype = {
    name: "Epu",
    age: 18,
    friends: ["a", "b"],
    sayName: function() {
        console.log(this.name);
    }
};

var obj1 = new CreateObj();
var obj2 = new CreateObj();

obj1.friends.push("c");
console.log(obj1.friends); //[ 'a', 'b', 'c' ]
console.log(obj2.friends); //[ 'a', 'b', 'c' ]
console.log(obj1.friends == obj2.friends); //true
```
　　25、构造函数模式和原型模式的组合使用：创建自定义类型的最常见方式。构造函数模式用于定义实例属性，原型模式用于定义方法和共享属性。因此，每个实例有自己的一份实例属性的副本，但同时又共享着对方法的引用，最大限度地节省了内存。并且这种混成模式还支持向构造函数传递参数。  
```
function CreateObj(name, age) {
    this.name = name;
    this.age = age;
    this.friends = ["a", "b"];
}

CreateObj.prototype = {
    constructor: CreateObj,
    sayName: function() {
        console.log(this.name);
    }
};

var obj1 = new CreateObj("a", 1);
var obj2 = new CreateObj("b", 2);

obj1.friends.push("c");
console.log(obj1.friends); //[ 'a', 'b', 'c' ]
console.log(obj2.friends); //[ 'a', 'b' ]
console.log(obj1.friends == obj2.friends); //false
console.log(obj1.sayName == obj2.sayName); //true
```
　　26、动态原型模式：把所有信息封装在构造函数中，而通过在构造函数中初始化原型（仅在必要的情况下），又保持了同时使用构造函数和原型的优点。也就是，可以通过检查某个应该存在的方法是否有效，来决定是否需要初始化原型。  
```
function CreateObj(name, age) {
    this.name = name;
    this.age = age;

    if (typeof this.sayName != "function") {
        CreateObj.prototype.sayName = function() {
            console.log(this.name);
        }
    };

}
var obj1 = new CreateObj("a", 1);
obj1.sayName(); //a
```
　　27、构造函数在不返回值的情况下，默认返回新对象的实例；而添加return后可以重写调用构造函数时返回的值。  
　　28、寄生(parasitic)构造函数模式：创建对象，以相应的属性和方法初始化该对象，然后返回这个对象。在前面的几种模式都不适用的情况下可以使用的方法。基本思想：创建一个函数，其作用仅仅是封装创建对象的代码，然后再返回新创建的对象；但从表面上看，这个函数很像是典型的构造函数。  
　　该模式返回的对象与构造函数或者构造函数的原型属性之间没有关系。即构造函数返回的对象与在构造函数外部创建的对象没有什么不同。因此不能使用instanceof操作符来确定对象类型。因此一般情况下不建议使用这种模式。  
```
function CreateObj(name, age) {
    var obj = new Object();
    obj.name = name;
    obj.age = age;
    obj.sayName = function() {
        console.log(this.name);
    }
    return obj;
}
var obj1 = new CreateObj("a", 1);
obj1.sayName(); //a
```
　　29、在特殊情况下用寄生(parasitic)构造函数模式为对象创建构造函数。  
```
//创建一个具有额外方法的特殊数组，并且不能直接修改Array构造函数
function SpecialArray() {
    //创建数组
    var values = new Array();
    //添加值: 用构造函数接收到的所有参数初始化数组值
    values.push.apply(values, arguments);
    //添加方法
    values.toPipedString = function() {
        return this.join(" | ");
    };
    //返回数组
    return values;
}
var colors = new SpecialArray("red", "blue", "green");
console.log(colors.toPipedString()); //red | blue | green
```
　　30、稳妥构造函数模式：稳妥对象(durable objects)指没有公共属性，其方法不引用this的对象。稳妥对象适合在一些安全的环境中（这些环境中会禁止使用this和new），或者在防止数据被其他应用程序改动时使用。
　　稳妥构造函数遵循与寄生构造函数类似的模式，有两点不同：新创建对象的实例方法不引用this、不适用new操作符调用构造函数。  
　　在下面的例子中，变量obj1中保存的是一个稳妥对象，而除了调用sayName()方法外没有别的方法可以访问其数据成员。即使有其他代码会给这个对象添加方法或数据成员，但也不可能有别的方法访问传入到构造函数中的原始数据。  
```
function CreateObj(name, age) {
    var obj = new Object();
    //这些是相同的
    obj.name = name;
    obj.age = age;
    obj.sayName = function() {
        console.log(name); //没有this
    }
    return obj;
}
var obj1 = CreateObj("a", 1); //没有new
obj1.sayName(); //a
```
　　30、构造函数、原型、实例的关系：每个构造函数都有一个原型对象，原型对象都包含一个指向构造函数的指针，实例都包含一个指向原型对象的内部指针。  
　　31、继承：许多OO语言支持的继承方式：接口继承和实现继承。前者只继承方法签名，后者继承实际的方法。由于函数没有签名，因此ECMAScript只支持实现继承，并且主要依靠原型链实现。  
　　32 、原型链：实现继承的主要方法。基本思想：利用原型让一个引用类型继承另一个引用类型的属性和方法。  
　　原型链的基本概念：如果让原型对象等于另一个类型的实例，则此时的原型对象将包含一个指向另一个原型的指针，相应地，另一个原型中也包含着一个指向另一个构造函数的指针。加入另一个原型又是另一个类型的实例，那么上诉关系依然成立，如此层层递进，就构成了实例与原型的链条。  
　　子类型有时候需要重写超类型中的某个方法，或者需要添加超类型中不存在的某个方法，但不管怎样，给原型添加方法的代码一定要放在替换原型的语句之后。  
　　通过原型链实现继承时，不能使用对象字面量创建原型方法，因为这样做会重写原型链，则这样的原型包含的是一个Object的实例，而非SuperType的实例，则继承语句无效。  
```
function SuperType() {
    this.property = true;
}
SuperType.prototype.getSuperValue = function() {
    return this.property;
}

function SubType() {
    this.subproperty =false;
}

//继承了SuperType：重写原型对象，代之以一个新类型的实例
SubType.prototype = new SuperType();

SubType.prototype.getSubValue = function() {
    return this.subproperty;
}

var instance = new SubType();
console.log(instance.getSubValue()); //false
console.log(instance.getSuperValue()); //true

console.log(instance instanceof Object); //true
console.log(instance instanceof SuperType); //true
console.log(instance instanceof SubType); //true

//重写超类中的方法
SubType.prototype.getSuperValue = function() {
    return false;
}

console.log(instance.getSubValue()); //false
console.log(instance.getSuperValue()); //false

console.log(instance instanceof Object); //true
console.log(instance instanceof SuperType); //true
console.log(instance instanceof SubType); //true

//使用字面量添加新方法，重写原型链，SubType.prototype = new SuperType()无效
SubType.prototype = {
    getSubValue: function() {
        return this.subproperty;
    },
    someOtherMethod: function() {
        return false;
    }
}

console.log(instance.getSubValue()); //false
console.log(instance.getSuperValue()); //false

var instance1 = new SubType();
console.log(instance1.getSubValue()); //false
console.log(instance1.getSuperValue()); //报错
```
　　33、原型链的问题：最主要的问题来自包含引用类型值的原型。在通过原型来实现继承时，原型实际上会变成另一个类型的实例。从而原先的实例属性也顺理成章地变成了现在的原型属性了，而前面提到过包含引用类型值的原型属性会被所有实例共享。  
　　第二个问题：在创建子类型的实例时，不能向超类型的构造函数中传递参数。实际上，应该说是没有办法在不影响所有对象实例的情况下，给超类型的构造函数传递参数。由于这两个问题的存在，实践中很少会单独使用原型链。  
```
function SuperType() {
    this.colors = ["red", "blue", "green"];
}
function SubType() {
}

//继承了SuperType：重写原型对象，代之以一个新类型的实例
SubType.prototype = new SuperType();

var instance1 = new SubType();
instance1.colors.push("black");
console.log(instance1.colors); //[ 'red', 'blue', 'green', 'black' ]

var instance2 = new SubType();
console.log(instance2.colors); //[ 'red', 'blue', 'green', 'black' ]
```
　　34、借用构造函数：在子类型构造函数的内部调用超类型构造函数。  
　　下面例子中使用call()方法（或者apply()方法也可以），实际上是在（未来将要）新创建的SubType实例的环境下调用SuperType构造函数。这样，就会在新SubType对象上执行SuperType()函数中定义的所有对象初始化代码。结果，SubType的每个实例就会具有自己的colors属性的副本了。  
　　优点：在子类型构造函数中向超类型构造函数传递参数。为了确保SuperType构造函数不会重写子类型的属性，可以在调用超类型构造函数后，再添加应该在子类型中定义的属性。  
　　问题：如果只是借用构造函数，则方法都在构造函数中定义，因此函数无法复用。并且在超类型的原型中定义的方法对子类型是不可见的，因此所有类型都只能使用构造函数魔术。因此这种方法也很少单独使用。  
```
function SuperType() {
    this.colors = ["red", "blue", "green"];
}
function SubType() {
    //继承了SuperType
    SuperType.call(this);
    //子类型中定义的属性
    this.age = 18;
}

var instance1 = new SubType();
instance1.colors.push("black");
console.log(instance1.colors); //[ 'red', 'blue', 'green', 'black' ]
console.log(instance1.age); //18

var instance2 = new SubType();
console.log(instance2.colors); //[ 'red', 'blue', 'green' ]
```
　　35、组合继承(combination inheritance)：也叫伪经典继承。将原型链和借用构造函数的技术组合到一块，从而发挥二者之长的一种继承模式。思路：使用原型链实现对原型属性和方法的继承，而通过借用构造函数来实现对实例属性的继承。这样，既通过在原型上定义方法实现了函数复用，又能够保证每个实例都有它自己的属性。  
　　组合继承避免了原型链和借用构造函数的缺陷，融合了它们的优点，称为JavaScript中最常用的继承模式。而且，instanceof和isPrototypeOf()也能够用于识别基于组合继承创建的对象。  
```
function SuperType(name) {
    this.name = name;
    this.colors = ["red", "blue", "green"];
}

SuperType.prototype.sayName = function() {
    console.log(this.name);
}

function SubType(name, age) {
    //继承了属性
    SuperType.call(this, name);
    this.age = age;
}

//继承方法
SubType.prototype = new SuperType();
SubType.prototype.constructor = SubType;
SubType.prototype.sayAge = function() {
    console.log(this.age);
};

var instance1 = new SubType("Ep", 18);
instance1.colors.push("black");
console.log(instance1.colors); //[ 'red', 'blue', 'green', 'black' ]
instance1.sayName(); //Ep
instance1.sayAge(); //18

var instance2 = new SubType("Epu", 19);
console.log(instance2.colors); //[ 'red', 'blue', 'green' ]
instance2.sayName(); //Epu
instance2.sayAge(); //19
```
　　36、原型式继承：ECMAScript5中新增了Object.create()方法规范化了原型式继承。两个参数：用作新对象原型的对象、(可选的)新对象定义额外属性的对象。在没有必要创建构造函数，而只想让一个对象与另一个对象保持类似的情况下，原型式继承时完全可以胜任的。但是包含引用类型值的属性始终都会共享相应的值，就像使用原型模式一样。  
```
//原理
function object(o) {
    function F() {}
    F.prototype = o;
    return new F();
}

//使用Object.create()则是基于上面的原理实现的
var person = {
    name: "Epu",
    friends: ["a", "b"]
};

var person1 = Object.create(person);
person1.name = "per1";
person1.friends.push("c");

var person2 = Object.create(person);
person2.name = "per2";
person2.friends.push("d");

console.log(person.friends) //[ 'a', 'b', 'c', 'd' ]

console.log(person1.friends) //[ 'a', 'b', 'c', 'd' ]
console.log(person1.name) //per1
console.log(person2.friends) //[ 'a', 'b', 'c', 'd' ]
console.log(person2.name) //per2

var person3 = Object.create(person, {
    name: {
        value: "per3"
    }
});
console.log(person3.friends) //[ 'a', 'b', 'c', 'd' ]
console.log(person3.name) //per3
```
　　37、寄生式(parasitic)继承：创建一个仅用于封装继承过程的函数，该函数在内部以某种方式来增强对象，最后再像真的是它做了所有工作一样返回对象。在主要考虑对象而不是自定义类型和构造函数的情况下，寄生式继承也是一种有用的模式。下面例子中使用的object()函数不是必需的，任何能够返回新对象的函数都适用于此模式。  
```
function object(o) {
    function F() {}
    F.prototype = o;
    return new F();
}
function createPerson(original) {
    var clone = object(original); //通过调用函数创建一个新对象
    clone.sayHi = function() { //以某种方式来增强这个对象
        console.log("hi");
    };
    return clone; //返回这个对象
}

var person = {
    name: "Epu",
    friends: ["a", "b"]
};

var person1 = createPerson(person);
person1.sayHi(); //hi
```
　　38、组合继承缺点：无论什么情况下，都会调用两次超类型构造函数：一次是创建子类型原型的时候、另一次是在子类型构造函数内部。子类型最终会包含超类型对象的全部实例属性，但我们不得不在调用子类型构造函数时重写。  
```
function SuperType(name) {
    this.name = name;
    this.colors = ["red", "blue", "green"];
}

SuperType.prototype.sayName = function() {
    console.log(this.name);
}

function SubType(name, age) {
    //继承了SuperType
    //第二次调用SuperType()，在新对象上创建实例属性name/colors
    //屏蔽了第一次调用时原型得到的两个同名属性
    SuperType.call(this, name);

    this.age = age;
}

//第一次调用SuperType()，SubType.prototype得到两个属性：name/colors
//它们都是SuperType的实例属性，但现在位于SubType的原型中
SubType.prototype = new SubType();

SubType.prototype.constructor = SubType;
SubType.prototype.sayAge = function() {
    console.log(this.age);
}
```
　　39、寄生组合式继承：通过借用构造函数来继承属性，通过原型链的混成形式来继承方法。基本思路：不必为了指定子类型的原型而调用超类型的构造函数，我们需要的只是超类型原型的副本。本质上，就是使用寄生式继承来继承超类型的原型，然后再将结果指定给子类型的原型。开发人员普遍认为寄生组合式继承时引用类型最理想的继承范式。  
```
function object(o) {
    function F() {}
    F.prototype = o;
    return new F();
}

//该函数为寄生组合式继承的基本模式
function inheritPrototype(subType, superType) {
    //创建对象：创建超类型原型的副本
    var prototype = object(superType.prototype);
    //增强对象：为创建的副本添加constructor属性，从而弥补因重写原型而失去的默认的该属性
    prototype.constructor = subType;
    //指定对象：将新创建的对象(即副本)赋值给子类型的原型
    subType.prototype = prototype;
}

function SuperType(name) {
    this.name = name;
    this.colors = ["red", "blue", "green"];
}

SuperType.prototype.sayName = function() {
    console.log(this.name);
}

function SubType(name, age) {
    SuperType.call(this, name);
    this.age = age;
}

inheritPrototype(SubType, SuperType);

SubType.prototype.sayAge = function() {
    console.log(this.age);
}

var instance1 = new SubType("a", 18);
console.log(instance1.name); //a
console.log(instance1.age); //18
instance1.sayName(); //a
instance1.sayAge(); //18
instance1.colors.push("black");
console.log(instance1.colors); //[ 'red', 'blue', 'green', 'black' ]

var instance2 = new SubType("b", 19);
console.log(instance2.name); //b
console.log(instance2.age); //19
instance2.sayName(); //b
instance2.sayAge(); //19
console.log(instance2.colors); //[ 'red', 'blue', 'green' ]
```
　　40、小结：ECMAScript支持面向对象（OO）编程，但不使用类或接口。  
　　41、对象可以在代码执行过程中创建和增强，因此具有动态性而非严格定义的实体。  
　　42、在没有类的情况下，可以采用下列模式创建对象：  
　　工厂模式：使用简单函数创建对象，为对象添加属性和方法，然后返回对象。这个模式后来被构造函数模式所取代。  
　　构造函数模式：可以创建自定义引用类型，可以像创建内置对象实例一样使用new操作符。但它的每个成员无法得到复用，包括函数。由于函数可以不局限于任何对象（即与对象具有松散耦合的特点），因此没有理由不在多个对象间共享函数。  
　　原型模式：使用构造函数的prototype属性来指定那些应该共享的属性和方法。  
　　组合使用构造函数模式和原型模式时，使用构造函数定义实例属性，使用原型定义共享的属性和方法。  
　　43、JavaScript主要通过原型链实现继承。原型链的构建时通过将一个类型的实例赋值给另一个构造函数的原型实现的。这样，子类型就能够访问超类型的所有属性和方法，这一点与基于类的继承很相似。  
　　原型链的问题是对象实例共享所有继承的属性和方法，因此不适宜单独使用。解决这个问题的技术是借用构造函数，即在子类型构造函数的内部调用超类型构造函数。这样就可以做到每个实例都具有自己的属性，同时还能保证只使用构造函数模式来定义类型。  
　　使用最多的继承模式是组合继承，这种模式使用原型链继承共享的属性和方法，而通过借用构造函数继承实例属性。  
　　此外，还存在下列可供选择的继承模式：  
　　原型式继承：可以在不必预先定义构造函数的情况下实现继承，其本质是执行对给定对象的浅复制。而复制得到的副本还可以得到进一步改造。  
　　寄生式继承：与原型式继承非常相似，也是基于某个对象或某些信息创建一个对象，然后增强对象，最后返回对象。为了解决组合继承模式由于多次调用超类型构造函数而导致的低效率问题，可以将这个模式与组合模式一起使用。  
　　寄生组合式继承：集寄生式继承和组合继承的优点于一身，是实现基于类型继承的最有效方式。  

# 第七章 函数表达式
　　1、定义函数的方式：函数声明、函数表达式。  
　　2、函数声明重要特征之一：函数声明提升(function declaration hoisting)。即在执行代码之前会先读取函数声明。这意味着可以把函数声明放在调用它的语句后面。  
```
//执行函数
sayHi();
//使用函数声明声明函数
function sayHi() {
}

//非标准的name属性,这个属性的值永远等于跟在function关键字后面的标识符
console.log(sayHi.name);
```
　　3、使用函数表达式创建函数。函数表达式有几种不同的语法形式，下面是最常见的一种。这种情况下创建的函数叫做匿名函数(anonymous function)，因为function关键字后面没有标识符。匿名函数有时候也叫拉姆达函数。匿名函数的name属性是空字符串。函数表达式与其他表达式一样，在使用前必须先赋值，否则会报错。  
```
//执行函数
sayHi(); //报错

//使用函数表达式声明函数
var sayHi = function() {
}
```
　　4、递归：递归函数是在一个函数通过名字调用自身的情况下构成的。下面使用了三种方法来进行递归。  
```
//递归1：使用函数名进行递归
function factorial(num) {
    if (num <= 1) {
        return 1;
    } else {
        //使用函数名进行递归
        return num * factorial(num - 1);
    }
}

//递归2：使用函数内部变量属性进行递归
function factorial(num) {
    if (num <= 1) {
        return 1;
    } else {
        //arguments.callee是一个指向正在执行的函数的指针
        return num * arguments.callee(num - 1);
    }
}

//递归3：定义命名函数表达式，并将之赋值给变量
var factorial = (function f(num) {
    if(num < 1) {
        return 1;
    } else {
        return num * f(num -1);
    }
});

//对3种方法执行相同操作
var fac = factorial;
factorial = null; //切断名称与函数的连接
console.log(fac(4)); //递归1报错，递归2在严格模式下报错，递归3不报错
```
　　5、闭包：指有权访问另一个函数作用域中的变量的函数。创建闭包的常见方式，就是在一个函数内部创建另一个函数。  
　　先来复习一下作用域链：后台的每个执行环境都有一个表示变量的对象：变量对象。全局环境的变量对象始终存在。而像下面compare()函数这样的局部环境的变量对象，则只在函数执行的过程中存在。在创建函数时，会创建一个预先包含全局变量对象的作用域链，这个作用域链被保存在内部的[[Scope]]属性中。当调用该函数时，会为函数创建一个执行环境，然后通过复制函数的[[Scope]]属性中的对象构建起执行环境的作用域链。此后，又有一个活动对象（在此作为变量对象使用）被创建并被推入执行环境作用域链的前端。显然，作用域链本质上是一个指向变量对象的指针列表，它只引用但不实际包含变量对象。  
　　在下面代码中，在compare()执行环境的作用域链中，包含两个变量对象：compare()的活动对象(arguments、val1、val2)处于第1位，全局执行环境的变量对象(compare、result)处于第2位。  
```
function compare(val1, val2) {
    if(val1 < val2) {
        return -1;
    } else if(val1 > val2) {
        return 1;
    } else {
        return 0;
    }
}

var result = compare(5, 10);
```
　　一般来讲，当函数执行完毕后，局部活动对象就会被销毁，内存中仅保存全局作用域。但是，闭包的情况又有所不同。在另一个函数内部定义的函数会将包含函数（即外部函数）的活动对象添加到它的作用域链中。因此，下面的例子中，在createComparisonFunction()函数内部定义的匿名函数的作用域链中，实际上会包含外部函数createComparisonFunction()的活动对象。在匿名函数从createComparisonFunction()中被返回后，它的作用域链被初始化为包含createComparisonFunction()函数的活动对象和全局变量对象。这样，匿名函数就可以访问在createComparisonFunction()中定义的所有变量。更为重要的是，createComparisonFunction()函数在执行完毕后，其活动对象不会被销毁，因为匿名函数的作用域仍然在引用这个活动对象。换句话说，当createComparisonFunction()函数返回后，其执行环境的作用域链会被销毁，但它的活动对象仍然会留在内存中。直到匿名函数被销毁后，createComparisonFunction()的活动对象才会被销毁。  
　　首先，创建的比较函数被保存在变量compareNames中。而通过将compareNames设置为null解除该函数的引用，等价于通知垃圾回收例程将其清除。随着匿名函数的作用域链被销毁，其他作用域（除了全局作用域）也都可以安全地销毁了。  
　　由于闭包会携带包含它的函数的作用域，因此会比其他函数占用更多的内存。过度使用闭包可能会导致内存占用过多，因此只在绝对必要时再考虑使用闭包。  
```
//参数：一个属性名，根据这个属性名来进行判断
function createComparisonFunction(propertyName) {
    return function(object1, object2) { //匿名函数传给sort()方法，参数为要比较的值
        var value1 = object1[propertyName];
        var value2 = object2[propertyName];

        if(value1 < value2) {
            return -1;
        } else if (value1 > value2) {
            return 1;
        } else {
            return 0;
        }
    };
}

//创建函数
var compareNames = createComparisonFunction("name");
//调用函数
console.log(compareNames({name:"N"}, {name:"G"})); //1
//解除对匿名函数的引用，以便释放内存
compareNames = null;
```
　　6、闭包与变量：作用域链的这种配置机制导致闭包只能取得包含函数中任何变量的最后一个值。  
　　下面两个函数，第一个函数会返回一个函数数组，数组中的每个函数看似应该都返回自己的索引值，但实际上由于每个函数的作用域链中都保存着createFunctions()函数的活动对象，而当函数createFunctions()返回后，i的值是10，此时每个函数都引用着保存变量i的同一个变量对象，因此每个函数内部i的值都是10。  
　　在第二个函数中，修改了数组值的返回方式：定义一个匿名函数，并将立即执行该匿名函数的结果赋给数组。这个匿名函数有一个参数num，也就是最终的函数返回值。在调用每个匿名函数时，传入变量i，函数参数按值传递，则i的当前值会复制给参数num。而在这个匿名函数内部，又创建并返回了一个访问num的闭包。这样一来，result数组中的每个函数都有自己num变量的副本，因此就可以返回不同的值了。  
```
function createFunctions() {
    var result = new Array();
    for(var i = 0; i < 10; i++) {
        result[i] = function() {
            return i;
        };
    }
    return result;
}

function createFunctions() {
    var result = new Array();
    for(var i = 0; i < 10; i++) {
        result[i] = function(num) {
            return function() {
                return num;
            };
        }(i);
    }
    return result;
}

var b = createFunctions();
for(var i = 0; i < 10; i++) {
    console.log(b[i]());
}
//10 10 10 10 10 10 10 10 10 10
//0 1 2 3 4 5 6 7 8 9
```
　　7、闭包与this对象：匿名函数的执行环境具有全局性，因此其this对象通常指window（当然，在通过call()或apply()改变函数执行环境的情况下，this就会指向其他对象）。但有时候由于编写闭包的方式不同，这一点可能不会那么明显。  
　　为什么匿名函数取得的是全局作用域的this，而不是其包含作用域或者外部作用域的this对象呢？前面提到过，每个函数在被调用时都会自动取得两个特殊变量：this和arguments。内部函数在搜索这两个变量时，只会搜索到其活动对象为止，因此永远不可能直接访问外部函数中的这两个变量。不过，把外部作用域中的this对象保存在一个闭包能够访问到的变量里，就可以让闭包访问该对象了。  
```
//直接在node.js中运行可能为undefined，在浏览器中运行则为a
var name = "a";

var obj = {
    name: "b",
    getNameFunc: function() {
        return function() {
            return this.name;
        };
    }
};
console.log(obj.getNameFunc()); //a

var obj = {
    name: "b",
    getNameFunc: function() {
        //想访问作用域中的this和arguments对象时必须将该对象的引用保存到另一个闭包能够访问的变量中
        var that = this;
        return function() {
            return that.name;
        };
    }
};
console.log(obj.getNameFunc()()); //b

var obj = {
    name: "b",
    getNameFunc: function() {
        return this.name; //简单返回this.name的值
    }
};
console.log(obj.getNameFunc()); //b
//调用方法钱先加上了括号，虽然加上括号之后，就好像只是在引用一个函数，但this的值得到了位置
console.log((obj.getNameFunc)()); //b
//先执行赋值语句，再调用赋值后的结果，因为这个赋值表达式的值是函数本身，所以this的值不能得到维持
console.log((obj.getNameFunc = obj.getNameFunc)()); //a 需要在浏览器中运行
```
　　8、闭包与内存泄漏：前面提到过，IE9之前的版本对JScript对象和COM对象使用不同的垃圾收集例程，因此在IE中，如果闭包的作用域链中保存着一个HTML元素，那么意味着该元素将无法被销毁。  
　　下面例子中，第一个函数创建了一个作为element元素事件处理程序的闭包，而这个闭包则又创建了一个循环引用。由于匿名函数保存了一个对assignHandler()的活动对象的引用，因此就会导致无法减少element的引用数。只要匿名函数存在，element的引用数至少也是1，因此它所占用的内存就永远不会被回收。  
　　第二个函数对第一个函数作了修改：把element.id的一个副本保存在变量中，并且在闭包中引用该变量消除了循环引用。但仅仅这样还是不能解决内存泄漏的问题。因为闭包会引用包含函数的整个活动对象，而其中包含着element。即使闭包不直接引用element，包含函数的活动对象中也仍然会保存一个引用。因此，有必要把element变量设置为null。这样就能解除对DOM对象的引用，顺利地减少其引用数，确保正确回收其占用的内存。  
```
function assignHandler() {
    var element = document.getElementById("someElement");
    elememt.onclick = function() {
        console.log(elememt.id);
    };
}

function assignHandler() {
    var element = document.getElementById("someElement");
    var id = elememt.id;
    element.onclick = function() {
        console.log(id);
    };
    element = null;
}
```
　　9、JavaScript没有块级作用域的概念：这意味着，在块语句中定义的变量，实际上是在包含函数中而非语句中创建的。  
　　在下面函数中，即使错误地重新声明了同一个变量，也不会改变它的值。JavaScript不会告诉你是否多次声明了同一个变量，除了执行后续声明中的变量初始化外，只会对后续的声明视而不见。匿名函数可以用来模仿块级作用域并避免这个问题。
```
function a() {
    for(var i = 0; i < 10; i++) {
    }
    var i;
    console.log(i);
}
a();
```
　　10、匿名函数模仿块级作用域：以下代码定义并立即调用了一个匿名函数。将函数声明包含在一对圆括号里，表示它实际上是一个函数表达式。而仅随其后的另一对圆括号会立即调用这个函数。  
　　这种技术经常在全局作用域中被用在函数外部，从而限制向全局作用域中添加过多的变量和函数。一般来说，应该尽量少地向全局作用域中添加变量和函数。这种做法也可以减少闭包占用的内存问题，因为没有指向匿名函数的引用。只要匿名函数执行完毕，就可以立即销毁其作用域链了。  
```
(function() {
    //这里是块级作用域
})();
```
　　11、私有变量：严格来讲，JavaScript中没有私有成员的概念；所有对象属性都是公有的。但有私有变量的概念：任何在函数中定义的变量，都可以认为是私有变量，因为不能在函数的外部访问这些变量。私有变量包括函数的参数、局部变量、在函数内部定义的其他函数。  
　　12、特权方法(privileged method)：有权访问私有变量和私有函数的公有方法。有两种在对象上创建特权方法的方式：  
　　13、在构造函数中定义特权方法：特权方法作为闭包有权访问在构造函数中定义的所有变量和函数。在下面例子中，私有变量和私有函数只能通过特权方法来访问，创建MyObject的实例后，除了使用特权方法publicMethod()这一途径外，没有任何办法可以直接访问privateVariable和privateFunction()。  
　　缺点：每个实例都会创建同样一组新方法。使用静态私有变量来实现特权方法可以避免这个问题。  
```
//在构造函数中定义特权方法
function MyObject() {
    //私有变量和私有函数
    var privateVariable = 10;
    function privateFunction() {
        return false;
    }

    //特权方法
    this.publicMethod = function() {
        privateVariable++;
        return privateFunction();
    };
}

//利用私有和特权成员，可以隐藏不应该被直接修改的数据
function Person(name) {
    this.getName = function() {
        return name;
    };
    this.setName = function(val) {
        name = val;
    };
}
var person = new Person("N");
console.log(person.getName()); //N
person.setName("G");
console.log(person.getName()); //G
```
　　14、通过在私有作用域中定义私有变量或函数创建特权方法。在下面例子中，需要注意，这个模式在定义构造函数时并没有使用函数声明，而是使用了函数表达式。函数声明只能创建局部函数，但那并不是我们想要的。出于同样的原因，也没有在声明MyObject时使用var关键字。初始化未经声明的变量，总是会创建一个全局变量。因此，MyObject就成了一个全局变量，能够在私有作用域之外被访问到。  
　　这个模式与在构造函数中定义特权方法的主要区别：私有变量和函数是由实例共享的。由于特权方法是在原型上定义的，因此所有实例都使用同一个函数。而这个特权方法，作为一个闭包，总是保存着对包含作用域的引用。但以这种方式创建静态私有变量会因为使用原型而增进代码复用，但每个实例都没有自己的私有变量。  
```
(function() {
    //私有变量和私有函数
    var privateVariable = 10;
    function privateFunction() {
        return false;
    }

    //构造函数
    MyObject = function() {
    };

    //公有/特权方法
    MyObject.prototype.publicMethod = function() {
        privateVariable++;
        return privateFunction();
    };
})();

//例子
(function() {
    var name = ""; //静态的、由所有实例共享的属性

    Person = function(val) {
        name = val;
    };

    Person.prototype.getName = function() {
        return name;
    };
    Person.prototype.setName = function(val) {
        name = val;
    };
})();

var person1 = new Person("N");
console.log(person1.getName()); //N
person1.setName("G");
console.log(person1.getName()); //G

var person2 = new Person("M");
console.log(person1.getName()); //M
console.log(person2.getName()); //M
```
　　15、多查找作用域链中的一个层次，就会在一定程度上影响查找速度。这是使用闭包和私有变量的一个显眼的不足之处。  
　　16、模块模式(module pattern)：为单例创建私有变量和特权方法。单例(singleton)：只有一个实例的对象。在Web应用程序中，经常需要使用一个单例来管理应用程序级的信息。  
　　如果必须创建一个对象并以某些数据对其进行初始化，同时还要公开一些能够访问这些私有数据的方法，那么就可以使用模块模式。以这种模式创建的每个单例都是Object的实例，因为最终要通过一个对象字面量来表示它。但是一般情况下，单例都是作为全局对象存在的，我们不会把它传递给一个函数。因此，也没有什么必要使用instanceof操作符来检查其对象类型了。  
```
//单例
var singleton = {
    name: value,
    method: function() {
        //方法的代码
    }
};

//模块模式的特权方法
var singleton = function() {
    //私有变量和私有函数
    var privateVariable =10;
    function privateFunction() {
        return false;
    }

    //特权/公有方法和属性
    return {
        publicProperty: true,
        publicMethod: function() {
            privateVariable++;
            return privateFunction();
        }
    };
}();

//对单例进行某些初始化，同时又维护其私有变量的实例
var application = function() {
    //私有变量和函数
    var components = new Array();
    //初始化：aseComponent()函数只是用于展示例子，不用管内容
    components.push(new BaseComponent());

    //公共：其中的方法都是有权访问数组components的特权方法
    return {
        getComponentCount: function() { //返回已注册的组件数目
            return components.length;
        },
        registerComponent: function(component) { //用于注册新组件
            if(typeof component == "object") {
                components.push(component);
            }
        }
    };
}();
```
　　17、增强的模块模式：在返回对象之前加入对其增强的代码。这种增强的模块模式适合那些单例必须是某种类型的实例，同时还必须添加某些属性和（或）方法对其加以增强的情况。  
　　如果上面的例子中，application对象必须是BaseComponent的实例，那么修改代码：在这个重写后的应用程序(application)单例中，修改了命名变量app的创建过程，因为它必须是BaseComponent的实例。这个实例实际上是application对象的局部变量版。此后，又为app对象添加了能够访问私有变量的公有方法，最后一步返回app对象，结果仍然是将它赋值给全局变量application。  
```
var application = function() {
    //私有变量和函数
    var components = new Array();
    //初始化：aseComponent()函数只是用于展示例子，不用管内容
    components.push(new BaseComponent());

    //创建application的一个局部副本
    var app = new BaseComponent();

    //公共接口
    app.getComponentCount: function() { //返回已注册的组件数目
        return components.length;
    };
    app.registerComponent: function(component) { //用于注册新组件
        if(typeof component == "object") {
            components.push(component);
        }
    };
    return app;
}();
```
　　18、小结：使用函数表达式可以无须对函数命名，从而实现动态编程。  
　　19、当函数内部定义其他函数时，就创建了闭包。闭包有权访问包含函数内部的所有变量。  
　　在后台执行环境中，闭包的作用域链包含着它自己的作用域、包含函数的作用域和全局作用域。  
　　通常，函数的作用域及其所有变量都会在函数执行结束后被销毁。  
　　但是，当函数返回了一个闭包时，这个函数的作用域将会一直在内存中保存到闭包不存在为止。  

