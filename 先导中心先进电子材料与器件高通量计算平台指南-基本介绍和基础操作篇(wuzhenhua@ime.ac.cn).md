## 集群概述
计算平台基硬件本配置主节点 (Intel 2680V4处理器, 2CPU28core; 256G内存) X 1.
计算节点 (Intel 6140  处理器, 2CPU36core; 192G内存) X 5.
 
`hostname||  IP (static)||      --   MAC ADDRESS    --        || cores`

`server ||  10.20.91.243||  6c:92:bf:1b:92:4c	      || 28`

`node01 ||  10.20.91.21	||  50:af:73:29:1d:db	      || 36`

`node02 ||  10.20.91.22	        ||   50:af:73:29:1d:a1	      || 36`
 
`node03	||  10.20.91.23	        ||   50:af:73:29:1d:9b	      || 36`

`node04 ||  10.20.91.24	        ||   50:af:73:29:1d:c1	      || 36`
 
`node05 ||  10.20.91.25	        ||   50:af:73:29:1e:07	      || 36`

 
系统环境为

`$ uname -a `

Linux server.cluster 3.10.0-229.el7.x86_64 #1 SMP Fri Mar 6 11:36:42 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux

`$ cat /etc/centos-release` 

CentOS Linux release 7.3.1611 (Core) 

应用软件安装情况下面会提到，并会不断更新，如有需要请联系管理员

## 责任与义务
管理员有义务为用户提供除本文说明外的应用支持，同时用户需合理使用服务器并留意如下
1. **不建议在集群上存储大量数据**，个人数据需及时备份，防止不可控系统硬件问题造成数据丢失。(非常重要！管理员水平有限，硬盘故障不可能100%避免，此前有过数据丢失的惨痛经验，请集群用户一定定期做好数据备份)
2. 集群是一个多用户的复杂计算机环境，**用户不得将集群系统平台作为学习与研究Linux的试验平台**，以免影响其他用户正常使用。
3. 集群搭建得到国家自然科学基金(12174423)支持，2022-2025年期间**使用此集群的成果产出需做出相应标注，格式如下：This work was supported by the NSFC (Grants No. 12174423)。**
4. 集群用户有义务分担先导中心重大研究项目中的仿真任务，具体工作由中心主任、课题组长、仿真平台负责人协商讨论后进行安排。
5. 管理员需重启或关闭节点时，有权在不知会用户情况下中止用户进程。
6. 管理员在某些情况下可对用户进程进行一定限制以确保集群稳定，如有特殊计算需求（大内存，大量并行，长时间）应当及时与管理员反映。
7. 用户使用出现问题或故障应当及时联系管理员。
8. 鼓励用户发表仿真相关的成果和提供技术文档、计算案例。作为鼓励措施,对于有贡献的用户，管理员有权提升该用户队列优先级，增加该用户最大运行任务数等。相应的，对于上一年度无研究成果、技术文档、计算案例产出的用户，管理员有权调减该用户的计算资源配置。 


## 登录到工作站
 
目前服务器只限所内登录，IP地址为

**ipv4: 10.20.91.243**

**ipv6: 2400:dd01:100b:1091:fe88:484:b36:866f**

登陆端口： 22

用户为Linux系统

在终端使用如下命令登录服务器

`$ ssh username@ip_address`

用户为Mac OS操作系统 

在 Mac OS 中，同样可以使用 ssh 命令进行本地和服务器之间的文件传输，使用方法同 Linux 下的 ssh。

用户为windows系统

使用客户端连接服务器进行计算。推荐使用xmanager，putty，vncviewer等软件。
请联系管理员设置用户账户，目前已为一些同事开通了账户，
默认账户名为GavinName首字母和Family，初始密码为用户姓名全拼，举个例子 

`id: zhwu `

`pw: wuzhenhua`

初始密码可用以下命令更改
`$ passwd`

