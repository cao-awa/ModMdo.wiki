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

## loginCheckTimeLimit
default 3000ms

> ModMdo consider this is not cheat or hyper Vanilla category

this option can set time out limit of login check, unit used milliseconds\
player must completed checked by the server, else will be disconnect

## useModmdoWhitelist
default disable

> ModMdo consider this is not cheat or hyper Vanilla category

use modmdo whitelist to ensure player will send identifier when connect to server\
this is independent of the Vanilla whitelist, did not need to use together\
so if you want use this function, then please do not enable Vanilla whitelist

## whitelist

> ModMdo consider this is not cheat or hyper Vanilla category

need enable modmdo whitelist to use this command

### remove
remove a whitelist record of player

example:
``` /modmdo whitelist remove Player233 ```

example:
``` /modmdo whitelist remove Player233 ```

### list 
show all players in whitelist

## onlyCheckIdentifier
default disable\
need enable modmdo whitelist to use this command

> ModMdo consider this is not cheat or hyper Vanilla category

when enable, ModMdo will not to check player name\
only need player identifier is white-listed

## clearEnchantIfLevelTooHigh
default disable\

> ModMdo consider this is not cheat or hyper Vanilla category

when enable, if enchantment level of item is higher than settings\
ModMdo will clear all enchantment for target item

## compatibleOnlineMode
default enable\
need enable modmdo whitelist to use this command

> ModMdo consider this is not cheat or hyper Vanilla category

when enable, player can join without ModMdo when using ModMdo whitelist\
but player must have minecraft account\
then player can be add to temporary whitelist, next is not diff than using ModMdo

when disable, then player must join with ModMdo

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

# temporary-whitelist
need enable modmdo whitelist to use this command

## add
add a temporary whitelist using a player name

example:
``` /temporary whitelist add Player233 ```

this command will create a five minutes whitelist for this player\
player need join server within five minutes\
if player joined, this whitelist will transform to a permanent whitelist\
else then this whitelist will be expired

if a player not who you need using matching name join server get this whitelist\
you need check it by you self\
and use ``` /modmdo whitelist remove PlayerName ``` to remove this whitelist

## remove 
remove a temporary whitelist record of player

example:
``` /temporary whitelist remove Player233 ```

## list 
show all players in temporary whitelist 