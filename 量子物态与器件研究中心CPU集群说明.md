### 集群概述

计算平台基本硬件配置：

- **主节点** Intel(R) Xeon(R) Silver 4310 CPU @ 2.10GHz
- **计算节点** INTEL(R) XEON(R) PLATINUM 8575C

| hostname   | IP (static)       | MAC ADDRESS            | cores |
|------------|-------------------|------------------------|-------|
| server     | 10.13.32.200      | 68:91:d0:6e:3b:94      | 24    |
| node1      | xx.xx.xx.xx       | xx:xx:xx:xx:xx:xx      | 96    |
| node2      | xx.xx.xx.xx       | xx:xx:xx:xx:xx:xx      | 96    |
| node3      | xx.xx.xx.xx       | xx:xx:xx:xx:xx:xx      | 96    |
| node4      | xx.xx.xx.xx       | xx:xx:xx:xx:xx:xx      | 96    |
| node5      | xx.xx.xx.xx       | xx:xx:xx:xx:xx:xx      | 96    |

系统环境为：
```bash
$ uname -a 
Linux server 4.18.0-553.el8_10.x86_64 #1 SMP Fri May 24 13:05:10 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux

$ cat /etc/centos-release
Rocky Linux release 8.10 (Green Obsidian)
```

应用软件安装情况下面会提到，并会不断更新，如有需要请联系管理员。

### 责任与义务

管理员有义务为用户提供除本文说明外的应用支持，同时用户需合理使用服务器并留意如下：

- 不建议在集群上存储大量数据，个人数据需及时备份，防止不可控系统硬件问题造成数据丢失。(非常重要！管理员水平有限，硬盘故障不可能100%避免，此前有过数据丢失的惨痛经验，请集群用户一定定期做好数据备份)
- 集群是一个多用户的复杂计算机环境，用户不得将集群系统平台作为学习与研究Linux的试验平台，以免影响其他用户正常使用。
<!-- - 集群搭建得到国家自然科学基金(xxxxx)支持，2022-2025年期间使用此集群的成果产出需做出相应标注，格式如下：This work was supported by the NSFC (Grants No. xxxxxx)。 -->
<!-- - 集群用户有义务分担先导中心重大研究项目中的仿真任务，具体工作由中心主任、课题组长、仿真平台负责人协商讨论后进行安排。 -->
- 管理员需重启或关闭节点时，有权在不知会用户情况下中止用户进程。
- 管理员在某些情况下可对用户进程进行一定限制以确保集群稳定，如有特殊计算需求（大内存，大量并行，长时间）应当及时与管理员反映。
- 用户使用出现问题或故障应当及时联系管理员。
<!-- - 鼓励用户发表仿真相关的成果和提供技术文档、计算案例。作为鼓励措施,对于有贡献的用户，管理员有权提升该用户队列优先级，增加该用户最大运行任务数等。相应的，对于上一年度无研究成果、技术文档、计算案例产出的用户，管理员有权调减该用户的计算资源配置。 -->

### 登录到工作站

服务器只限校内登录，IP地址为：

- ipv4: 10.13.32.200
<!-- - ipv6: 2400:dd01:100b:1091:fe88:484:b36:866f -->

登陆端口：22

用户为Linux系统，在终端使用如下命令登录服务器：

```bash
$ ssh username@ip_address
```

用户为Mac OS操作系统，在 Mac OS 中，同样可以使用 ssh 命令进行本地和服务器之间的文件传输，使用方法同 Linux 下的 ssh。

用户为windows系统，使用客户端连接服务器进行计算。推荐使用xmanager，putty，vncviewer等软件。请联系管理员设置用户账户，目前已为一些同事开通了账户，默认账户名为GavinName首字母和Family，初始密码为用户姓名全拼，举个例子：

- id: zhwu
- pw: wuzhenhua

初始密码可用以下命令更改：

```bash
$ passwd
```

### 服务器文件传输

