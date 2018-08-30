### dot 前面额对象决定this的实际归属
> javascript 中 函数内部的this, 只有在执行期间才能最终确定this最终代表的是谁。

```
let user = { name: "John" };
let admin = { name: "Admin" };

function sayHi() {
  alert( this.name );
}

// use the same functions in two objects
user.f = sayHi;
admin.f = sayHi;

// these calls have different this
// "this" inside the function is the object "before the dot"
user.f(); // John  这个时候确定了this   (this == user) 
admin.f(); // Admin 这个时候确定了this  (this == admin)

admin['f'](); // Admin (dot or square brackets access the method – doesn't matter)
```
> 上面例子说明，不到最后一刻 你知道this是谁

#### 下面复杂情形
```
let user = {
  name: "John",
  hi() { alert(this.name); },
  bye() { alert("Bye"); }
};

user.hi(); // John (the simple call works)  这里输出正常  

// now let's call user.hi or user.bye depending on the name
(user.name == "John" ? user.hi : user.bye)(); // Error!   这里换了个马甲就不行了
```
> 分解说明下最后一行


