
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