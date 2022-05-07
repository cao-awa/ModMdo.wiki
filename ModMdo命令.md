# 配置命令
使用 ``` /modmdo ``` 来配置命令

## here
默认开启

> ModMdo认为这不属于作弊/超原版范畴

## secureEnchant
默认开启

> ModMdo认为这不属于作弊/超原版范畴

如果开启, 将会使用SecureRandom来附魔\
可以防止随机种子操控(附魔操控)\
防止例如 [ClientCommands](https://github.com/Earthcomputer/clientcommands) 或其他mod

这会在对附魔影响不大的情况下防止控制\
(如果你正常地附魔)

SecureEnchant在迭代附魔时使用SecureRandom\
将会替换随机种子

所以如果你使用SecureEnchant, 那么你会失去麻将的恩惠

## rejectReconnect
默认开启

> ModMdo认为这不属于作弊/超原版范畴

如果开启, 将会拒绝重新连接\
有一个玩家在游戏里时, 则不能再加入一个相同的玩家

这个选项会直接取消连接\
不会去发送取消连接的数据包\
所以说再也没有人能把你顶下去了

## deadMessage
默认开启

> ModMdo认为这不属于作弊/超原版范畴

如果开启, 玩家死亡时将会检查玩家设定然后发送死亡反馈\
会发送当时的坐标、维度, 仅此而已

## itemDespawnTicks
默认6000ticks(Vanilla)

> ModMdo认为这属于作弊/超原版范畴\
> 在禁止作弊或原版向的游戏中建议不要修改

这个选项可以设置清除掉落物需要的游戏刻\
在Vanilla Minecraft中, 它被设为6000游戏刻, 也就是5分钟

你可以修改成更多或者更少时间来清除掉落物\
也许这个功能可以做一些有趣的挑战?

使用 ``` /modmdo itemDespawnTicks become <ticks> ``` 来修改清除时间\
使用 ``` /modmdo itemDespawnTicks original ``` 恢复正常值

## tickingEntities
默认启用(Vanilla)

> 待确定条目\
> ModMdo认为这可能属于作弊/超原版范畴\
> 在禁止作弊或原版向的游戏中建议不要修改

这个选项可以设置是否把实体任务加入游戏刻中

当启用时, 将会正常计算实体, 和原版没有任何区别\
当禁用时, 游戏刻将不再会计算实体

禁用可能大幅度降低MSPT\
适用于实体过量卡服时紧急缓解卡顿

## tickingGame
默认启用(Vanilla)

> 已废弃条目 > 自v1.0.17起\
> ModMdo认为这可能属于作弊/超原版范畴\
> 在禁止作弊或原版向的游戏中建议不要修改

这个选项可以设置是否进行游戏刻

当启用时, 游戏将会正常运作, 和原版没有区别\
当禁用时, 游戏将不会进行任何计算, 也不会再同意新的连接

因此暂时只是有命令, 实际上一禁用就会恢复启用状态\
目前还不知道禁用有什么用, 如果没有用的话可能几个版本就会删了\
(也许只是不知道干啥用瞎搞的)

## timeActive
默认启用(Vanilla)

> ModMdo认为这可能属于作弊\
> 在禁止作弊或原版向的游戏中建议不要修改

当启用时, 服务器世界时间会正常运作, 和原版没有区别\
当禁用时, 服务器世界时间将不会运作, 效果类似基岩版的 ```/daylock ```
但是不会锁定时间到白天, 可以是白天也可以是晚上

## runCommandFollow
默认为ops

> ModMdo认为这不属于作弊/超原版范畴

当设为ops时, 具有ops权限的玩家可以订阅运行命令事件\
玩家运行命令时会报告给已订阅的玩家

可选项有ops、all、disable\
ops需要ops权限来订阅\
all不需要权限来订阅\
disable时任何人都不能订阅

## joinServerFollow
默认为ops

> ModMdo认为这不属于作弊/超原版范畴

当设为ops时, 具有ops权限的玩家可以订阅加入游戏事件\
玩家尝试加入游戏和被拒绝加入游戏时会报告给已订阅的玩家

可选项有ops、all、disable\
ops需要ops权限来订阅\
all不需要权限来订阅\
disable时任何人都不能订阅

## loginCheckTimeLimit
默认为3000ms

> ModMdo认为这不属于作弊/超原版范畴

这个选项可以设置登录时检查的超时时间, 使用的单位是毫秒\
玩家必须在超时前完整地通过服务器检查, 否则会被断开连接

## useModmdoWhitelist
默认关闭

> ModMdo认为这不属于作弊/超原版范畴

使用modmdo白名单来确保玩家加入游戏时会发送id\
这是独立于Vanilla白名单的, 这两个东西不需要一起使用\
所以如果你想使用这个功能, 那就请不要弃用Vanilla白名单

## whitelist
需要启用modmdo白名单来使用此命令

### remove
删除玩家的白名单记录

例子:
``` /modmdo whitelist remove Player233 ```

### list 
显示所有在白名单中的玩家

## onlyCheckIdentifier
默认关闭\
需要启用modmdo白名单来使用此命令

> ModMdo认为这不属于作弊/超原版范畴

当启用时, ModMdo将不会检查玩家的名称\
只需要玩家的id在白名单中

## clearEnchantIfLevelTooHigh
默认关闭\

> ModMdo认为这不属于作弊/超原版范畴

当启用时, 如果一个物品中存在超过限制的附魔等级\
ModMdo将清除此物品的所有附魔


## compatibleOnlineMode
默认启用\
需要启用modmdo白名单来使用此命令

> ModMdo认为这不属于作弊/超原版范畴

当启用时, 玩家可以在启用ModMdo白名单时不通过ModMdo加入游戏\
但是玩家必须有正版账号\
然后玩家就可以被添加进临时白名单, 接下来的操作和使用ModMdo是没有什么区别的

when disable, then player must join with ModMdo

# Ranking命令

> ModMdo认为这不属于作弊/超原版范畴

## disable
``` /ranking disable ``` \
禁用排行功能, 会清除正在显示的内容

## create

例: ``` /ranking create onlineTime ```\
设置排行中显示的内容, 完整的例子应该为: ``` /ranking create onlineTime setDisplay {"text":"在线时间"} ```

其他的内容也是一样的格式

onlineTime具有两种可选项\
setDisplay和setScale

setDisplay即设置显示, setScale则是设置时间尺度\
时间尺度可选秒、分钟、小时、天、月，最高只给到月刻度

### deaths
用于排行死亡次数\
``` /ranking create deaths setDisplay {"text":"deaths"} ```

### destroyBlocks
用于排行玩家挖掘的方块数\
``` /ranking create destroyBlocks setDisplay {"text":"destroy blocks"} ```

### onlineTimes
用于排行在线时间(ModMdo时间)\
如果服务器不是一直使用ModMdo, 那么这个数据可能比 gameOnlineTime 排行出来的更少\
假设一直使用, 这个数据可能在服务器卡顿时比 gameOnlineTime 排行出来更多\

因为此时间记录为真实时间, 而原版所使用的记录则为tick\
因此当tick时间过长时, gameOnlineTime 就会少于真实时间
``` /ranking create onlineTime setDisplay {"text":"online time"} ```

### gameOnlineTimes
用于排行在线时间(游戏时间)\
``` /ranking create gameOnlineTime setDisplay {"text":"online time"} ```

### tradesWithVillager
用于排行玩家与村民交易的次数\
``` /ranking create destroyBlocks setDisplay {"text":"destroy blocks"} ```

## randomSwitch

随机切换显示项目

直接运行 ``` /ranking randomSwitch ``` 可以随机切换已经添加的项目\
使用 ``` /ranking randomSwitch interval 100 ``` 来设置每100游戏刻自动随机切换\
使用 ``` /ranking randomSwitch interval 100 nodump ``` 来设置每100游戏刻自动随机不重复切换

将示例中的100替换为-1可以关闭自动切换

# Analyzer命令

> ModMdo认为这不属于作弊/超原版范畴

## self

### vec

使用 ``` /analyzer self vec ``` 来获取自己在服务器中的维度、 坐标、旋转信息

### gameOnlineTime

使用 ``` /analyzer self gameOnlineTime ``` 来获取自己的在线时间

## server

### cpu

使用 ``` /analyzer server cpu ``` 来获取服务器cpu使用

### memory

使用 ``` /analyzer server memory ``` 来获取服务器内存使用

### tps

使用 ``` /analyzer server tps ``` 在actionbar中显示20次tick

使用 ``` /analyzer server tps while 1000 ``` 在actionbar中显示1000次tick

使用 ``` /analyzer server tps keep ``` 在actionbar显示tps监视

使用 ``` /analyzer server tps subscribe ``` 来订阅tps监视器, 运行以上三个命令会自动订阅\
如果已经订阅, 再运行一次此命令即可取消订阅

使用 ``` /analyzer server tps stop ``` 来停止tps监视器

# temporary-whitelist命令
需要启用modmdo白名单来使用此功能

## add
使用一个玩家名称添加临时白名单

例子:
``` /temporary whitelist add Player233 ```

这个命令将为此玩家创建一个五分钟的白名单\
玩家需要在五分钟内进入服务器\
如果玩家加入, 这个白名单将转换为永久白名单\
不然此白名单将会过期

如果一个不是你期望加入的同名玩家获得了这个白名单\
你需要自行检查\
然后使用 ``` /modmdo whitelist remove PlayerName ``` 来清除这个白名单

## remove 
删除玩家的临时白名单记录

例子:
``` /temporary whitelist remove Player233 ```

## list 
显示所有在临时白名单中的玩家