# 介绍

publicBackground()可修改公共GUI的背景图片

# 如何使用

`gui.publicBackground(meshID)`

meshID为.vb模型储存在地图的路径，可在“文件”中查找

### 案例

在地图放入一个名称为Background.vb的模型

<img width="1440" alt="案例" src="https://user-images.githubusercontent.com/77569325/205468639-ea89ad59-82ac-4b2b-a331-8dbaa0217248.png">

<img width="1439" alt="案例" src="https://user-images.githubusercontent.com/77569325/205468709-760be7f6-b362-4711-b39a-71ad8a0841ae.png">

`world.gui.publicBackground('mesh/Background.vb')//服务器开启时，设置背景为Background.vb`

# 注意事项

- 可使用`world.gui.publicBackground()`，也可使用`entity.gui.publicBackground()`。即玩家与世界都有执行权限

- 模型大小必须为`1*64*144`
