there are seven language types in JavaScript. Six of them are called “primitive”, because their values contain only a single thing (be it a string or a number or whatever).

javascript 中有7中类型的数据， 其中6中被称为基本数据类型。


## Computed properties  可计算的属性，即这个属性是经过运算后加上去的。

>  一般情况下，我们都是这样给一个 object 赋值的
```
var obj = {
   name:"zhang"
}
```
> 其实你也可以这样 

```
var varstr = "age";
var obj = {
   name:"zhang",
   [varstr]:99
}

obj.age // 99
```
```
let bag = {
  [fruit + 'Computers']: 5 // bag.appleComputers = 5
};
```