## 服务器文件传输
你准备提交任务之前，通常需要进行如下的工作。
将本地文件上传至服务器
你需要将任务的源码以及所需的输入文件上传至服务器。
注意，通常情况下，由于系统环境不同，服务器不能直接运行从本地上传的可执行文件，因此编译的工作必须在服务器上重新执行一次。

1. 用户为Linux系统 

启动一个新的终端,在新终端下使用scp命令来远程复制文件或文件夹。代码中‘$’是Shell提示符，使用时无需输入，此后不再说明。
复制文件（将本地文件复制到你的Home文件夹下，需要输入你的登录密码，username为用户名。）

``$ scp 本地文件 username@ip_address:/home/username``

复制文件（将服务器文件复制到你当前计算机的当前目录下，需要输入你的登录密码，username为用户名。）

``$ scp username@ip_address:/home/username/远程文件 .``

复制文件夹（将本地文件夹复制到你的Home文件夹下，需要输入你的登录密码，username为用户名。）

``$ scp -r 本地文件夹 username@ip_address:/home/username/``

复制文件夹（将服务器文件夹复制到你当前计算机的当前目录下，需要输入你的登录密码，username为用户名。）

``$ scp -r username@ip_address:/home/username/远程文件夹 .``

如果不想使用 scp 命令，可以利用 sshfs 将服务器的 home 目录挂载到本地。这并不会消耗你本地的存储空间。

用户为Mac OS操作系统 

在 Mac OS 中，同样可以使用 scp 命令进行本地和服务器之间的文件传输，使用方法同 Linux 下的 scp。

用户为Windows操作系统

使用ftp软件在个人电脑和服务器之间传输文件，推荐使用xmanager,flashFXP,fileZilla等软件

 -----------------------------------------------

_关于Windows系统下的远程登录，和文件传输，建议使用xmanager套件中的xshell软件，集成了远程连接和文件传输功能_
_下载地址：链接: https://pan.baidu.com/s/1drbKeE 密码: naf6_
 
------------------------------------------------

## 环境变量设置
 环境变量是操作系统的一个重要概念，下文的软件使用说明中会大量涉及环境变量设置。在Windows系统下，环境变量被MS隐藏了，通常不需要对它进行配置，但是在Linux系统下，需要用户针对具体应用需求进行定制化设置。环境变量是包含了Linux命令、头文件及库文件的自动搜索目录的变量。Linux系统有很多环境变量，可以用set命令查看（环境变量的详细概念可以查看相关Linux书籍）。 对于本服务器，用户可直接修改个人主目录下的.bashrc文件。

## 常用文本编辑和代码编译工具
将源码编译成可执行文件
使用C/C++等语言编写的程序时，需要在服务器上对源码进行编译，尽量不要在本地编译，否则你的程序可能因为库版本不一致而导致无法运行。 

如何编辑、编译源代码(C/C++/Fortran)

（1） 文本编辑器：服务器有emacs， vi， nano， gedit等文本编辑器

（2） 编译器(C/C++/Fortran)和数学库(MKL), 目前服务器已安装 Intel Parallel studio 2019 集成开发环境，
     只需简单环境变量设置： 用文本编辑器编辑个人目录中.bashrc，将如下代码加入该文件

-------------------------------------------------------------------------
`### define the path of intel compilers and MKL libs `

`source /opt/intel/compilers_and_libraries_2020.1.217/linux/bin/compilervars.sh intel64`

`source /opt/intel/compilers_and_libraries_2020.1.217/linux/mkl/bin/mklvars.sh intel64`

`source /opt/intel/compilers_and_libraries_2020.1.217/linux/mpi/intel64/bin/mpivars.sh`

--------------------------------------------------------------------------

（3） 编译器
 
     C和C++程序：icc和icpc（并行为mpiicc和mpiicpc） 

     Fortran程序：ifort （并行为mpiifort）

（4） 编译源代码 （以Fortran程序main.f90为例说明）

     直接编译单个源程序：ifort -o p.exe main.f90 （其中p.exe为编译结果）

     编译多个复杂程序(需要一定时间学习)：
                      第一步：撰写Makefile
                      第二步：make


