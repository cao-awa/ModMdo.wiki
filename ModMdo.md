# introduction
this is a introduction of ModMdo

> this wiki is for the latest ModMdo version

"草" is ModMdo main author and originator\
"草二号机" is ModMdo main author\
"zhuaidadaya" is ModMdo author

contact to "草":
use Tencent QQ: 1501917367
or mail: 1501917367@qq.com

## agreement
"草" requirements ModMdo use the MCH agreement, extend the agreement from MCH, ModMdo modify and sign in project

about pay for, is continue the MCH agreement, never pay for use ModMdo\
but ModMdo will open sponsorship in the future, if this project is acknowledges by peoples

## notes
ModMdo are experimental now, it not stable\
if you want to try use\
please backup your world when you install new release version

if what problems is happened \
please send issue, note the ModMdo version, Fabric version, and other\
we will solve it(maybe)
## install
ModMdo need Fabric Loader and Fabric API
better to be the latest Fabric Loader and Fabric API version

you can view md file to check minimum version, view in version branch

download in [releases](https://github.com/zhuaidadaya/ModMdo/releases)
## what we do
we modified Minecraft, used Fabric

this mod maybe incompatible to other mods\
(because we used ``` @Overwrite ``` in mixins)\
but we will do best compatible if we can
``` 
solved compatibility issues:
Lithium -> @Overwrite for ItemEntity cause conflict to lithium
solved in v1.0.25

no anything else
```
## other
if you wanna got more details, contact to we, we will make a detailed explains at time
(update in md files)

# Next
next page is [[ModMdo command]]

## a story

> waiting for translate

ModMdo的开发其实挺突然的, 只是因为某一天\
草的minecraft服务器被黑客入侵啦, 黑客扫描IP和端口发现了草的服务器\
因为服里有很多人没有正版, 所以没有打开正版验证, 就导致了黑客猖狂开挂, 非常嚣张\
后面实在是忍不了, 打开了正版验证, 许多人都进不了服了, 但是黑客还在猖狂开挂

开挂其实也就算了, 但是它们破坏了服务器的地图\
然后草选择了直接关闭服务器, 随后找了许多的登录mod尝试\
重新开服过后, 外挂暂时防住了, 但是不一会它们又开始猖狂

这让草突然意识到, 看来应该找一个只让自己人能够进服的mod才能防住它们

在经过几小时的关服寻找, 不负众望, 果然没有找到

就在快要放弃时, 草突然想起来, 好像草会那么一点点的java\
于是便召集草二号机, 以及zhuaidadaya, 准备开始ModMdo的开发(当时还没有这个名)

于是我们花了一天时间, 把基本的fabric, 以及mixin给学会了\
再然后又花了一两天, 看了minecrtaft的源码, 做到了基本的阻止外人登录

不过在那时, token的校验是需要玩家加入游戏的\
就导致了每次玩家进服, 如果不成功的话, 服内玩家总会看到某人加入了游戏又退出了游戏

这很影响游戏

不过因为懒, 就这样咕咕了好几天, 虽然抱怨很多, 但是还是用下来了

就在开发后的一个星期左右, 草觉得这样不行\
于是草就开始阅读minecraft和进行大量的尝试\
但是大多数尝试都以NullPointerException结束

在许多次没有进展时, 草决定暂时不尝试, 先专心研究minecraft的源码\
经过几天的边摸鱼边看代码, 草悟了\
于是就开始了新的尝试, 这次, 依旧是不成功hhhh\
("这次"的尝试是在 ``` onPlayerConnect ``` 方法)

但是这一次尝试过后, 草尝试从更上级的 ```addToServer ``` 方法进行修改\
就这次, 成功解决了登录时提示加入游戏的问题

至此, ModMdo已经解决了扫IP加入游戏的问题

### solicitation tester
```
目前ModMdo找到多名专业外挂使用者, 以及一名玩minecraft的网络工程师
当时使用了 v1.0.7 版本进行测试, 在不使用ModMdo的情况下尝试登录服务器

外挂均表示完全没有办法登录到游戏

而那名网络工程师, 在多次尝试和修改的情况下, 强制(大概)登陆了服务器
不过仅此一次, 在这一次以后进行的数次尝试均为能成功

在v1.0.8版本, 还是同样的人, 试了很多不同的方法, 曾经强制登陆的辉煌却不再
也就是说从v1.0.8版本开始, 除非你是世界知名的黑客, 否则强制连接服务器几乎不可能

在此有偿征集强制进服测试, 在自己机器上建立ModMdo服务器并开启加密token后强制进服
要求保证服务端的ModMdo没有进行过任何修改
要求进服后能够不被断开连接
要求服务端没有任何其他mod重写了ModMdo的修改
在达到以上要求后可以联系 1501917367@qq.com 报告并进行远程服务器测试
在成功连接到草的服务器后可以与草索要回报
```

从 ModMdo v1.0.8 在服务器实装到此次编辑(2022.1.25)\
之前那些人没有任何任何一个成功连接过服务器\
在它们尝试了几天没有成功后, 目前草的服务器以及没有外人尝试连接啦

--write by "草二号机"\
--detail modification by "草"\
--zhuaidadaya translated