```
ctx.save(); // 存储这个ctx（上下文）
ctx.绘图
ctx.lineTo
ctx.stroke()
ctx.fillRect()
ctx.restore();// 获取存储的ctx，并释放这个ctx  ，中间绘图的部分就是一个临时的ctx， ctx的矩阵设置，颜色，笔触都回复到原始状态

<canvas id="me" width="300" height="400" ></canvas>
var canvas = document.getElementById("me")

canvas 有两个属性 width   height    没有单位
canvas 有三个方法  
getContex(id,any...args)
toDataURL(optional,type,any....)
toBlob(callback,any....)
```