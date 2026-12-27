# 棱镜光语 · PRISM OPTICS

> 竖屏实时物理光学解谜与创意光谱实验室（纯原生 HTML5 Canvas 2D + Web Audio，零外部依赖）

**在线直接试玩**：https://yuhaoh526-coder.github.io/prism-optics-lab/

![棱镜光语四联预览](preview/preview_showcase.png)

## 作品简介

**《棱镜光语 · PRISM OPTICS》** 是一款面向移动端竖屏（9:16）单手交互设计的物理光学互动科普作品。无需安装任何依赖，打开即在暗夜光学实验台上实时操控平面镜与冕牌玻璃三棱镜，亲手将白光折射出七色光谱，解密光的反射、色散、复合折叠光路与全内反射之美。

## 核心特性

- **真实物理射线追踪引擎**：实时计算射线—线段/多边形求交、镜面反射向量、斯涅尔折射定律（Snell's Law）与全内反射（TIR）。
- **7 波段柯西色散模拟**：白光入射三棱镜后按波长（650nm 红光 → 420nm 紫光）独立折射，自然展开高对比度发光彩虹光谱。
- **三阶解谜关卡 + 自由光艺工坊**：
  - `01 反射`：调节黄铜平面镜角度，满足 $\theta_i = \theta_r$ 绕过光阑点亮全光谱晶石。
  - `02 分光`：旋转冕牌玻璃三棱镜，让 650nm 红光与 455nm 蓝光同时点亮双晶石。
  - `03 协奏`：三棱镜分光 + 镜面折叠回旋，同步激活红、绿、蓝三色共振晶石。
  - `自由工坊`：自由增删与拖拽三棱镜、平面镜和光阑，探索全内反射与万花筒光路。
- **轻量化科普解析卡与程序化音效**：内置可展开光学原理卡片与 Web Audio 水晶共振音效。

## 本地体验

直接用现代浏览器打开 [index.html](index.html) 即可开始试玩。

## 预览素材

- 四联总览海报：[preview/preview_showcase.png](preview/preview_showcase.png)
- 16 秒竖屏高清演示视频：[preview/demo_preview.mp4](preview/demo_preview.mp4)
- 单屏高清截图：`preview/preview_01_cover.png` ～ `preview/preview_05_reflection.png`
