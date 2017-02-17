AMD 是 RequireJS 在推广过程中对模块定义的规范化产出
CMD 是 SeaJS 在推广过程中对模块定义的规范化产出
CommonJS Modules/2.0 规范，是 BravoJS 在推广过程中对模块定义的规范化产出

目的都是 JavaScript 的模块化开发

区别：

1. 对于依赖的模块，AMD 是 **提前执行**，CMD 是 **延迟执行**。不过 RequireJS 从2.0开始，也改成可以延迟执行（根据写法不同，处理方式不同）。CMD 推崇 as lazy as possible.
2. CMD 推崇 **依赖就近**，AMD 推崇 **依赖前置**。

> //CMD

>define(function(require, exports, module) { 

>    var a = require('./a');

>    a.doSomething();

>// 此处省略 100 行

>    var b = require('./b');// 依赖可以就近书写

>    b.doSomething();

>})
***
>//AMD 默认推荐的是

>define(['./a', './b'], function(a,b){ //依赖必须一开始就写好

>a.doSomething();

>// 此处省略 100 行

>b.doSomething();

>})