你准备提交任务之前，通常需要进行如下的工作。将本地文件上传至服务器你需要将任务的源码以及所需的输入文件上传至服务器。注意，通常情况下，由于系统环境不同，服务器不能直接运行从本地上传的可执行文件，因此编译的工作必须在服务器上重新执行一次。

用户为Linux系统，启动一个新的终端，在新终端下使用scp命令来远程复制文件或文件夹。代码中‘$’是Shell提示符，使用时无需输入，此后不再说明。

```bash
# 复制文件（将本地文件复制到你的Home文件夹下，需要输入你的登录密码，username为用户名。）
$ scp 本地文件 username@ip_address:/home/username

# 复制文件（将服务器文件复制到你当前计算机的当前目录下，需要输入你的登录密码，username为用户名。）
$ scp username@ip_address:/home/username/远程文件 .

# 复制文件夹（将本地文件夹复制到你的Home文件夹下，需要输入你的登录密码，username为用户名。）
$ scp -r 本地文件夹 username@ip_address:/home/username/

# 复制文件夹（将服务器文件夹复制到你当前计算机的当前目录下，需要输入你的登录密码，username为用户名。）
$ scp -r username@ip_address:/home/username/远程文件夹 .
```

如果不想使用 scp 命令，可以利用 sshfs 将服务器的 home 目录挂载到本地。这并不会消耗你本地的存储空间。

用户为Mac OS操作系统，在 Mac OS 中，同样可以使用 scp 命令进行本地和服务器之间的文件传输，使用方法同 Linux 下的 scp。

用户为Windows操作系统，使用ftp软件在个人电脑和服务器之间传输文件，推荐使用xmanager,flashFXP,fileZilla等软件。

