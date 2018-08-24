python本身及各种库有众多版本，现在各种开源项目基于不同版本的python和库进行开发。所以很难在服务器上配置一个统一的python环境满足所有用户的需求，即使一个用户在不同项目的开发中中也会用到不同的python版本和调用不同版本的库。anaconda可以方便得为每一位用户的每一个项目配置专门的python环境。所以我们的集群里安装了anaconda环境。本文以机器学习常用的tensorflow库安装为例，向大家介绍服务器中anaconda配置python环境的方法。
一. Anaconda安装
为了方便用户使用，现已将Anaconda安装在/usr/local/binaries4nodes/anaconda3目录下，所有用户均可调用执行。
使用方法
根目录下，修改~/.bashrc，添加anaconda的bin目录到PATH：

注意，如果之前定义了PYTHONPATH,需要注释掉并source .bashrc文件。 否则开启anaconda时会发生冲突。

保存并source .bashrc文件, anaconda环境已在个人账户下配置完成；

下面一部分操作不是必须操作================================
查看conda版本：
$ conda --version
conda 4.4.10
列出安装的包：
$ conda list
...
更新包：
$ conda update conda
...
官方下载更新工具包的速度很慢，所以继续添加清华大学提供的Anaconda仓库镜像，在终端或cmd中输入如下命令进行添加
$ conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
$ conda config --set show_channel_urls yes
之后会自动在用户根目录生成“.condarc”文件，Centos环境下路径为~/.condarc，执行上面两个命令后该文件为：
channels:
 - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
 - defaults
show_channel_urls: yes
如果要删除镜像，直接删除“.condarc”文件即可
上面一部分操作不是必须操作================================

二. Tensorflow安装
在Linux环境下安装的tensorflow1.0版本。
创建conda环境
$ conda create -n tensorflow python=3.6         ###注意这里tensorflow只是一个名字！，真正的tensorflow安装见后面pip3命令###
进入创建的以tensorflow命名的python环境, 进入后命令行的开头出现(tensorflow)标注
$ source activate tensorflow
利用pip3安装Tensorflow,(因为我们这里是在annaconda3环境下安装，要用pip3而不是pip命令)
(tensorflow) $ pip3 install tensorflow 

如果没有报错，则tensorflow安装已经完成, 简单测试一下是否安装成功
进入python环境
(tensorflow) $ python
   >> import tensorflow as tf
   >>hello=tf.constant('hello,Tensorflow')
   >>sess=tf.Session()
   >>print (sess.run(hello))
   --输出hello,Tensorflow表明成功--

退出tensorflow环境
(tensorflow) $ source deactivate

现在可以利用anaconda环境下的tensorflow库进行machine learning的学习和研究了。

三. kwant安装
$ conda create -n kwant python=3.6
$ source activate kwant
$ conda install -c conda-forge kwant
进入python环境，检查安装是否成功
$ python
   >> import kwant
没有报错，安装成功。
进入目录/home/zhwu/kwant_project/Tutorial/01_quantum_wire测试
$ python quantum_wire.py
===============================================================
QXcbConnection: Failed to initialize XRandr
Qt: XKEYBOARD extension not present on the X server.
libGL error: No matching fbConfigs or visuals found
libGL error: failed to load driver: swrast
Traceback (most recent call last):
  File "/home/zhwu/.conda/envs/kwant/lib/python3.6/site-packages/matplotlib/backends/backend_qt5agg.py", line 68, in paintEvent
    self._update_figure_dpi()
  File "/home/zhwu/.conda/envs/kwant/lib/python3.6/site-packages/matplotlib/backends/backend_qt5.py", line 230, in _update_figure_dpi
    dpi = self._dpi_ratio * self.figure._original_dpi
AttributeError: 'Figure' object has no attribute '_original_dpi'
Aborted (core dumped)
================================================================
错误原因是matplotlib版本兼容性，默认安装的最新2.1.1. 重新安装2.1.0即可解决问题。
$ pip3 intall matplotlib==2.1.0

安装成功后，通常需要安装jupyter notebook，方便调试程序
$ conda install -c kwant jupyter
安装完成后执行
$ jupyter notebook
如有报错“AttributeError: type object 'IOLoop' has no attribute 'initialized'”
原因：tornado版本过高，不支持jupyter notebook. 解决方法：
$ conda install tornado=4.5

三. NanoTCAD vides安装
$ conda create -n vides python=2.7
$ source activate vides
安装vides所需要的数学库
$ pip install six
$ pip install numpy==1.7.1
$ pip install matplotlib
$ pip install mpi4py
进入NanoTCAD vides 源代码目录， 生成Makefile
$ python configure.py
检查Makefile 是否正确，发现INCPY不能正确配置，需要手动修正，以zhwu用户为例

编译安装
$ make
$ make install
进入/home/zhwu/vides_project/Tutorials/01_CNT 测试
$ python tutorial_CNT.py
发现报错
====================================================
Traceback (most recent call last):
  File "tutorial_CNT.py", line 3, in <module>
    CNT=nanotube(13,2);
  File "/home/zhwu/.conda/envs/vides/lib/python2.7/NanoTCAD_ViDES.py", line 485, in __init__
    self.E=zeros(NEmax);
TypeError: 'float' object cannot be interpreted as an index
=====================================================
错误由于Python版本不同，对inte float型数据定义。需要修改NanoTCAD_ViDES.py
$ vim /home/zhwu/.conda/envs/vides/lib/python2.7/NanoTCAD_ViDES.py
将NEmax=5e3; 改成NEmax=5000；   在当前使用的python版本中5e3被识别为浮点数，而程序需要的是整形，故采取上述修改。
回到/home/zhwu/vides_project/Tutorials/01_CNT
$ python tutorial_CNT.py
结果正确！
vides 没有conda源 安装中可能出现的其他问题，可参考
http://note.youdao.com/noteshare?id=ebf00f4b6aedd296964ab550f6174eff