## 作业提交和任务管理 
目前服务器采用torque+maui任务调度管理软件进行作业管理
在提交任务之前，务必检查一下各个节点的状态，例如资源是否充足，当前有多少正在执行的任务等。

（1）. 查看可用资源与计算节点状态

`qsub`  提交作业

`qstat`  查看作业状态

`qdel 作业id`  删除id号的作业

`showq` 查看作业进度情况

`pbsnodes` 查看服务器空闲节点情况

`pbsnodes -a` 命令可以显示所有计算节点的状态，如下图。状态为free时计算机空闲。



 (2). 提交任务
 需要编写一个PBS脚本来完成任务提交的设置。PBS脚本可以在本地编写后上传，也可以直接在工作站服务器上编辑。如何编辑

编写PBS脚本
一个PBS脚本的模板如下(--之间为该脚本的内容，脚本是文本文件)

-------------------------------------------------------------------------

``#!/bin/sh``

``#PBS -N <作业名>``

``#PBS -a <作业开始运行时间>``

``#PBS -l walltime=hh:mm:ss 作业最长运行时间``

``#PBS -l nodes=X:ppn=Y 在 X 个节点上申请 Y 个 CPU 核心``

``#PBS -l mem=XXmb 申请最大内存为 XX MB``

``#PBS -q <队列名>``

``#PBS -o <标准输出流文件路径>``

``#PBS -e <标准错误流输出路径>``

`# 在输入表示计算任务的命令之前，需要强制设置当前的工作路径`

``cd $PBS_O_WORKDIR``

`# 设置运行环境`

`# 输入要执行的Shell脚本`

-------------------------------------------------------------------------

其中，第一行是固定的，表示使用/bin/sh来执行脚本。其余的说明如下
申请资源（例如节点，运行时间等）的选项名为小写的字母‘L’，不是大写字母‘I’。
作业开始运行时间的格式为CCYYMMDDHHMM.SS，为了方便，可以直接写HHMM的部分，这样默认的日期就是当前日期。
总共的核心数为 180，申请时请合理设置并行规模。建议使用pbsnodes命令查看剩余资源数量，在确定申请 CPU 核心数量之前，请确认你的程序是否真的需要这些计算资源。如果程序的并行程度不高，申请过多的 CPU 核心数会造成资源的浪费（多数 CPU 占用率会较低），并且会影响他人使用。在这里我们建议申请的节点数为 1（目前的 MATLAB 不支持跨节点运行），CPU 核心数不超过 8。
当前有4个队列，low，high，middle，batch，默认提交到 batch 队列中。
以上的所有#PBS属性均可以不设置，当缺少某属性时，系统将使用默认值。
通常使用如下简化设置，以并行程序为例

-------------------------------------------------------------------------

   `#!/bin/sh` 

   `#PBS -l nodes=1:ppn=4`

   `#PBS -q batch`

   `#PBS -j oe`
 
   `cd $PBS_O_WORKDIR`

   `mpirun vasp >outputfilename`

-------------------------------------------------------------------------

(3). 提交作业脚本（假设上面例子脚本名为work.sh）

   `qsub work.sh`

## 常用软件使用（一） MATLAB
 目前服务器已安装Matlab R2016b，由于兼容性问题，还安装了Matlab R2011b,一共两个版本
 使用前需进行环境变量设置： 用文本编辑器编辑个人目录中.bashrc，将如下代码加入该文件

-------------------------------------------------------------------------

`!!! settings for matlab`

`export PATH=/home/PUB/MATLAB/R2011b/bin:$PATH`

`export PATH=/home/PUB/MATLAB/R2016b/bin:$PATH`

`alias m11run='matlab11 -nodesktop -nosplash -r'`

`alias mrun='matlab -nodesktop -nosplash -r'`

-------------------------------------------------------------------------

   调试时，可使用常规窗口模式，在终端直接输入 `matlab` 打开matlab2016b界面。
   如需使用matlab2011请使用`matlab11`命令
   执行大规模计算时，要求使用非窗口模式，并用脚本（work.sh）提交任务。

