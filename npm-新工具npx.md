npm 5.2.0 版本中内置了伴生命令：npx

在传统的命令执行中，我们需要将工具添加到 package.json 的 scripts 配置中，这种方式还需要我们以 -- 方式传递参数；我们也可以使用 alias npmx=PATH=$(npm bin):$PATH, 或者 ./node_modules/.bin/mocha 方式来执行命令

npx 可用来安装 本地安装的命令

比如你安装了一个 webpack-cli   那么你可以直接使用 npx webpack 来执行命令