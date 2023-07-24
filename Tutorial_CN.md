# 准备工作

## 前置知识

1. 立绘按照实装顺序，使用_1、_2等序号依次标记
2. 立绘存在复数图层的情况，除了基本的_tex以外，还有_rw_tex、_front_tex、_middle_tex等后缀
3. 特殊的皮肤有特殊的后缀，比如改造皮肤带_g后缀、誓约皮肤带_h后缀、国服特供带_hx后缀、META阵营带_alter后缀等
4. 一些皮肤可以隐藏背景，隐藏了背景的皮肤带_n后缀，以与本体区分

## 目录结构

以dafeng_h（大凤誓约）为例

![file_hierachy](https://raw.githubusercontent.com/MuteApo/MyPics/master/AzurLaneTachieHelper/20230724221650.png?token=AP3QHBASM6M4WQ6Y74AASDLEX2EBA)

* 顶层文件夹名称随意，此处需存放立绘的元数据（游戏文件夹AssetBundles\painting下不带_tex的文件），请注意与表情差分文件区分，它们具有相同的文件名
* painting文件夹下存放立绘的各个依赖项（游戏文件夹AssetBundles\painting下所有带有_tex后缀的文件），也就是立绘每个图层的资源包
* paintingface文件夹下存放立绘的表情差分，来自游戏文件夹AssetBundles\paintingface，请注意与元数据文件区分，它们具有相同的文件名

需要注意，_n立绘与本体立绘使用不同的mesh，本质上可以认为是两个立绘

比如dafeng_h_n引用的图层资源包是dafeng_h_n_tex，并非本体的dafeng_h_tex

工具使用时的懒人做法，或者说保险起见，可以把带和不带_n的_tex文件都复制过来

表情差分是可选的，工具可以单独对立绘进行处理，不要求两个同时都有

## 立绘拆包

以dafeng_h（大凤誓约）为例。

启动工具，点击文件->打开元数据，选择dafeng_h

若目录结构放置正确，工具能自行检测并读取依赖项。

表格中显示了部件名称与完整路径，用于确认自动解析的结果是否正确

![open_meta](https://raw.githubusercontent.com/MuteApo/MyPics/master/AzurLaneTachieHelper/20230724223454.png?token=AP3QHBHV2WRO3NMTP5ARCULEX2GEY | height=200)