-------------------------------------------------------------------------

   `#!/bin/sh`

   `#PBS -l nodes=1:ppn=1`
   
   `#PBS -q batch`
   
   `#PBS -j oe`
   
   `cd $PBS_O_WORKDIR`
   
   `matlab -nodesktop -nosplash -r your_matlab_mfilename`

-------------------------------------------------------------------------

待完善。。。

## 常用软件使用（二） VASP
VASP是一款在学术界和工业界应用非常广泛且成熟的商业软件。如何正确高效使用VASP需要系统学习，这里只对针服务器上VASP的使用方法做一简单说明。我们将在另外的地方对VASP计算电子结构、有效质量、迁移率、功函数、应力、熔点等方面的应用进行介绍和实例演示.
目前服务器已安装VASP 6.X.X. 其中 VASP6.1.1已集成VTST和wannier2.1.0并编译安装; VASP6.2.1 VASP6.3.0已集成wannier2.1.0编译安装 同样,在使用前需进行环境变量设置： 用文本编辑器编辑个人目录中.bashrc，将如下代码加入该文件.

-------------------------------------------------------------------------

  `!!! settings for vasp6.1.1 and vasp6.2.1 and vasp6.3.0, users should ONLY uncomment one line of selected version in the following, otherwise the last line would make sense`

  `!!! export PATH=/home/PUB/vasp6.1.1/vasp.6.1.1/bin:$PATH`

  `!!! export PATH=/home/PUB/vasp6.2.1/vasp.6.2.1/bin:$PATH`

  `export PATH=/home/PUB/vasp6.2.1/vasp.6.2.1/bin:$PATH`
-------------------------------------------------------------------------

调试时，可在输入文件目录下端直接输入 `vasp` 使用vasp5.4.1计算。如需使用vasp5.3.3版本则使用`vasp5.3`命令
执行大规模计算时，要求使用脚本（work.sh）提交任务，例如

-------------------------------------------------------------------------

   `#!/bin/sh`

   `#PBS -l nodes=1:ppn=1  ##asign node and core numbers for simulations`

   `#PBS -q batch`

   `#PBS -j oe`

   `cd $PBS_O_WORKDIR`

   `mpirun vasp`

-------------------------------------------------------------------------

待补充。。。

## 常用软件使用（三） NanoDcal (DFT+NEGF计算程序)
目前已安装r20170601并行版，仍然需要在.bashrc中指定相应路径

-------------------------------------------------------------------------

`### settings for nanodcal`

`export MATLABPATH=/usr/HZWsoft/nanodcal20170601/:/usr/HZWsoft/nanodcal20170601/classes/toplevel:$MATLABPATH`

`### PLEASE set the environment variables and type the lines below: ##########`

`export MATLABPATH=/usr/HZWsoft/mobcal/mobCalPackage:$MATLABPATH`

`export MATLABPATH=/usr/HZWsoft/mobcal/mobCalPackage/MobCalfunction:$MATLABPATH`
 
-------------------------------------------------------------------------

使用方法请参考软件manual及tutorial

## 常用软件使用（四） NEMO5 （开源NEGF程序） 
在.bashrc中指定软件路径

-------------------------------------------------------------------------

`### settings for nemo5`

`export PATH=/usr/local/binaries4nodes:$PATH`

-------------------------------------------------------------------------

使用方法请参考manual及tutorial

## 常用软件使用（五） NanoTCAD vIDEs （开源TB+NEGF程序，可与DFT计算结合）
在.bashrc中指定软件路径

-------------------------------------------------------------------------

`### NanoTcad vIDES mod is also included in the following path`

`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib64/python2.7`

-------------------------------------------------------------------------

使用方法请参考软件manual及tutorial

## 常用软件使用（六） Shred (1D/2D 泊松薛定谔方程求解程序)  
在.bashrc中指定软件路径

