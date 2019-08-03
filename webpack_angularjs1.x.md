## 环境安装和准备工作

（1）创建一个项目

     npm init -y

（2）创建文件夹和必要的文件
    
     mkdir src config

     touch index.html

     touch src/app.js

（3）安装webpack
   
     npm install --save-dev webpack

（4）babel

    npm install --save-dev babel-loader @babel/core

    npm install @babel/preset-env --save-dev

    touch .babelrc   //根目录创建.babelrc

.babelrc里面写
    
    {
        "presets" : ["@babel/preset-env"]
    }




