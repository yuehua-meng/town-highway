# 城镇高速公路 · Town Highway

在钟楼发夹弯漂移出弯，抢到道具箱，再从高架桥顶飞过去。和五辆 AI 赛车争第一，或让自己上一次的最佳成绩成为下一场的对手。

**[▶ 在线试玩](https://yuehua-meng.github.io/town-highway/)**　·　[下载离线版 HTML](https://github.com/yuehua-meng/town-highway/releases/download/v1.0.0/town-highway.html)

*An offline-ready 3D browser kart racer. Race five AI rivals or chase your personal-best ghost across the city in a two-lap time attack.*

## 游戏截图

**六车道具赛 · 起跑看台**  
![六辆卡丁车冲过起跑线，前方是第一排彩色道具箱](六车道具赛-起跑预览.jpg)

**双圈计时赛 · 高架飞跃**  
![红色卡丁车在桥顶追逐蓝色幽灵车，左侧显示第三个计时点的差距](高架飞跃-幽灵车预览.jpg)

| Sprint07 · 车头与驾驶员 | Sprint07 · 车尾视角 |
| --- | --- |
| ![Sprint07 赛车前视实机图](模型/Sprint07-前视实机.jpg) | ![Sprint07 赛车后视实机图](模型/Sprint07-后视实机.jpg) |

## 选一场比赛

| 模式 | 这一局怎么玩 |
| --- | --- |
| **六车道具赛** | 在休闲、标准、高手三档中选择对手。撞开彩色道具箱，用磁铁追近前车，或把护盾留给来袭的导弹。两格道具可以换位。 |
| **双圈计时赛** | 漂移集气，出弯小喷。跑完第一场后，勾选「挑战最佳录像」，下次就能和自己的幽灵车同场出发。每圈八个计时点显示分段差距。 |

## 第一圈怎么开

按 **Enter** 发车，用 **↑ / W** 给油。入弯时按住方向和 **Shift** 漂移，出弯回正，松开油门再按一次触发小喷。触屏设备可以用屏幕上的踏板和方向键驾驶。

| 操作 | 按键 |
| --- | --- |
| 加速、刹车、转向 | ↑ ↓ ← → 或 W S A D |
| 漂移 | Shift |
| 使用道具 / 计时赛氮气 | 空格 |
| 交换道具栏 | Tab |
| 切换视角 / 赛车复位 | C / R |

冲线后可以保存一张 PNG 战绩海报。最佳成绩与幽灵录像保存在当前浏览器。

## 离线运行与模型

用支持 WebGL 的浏览器打开下载的 HTML 即可开赛。游戏逻辑、Three.js 和赛车模型都已内嵌。克隆仓库后也可以直接打开根目录的 `index.html`。

想看看 Sprint07 赛车是怎么做的？仓库附有 [Blender 源文件](模型/Sprint07.blend)、[glTF 二进制模型](模型/Sprint07.glb) 和 [赛车前视图](模型/Sprint07-前视实机.jpg)。
