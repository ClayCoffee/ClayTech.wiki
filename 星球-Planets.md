**This page is not fully translated, there may be some grammatical errors or untranslated words.**

# 启用&禁用一颗星球 (服主看)
## 简述
粘土科技中添加了几颗星球。然而,默认这些星球都不会被启用。你可以打开插件配置文件夹中的`planets.yml`文件，并修改对应星球的项的值为`true`。
## 示例
例如，我要启用`CMoon`这颗星球，编辑星球配置文件(planets.yml)，它里面的内容应该是类似于这样的:  
`world: true`   
`CMoon: false`  
`world-spawnMobs: true` #是否生成怪物,可自定义  
`CMoon-spawnMobs: false`  
只需要修改`CMoon`中的`false`为`true`，并重启服务器，即可启用该颗星球。禁用同理。

# 前往某颗星球 (玩家看)
## 简述
服主启用了星球之后，该如何前往呢?粘土科技添加了多种机器和资源，用于制造火箭和燃料。  
关于火箭的机器:  
主要有:  
`火箭发射器` ——发射火箭,拿着充满足够燃料的火箭右键本机器,并选择一颗目标星球,即可发射。  
`火箭组装器` ——组装火箭,根据配方放入图纸(一阶火箭不需要)和配方,即可开始合成.  
`火箭燃料制造器` ——制造火箭燃料,放入资源`粘土燃料`和其他物品即可制造燃料。  
`火箭燃料注入器` ——为火箭注入燃料.  
** 以上机器除了火箭发射器,均需要足够电力才能开始运转  
关于火箭的燃料:  
主要有:  
`混合火箭燃料` ——用于为火箭注入燃料,一次可注入五点  
燃料所需的计算公式:
设距离为d,所需燃料应为`25+d`.例如:主世界与月球的距离是`100`ly,所需的燃料即为100+25=`125`点。  
**此外,针对非宜居星球还需制造对应危害等级的宇航服，宇航服可以用于危害等级等于或小于其防护等级的任何星球上。宇航服需要注入氧气，需要使用`宇航服氧气注入机`。工作时，这个机器额外会消耗高于机器方块一格的树叶，每注入一次消耗一次。宇航服一共有4件装备，如果不穿齐或氧气不足会受到每秒5点的伤害。**  
**此外要注意的是,请带好回程的燃料及所需的燃料注入机,否则可能会被困在该星球上。**
## 示例
制造好对应的机器和火箭的材料,组装好火箭并注入燃料,造出宇航服并注入好氧气,通过火箭发射器即可去往你想要的星球.
# 星球的特性
## 简述
到达星球后,会根据其表面重力给予无限期时长(直到离开该星球)的跳跃提升buff，且buff的等级会根据该星球的重力而给予。设该星球的重力为1/nG，则buff的等级应为`n-1`。  
此外，在寒冷的星球上无法放置液体(除了炼药锅和粘液科技的坩埚可以放置,因为特性,你懂的)。尝试放置水液体会导致水的源头方块变成蓝冰,尝试放置岩浆液体会导致岩浆的源头方块变为黑曜石。  
在每一颗星球上会有不同的矿物分布。详见下一节。
# 星球
## 月球
月球作为一颗主世界的卫星,距离主世界100ly,不宜居,且寒冷,危害等级为1级。月球表面有着白色的月球岩石,在某些极低的地方(y≤66)，还会有岩浆湖。(为什么这里的岩浆不变成黑曜石?因为那里太热)(划掉)  
月球分布着如下矿物:  
`钻石矿` ——较多,y轴随机,一次最多生成12个,最少生成7个  
`煤矿` ——超多,y轴随机,一次最多生成18个,最少生成12个  
`粘土融合矿` ——一般,y轴随机,一次最多生成6个,最少生成3个,在Y=15处分布最多  
`铜矿` ——富含,y轴随机,一次最多生成8个,最少生成5个  
`克里普岩` ——稀少,分布在y≥20,≤30的地方.一次最多生成6个,最少生成3个  
**月球应该是你第一颗登陆的星球,因为这颗卫星分布着丰富的矿物和较低的危害等级**
## 火星
**目前仅限预览版,bug较多,仅供测试,之后可能更改**  
嘿!登陆月球之后是不是应该登陆火星呢?这颗星球距离主世界100ly(搞了二阶火箭之后会更改),不宜居,且寒冷,没有危害等级。火星表面有着赤红色的岩石。  
请注意，火星地表下有巨大的岩浆湖。  
火星目前没有矿物分布。（未添加）
## 小行星带
**需要安装附属 AsteroidBelt**  
小行星带是主世界的一个卫星环，距离主世界30ly,不宜居,且寒冷,危害等级为1级。  
小行星带分布着如下矿物:  
`金块` ——较少,分布在星核周围;  
`铁块` ——比金块略多,分布在星核周围.  
**不建议新手登陆这里,因为矿物资源稀少,但是又是距离主世界最近的地方,可以当做中转站**  

** English Version **

