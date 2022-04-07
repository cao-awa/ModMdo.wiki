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

## encryptionToken
默认关闭

> ModMdo认为这不属于作弊/超原版范畴

这个选项会生成一个128~1024位的随机字节\
(具体大小使用 [token命令](#Token命令) 进行设置)

然后用AES256算法进行加密\
(AES256加密时用的公钥也是随机生成的)

加密的结果将被用于玩家加入游戏的校验

如果客户端没有发送相同的数据
那么这个客户端将被断开连接

如果客户端安装了ModMdo, ModMdo会自动发送数据
但是需要在"编辑服务器信息"中设置Token

这里有一个Token文件示例(客户端侧)
```
/**
 * this file is database file of "ModMdo"
 * not configs only
 * so this file maybe get large and large
 * but usually, it will smaller than 1MB
 * 
 */
{
    "configs": [
        {
            "encryption_token": {
                "listTag": false,
                "value": "enable"
            }
        },
        {
            "token_by_encryption": {
                "listTag": false,
                "value": {
                    "client": {
                        "minecraft.xxx.com/127.0.0.1:25565": {
                            "token": "ufpDo2mRyCrU9WPlhvyWmCZ/6fUTl3FwsWnwjPs9HNoicSP3mRsID58bS4c8wFg6e4PjgNYnk4diKJK/GGOJKJBU4r6nL9Hapd4rPEG44huzOmV1vgOh/wTCS8dFTl1ixxvI0UEghxapzJH3uwcAYbjrMz8d0Om1Jkq9577D66qpBHnuSlWoprPYJG6TiU2d//BNQzi4JskhJMRqUCc2zp2JQxj4sauPQarx6i4pGwF/K3JWJBFI5pz4/d+CfCF2EuTb2z18xRcDAVj+aoS9q7pUsKwcBCK60GcPxxFsELqUlrD413nBvTyK8JZNs8oVHtPnnP9opMvm1kewNA2ro/vLXPOBN+y3hQmppCnWwPrhzAJPfhgBdrqrD64oLClgN3FuLB/IW6eLrlvbIl2l1I3Wo5Mmr+OT0QdXwh0AOc4HYVrvT0goI6f8OeHmM9kjaYL8zYlc0iCwXUKIOIaF6g==",
                            "login_type": "default"
                        },
                        "backup_minecraft.xxx.com/111.111.111.111:25565": {
                            "token": "ufpDo2mRyCrU9WPlhvyWmCZ/6fUTl3FwsWnwjPs9HNoicSP3mRsID58bS4c8wFg6e4PjgNYnk4diKJK/GGOJKJBU4r6nL9Hapd4rPEG44huzOmV1vgOh/wTCS8dFTl1ixxvI0UEghxapzJH3uwcAYbjrMz8d0Om1Jkq9577D66qpBHnuSlWoprPYJG6TiU2d//BNQzi4JskhJMRqUCc2zp2JQxj4sauPQarx6i4pGwF/K3JWJBFI5pz4/d+CfCF2EuTb2z18xRcDAVj+aoS9q7pUsKwcBCK60GcPxxFsELqUlrD413nBvTyK8JZNs8oVHtPnnP9opMvm1kewNA2ro/vLXPOBN+y3hQmppCnWwPrhzAJPfhgBdrqrD64oLClgN3FuLB/IW6eLrlvbIl2l1I3Wo5Mmr+OT0QdXwh0AOc4HYVrvT0goI6f8OeHmM9kjaYL8zYlc0iCwXUKIOIaF6g==",
                            "login_type": "default"
                        },
                        "minecraft.server.com/123.123.123.123:25565": {
                            "token": "OX1Bv4h6uhRKWbCnRJIBvf2zJuiLJbgN0Oz6UfuTr+P4861KmHaVltpK8UTFcXBY7Y4sTFnwFVnzhJlc8dxR93Ew+l1TxA6sxmq1g9ML/Cc/5LjU1gxVhhz8bzkSaEErO6CPcWEGr9WhvqIBOoVHhKaIHLaVzHunpUB3AiBvtuvAH/Z7p22zE7gK0rMNnJ/YYM1+4DXHZ4jB5/H/ASAeSkOJ3qe8gpkMkK8UfSr8+Ao+fb2p3m8AuMwQjkO6ZAMqomAuSncLJr5WVoI/9Mn3fc42S0dQ4/WXLxMc/cwXf+HDqr5YQHDpX13PNRuu5hH/tjjieBNmHT3fLCVZrufQ1dMIpPtUgMHQMlSalSBo3sxcZ7+OHK85QX2y7TBJDGRwrAhb4PS9aG8o/Yowtz3N9HnGNBYh4AAyW0lM5+hqJGQ3brg5YO1SXoMtBW37X8AoB4mpB0DIXeaf22Gh/5NzOw==",
                            "login_type": "ops"
                        }
                    }
                }
            }
        }
    ],
    "manifest": {
        config: ""
    }
}
```

所有IP都是同一个服务器, 但是你看\
default 和 ops 是不同的\
所以你可以专门设置一个IP来使用op权限

 或者将default的token替换成ops的\
(同时也要把``` default ``` 换成 ``` ops ```)

这个加密不会被成功解密

如果想解密, 你需要尝试非常久
如果你不知道有多久, [看这个](https://zh.wikipedia.org/wiki/%E9%AB%98%E7%BA%A7%E5%8A%A0%E5%AF%86%E6%A0%87%E5%87%86)\
谁想短时间破坏服务器的话, DDoS比这可好太多了

服务器使用本地检查, 公钥没有用了
公钥只在生成时使用到而已

就到这里, 下一个是...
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

## tokenCheckTimeLimit
默认为3000ms

> ModMdo认为这不属于作弊/超原版范畴

这个选项可以检查token时的超时时间, 使用的单位是毫秒\
玩家必须在超时前完整地发送token并通过服务器检查, 否则会被断开连接

# Token命令

> ModMdo认为这不属于作弊/超原版范畴

## regenerate

使用 ``` /token regenerate ``` 生成新的token

以下三种参数
all, 为所有token都重新生成(包括default和ops)\
``` /token regenerate all ```

default, 为default的token重新生成, ops的不变\
``` /token regenerate default ```

ops, 为ops的token重新生成, default的不变\
``` /token regenerate default ```

## size

使用 ``` /token size ``` 来设置生成新token时使用的随机字节大小

参数可选128、256、512、1024或者custom

例如:\
``` /token size 512 ```\
此命令将会设置随机字节大小为512字节

再例如:\
``` /token size custom 114514 ```\
此命令将会设置随机字节大小为114514字节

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

# Jump命令

> ModMdo认为这不属于作弊/超原版范畴

这个命令用于跳转服务器
可以在服务器中连接其他服务器

## to
跳转服务器

语法: ``` /jump to <name> [type] ```\
示例: ``` /jump to test ops ```

这个命令会跳转服务器到"test", 使用"ops"的token
这个token由当前服务器提供

"type"选项有"default"和"ops"

如果没有选择"type", 将会使用客户端token\
这个用法需要客户端有目标服务器, 而且有token

## add
添加服务器到支持列表

语法: ``` /jump add <name> <host> <port> ```\
示例: ``` /jump add test 127.0.0.1 25565 ```

"test"将会显示在支持列表

## remove
从支持列表中删除服务器

语法: ``` /jump remove <name> ```\
示例: ``` /jump remove test ```

如果"test"存在, 将删除, 如果不存在则会出错

## token
设置支持的服务器的token

### remove
删除服务器的token

语法: ``` /jump token remove <name> [type] ```\
示例: ``` /jump token remove test ```

这个命令会删除"test"的"ops"和"default"的token\
如果"test"有token, 即便就一个, 则会清除, 如果没有则会出错

"type"选项有"default"和"ops"\
示例: ``` /jump token remove test ops ```\
这个命令会删除"test"的"ops"的token, 不会删除"default"的token

如果"test"有"ops"的token, 将删除, 如果没有则会出错

"default"也是一样, 只是把"ops"换为"default"

### set
设置服务器的token

语法: ``` /jump token set <name> <type> from <source> [source path] ```\
示例: ``` /jump token set test ops from jsonFile "token/token.json" ```

这条命令的意思是: 从"token/token.json"文件设置"test"的"ops"的token\
以及这个文件是json格式的

"type"选项有"default"和"ops"

"source"选项有"sourceFile"、"jsonFile"、"this"

"sourceFile"是直接的token文件, 只有token, 没有其他任何内容\
格式就像是在 ``` token/token.txt ``` 的token文件\
需要一个文件路径

"jsonFile"是json文件\
格式就像是在 ``` token/token.json ``` 的token文件
需要一个文件路径

"this"是当前服务器的token