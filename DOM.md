# DOM
严格来说SCRIPT的TYPE属性应该设置为application/javascript，但是由于IE不支持这个，所以平时我们不得不写成text/javascript或者直接去掉type。

# JavaScript 的基本类型
## Number
在JavaScript里所有的Number都是浮点型的，当声明一个数字变量的时候，记得不要使用任何引号。
## String
JavaScript里声明字符串特别简单，和其它语言一样，在JS里使用单引号或双引号都可以。
## Boolean
布尔类型用于条件判断，布尔类型是只有2个值：true和false。任何使用逻辑操作符的比较都会返回布尔值。

“===”也是比较操作符，不仅比较数值，还比较类型。
## Function
函数是特殊的对象。
## Array
数组也是特殊的对象，它包含了一批值（或对象），访问这些数据的话需要使用数字索引
## Object
一个对象是一个key-value的集合，和数组相似，唯一的不同是你可以为每个数据定义一个名称。
# CSS
基本的CSS属性名称，唯一区别是CSS属性的名称如果带有-的话.

# Event
DOM和JavaScript语言是2个单独的东西，浏览器事件是DOM API的一部分，而不是JavaScript的一部分。

## 事件模型
* W3C模型：

`// 格式：target.addEventListener( type, function, useCapture );  `
`// 例子:  `
`var myIntro = document.getElementById('intro');`
`myIntro.addEventListener('click', introClick, false);`

* IE模型：

`// 格式: target.attachEvent ( 'on' + type, function );  `
`// 例子:  `
`var myIntro = document.getElementById('intro');`
`myIntro.attachEvent('onclick', introClick);`

为了夸浏览器兼容：

`function addEvent(elem, type, fn) {`
    `if (elem.attachEvent) {`
        `elem.attachEvent('on' + type, fn);`
        `return;`
    `}`
    `if (elem.addEventListener) {`
        `elem.addEventListener(type, fn, false);`
    `}`
`}`

该函数首先检查attachEvent和addEventListener属性，谁可以就用谁，这两种类型的模型都支持删除句柄功能，参考下面的removeEvent函数。