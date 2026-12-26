# 豆包战术突袭

离线单文件 3D 触屏 FPS。Three.js 已内联到页面中，不依赖外部 CDN，直接用浏览器打开就能玩（电脑可用键盘鼠标，手机横屏可触屏操作）。

## 在线直接玩（GitHub Pages）

- **最新版 v2.2**：https://chinazengjunwei.github.io/doubao-tactical-raid/v2.2-index.html （主入口 https://chinazengjunwei.github.io/doubao-tactical-raid/ 也已同步为 v2.2）
- v2.1：https://chinazengjunwei.github.io/doubao-tactical-raid/v2.1-index.html
- v2.0：https://chinazengjunwei.github.io/doubao-tactical-raid/v2.0-index.html
- v1.0（最初版）：https://chinazengjunwei.github.io/doubao-tactical-raid/v1.0-index.html

## 下载到本地游玩（Releases）

打开右侧 **Releases** 页面，每个版本都挂了独立附件，下载双击即可离线游玩（电脑用 Chrome / Edge，手机把 `.html` 存到手机用浏览器打开即可，手机端建议横屏）：

| 版本 | 下载文件 | 说明 |
| --- | --- | --- |
| **v2.2（最新）** | `doubao-tactical-raid-v2.2.html` | 左半屏摇杆误触修复、塞斯纳 172 重做与油门/摇杆分工、电梯全面修复、车内视角加固、倍镜箱大量增加 |
| v2.1 | `doubao-tactical-raid-v2.1.html` | 鼠标拖动不误开火、横屏触屏方向纠正、翻窗攀爬、飞行摇杆与上机提示 |
| v2.0 | `doubao-tactical-raid-v2.0.html` | 飞机摇杆初版、车辆单摇杆、双队各 10 人、残敌标记、倍镜顺滑 |
| v1.0 | `doubao-tactical-raid-v1.0.html` | 最初版本 |

## 仓库里的版本入口（旧版全部保留，互不覆盖）

| 版本 | 文件 | 说明 |
| --- | --- | --- |
| v2.2（最新，主入口） | `index.html` / `v2.2-index.html` | 当前最新版 |
| v2.2 改动清单 | `v2.2-README.md` | v2.2 相对 v2.1 的逐条差异 |
| v2.1 | `v2.1-index.html` | 保留不覆盖 |
| v2.1 改动清单 | `v2.1-README.md` | v2.1 相对 v2.0 的差异 |
| v2.0 | `v2.0-index.html` | 保留不覆盖 |
| v2.0 改动清单 | `v2.0-README.md` | v2.0 相对 v1.0 的差异 |
| v1.0（最初版） | `v1.0-index.html` | 初版归档，方便回退 |

## 操作速查

- **触屏**：
  - **左下角固定摇杆圆环内**按下拖动才控制移动 / 驾驶 / 机头；**圆环外任何地方（包括整个左半屏其余区域）拖动都只转视角**，绝不误触摇杆。
  - 汽车：单个方形摇杆，前推满油门、后拉倒车到底、左右转向、松手回中；车内视角刚性固定在座椅上，车转向镜头同一帧同步。
  - 飞机（塞斯纳 172）：**右侧油门滑杆管速度**（推到哪里松手就保持在哪里，不自动归零）；**左下摇杆只管机头**（上推机头上仰爬升、下拉机头下俯、左右推压坡度转向）。起飞需要滑跑提速（约 80 km/h 以上且轻带机头离地），低速会失速、超速会解体、轻接地可继续滑跑、重着陆坠毁散架（有限生命直接血条归零）。
  - 电梯：走到轿厢门口或厢内右侧会亮起「▲ 上一层 / ▼ 下一层」面板（显示当前层与顶层），点一下自动接送并开门，可直达天台。
- **电脑**：`W` `S` 前后（飞行俯仰）、`←` `→` 平移（飞行压坡）、鼠标拖动转视角（**拖动绝不开枪**）、左键**单击**射击（车内仅手枪可打）、右键回正驾驶视角、`PgUp`/`PgDn` 或鼠标滚轮调飞机油门、`空格` 跳跃 / 翻窗 / 攀爬雨棚、`A` 开镜、`B` 背包、`C` 上/下载具（飞机旁显示「上飞机」）、`D` 换弹、`E` 蹲下、`F` 趴下。

## 版本说明

- v2.2 与 v2.1 的差别见 [`v2.2-README.md`](./v2.2-README.md)。
- v2.1 与 v2.0 的差别见 [`v2.1-README.md`](./v2.1-README.md)。
- v2.0 与 v1.0 的差别见 [`v2.0-README.md`](./v2.0-README.md)。
