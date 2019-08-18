
# MorusCom+Bootloader+UserApp开发历程

## 版权所有
>&emsp;&emsp; 本项目所有权归木卫智能科技（深圳）有限公司。

## 项目需求
 >&emsp;&emsp; 公司为了满足工厂量产程序烧写、样机测试、程序调试等实际需求，特此开发了一套完整体系的上位机与下位机的通信系统。

## 项目功能
 >&emsp;&emsp; 1.关于stm32的iap程序下载，上位机AES加密数据与单片机AES解密数据的实现；
 >
 >&emsp;&emsp; 2.关于stm32与上位机通信，实现stm32数据波形显示于电脑窗口；       
 > 
 >&emsp;&emsp; 3.关于stm32F103固件与stm32F303固件RSA合并加密成一个rus后缀的文件；
 >
 >&emsp;&emsp;4.关于rus加密固件的解密解析，根据获取的信息自主判断 该下载的固件型号；
 >
 >&emsp;&emsp; 5.关于上位机向单片机发送控制指令；
 >
 >&emsp;&emsp; 6.关于下载记录的查看，通过向SQLite数据库提交数据进行更新，读取；
 >
 >&emsp;&emsp; 7.关于干衣机的样机测试，目前该功能暂未加上。
##开发环境
 >&emsp;&emsp; 操作系统：Windows10专业版
 >
 >&emsp;&emsp; 开发软件：Vistual Studio 2017专业版
 >
 >&emsp;&emsp; 芯片型号：STM32F103RCT6和STM32F303RCT6

## 项目架构
```flow
st=>start: Start|past:>http://www.google.com[blank]
e=>end: End:>http://www.google.com
op1=>operation: My Operation|past
op2=>operation: Stuff|current
sub1=>subroutine: My Subroutine|invalid
cond=>condition: Yes
or No?|approved:>http://www.google.com
c2=>condition: Good idea|rejected
io=>inputoutput: catch something…|request

st->op1(right)->cond
cond(yes, right)->c2
cond(no)->sub1(left)->op1
c2(yes)->io->e
c2(no)->op2->e
```

## 

