**(NOTICE for English Users: Using tools like Google Translate for translating this article may lead to inaccuracies.)**  

Q:为什么有suu版本的面具，suu版本的面具真的是残血root吗？

A:由于vivo**禁止用户执行su命令**，我们只能将su命令重命名为**suu**或者其它名字来规避这个限制。  
关于残血root，我其实并不理解为什么suu面具就是所谓的残血root  
suu版本的面具和官方版本的面具只有超级用户二进制文件(即su)名字不同而已，其它功能**只要是官方magisk支持的我们也支持**  
某些软件不能获取到root是因为**这些软件仍然试图使用su命令而不是suu命令获得超级用户权限**
<br/></br>

<br/></br>
Q:suu面具真的安全吗？会不会自动安装间谍软件？ 

A:我敢保证我的suu面具和原版的区别只有su文件名不同。
<br/></br>

<br/></br>
Q:为什么过不了momo/hunter/native test/... 等等root检测软件？

A:首先，普通版本的面具从**24.0**版本开始就删除了MagiskHide，所以现在的普通面具根本没有隐藏的功能，被发现环境异常很正常  
如果你仍然想用MagiskHide功能可以考虑使用**KitsuneMask**(即原**MagiskDelta**)  
但我想提醒你注意的是，即使启用了MagiskHide，部分特征可能仍然无法被隐藏，被发现环境异常和我无关。  
特别是momo提示 **"找到 Magisk"** 的，我自己的手机什么异常都有就是没有找到Magisk，**多找找自己的原因**。
<br/></br>

<br/></br>
Q:为什么我手机刷这个面具变砖了/不能用/一堆BUG？  

A:本人学生党，时间紧，且我没有义务专门为了某个机型适配面具  
建议多换几个版本的面具试试  
至于狐狸面具的MagiskHide不能用这问题你得去找huskydg，别私信找我。
<br/></br>

<br/></br>
Q:我有root权限，为什么不能直接安装/卸载面具？

A:此问题常见于vivo联发科机型，在Android系统下无法**读写**boot分区。  
之前有人说此为**联发科**限制且**无法绕过** ~~_虽然我没找到任何证据但事实确实如此_~~
<br/></br>

<br/></br>
Q:为什么我刷了GSI后手机不能触屏了? 

A:解决方法见:[issue #17](https://github.com/4accccc/vivo-Magisk-suu/issues/17#issuecomment-2314446363)
<br/></br>

<br/></br>
Q:为什么没有suu版本的Magisk Alpha？

A:Magisk Alpha 不对**公众**开源。  
不向公众开放源码下载也是情有可原。
<br/></br>

<br/></br>
Q:为什么不做23.0/22.1/....等等老版本面具的suu版？

A:~~因为我懒~~首先网上有23.0的suu版面具，其次老版本面具即使改了也**没啥意义**。
<br/></br>

<br/></br>
Q:我不是vivo手机，可以用suu面具吗？

A:**当然可以**，但我还是建议其它品牌的手机去用普通的面具，我们改suu是无奈之举。  
除非你的手机**也屏蔽su命令**，那当我没说。
<br/></br>

<br/></br>
Q:你可以研究下怎么在vivo的4系内核手机上使用su命令吗？

A:我不可以，但我相信你可以。
<br/></br>

<br/></br>
Q:我可以拿这个面具开挂吗？

A:随你便。但我还是要说，开挂一时爽，蝶嘛火葬场。