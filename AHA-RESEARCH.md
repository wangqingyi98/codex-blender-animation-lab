# 阿哈半写实静帧实验的资料和判断依据

[任务书](START-HERE.md) · [环境](SETUP.md) · [通用动画研究](RESEARCH.md) · 2026-12-30

## 先回答什么

在固定灯光和取景下，已有 MMD 模型能否靠材质调整同时保留人物辨识度和面部体积？目前没有实机结论。先比较原始材质、脸部优化、全套材质三张静帧。保留三套工程，允许退回上一版。只在本地使用个人提供的参考图。

## 资产出处

| 角色 | 活动入口 | 配布记录和核验范围 |
| --- | --- | --- |
| 星神★阿哈 | [B 站 4.7 激励计划](https://www.bilibili.com/blackboard/era/mruXBu0dRTHxDRgf.html) | [HoYoLAB 社区说明](https://www.hoyolab.com/article/47406599) 列出「星穹铁道-阿哈.zip」和「星穹铁道-阿哈（皮肤）.zip」。首轮选前者。记录提及 Change 控制，导入后检查实际映射。 |
| 星（后续备选） | [跃迁特别招募](https://www.bilibili.com/blackboard/activity-Hk1xELkY1x.html) | [早期配布索引](https://www.hoyolab.com/article/17994319) 列有男女开拓者。首轮不下载。 |

这些是活动入口和社区索引。压缩包可用性、版本、许可、拓扑和表情均待本地核验。视觉参考可看[官方短片《月下的欢快葬礼》](https://www.youtube.com/watch?v=9Sv425w89tk)，用于观察脸部轮廓、色彩和明暗。按包内规约使用，勿将原包、贴图、改模或私人参考上传到本仓库。

## 公开作品能证明多少

| 成片 | 可核实的内容 | 局限 |
| --- | --- | --- |
| [星与穹 · 我与我，相生相蚀](https://www.bilibili.com/video/BV1ig4y1K7qB/) | 简介署名 miHoYo / 神帝宇，作者自制 Blender 材质和灯光，[作者资源](https://www.aplaybox.com/u/762918786) | 明确为三渲二，未核验原包 |
| [花火 8K](https://www.bilibili.com/video/BV1oq421F78i/) | 简介注明 Blender 4.2 Cycles | 未核验模型来源和成片画风，分辨率不能证明写实度 |
| [银狼与流萤](https://www.bilibili.com/video/BV13CKszQENi/) · [YouTube](https://www.youtube.com/shorts/ezJPB1kRSTQ) | B 站简介列出 miHoYo 与 Blender，抽看 YouTube 版，发束和肤色偏卡通 | 署名不足以确认原包未经修改 |
| [流萤 Chu♡Chu♡Chu](https://www.youtube.com/shorts/5Zhi8ikPnns) | 抽看过人物近景，标题标注 MMD × Blender | 有描边，模型出处待核实 |
| [流萤的不眠之夜](https://www.bilibili.com/video/BV1eD421J7Vc/) | 简介列出 MMD、Blender、Premiere Pro | 未单独确认哪个环节负责最终渲染 |

B 站资料以公开索引的作者简介为主。X 站内搜索要求登录，未找到可同时核验官方原包、Blender 渲染和目标半写实画风的案例。以上作品均不作为 Codex 自动完成该效果的证据。

## 工具取舍

- [MMD Tools](https://github.com/MMD-Blender/blender_mmd_tools) 负责 PMX 导入。上游兼容表列出 Blender 4.2–5.2 配 v4.x，安装时复核。[Blender 形态键](https://docs.blender.org/manual/en/latest/animation/shape_keys/introduction.html)用于检查是否能控制嘴角和眼睑。
- [Principled BSDF](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html)用于皮肤、布料和金属。[Cycles GPU 手册](https://docs.blender.org/manual/en/latest/render/cycles/gpu_rendering.html)用于设备与内存排查。先看侧面轮廓，再判断材质能否解决问题。
- [startoon-srs](https://github.com/XIEYUANSHEN/startoon-srs) 和 [anime-cel-render](https://github.com/Sy1via-sys/anime-cel-render) 属于卡通渲染参考。[StellarToon](https://github.com/festivities/Blender-StellarToon) 明确排除 MMD 变体。这三项不装。
- [Hunyuan3D 2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) 上游列出的几何和纹理生成显存分别为 10 GB 和 21 GB，超过本实验 8 GB 预算。[Meshy 的拓扑说明](https://help.meshy.ai/en/articles/16102152-fix-character-pose-face-and-hand-issues-in-meshy)也指出生成后需检查关节网格。本轮不走图生三维、云服务或视频重绘。

## 结果怎么判

1. 在相同尺寸下看脸。眼睛有神、眼尾不过长，白发有层次，鼻唇保留体积，才考虑采用新版。
2. 正面好看、侧面鼻唇塌陷时先查轮廓和法线。侧面轮廓正常但正面脏灰时先排查贴图、重复阴影和灯光。
3. 若材质版胜出且重开工程可复现，保留该工程作为下一轮基线。若两轮局部修正后仍明显失真，保存最佳版及问题截图，转入局部网格评估。不要继续堆采样或启动整段动画。
