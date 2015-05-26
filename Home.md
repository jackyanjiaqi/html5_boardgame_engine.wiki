# Html5 桌游引擎
游戏元素包含两个主要的实体部分
HexagonMaptile 六边形的地图瓦片 和 Card 卡牌
主要的对象有：
## 1.牌类管理
### 1.1 牌堆 CardStack 
**cardStack.regroup()** 牌堆洗牌
**cardStack.addStack(cardStack)** 加入另一个牌堆
**cardStack.addCard(card)** 加入卡牌
**card.drawACard()** 抽一张牌返回一张卡牌 
### 1.2 卡牌 Card 
####1.2.1 Card属性
card.place 代表卡牌所处的位置
`if(type of card.place == 'object'){
if(instanceof card.place == CardStack){
//表示在牌堆
}
if(instanceof card.place == GameBoard){
//表示在游戏板
}
if(instanceof card.place == UserHand){
//表示在一个玩家的手牌中
}}`
**card.showTo(user)** 展示给一个玩家
//在一个玩家的屏幕上展示这个牌面
注意：在GameBoard上非扣住的牌  instanceof card.place == GameBoard && card.isFlipped 为公开的牌 公开的牌在公共区域默认所有人可见
**card.data** 用于创建该卡牌的原始数据 
**card.isFlipped** 表示该卡牌是否翻面
####1.2.2 Card动作
card.flipOver() 表示一个翻转动作 包含一个动画和一个触发事件{card.playFlipAnimation();card.onFlipped(isDesUp)}
card.executeAsDeclared() 按照声明的内容执行 如果需要交互(例如：选择一名玩家XXXX,决定是否要做XXX)则交互内容必须在声明内容中以脚本的形式写出 否则程序自动决定是否弹出ask框或直接声明失败。
card可以以脚本技能的方式添加任何属性并判断任何属性 但是其作用域仅限定于此card对象 若是对一个类别或是创建全局对象请用字面量集合或在GameBoard上创建（也可以给User添加属性 注意user和User的区别）
注意：大部分系统动作都包含一个以on为开头的回调 对其内部的通知对象列表进行事件分发
## 2.游戏版图
###2.1 MapRegion 地图区
地图区不是一个瓦片 可以理解为可以用于作战的地图
MapRegion除了不能承载游戏声明外 最重要的特点是可以自扩展
通过方法**mapRegion.growMap(mapRegion)**进行地图扩展
一个MapRegion可以包含一个或多个MapTile
一个MapRegion维持一个MapTile链表和各种路径算法 可以看成是MapTile的管理类 同时它还与游戏显示相关类紧密关联负责游戏版图的显示、在相机视角等方面扩展以给游戏以提供更好的战场背景支持。
###2.2 MapTile 瓦片地图
能够实现瓦片的主要有正四边形、正六边形和正八边形尤以正四边形和正六边形居多。
正四边形足够简单 而正六边形变化更多
MapTile更多地承载了计算单元的责任 其承载的地图数据在游戏人物进入 经过 以及离开时分别触发了其**onEnter()**、**onPassby()**和**onLeave()**很好利用该函数可以实现很多战场变化因素

####2.2.1 MapTile 属性
**maptile.pic** 作为地图显示的一个子逻辑MapTile的主要功能是提供地图纹理
**maptile.isEnabled** 以及简单判断是否可以进入等
**maptile.directions** 维持一个方向列表
this.directions.forEach(function(x){console.log(x.renderProxy.cx+":"+x.renderProxy.cy)})//打印所有方向上临位的瓦片的坐标
####2.2.2 MapTile 动作
MapTile也可以作为复杂游戏的一个属性载点 例如添加建筑物、装载属性等 从地图的角度展开变化独有新意。
同时MapTile具有一些方向属性用以链接相邻的瓦片 多个MapTile的方向序列组成一条路径
## 3.Indicator 指示物
指示物在实体游戏中唯一的作用是标示和帮助玩家记忆参数，例如金币、血量、士兵、房屋、财产、金钱等等。
然而游戏中的指示物其实可以通过游戏渲染的方式很好地执行其能力。
在此指示物继承于顶层显示对象View并执行其渲染方法显示在桌面上
Indicator有一个最简单却最重要的属性就是visible来表示是否显示该元素。
事实上所有能在屏幕上显示的元素我们都让他继承于该Indicator对象，然而有一些不同的是Card对象有自己的独特性（我们认为Card对象始终存在于场上且其始终可见）因此不同类型的Indicator的实现方式稍有不同
以下是一些共有方法
indicator.onAddScreen()
indicator.print();
indicator.animateXXX(animEndFunc);
注意:为了加强游戏的吸引力我们在显示对象上引入动画
在原非回调函数前加上animate即可将一个动作动画化
然而动画的异步性使得逻辑判断尤为困难 因此我们加入通用的animEndFunc函数表示一个动画结束时执行的内容我们建议在动画前判断动画是否可行并计算动画所需数据(坐标信息、色值、图片序列等数据)并在动画期间关闭所有用户输入以保持数据一致性等到动画结束再恢复用户行为
默认的用户行为包括'询问' 在脚本中用ask关键字来表示
所有用户行为包含一个沙漏来计数,到达一定时间后关闭询问并执行预设或者程序默认值。
一个可选的用户交互方案是'抢占' 指在一个活动期间内提交一个用户交互请求并挂起等待其他工作完成后完成'交互交接'