-------------------------------------------------------------------------

`### settings for 1D poisson-schrodinger`

`export PATH=/usr/local/schred:$PATH`

-------------------------------------------------------------------------

使用方法请参考manual及tutorial

## 常用软件使用（七） Global Tcad Solution
在.bashrc中指定软件路径

-------------------------------------------------------------------------

`### for GTS`

`#export GTS=/usr/GTS_global_TCAD_solutions`

`#export PATH=$GTS/GTS_Framework/release-gts-2021-03_GCCLinux_x64RHEL6_SWRast_b45:$PATH`

`#source $GTS/GTS_Framework/release-gts-2021-03_GCCLinux_x64RHEL6_SWRast_b45/setup.sh`

------------------------------------------------------------------------- 

使用方法请参考manual及tutorial
 
## 常用软件使用（八）Sentaurus TCAD/Cadence IC617/MentorCalibre2015 集成开发环境
安装目录如下：
1. Sentaurus TCAD

`/usr/synopsys/sentaurus/S_2021.06`

2. Sentaurus Hspice

`/usr/synopsys/hspice/S-2021.09`

3. Sentaurus waveviewer 

`/usr/synopsys/wv/S-2021.09`

4. Sentaurus icwbev

`/usr/synopsys/icwbev_plus/O-2018.06-SP2`

-------------------------------------------------------------------------

5. cadence IC617

`/opt/cadence/IC617`

7. candence MMSIM

`/opt/cadence/MMSIM151`

8. Mentor Calibre

`/opt/mentor/Calibre2015/aoi_cal_2015.2_36.27`

-------------------------------------------------------------------------

例：cadence 环境变量设置和启动

`##环境变量`

`export CADHOME=/opt/cadence`

`export CDS_LIC_FILE=$CADHOME/cadence_license/license.dat`

`export MGC_HOME=/opt/mentor`

`export CALIBRE_HOME=$MGC_HOME/Calibre2015/aoi_cal_2015.2_36.27`

`export MGC_LICENSE_FILE=$MGC_HOME/license/license.dat`

`export MGC_CALIBRE_SCHEMATIC_SERVER=server`

`export MGC_CALIBRE_LAYOUT_SERVER=server`

`#####`

`export CDS=$CADHOME/IC617`

`export CDSDIR=$CDS`

`export PATH=$PATH:$CDSDIR/tools/dfII/bin:$CDSDIR/tools/plot/bin`

`##启动`

`virtuoso &`


毕津顺老师的TCAD课件：https://pan.baidu.com/s/14ezzTao9P8e8GtBTETOrIg 密码：omor


## 其他常用辅助工具： VIM 编辑器
为了编写脚本方便，可以直接使用服务器系统的 VIM 编辑器进行对脚本的编辑。

使用

$ vim <文件名>
可以新建或者打开已有的文本文件。

VIM 编辑器一共有两个主要的编辑模式：普通模式和插入模式。进入 VIM 编辑器后，编辑器处于普通模式。

在普通模式下，VIM编辑器会将按键解释成命令。

:q 如果未修改数据，退出
:q! 取消所有修改，退出
:wq 保存并退出
x 删除当前位置字符
dd 删除当前行
dw 删除当前光标所在单词
d$ 删除当前光标所在位置至行尾的内容
yy 复制当前行
yw 复制当前光标所在单词
y$ 复制当前光标所在位置至行尾的内容
p 粘贴文本至当前位置
i 进入插入模式
在插入模式下，即可插入文本到光标的位置。按下Esc键即可返回普通模式。

## FAQ
Q：提交任务时，任务显示在‘Q’（排队）状态，但是有空闲的计算资源存在。
A：每个用户提交的任务的数量和占用的核数有一定限制，请查看工作站用户使用限制。

Q：我如何才能保存计算过程中控制台中输出的结果？
A：请使用输出重定向符号‘>’。例如将程序 text 的控制台输出重定向到文件 ‘out.txt’ 中

./test > out.txt

待补充
