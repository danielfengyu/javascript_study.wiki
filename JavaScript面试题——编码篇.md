
//找出数字数组中最大的元素（使用Match.max函数）

  `function findMax(arr){`
     `var max = arr[0];`
     `for(var i = 1, len = arr.length; i < len; i++){`
        `max = Math.max(max,arr[i]);`
     `}`
     `console.log	(max);`
  `}`

//转化一个数字数组为function数组（每个function都弹出相应的数字）

`function arr2FunArr(arr){`
    `var funcs = [];`
    `arr.forEach(function(data,index){`
        `funcs[index] = function(){alert(data)};`
    `});`
    `return funcs;`
`}`

//利用JavaScript打印出Fibonacci数（不使用全局变量）

`function fabnaci(n){`//递归
    `if( n <= 2){`
        `return 1;`
    `}`
    `return  fabnaci(n-1) + fabnaci(n-2) ;`
`}`


`function fibonaci(n){//递推法`
    `if(n <= 2){`
        `return 1;`
    `}`
    `var n1 = 1 , n2 = 1, sn;`
    `for(var i = 0; i < n-2; i++){`
        `sn = n1 + n2;`
        `n1 = n2;`
        `n2 = sn`
    `}`
    `return sn;`
`}`

//实现如下语法的功能：var a = (5).plus(3).minus(6); //2

`Number.prototype.plus = function(a){`
    `return this + a;`
`}`

`Number.prototype.minus = function(a){`
    `return this - a;`
`}`

//实现如下语法的功能：var a = add(2)(3)(4); //9

`function add(num) { `
    `function _add(args) {`
       `num += args;`
       `return arguments.callee;`
    `}`
`_   add.valueOf = function () {`
       `return num;`
    `};`
    `return _add;`
`}`

`var add = function (num) {`
    `var fn= function(args) {`
        `num+=args;`
        `return fn;`
    `}`
    `fn.toString = fn.valueOf = function() { return num; };`
    `return fn;`
`}`