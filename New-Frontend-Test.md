### HTML + CSS部分
1、请罗列出你所知道的 display 属性的全部值。(例如：display: block)  

2、解释一下cookie, sessionStorage和localStorage的区别。

3、设置元素的box-sizing属性值分别为border-box和content-box，其所对应的元素盒模型（盒子模型）有什么区别？

4、页面的HTML结构片段如下  
```html
<div class="parent">
  <div class="child left">1</div>
  <div class="child left">2</div>
  <div class="child left">3</div>
  <div class="child right">4</div>
  <div class="child right">5</div>
  <div class="child right">6</div>
</div>
```
对应的CSS样式如下：  
```css
.parent{width:200px;}
.child{width:50px;height:50px;}
.left{float:left;}
.right{float:right;}
```
请问：  
1. 请简要画出6个子节点的排列情况。  
2. 父节点的高度为多少？



***




### Javascript和jQuery部分

1、阅读下面一段代码：
```javascript
var foo = "Hello"; 
(function() { 
  var bar = " World"; 
  alert(foo + bar); 
})(); 
alert(foo + bar);
```
代码中两个Alert语句的输出结果是什么？


2、下面的语句的返回值是什么？
```javascript
"Welcome To Kaikeba!".split("").reverse().join("");
```


3、(jQuery)你有使用过下面的对象deferredObj吗？列举你知道的deferredObj的方法或说明其用途。
```javascript
var deferredObj = $.ajax(...)
```


4、完成一个数组内容复制的函数duplicate，实现以下功能
```javascript
function duplicate(arr){
  //你的代码


}
duplicate([1,2,3,4,5]); // 返回[1,2,3,4,5,1,2,3,4,5]
```


5、以下两个函数分别在浏览器页面加载的什么时候执行？加载的先后顺序是什么？
```javascript
// 函数1 （jQuery方法）
$(function(){});

// 函数2
window.onload = function() {}
```


6、以下两种函数声明方式有什么区别？你偏向使用哪一种形式？为什么？
```javascript
//声明1
var foo = function(){//Some Codes}

//声明2
function foo(){//Some Codes}
```