# 第一章

## 网格表示

三角形网格的编码：一对矩阵

```c++
Eigen::MatrixXd V;//存储顶点坐标
Eigen::MatrixXi F;//F的值表示顶点索引，顺序表示三角形的方向
```

优点：

1. 它内存高效且缓存友好

2. 使用索引而不是指针大大简化了调试

3. 数据可以简单地复制和序列化

   网格的读取

   OFF文件->OBJ文件

   ```c++
   igl::readOFF(TUTORIAL_SHARED_PATH "/cube.off", V, F);//读取网格，填充V、F
   igl::writeOBJ("cube.obj",V,F);
   ```

   

## 可视化表面

​	基于glfw的openGL查看器来可视化表面

```c++
#include <igl/readOFF.h>
#include <igl/opengl/glfw/Viewer.h>

Eigen::MatrixXd V;    
Eigen::MatrixXi F;   //表示网格

int main(int argc, char *argv[])
{
  // Load a mesh in OFF format
  igl::readOFF(TUTORIAL_SHARED_PATH "/bunny.off", V, F);

  // Plot the mesh
  igl::opengl::glfw::Viewer viewer; //加载查看器
  viewer.data().set_mesh(V, F);     //网格输入到查看器上
  viewer.launch();               //创建Viewer窗口
}
```

## 交互

示例103，通过键盘“1”、“2”切换不同的图形

```c++
bool key_down(igl::opengl::glfw::Viewer& viewer, unsigned char key, int modifier)
{
  if (key == '1')
  {
    viewer.data().clear();
    viewer.data().set_mesh(V1, F1);
    viewer.core.align_camera_center(V1,F1);
  }
  else if (key == '2')
  {
    viewer.data().clear();
    viewer.data().set_mesh(V2, F2);
    viewer.core.align_camera_center(V2,F2);
  }
  return false;
}
```

key_down在viewer中register

```c++
viewer.callback_key_down = &key_down;
```

## 标量场可视化

颜色（RGB）与面或者顶点关联

```C++
viewer.data().set_colors(C)//C是C*3矩阵，行数需要跟面数或者顶点数一样多
```

顶点标量场可以使用`set_data`函数直接可视化：

```c++
viewer.data().set_data(D);//
```

## 叠加层

绘制点

```c++
viewer.data().add_points(P,Eigen::RowVector3d(r,g,b));
//P是P*3的矩阵，表示点的坐标；  点的颜色
```

绘制线

```c++
viewer.data().add_edges(P1,P2,Eigen::RowVector3d(r,g,b));
```

绘制标签

```c++
viewer.data().add_label(p,str);
//在P处绘制标签
```

绘制网格的边界框

```c++
Eigen::Vector3d m = V.colwise().minCoeff();
Eigen::Vector3d M = V.colwise().maxCoeff();
//可以通过取colwise 最大值和最小值来找到网格的边界框
```



## 菜单

ImGui？？？

## 多重网格

选择网格

viewer.selected_data_index是网格的索引



## 多重视图

Viewer视图核心Viewer::append_core()，每个核心分配唯一的`unsigned int` **id** 

调用Viewer::core(id)访问核心

# 第二章：离散几何量和算子

## 法线

表面法线：渲染表面的基本量

逐面计算法线：与三角形平面正交的向量	

逐顶点计算法线：计算法线存储在顶点上，在三角形内部插值产生平滑的渲染

## 高斯曲率

高斯曲率是主曲率的乘积

三角形网格的离散高斯曲率

![image-20220504020252622](C:\Users\Heisenberg\AppData\Roaming\Typora\typora-user-images\image-20220504020252622.png)

## 曲率方向

## 梯度

## 拉普拉斯

# 第三章：矩阵和线性代数



## 切片

igl::slice(A,R,C,B)函数：根据R跟C切割A并赋值给B

igl::slice_into(B,R,C,A) 函数：把B（j*k）赋给A的子矩阵

## 排序

## 拉普拉斯方程

## 线性等式约束

## 二次规划

## 特征分解
