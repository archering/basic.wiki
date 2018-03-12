ECMAScript2015 vs ES6 

（1）标准委员会决定，标准在每年的 6 月份正式发布一次，作为当年的正式版本
（2）ES6 的第一个版本在 2015 年 6 月发布了，正式名称就是《ECMAScript 2015 标准》（简称 ES2015）。
（3）2016 年 6 月，小幅修订的《ECMAScript 2016 标准》（简称 ES2016）如期发布，这个版本可以看作是 ES6.1 版，因为两者的差异非常小（只新增了数组实例的includes方法和指数运算符），基本上是同一个标准。
（4）2017 年 6 月发布 ES2017 标准。

> ES6 既是一个历史名词，也是一个泛指，含义是 5.1 版以后的 JavaScript 的下一代标准，涵盖了 ES2015、ES2016、ES2017 等等，而 ES2015 则是正式名称，特指该年发布的正式版本的语言标准。

由于目前并不是所有浏览器都支持ES6,所以需要借助工具将ES6编写的程序转成ES5的代码。Babel是目前广泛使用的转码器，他是一个第三方开发的jvascript库，运行在node下。

> 在unix like的操作系统上，常常能看到.bashrc 或者shrc .bowerrc等 rc文件，这个rc的全称是 “run command”。 脚本程序在启动阶段通常会首先读取rc文件。

Babel 的配置文件是.babelrc，存放在项目的根目录下。使用 Babel 的第一步，就是配置这个文件。

该文件用来设置转码规则和插件，基本格式如下。
 ```
{
  "presets": [],
  "plugins": []
}
```
presets字段设定转码规则，官方提供以下的规则集，你可以根据需要安装。

# 最新转码规则
```
$ npm install --save-dev babel-preset-latest
```
# react 转码规则
```
$ npm install --save-dev babel-preset-react
```
然后，将这些规则加入.babelrc。
```
  {
    "presets": [
      "latest",
      "react"
    ],
    "plugins": []
  }
```

注意，以下所有 Babel 工具和模块的使用，都必须先写好.babelrc。 Babel 6.0 开始，不再直接提供浏览器版本，而是要用构建工具构建出来.



#### ES6新增let，const 和块级作用域




箭头函数 Arrow Functions

当你只需要一个只有一个参数的简单函数时，可以使用新标准中的箭头函数，它的语法非常简单：标识符=>表达式

    // ES5
    var selected = allJobs.filter(function (job) {
      return job.isSelected();
    });
    // ES6
    var selected = allJobs.filter(job => job.isSelected());