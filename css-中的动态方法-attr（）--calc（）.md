当用户打印页面时将页面链接显示出来

attr  用来获取相应选择器html上的属性值，默认返回一个字符串， css3 之后允许返回多种类型.
```
@media print {     
    a:after {     
    content: " (link to " attr(href) ") ";     
    }     
 } 
```  