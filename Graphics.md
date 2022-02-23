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
### 平移  
![](https://github.com/He-Jia-Hui/note/blob/8613129715551798aabbde9308f50337fb940101/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-6.png)  
平移操作不属于线性变换，为了把所有的变换以相同方式表示，引入了齐次坐标，增加了一个维度，其中点所增加的维度数值为1，向量为0，这是因为向量经过平移变换如图中
乘以一个平移变换矩阵得到的还是向量本身，0保证了这点  
![](https://github.com/He-Jia-Hui/note/blob/f4d9ad04a7eab70e7eeb0db2ab61497968db4b2e/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-7.png)  
![](https://github.com/He-Jia-Hui/note/blob/6836917919cd108778d2a4875ddbe900ea6d8c3b/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-8.png)  
点加点转化后为定义为中点  
![](https://github.com/He-Jia-Hui/note/blob/a4c3a049dea21a80be8ab208aab2e01258036fed/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-9.png)  
### 逆变换  
乘以对应正变换的逆矩阵  
### 变换组合  
变换矩阵相乘，顺序相当重要，对于变换顺序和乘法排列如图所示  
![](https://github.com/He-Jia-Hui/note/blob/c3752cc8e649eb6e36e5ec1e0611f866b8acf636/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-10.png)  
![](https://github.com/He-Jia-Hui/note/blob/569d86d3114f86143e4780cb705b07cdf7af921c/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-11.png)  
### 绕任意点旋转  
![](https://github.com/He-Jia-Hui/note/blob/901c9c6e2c232bdd4c3b6d8a27590f1368a645e9/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-12.png)  
### 三维坐标变换  
![](https://github.com/He-Jia-Hui/note/blob/7de1db600492a2cfdcb0744fd41a33c5b5c32172/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course2-13.png)  
不管几维，都是先做线性变换后做平移变换  
## 第三课观测变换  
![](https://github.com/He-Jia-Hui/note/blob/b89c5aedc49b7b0b329ab32a162bc305aebd4560/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course3-1.png)  
反向旋转矩阵规律  
三维旋转  
![](https://github.com/He-Jia-Hui/note/blob/198093ffbcd1f7b7d6671946731b857ef47702f9/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6/course3-2.png)
### 视图变换  

### 投影变换  
