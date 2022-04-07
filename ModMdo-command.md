# config commands
use ``` /modmdo ``` to config ModMdo

## here
default enabled

> ModMdo consider this is not cheat or hyper Vanilla category

## secureEnchant
default enabled

> ModMdo consider this is not cheat or hyper Vanilla category

if enable, will use SecureRandom to enchant\
can prevent random seeds control(in enchant)\
prevent like [ClientCommands](https://github.com/Earthcomputer/clientcommands) or other mod

it will not be much enchant deviation when prevent control\
(if your enchant in normally)

SecureEnchant use SecureRandom in iteration enchanting\
will replace the random seed

so if use SecureEnchant, you lost the favours of Mojang

## rejectReconnect
default enabled

if enable, will reject reconnect\
have a player in the game, then cannot join same player again

this option will direct cancel connect\
no send disconnect packet\
so no anyone can reconnect to server with your account

## encryptionToken
default disabled

> ModMdo consider this is not cheat or hyper Vanilla category

this option will spawn 128~1024 random bytes\
(bytes size set by [token command](#Token-command))

and encryption by AES256\
(AES256 public key also is random spawn)

the result will checked when player join game

if client did not send a data identical this result\
then this client will disconnected

if client installed ModMdo, ModMdo will auto send data\
but need set token in "edit server info" screen

here is a token config example(client side)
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

all IP address are the same server, but you see\
default and ops is different\
so you can set a IP to use op\

or replace default token to ops token\
(and replace the ``` default ``` to ``` ops ```)

this encryption will not be decryption

if want to decryption, need to try lots time\
if you do not know how long, [see this](https://en.wikipedia.org/wiki/AES_Corporation)\
who want to destroy server in a short time, DDoS is better than this

server use local check, public key not be useful\
public key only used in spawn token

end this, next is...

## deadMessage
default enabled

if enable, when player dead will check player profile and send dead message\
will send position, dimension, only that

## itemDespawnTicks
default 6000ticks(Vanilla)

> ModMdo consider this is cheat or hyper Vanilla category\
> recommended not to modify in no cheating game or Vanilla game

this option can set remove dropped items after how many ticks\
in Vanilla Minecraft, it is 6000ticks, is 5 minutes

you can modify to more time or less time for remove items\
maybe this function can make a funny game challenge?

use ``` /modmdo itemDespawnTicks become <ticks> ``` to modify remove time\
use ``` /modmdo itemDespawnTicks original ``` reset remove time to Vanilla value

## tickingEntities
default enabled(Vanilla)

> no determined entry\
> ModMdo consider this maybe is cheat or hyper Vanilla category\
> recommended not to modify in no cheating game or Vanilla game

this option can set tick entities or not

if enabled, will tick entities, is Vanilla option\
if disabled, will not tick entities

disable maybe significantly reduced MSPT\
it is applicable urgent reduce lag when excessive entities cause server overload

## tickingGame
default enabled(Vanilla)

> obsolete entries > since v1.0.17\
> ModMdo consider this maybe is cheat or hyper Vanilla category\
> recommended not to modify in no cheating game or Vanilla game

this option can set tick game or 

if enabled, game will function properly, is Vanilla option\
if disabled, game will stop game calculation, and will not accept new connect

so this only have command, it will be reset when you disabled\
we do not know what this use is, if useless, maybe delete it after few version\
(maybe just blind make, for funny)

## timeActive
default enabled(Vanilla)

> ModMdo consider this maybe is cheat\
> recommended not to modify in no cheating game or Vanilla game

if enabled, server world time will function properly, is Vanilla option\
if disabled, server world time will not be update, effect like command ``` /daylock ``` in bedrock editon
but will not be lock time to day, it can be day or night

## runCommandFollow
default is ops

> ModMdo consider this is not cheat or hyper Vanilla category

when ops, ops player can follow run command event\
will report to following player when player run command

option have "ops", "all", "disable"\
"ops" need ops permission to follow\
"all" is anyone can follow\
"disable" is anyone cannot follow

## joinServerFollow
default is ops

> ModMdo consider this is not cheat or hyper Vanilla category

when ops, ops player can follow join game event\
will report to following player when player try join game or rejected join by ModMdo

option have "ops", "all", "disable"\
"ops" need ops permission to follow\
"all" is anyone can follow\
"disable" is anyone cannot follow

## tokenCheckTimeLimit
default 3000ms

> ModMdo consider this is not cheat or hyper Vanilla category

this option can set time out limit of token check, unit used milliseconds\
player must completed sent token and checked by the server, else will be disconnect

# Token command

> ModMdo consider this is not cheat or hyper Vanilla category

## regenerate

use ``` /token regenerate ``` to spawn new token

here have 3 options
all, spawn token for all(default and ops)\
``` /token regenerate all ```

default, spawn token for default, do not change ops\
``` /token regenerate default ```

ops, spawn token for ops, do not change default\
``` /token regenerate default ```

## size

use ``` /token size ``` to set random bytes size of spawn new token

have 4 options, 128、256、512、1024 or custom

example:\
``` /token size 512 ```\
this command will set random bytes to 512bytes

example:\
``` /token size custom 114514 ```\
this command will set random bytes to 114514bytes

# Ranking command

> ModMdo consider this is not cheat or hyper Vanilla category

## disable
``` /ranking disable ``` \
disable ranking feature, will remove displaying ranks

## create

example: ``` /ranking create onlineTime ```\
set ranking display object, a completed example: ``` /ranking create onlineTime setDisplay {"text":"online time"} ```

other object are same to this

onlineTime and gameOnlineTime have two options\
setDisplay and setScale

setDisplay is set display, setScale is set time scale\
time scale can option second, minute, hour, day, month，the month is highest

### deaths
use to rank deaths\
``` /ranking create deaths setDisplay {"text":"deaths"} ```

### destroyBlocks
use to rank destroy blocks of player\
``` /ranking create destroyBlocks setDisplay {"text":"destroy blocks"} ```

### onlineTimes
use to rank online times(ModMdo time)\
if server is not always use ModMdo, then this data may less than gameOnlineTime object\
assumed to always use, this data may more than gameOnlineTime object if server lags

because this recorder using real time, and Vanilla recorder using tick\
so gameOnlineTime will less than real time if tick time too long
``` /ranking create onlineTime setDisplay {"text":"online time"} ```

### gameOnlineTimes
use to rank online times(game time)\
``` /ranking create gameOnlineTime setDisplay {"text":"online time"} ```

### tradesWithVillager
use to rank trades with villager of player\
``` /ranking create destroyBlocks setDisplay {"text":"destroy blocks"} ```

## randomSwitch

random switch display object

direct run command ``` /ranking randomSwitch ``` can random switch display to added object\
use ``` /ranking randomSwitch interval 100 ``` to set auto switch every 100 ticks\
use ``` /ranking randomSwitch interval 100 nodump ``` to set auto no dump switch every 100 ticks

changed 100 in examples to -1 off the auto switch

# Analyzer command

> ModMdo consider this is not cheat or hyper Vanilla category

## self

### vec

run ``` /analyzer self vec ``` to get dimension, position, rotation information of self in server

### gameOnlineTime

run ``` /analyzer self gameOnlineTime ``` to get online time of self

## server

### cpu

run ``` /analyzer server cpu ``` to get cpu usage of server

### memory

run ``` /analyzer server memory ``` to get memory usage of server

### tps

run ``` /analyzer server tps ``` to show 20 times tick in actionbar

run ``` /analyzer server tps while 1000 ``` to show 1000 times tick in actionbar

run ``` /analyzer server tps keep ``` to show tick monitor in actionbar

run ``` /analyzer server tps subscribe ``` to subscribe to tps monitor, run above three commands will auto subscribe\
if subscribed, run this command again to unsubscribe

run ``` /analyzer server tps stop ``` to stop tick analyzer

# Jump command

> ModMdo consider this is not cheat or hyper Vanilla category

this command use to jump server\
can connect other server in server

## to
jump to server

syntax: ``` /jump to <name> [type] ```\
example: ``` /jump to test ops ```

this command will jump server to "test", used "ops" token
this token is provided by current server

"type" option have "default" and "ops"

if no "type" select, will use client token\
this usage need client have target server, and have token

## add
add server to supported list

syntax: ``` /jump add <name> <host> <port> ```\
example: ``` /jump add test 127.0.0.1 25565 ```

"test" will show in supported list

## remove
remove server from supported list

syntax: ``` /jump remove <name> ```\
example: ``` /jump remove test ```

if "test" is existent, will remove, if not then error

## token
setting token of supported server

### remove
remove token of server

syntax: ``` /jump token remove <name> [type] ```\
example: ``` /jump token remove test ```

this command will remove "ops" and "default" token for "test"\
if "test" has token, even just one, will remove, if not then error

"type" option have "default" and "ops"\
example: ``` /jump token remove test ops ```\
this command will remove "ops" token for "test", do no remove "default" token

if "test" has "ops" token, will remove, if not then error

"default" also is, just replace "ops" to "default"

### set
set token of server

syntax: ``` /jump token set <name> <type> from <source> [source path] ```\
example: ``` /jump token set test ops from jsonFile "token/token.json" ```

this command is mean: set "ops" token of "test", from "token/token.json" file\
and this file is json format

"type" option have "default" and "ops"

"source" option have "sourceFile", "jsonFile", "this"

"sourceFile" it is direct token file, only token, no other information any things\
format similar token file in ``` token/token.txt ```\
need a file path

"jsonFile" it is json file\
format similar token json file at ``` token/token.json ```\
need a file path

"this" is token in current server