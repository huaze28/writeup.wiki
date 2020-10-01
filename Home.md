# WEB新手练习

## view source

网页无法使用右键，f12查看源码即可



## get_post

get方式直接在浏览器后加上?a=1

post用插件发送



## robots

url后加上robots.txt发现禁止爬虫文件Disallow: f1ag_1s_h3re.php

访问获得flag



## backup

![屏幕截图 2020-09-27 174807](https://gitee.com/huatianze/huaze/raw/master/static/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202020-09-27%20174807.png)

url后访问index.php.bak,打开文件即可



## cookies

f12查看cookies值，是个文件名。

访问后提示http response，f12查看获得flag



## weak_auth

访问发现是登录页面，登录提示使用admin

盲猜密码123456获得flag



## command_execution

登录发现是ping页面，ping127.0.0.1发现有回显

输入127.0.0.1&ls /  查看目录文件

在/home目录下发现flag.txt,cat获得



## simple_php

打开php代码审计，需要get传参，变量a需要==0且a为真

变量b需要不是数字且>1234

变量a，没有规定变量类型，传参'0'即可

变量b,传参9999a即可，因为字符串与数值进行比较时会先将字符串转换为数值



## xff_referer

断点抓包，在请求头加上xff和refer即可



## webshell

题目提示变量为shell的一句话木马，post传参system()函数即可



## simple_js

f12看源代码，发现一串十六进制"\x35\x35\x2c\x35\x36\x2c\x35\x34\x2c\x37\x39\x2c\x31\x31\x35\x2c\x36\x39\x2c\x31\x31\x34\x2c\x31\x31\x36\x2c\x31\x30\x37\x2c\x34\x39\x2c\x35\x30"

转换字符串获得flag



# misc新手练习

## this_is_flag

复制提交即可



## pdf

转换为word移动图片，flag被图片盖住了，不会用winhex修改



## give_you_flag

查看gif发现有二维码，提取帧，发现少了定位符，补上即可

![4b0799f9a4d649f09a882b6b1130bb70](https://gitee.com/huatianze/huaze/raw/master/static/4b0799f9a4d649f09a882b6b1130bb70.png)



## gif

打开发现是多个黑图片和白图片，一开始还以为是莫斯电码，后面做不下去，看了wp才知道，代换成二进制再转换文本。



## 如来十三掌

不看wp不会做，了解了rot13编码，解码后再base64解码



## ext3

直接解压出来搜索flag，发现base64编码，解码即可.

后面看wp发现，可以用linux系统mount命令挂载光盘



## 掀桌子

之前在oj做过，十六进制的一串数字，两两分组转成十进制，减128转字符。以前是用工具一个个转换的

现在直接用脚本

```python
a='c8e9aca0c6f2e5f3e8c4efe7a1a0d4e8e5a0e6ece1e7a0e9f3baa0e8eafae3f9e4eafae2eae4e3eaebfaebe3f5e7e9f3e4e3e8eaf9eaf3e2e4e6f2'
flag=''
while len(a):
    flag+=chr(int(a[:2],16)-128)
    a=a[2:]
print(flag)
```



## Stegano

文件是一个pdf，打开后搜索flag，搜不到。

以记事本打开，发现了一行base64字符串，解码后发现“flag not here”被耍了。

但是发现提示，mores电码。

猜测文章大写字母代表摩斯电码，但是字母太多显然不对。



把文章删除后，随便搜索个a，搜到了一串BABA BBB BA BBA ABA AB B AAB ABAA AB B AA BBB BA AAA BBAABB AABA ABAA AB BBA BBBAAA ABBBB BA AAAB ABBBB AAAAA ABBBB BAAA ABAA AAABB BB AAABB AAAAA AAAAA AAAAB BBA AAABB字符串，以.代表A，-代表B。

```python
a='BABA BBB BA BBA ABA AB B AAB ABAA AB B AA BBB BA AAA BBAABB AABA ABAA AB BBA BBBAAA ABBBB BA AAAB ABBBB AAAAA ABBBB BAAA ABAA AAABB BB AAABB AAAAA AAAAA AAAAB BBA AAABB'
b=a.replace('B','-')
b=b.replace('A','.')
print(b)

```

找个在线转换工具拿到flag。

后面看writeup发现，是道隐写题。字符串藏在了空白区域



## SimpleRar

题目下载到一个压缩包，解压发现flag.txt,尝试foremost提取隐藏文件，失败了。

改后缀为png，打开失败

记事本打开rar，发现有secret.png

不会做，看wp

看了wp才发现rar被修改了，解压会失败（我这里没有提示失败）

然后了解到rar文件结构

### 一、rar标记块

```
52 61 72 21 1A 07 00 //高字节在右（00），低字节在左（52）
```



### 二、压缩文件头

![在这里插入图片描述](https://gitee.com/huatianze/huaze/raw/master/static/20200509130533242.png)



### 三、文件头

由两大块组成

![在这里插入图片描述](https://gitee.com/huatianze/huaze/raw/master/static/20191003145750196.png)

HEAD_TYPE由以下几块组成

![在这里插入图片描述](https://gitee.com/huatianze/huaze/raw/master/static/20191003145912776.png)

### 四、结尾块

![在这里插入图片描述](https://gitee.com/huatianze/huaze/raw/master/static/2020050915335642.png)

```
这个结尾块和标记块字节大小和分析方法是一样的。
C4 3D ：HEAD_CRC，2字节，从HEAD_TYPE到HEAD_SIZE的crc校验值
7B ：HEAD_TYPE，1字节，表示该块是结尾块
00 40 HEAD_FALGS ，2字节，位标记
07 00 ：HEAD_SIZE，2字节，块大小
与标记块类似的是，结尾块也是一个固定字节串的块，一次是 C4 3D 7B 00 40 07 00
```



这题里直接看文件头

![在这里插入图片描述](https://gitee.com/huatianze/huaze/raw/master/static/20200509145606294.png)

```
D5 56 ：HEAD_CRC，2字节，也就是文件头部分的crc校验值
74 ：HEAD_TYPE，1字节，块类型，74表示块类型是文件头
20 90 ：HEAD_FLAGS，2字节，位标记，这块在资料上没找到对应的数值，不知道20 90代表什么意思。
2D 00 ：HEAD_SIZE，2字节，文件头的全部大小（包含文件名和注释）
00 10 00 00 ：PACK_SIZE，4字节，已压缩文件大小
00 10 00 00 ：UNP_SIZE，4字节，未压缩文件大小
02：HOST_OS，1字节，保存压缩文件使用的操作系统，02代表windows
C7 88 67 36：FILE_CRC，4字节，文件的CRC值
6D BB 4E 4B ：FTIME，4字节，MS DOS 标准格式的日期和时间
1D：UNP_VER，1字节，解压文件所需要的最低RAR版本
30：METHOD，1字节，压缩方式，这里是存储压缩
08 00 ：NAME_SIZE，2字节，表示文件名大小，这里文件名大小是8字节（flag.txt）
20 00 00 00 ：ATTR，4字节，表示文件属性这里是txt文件
66 6C 61 67 2E 74 78 74：FILE_NAME（文件名） ，NAME_SIZE字节大小，这里NAME_SIZE大小为8
再往后是txt文件内容，一直到第六行 65 结束，下面是另一个文件块的开始

这个块中存在两个crc值，一个是文件头块中从块类型到文件名这38个字节的校验，后一个则是压缩包中所包含文件的crc校验，解压时，会计算解压后生成文件的crc值，如果等于这里的crc，则解压完成，如果不同，则报错中断。

```



紧接着两个字节是png文件crc值，然后是文件块类型，应修改为74



解压出图片后，ps打开提示不是png。放到winhex，发现是gif，修改后再打开

发现有两个空白图层，应该是图片隐写

用StegSolve发现两个半个二维码

ps拼接在一起加上定位符

![1](https://gitee.com/huatianze/huaze/raw/master/static/1.png)

## 坚持60s

下载发现是jar包，打开是个小游戏。

玩过几次放弃了，不可能通关的

eclipse导入jar包，在失败提示附近找，找到了flag



## base64stego

打开发现是base64字符串，解码之后是密码学的介绍

百度了解到base64隐写，脚本解密得到flag



## 功夫再高也怕菜刀

这题棋差一着，下载发现是一个数据包，wireshark打开。http contains"flag"

查看http流，按文件大小排序，发现一个post 包上传了一张图片

![image-20200930232719185](https://gitee.com/huatianze/huaze/raw/master/static/image-20200930232719185.png)

复制参数，winhex新建了一个文件导出后打开图片

![image-20200930233116431](https://gitee.com/huatianze/huaze/raw/master/static/image-20200930233116431.png)

我以为这个就是flag，多次提交失败，又发现数据包中提示需要密码

![image-20200930233051861](https://gitee.com/huatianze/huaze/raw/master/static/image-20200930233051861.png)

但是不知道在哪里输入密码

尝试分离图片，什么都分离不出来。最后去看了wp

原来要分离数据包,得到一个压缩包，图片密码为压缩包密码

还是差了一点