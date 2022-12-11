# 介绍

publicItemAdd()向屏幕添加元素，目前共有贴图与按钮两种类型的元素

# 如何使用

`publicItemAdd(name, position, meshID, type)`

|参数|定义|格式|
| ------------ | ------------ | ------------ |
name|元素名|字符串
position|位置|列表[x,y]
meshID|贴图文件路径|字符串('mesh/xx.vb')
type|类型|字符串('img'或'btn')

### 案例

在地图放入一个名称为Box3GUI.vb的模型

在代码区写入`world.gui.publicItemAdd('test',[10,10],'mesh/Box3GUI.vb','img')`

效果如下

<img width="1440" alt="效果" src="https://user-images.githubusercontent.com/77569325/206881460-82f04cc8-0ade-44bf-8aa8-96d3ae796798.png">


# 注意事项

- 玩家与世界都有执行权限

- 模型大小必须为`1*y*z`
