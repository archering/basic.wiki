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

canvas 你可以做四件事
（1）用基本的线条勾勒填充绘图
（2）绘制字体
（3）绘制图片
（4）display video inside a canvas

***

####canvas的高级概念

组合composing

```
globalCompositeOperation = type
```

**source-over**　　这是默认设置，新图形（source）会覆盖在原有内容（destination）之上。

**![Image:Canvas_composite_srcovr.png](https://developer.mozilla.org/@api/deki/files/73/=Canvas_composite_srcovr.png)**

**destination-over　　**会在原有内容（destination）之下绘制新图形。

![Image:Canvas_composite_destovr.png](https://developer.mozilla.org/@api/deki/files/68/=Canvas_composite_destovr.png)

**source-in**　　新图形会仅仅出现与原有内容重叠的部分。其它区域都变成透明的。（交汇部分只保留source）

![Image:Canvas_composite_srcin.png](https://developer.mozilla.org/@api/deki/files/71/=Canvas_composite_srcin.png)

**destination-in　　**原有内容中与新图形重叠的部分会被保留，其它区域都变成透明的。（交汇部分只保留destination）

![Image:Canvas_composite_destin.png](https://developer.mozilla.org/@api/deki/files/66/=Canvas_composite_destin.png)

**source-out　　**结果是只有新图形中与原有内容不重叠的部分会被绘制出来。

（不相交部分，只保留source）

![Image:Canvas_composite_srcout.png](https://developer.mozilla.org/@api/deki/files/72/=Canvas_composite_srcout.png)

**destination-out**　　原有内容中与新图形不重叠的部分会被保留。

（不相交部分只保留destination）

![Image:Canvas_composite_destout.png](https://developer.mozilla.org/@api/deki/files/67/=Canvas_composite_destout.png)

**source-atop　　**新图形中与原有内容重叠的部分会被绘制，并覆盖于原有内容之上。

（destination + 相交部分的source）

![Image:Canvas_composite_srcatop.png](https://developer.mozilla.org/@api/deki/files/70/=Canvas_composite_srcatop.png)

**destination-atop　　**原有内容中与新内容重叠的部分会被保留，并会在原有内容之下绘制新图形

（相交部分的destination + source）

![Image:Canvas_composite_destatop.png](https://developer.mozilla.org/@api/deki/files/65/=Canvas_composite_destatop.png)

**lighter　　**两图形中重叠部分作加色处理。（相交部分做色彩叠加处理）

![Image:Canvas_composite_lighten.png](https://developer.mozilla.org/@api/deki/files/69/=Canvas_composite_lighten.png)

**darker　　**两图形中重叠的部分作减色处理。

![Image:Canvas_composite_darken.png](https://developer.mozilla.org/@api/deki/files/64/=Canvas_composite_darken.png)

**xor　　**重叠的部分会变成透明。

![Image:Canvas_composite_xor.png](https://developer.mozilla.org/@api/deki/files/74/=Canvas_composite_xor.png)

**copy**　　只有新图形会被保留，其它都被清除掉。

![Image:Canvas_composite_copy.png](https://developer.mozilla.org/@api/deki/files/63/=Canvas_composite_copy.png)



### 裁剪 [**Clipping paths**](https://developer.mozilla.org/zh-CN/docs/Web/API/Canvas_API/Tutorial/Compositing#Clipping_paths)

>**裁切路径和普通的 canvas 图形差不多，不同的是它的作用是遮罩，用来隐藏没有遮罩的部分**

```
clip()
```

```
 6   // Create a circular clipping path
 7   ctx.beginPath();
 8   ctx.arc(0,0,60,0,Math.PI*2,true);
 9   ctx.clip();
```


