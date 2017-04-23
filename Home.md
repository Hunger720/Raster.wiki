Welcome to the Raster wiki!

# A Software Raster
  

因为最近项目需要，写了一个简单的光栅化渲染器。这个渲染器使用了计算质心坐标的算法来进行光栅化。
  

### 相关资料
[重心坐标](http://www.baike.com/wiki/%E9%87%8D%E5%BF%83%E5%9D%90%E6%A0%87)<br>
[塞瓦定理](http://www.baike.com/wiki/%E5%A1%9E%E7%93%A6%E5%AE%9A%E7%90%86)<br>
[Software Rasterization Algorithms for Filling Triangles](http://www.sunshine2k.de/coding/java/TriangleRasterization/TriangleRasterization.html)
  
  
  
### 输入输出
示例程序输入一个[obj文件](https://github.com/Hunger720/Raster/blob/master/triangle_depthPix.obj)，包含了一个mesh（顶点坐标为屏幕坐标，即x，y是像素的位置）；输出一个[obj文件](https://github.com/Hunger720/Raster/blob/master/triangle_depth_test.obj)，文件包含光栅化得到的像素信息（对深度进行插值）。

### 图示
* 输入
![input](https://github.com/Hunger720/Raster/blob/master/triangle.png)
* 输出
![input](https://github.com/Hunger720/Raster/blob/master/triangle_pixels.png)


### 项目依赖
+ Eigen
+ OpenMesh