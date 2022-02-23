## 第一课：线性代数回顾  
### 向量点乘作用  
![](https://github.com/He-Jia-Hui/note/blob/068c95cda4a8e243310a9d6b7d27beb753bd74b5/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course1-1.png)  
计算法线与向量夹角，计算向量投影，分解向量为与投影方向垂直向量和与平行的向量，计算两向量是否接近  
![](https://github.com/He-Jia-Hui/note/blob/dcb02745033c3dea6205c9d96658addd65bfbf47/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course1-2.png)  
计算两向量方向相反还是相同
### 向量叉乘作用  
根据两向量建立坐标系，两同向向量相叉乘为0向量  
![](https://github.com/He-Jia-Hui/note/blob/d04e2f04c86fcbf1cc03ccda342143acf8b89103/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course1-3.png)  
可用于判断向量在令一向量的左边还是右边，如图中  
**b(2,4,0) x a(-1,4,0)=**  
![](https://github.com/He-Jia-Hui/note/blob/5fded5c65ea1aa3e01a85abf8ffc3ae17e29f71b/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course1-4.png)  
**=(0,0,12)方向由屏幕向外**  
亦可以判断某点是否在三角形内，如由  
**ABxAP与BCxBP与CAxCP方向均为屏幕向外(同向)则P在▲ABC内**  
在边上：其中一个叉乘为0，其他叉乘同向  
### 矩阵相乘  
没有交换律，有分配律和结合律  
**2d用于求关于y轴镜像**  
![](https://github.com/He-Jia-Hui/note/blob/ffe155d289518dee93f186dfeddb8f99b56623c8/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course1-5.png)  
还可用于替换向量点乘和叉乘  
![](https://github.com/He-Jia-Hui/note/blob/c20f6aef7f01b1bbda28dfb67edfd0e84b30ea0a/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course1-6.png)  
## 第二课：变换  
### 缩放  
![](https://github.com/He-Jia-Hui/note/blob/35b6e3a38651a8ce9e7751985ac6130c2678028a/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-1.png)
### 镜像  
![](https://github.com/He-Jia-Hui/note/blob/4fa13c0eeabfb55440afa392aa92d6afaf5eaaa9/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-2.png)
### 简单拉伸
![](https://github.com/He-Jia-Hui/note/blob/71d52c6a029bab0674b536e47182e49ba7fb52d1/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-3.png)  
### 绕o点逆时针旋转  
![](https://github.com/He-Jia-Hui/note/blob/aeeb41864cb59735223ee550da56c9ada3e334bb/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-4.png)
![](https://github.com/He-Jia-Hui/note/blob/aeeb41864cb59735223ee550da56c9ada3e334bb/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-5.png)