关于Windows系统下的远程登录，和文件传输，建议使用xmanager套件中的xshell软件，集成了远程连接和文件传输功能 下载地址：[链接](https://pan.baidu.com/s/1drbKeE) 密码: naf6

### 环境变量设置

环境变量是操作系统的一个重要概念，下文的软件使用说明中会大量涉及环境变量设置。在Windows系统下，环境变量被MS隐藏了，通常不需要对它进行配置，但是在Linux系统下，需要用户针对具体应用需求进行定制化设置。环境变量是包含了Linux命令、头文件及库文件的自动搜索目录的变量。Linux系统有很多环境变量，可以用set命令查看（环境变量的详细概念可以查看相关Linux书籍）。对于本服务器，用户可直接修改个人主目录下的.bashrc文件。

### 常用文本编辑和代码编译工具

将源码编译成可执行文件 使用C/C++等语言编写的程序时，需要在服务器上对源码进行编译，尽量不要在本地编译，否则你的程序可能因为库版本不一致而导致无法运行。

如何编辑、编译源代码(C/C++/Fortran)

1. 文本编辑器：服务器有emacs， vi， nano， gedit等文本编辑器
2. 编译器(C/C++/Fortran)和数学库(MKL), 目前服务器已安装 Intel Parallel studio 2020 集成开发环境，只需简单环境变量设置：

```bash
# define the path of intel compilers and MKL libs 
source /opt/intel/compilers_and_libraries/linux/bin/compilervars.sh intel64
```

3. 编译器

- C和C++程序：icc和icpc（并行为mpiicc和mpiicpc）
- Fortran程序：ifort （并行为mpiifort）

4. 编译源代码 （以Fortran程序main.f90为例说明）

- 直接编译单个源程序：ifort -o p.exe main.f90 （其中p.exe为编译结果）

- 编译多个复杂程序(需要一定时间学习)：
  - 第一步：撰写Makefile
  - 第二步：make

### 作业提交和任务管理

目前服务器采用Slurm任务调度管理软件进行作业管理。在提交任务之前，务必检查一下各个节点的状态，例如资源是否充足，当前有多少正在执行的任务等。

1. 查看可用资源与计算节点状态

- sbatch 提交作业
- squeue 查看作业状态
- scancel 作业id 删除id号的作业
<!-- - showq 查看作业进度情况 -->
<!-- - pbsnodes 查看服务器空闲节点情况 -->

2. 提交任务 需要编写一个Slurm脚本来完成任务提交的设置。PBS脚本可以在本地编写后上传，也可以直接在工作站服务器上编辑。如何编辑

编写Slurm脚本 一个Slurm脚本的模板如下(--之间为该脚本的内容，脚本是文本文件)

```bash
#!/bin/bash
#SBATCH --job-name=my_job       # 作业名称
#SBATCH --output=output.%j.out  # 正常日志输出文件（%j为作业ID）
#SBATCH --error=error.%j.err    # 错误日志输出文件（%j为作业ID）
#SBATCH --partition=my_partition # 指定队列分区
#SBATCH --nodes=1                # 请求的节点数
#SBATCH --ntasks-per-node=4      # 每个节点上的任务数（即并行进程数）
#SBATCH --time=01:00:00          # 作业运行时间限制（格式为HH:MM:SS）

# 设置环境变量（可选）
# module load intel/2022  # 加载Intel环境（如果需要使用Intel编译器或库）
# export PATH=/path/to/custom/software:$PATH  # 添加自定义软件到PATH环境变量

# 作业执行的命令
# 这里可以写你的并行计算命令，比如使用mpirun、mpiexec等启动并行任务
# srun --ntasks=$SLURM_NTASKS my_parallel_program --input input_file --output output_file
```

3. 提交作业脚本（假设上面例子脚本名为work.sh）

```bash
sbatch work.sh
```

### 常用软件使用

#### （一） MATLAB

目前服务器已安装Matlab R2023b。使用前需进行环境变量设置：

```bash
#!!! settings for matlab

export PATH=/home/PUB/MATLAB/R2023b/bin:$PATH

alias mrun='matlab -nodesktop -nosplash -r'
```

调试时，可使用常规窗口模式，在终端直接输入 matlab 打开matlab2023b界面。执行大规模计算时，要求使用非窗口模式，并用脚本（work.sh）提交任务。

```bash
#!/bin/sh

#SBATCH --nodelist=node1

#SBATCH -o out

#SBATCH -n 1

matlab -nodesktop -nosplash -r your_matlab_mfilename
```

#### （二） VASP

VASP是一款在学术界和工业界应用非常广泛且成熟的商业软件。如何正确高效使用VASP需要系统学习，这里只对针服务器上VASP的使用方法做一简单说明。
<!-- 我们将在另外的地方对VASP计算电子结构、有效质量、迁移率、功函数、应力、熔点等方面的应用进行介绍和实例演示。 -->

目前服务器已安装VASP 6.4.2，在使用VASP前可以在环境变量设置：

```bash
!!! settings for vasp6.4.2

export PATH=/home/PUB/vasp.6.4.2/bin:$PATH
```

执行大规模计算时，要求使用脚本（work.sh）提交任务，例如：

```bash
#!/bin/bash
#SBATCH --job-name=my_job          # 作业名称
#SBATCH -o out_%A_%j.out           # 标准输出文件名，%A 是账户名，%j 是作业ID
#SBATCH --error=err_%A_%j.err      # 标准错误文件名，%A 是账户名，%j 是作业ID
#SBATCH -n 24                      # 请求的任务数量（通常对应于要并行运行的进程数）
# 注意：对于 MPI 作业，通常还需要指定 --ntasks-per-node 和/或 --cpus-per-task
# 但由于您正在使用 mpirun，这里 -n 可能被 mpirun 解释为其自己的参数（取决于 mpirun 的配置）
# 如果您确实需要为 Slurm 指定每个节点的任务数或每个任务的CPU数，请添加以下行之一：
# #SBATCH --ntasks-per-node=X      # 每个节点上的任务数（X 是您想要的数字）
# #SBATCH --cpus-per-task=Y        # 每个任务所需的CPU数（Y 是您想要的数字）
# 但请注意，这些可能与 mpirun 的参数冲突，因此请根据您的具体需求调整

# 加载 Intel 编译器环境变量
source /opt/intel/compilers_and_libraries/linux/bin/compilervars.sh intel64

# 运行 VASP 程序（这里假设它是 MPI 并行的）
mpirun /home/PUB/vasp.6.4.2/bin/vasp_std

# 输出作业完成时间
echo "Job finished $(date)"
```

<!-- #### （三） NanoDcal (DFT+NEGF计算程序)

目前已安装r20170601并行版，仍然需要在.bashrc中指定相应路径：

```bash
### settings for nanodcal

export MATLABPATH=/usr/HZWsoft/nanodcal20170601/:/usr/HZWsoft/nanodcal20170601/classes/toplevel:$MATLABPATH

### PLEASE set the environment variables and type the lines below: ##########

export MATLABPATH=/usr/HZWsoft/mobcal/mobCalPackage:$MATLABPATH

export MATLABPATH=/usr/HZWsoft/mobcal/mobCalPackage/MobCalfunction:$MATLABPATH
```

使用方法请参考软件manual及tutorial。

#### （四） NEMO5 （开源NEGF程序）

在.bashrc中指定软件路径：

```bash
### settings for nemo5

export PATH=/usr/local/binaries4nodes:$PATH
```

使用方法请参考manual及tutorial。

#### （五） NanoTCAD vIDEs （开源TB+NEGF程序，可与DFT计算结合）

在.bashrc中指定软件路径：

```bash
### NanoTcad vIDES mod is also included in the following path

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib64/python2.7
```

使用方法请参考软件manual及tutorial。

#### （六） Shred (1D/2D 泊松薛定谔方程求解程序)

在.bashrc中指定软件路径：

```bash
### settings for 1D poisson-schrodinger

export PATH=/usr/local/schred:$PATH
```

使用方法请参考manual及tutorial。
 -->
#### （三） Global TCAD Solution

安装位置在: /home/PUB/gts

启动文件为：

```bash
### for GTS

#export GTS=/home/PUB/gts

#export PATH=$GTS/release-gts-2024-09_GCCLinux_x64RHEL8_SWRast_b58:$PATH

#gtsframework
```

使用方法请参考manual及tutorial。

#### （四）Sentaurus TCAD集成开发环境

安装位置在:
/home/PUB/synopsys/sentaurus

启动文件为：

```bash
#!/bin/bash

export SNPSLMD_LICENSE_FILE=27000@server

export STROOT=$STROOT:/home/PUB/synopsys/sentaurus/V-2024.03

export STROOT=$STROOT:/home/PUB/synopsys/sentaurus/W-2024.09

export PATH=$STROOT/bin:$PATH

export STDB=~/STDB

export SWB_RAYUELA=1

swb
```

毕津顺老师的TCAD课件：[链接](https://pan.baidu.com/s/14ezzTao9P8e8GtBTETOrIg)  密码：omor

### 其他常用辅助工具： VIM 编辑器

为了编写脚本方便，可以直接使用服务器系统的 VIM 编辑器进行对脚本的编辑。

使用

```bash
$ vim <文件名>
```

可以新建或者打开已有的文本文件。

VIM 编辑器一共有两个主要的编辑模式：普通模式和插入模式。进入 VIM 编辑器后，编辑器处于普通模式。在普通模式下，VIM编辑器会将按键解释成命令。

- :q 如果未修改数据，退出
- :q! 取消所有修改，退出
- :wq 保存并退出
- x 删除当前位置字符
- dd 删除当前行
- dw 删除当前光标所在单词
- d$ 删除当前光标所在位置至行尾的内容
- yy 复制当前行
- yw 复制当前光标所在单词
- y$ 复制当前光标所在位置至行尾的内容
- p 粘贴文本至当前位置
- i 进入插入模式

在插入模式下，即可插入文本到光标的位置。按下Esc键即可返回普通模式。

### FAQ

Q：提交任务时，任务显示在‘Q’（排队）状态，但是有空闲的计算资源存在。

A：每个用户提交的任务的数量和占用的核数有一定限制，请查看工作站用户使用限制。

Q：我如何才能保存计算过程中控制台中输出的结果？

A：请使用输出重定向符号‘>’。例如将程序 text 的控制台输出重定向到文件 ‘out.txt’ 中

```bash
./test > out.txt
```