# Enable or disable a planet (for the server owners)
## Description
ClayTech added some planets. However, these planets will be not enabled by default. You can open the `planets.yml` file in the plugin configuration folder and modify the value of the corresponding planet to `true`.  
## Example
For example, I want to enable the planet `CMoon` and edit the planet configuration file (planets.yml). The content in it should be similar to this:  
`world: true`  
`CMoon: false`  
`world-spawnMobs: true` #Whether to spawn monsters, can be customized  
`CMoon-spawnMobs: false`  
Just modify the `false` in `CMoon` to `true` and restart the server to enable the planet. Disabling planets is the same way.

# Go to a planet (for the player)
## Description
After the server owner activates a planet, how should he go? ClayTech added a bunch of machines and resources to make rockets and fuel.
About the rocket machine:  
They are:    
`Rocket Launcher`- Launch a rocket, hold a rocket filled with enough fuel in your hand,and then right-click the machine, and select a target planet to launch.  
`Rocket Assembler`- Assemble a rocket, put in the blueprint (not required for the first tier rockets) and the recipe according to the recipe book.  
`Rocket Fuel Genetator` - To make rocket fuel, put the resource `Clay Fuel` and other items to make fuel.  
`Rocket Fuel Injector` - inject fuel into the rocket.  
** Except for the rocket launcher, all the above machines need enough power to start operation  
Regarding rocket fuel:  
They are:  
`Mixed rocket fuel` - used to inject fuel into the rocket, five fuel points can be injected at a time  
Calculation formula required for fuel:  
Suppose the distance is d, and the required fuel should be `25+d`. For example, if the distance between the overworld and the moon is `100`ly, the required fuel should be 100+25=`125` fuel points.  
** In addition, for non-livable planets, spacesuits with corresponding hazard levels must be manufactured. Spacesuits can be used on any planet with hazard levels equal to or less than its protection level. The spacesuits need to be injected with oxygen, and the `Spacesuit Oxygen Injector` is required. When the machine working, it consumes an extra leaf block which is a block higher than the machine, and it consumes every time when it starts injecting. The spacesuits have a total of 4 pieces of equipment. If you don’t wear it properly or you don’t have enough oxygen, you will suffer 5 points of damage per second. **
**In addition, please note that bring the enough fuel for the return and the Rocket Fuel Injecter, otherwise you may be trapped on the planet. **
## Example  
Make the corresponding machine and rocket materials, assemble the rocket and inject fuel, craft a spacesuit and inject oxygen, and go to the planet you want through the rocket launcher.
# The characteristics of the planet
## Description  
After reaching the planet, you will be given an indefinite time (until you leave the planet) jump boost buff, and the buff level will be determined according to the planet's gravity. Assuming that the gravity of the planet is 1/nG, the buff level should be `n-1`.  
In addition, liquids cannot be placed on cold planets (except for cauldrons and Slimefun crucibles, because of the characteristics, you know).  
Attempts to place water liquids will cause the water source block to turn into blue ice, and attempts to place lava will cause the lava source block to turn into obsidian.  
There will be a different distribution of minerals on each planet. See the next section for details.
# Planet
## Moon
As a moon of the overworld, the moon is 100 ly away from it. It is not livable and cold, and its hazard level is level 1. There are white lunar rocks on the surface of the moon, and in some extremely low places (y≤66), there will be lava lakes. (Why doesn't the lava here turn into obsidian? Because it is too hot) (crossed out)  
The moon is distributed with the following ores:  
`Diamond ore` - more, the y-axis is random, at most 12 are generated at a time, and at least 7 are generated  
`Coal ore` - super many, y-axis is random, at most 18 generated at a time, at least 12 generated  
`Clay fusion ore` - Generally, the y-axis is random, at most 6 are generated at a time, at least 3 are generated, and the most distributed at Y=15  
`Copper ore` - Generally, the y-axis is random, at most 8 generated at a time, at least 5 generated  
`Krip Rock` - rare, generated in places where 20≤y≤30. At most 6 will be generated at a time, and at least 3 will be generated  
**The moon should be your first planet to land, because it is rich in ores and has low hazard level**
## Mars
**Currently in heavy development, there might be many bugs, only for testing, and may be changed at any time**
Hey! Should we land on Mars after landing on the moon? This planet is 100 ly away from the overworld (it will be changed after the Tier-2 rocket comes out), and it is not livable, cold, and has no hazard level(Currently). There are scarlet rocks on the surface of Mars.
Note that there is a huge lake of lava beneath the surface of Mars.
There is currently no ores distribution on Mars.
## AsteroidBelt
**Require the addon AsteroidBelt**
The Asteroidbelt is a ring of the overworld. It is 30ly away from it. It is not habitable and cold, and its hazard level is level 1.
The Asteroidbelt is distributed with the following minerals:
`Gold block` - less, distributed around the star core;
`Iron block` - slightly more than gold blocks, distributed around the star core.
**It is not recommended for novices to log in here, because its resources are scarce, but it is the closest place to the overworld, which can be used as a transit point**