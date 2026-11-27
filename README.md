# 城镇高速公路 · Town Highway

**[▶ 浏览器直接开赛](https://yuehua-meng.github.io/town-highway/)**　·　[下载离线游戏](https://github.com/yuehua-meng/town-highway/releases/download/v1.1.0/town-highway.html)

<video controls playsinline preload="none" width="800" poster="https://yuehua-meng.github.io/town-highway/media/grid.jpg" src="https://yuehua-meng.github.io/town-highway/media/item-race.mp4"></video>

[![播放六车道具赛冠军第一视角，完整有声录像 1 分 03 秒](media/race-preview.webp)](https://yuehua-meng.github.io/town-highway/media/item-race.mp4)

[![Sprint07 赛车与车手的高清实机近照，点击进入赛道](模型/Sprint07-前视实机.jpg)](https://yuehua-meng.github.io/town-highway/)

从钟楼发夹弯漂移出弯，穿过高架桥顶，再和五名 AI 抢下一个问号箱。选好难度就能发车；如果想练走线，双圈计时赛会记住你最快的一场，让它成为下一局的幽灵对手。

## 这场高手局，从第五追到第一

**54.970 秒冲线，最高 275 km/h。** 两圈内拾取 15 件道具，释放 14 次，命中对手 2 次。后视镜里能看到追车，道具栏会显示刚刚抢到了什么。

[▶ 播放完整有声录像 · 1 分 03 秒](https://yuehua-meng.github.io/town-highway/replay.html)　·　[下载 4K60 原片（345 MB）](https://github.com/yuehua-meng/town-highway/releases/download/v1.1.0/town-highway-item-race-4k60.mp4)　·　[Gitee 网页版视频文件](https://gitee.com/kongbaiblank/town-highway/blob/main/media/item-race.mp4)

## 选你的比赛

| 模式 | 怎么赢 |
| --- | --- |
| **六车道具赛** | 选休闲、标准或高手，对阵五名 AI。撞箱后可存两件道具，用导弹追击前车，留护盾挡住反击，按冲线顺序决胜。 |
| **双圈计时赛** | 漂移集气，回正后补油小喷。跑完首场就能挑战自己的最佳录像，每圈八个计时点显示领先或落后的秒数。 |

## 第一个弯怎么跑

按 **Enter** 发车，用 **↑ / W** 给油。入弯时按方向和 **Shift** 漂移，松开 Shift，再松一下油门、重新给油触发小喷。道具赛中按 **空格** 使用第一格道具，**Tab** 交换两格。

| 操作 | 按键 |
| --- | --- |
| 加速、刹车、转向 | 方向键或 WASD |
| 漂移 | Shift |
| 使用道具 / 计时赛氮气 | 空格 |
| 交换道具 | Tab |
| 切换视角 / 赛车复位 | C / R |

触屏设备可用屏幕踏板和方向键。冲线后可保存 PNG 战绩海报。个人最佳成绩和幽灵录像保存在当前浏览器。

## 技术架构

| 模块 | 实现 |
| --- | --- |
| 前端 | HTML、CSS 和原生 JavaScript 集成在 `index.html` 中，浏览器可直接打开，支持离线游玩。 |
| 3D 渲染与建模 | Three.js 通过 WebGL 渲染画面，用闭合样条曲线生成赛道。Sprint07 赛车和车手使用 Blender 建模，以 GLB 格式内嵌。 |
| 驾驶与竞赛 | 在浏览器内计算转向、漂移、小喷和碰撞。道具赛由 1 名玩家对阵 5 名 AI，可选休闲、标准或高手难度。 |
| 操作与音效 | 键盘和触屏都能驾驶。Web Audio API 实时合成引擎、漂移和氮气音效。 |
| 成绩与回放 | `localStorage` 在当前浏览器保存个人最佳成绩和幽灵回放，供下次计时赛挑战。 |
| 部署与视频 | GitHub 和 Gitee 同步托管源码与完整的 1080p60 录像。GitHub Pages 提供试玩与在线播放，GitHub Releases 提供 4K60 原片下载。 |

## 离线与模型

用支持 WebGL 的浏览器打开 [离线 HTML](https://github.com/yuehua-meng/town-highway/releases/download/v1.1.0/town-highway.html) 即可游玩。游戏、Three.js 和 Sprint07 模型均已内嵌。仓库另附 [Blender 源文件](模型/Sprint07.blend)、[GLB 模型](模型/Sprint07.glb) 和 [高清车尾实机图](模型/Sprint07-后视实机.jpg)。

喜欢这条赛道，可以在 [GitHub](https://github.com/yuehua-meng/town-highway) 或 [Gitee](https://gitee.com/kongbaiblank/town-highway) 给项目点个 Star，也欢迎带着圈速和操作手感来提建议。
