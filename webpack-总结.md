## webpack核心功能：
1. 模块划分
2. 按照模块的依赖顺序将多个module合并成一个bundle文件，在浏览器上运行。

## webpack支持目前已知的三种主要module系统
1. commonJS
2. AMD
3. ES6(ES2015,import,export)


## webpack的运行依赖一个webpack.config.js的配置文件。
这个配置文件基本结构和关键点是：

var config = {

    entry:"./src/index.js",//入口文件地址 （相对路径，相对webpack.config.js）

    output:{
        path:path.resolve(__dirname,"dist"), //(绝对路径) 合并文件bundle.js 地址
        filename:"bundle.js"//合并输出文件的名字
    }

}

***
##### _babel 是一个node编译库（Babel is a JavaScript compiler），用来将ES6，ES7 转成目前浏览器支持的ES5_
##### _webpack 是一个node程序 用js写成，作用是将多个划分好的模块（js文件）合并成一个bundle_

如何使用babel，先要知道三个物件

babel-loader ： Teach babel how to work with webpack

babel-core :   Knows how to take in code,parse it, and generate some output code (输入输出机制)

babel-preset-env: 根据具体的语法规则将ES6/7/8转成 ES5, (BABEL的本职工作)

webpack仅仅能明白和理解纯javascript，要想使webpack能处理其他语言或者不同版本的语言，比如css（css-loader），typscript(ts-loader)，ES2016 ... 就需要一个预处理程序读取这些文件并将它们转成webpack能理解的东西。
webpack在它的配置文件中添加了一个module 属性，用于支持这种特性，当然可以支持多个。webpack文档专门有一节说明这个和用法。

**module.rules** allows you to specify several loaders within your webpack configuration

#### webpack 可以同时支持在一个项目里面使用多个module system 

***
webpack   module
```
	module:{
		rules:[
			{
				use:"babel-loader",
				test:/\.js$/
			},
			{
				use:["style-loader","css-loader"], //从右往左执行，先依赖css-loader处理，再依赖style-loader处理
				test:/\.css$/
			}
		]
	}
```

***
ES6 中import 有两种：
一种是引入并引用，需要module 显示的export default divi
```
import divi from "./divide"
```
另一种是引入并执行,不引用这里面的对象
```
import "./image_viewer";//引入并执行相关代码
```

