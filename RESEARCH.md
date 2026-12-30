# 用 Codex 做 3D 人物动画，哪些环节已有公开证据？

[首页](README.md) · [安装](SETUP.md) · [风铃动画](WINDBELL.md) · [阿哈静帧与 MMD 调研](AHA-RESEARCH.md)　｜　2026-12-30

## 先看这三组

1. **人物表演**　Aidan Stanik 的 [House Lights](https://www.youtube.com/watch?v=IgkP0Q0mfKM) 用 Blender Studio 的 Storm 绑定角色。先看 [20:42 成片](https://www.youtube.com/watch?v=IgkP0Q0mfKM&t=1242s)，再回到 [01:52 角色控制](https://www.youtube.com/watch?v=IgkP0Q0mfKM&t=112s)、[04:12 工作流](https://www.youtube.com/watch?v=IgkP0Q0mfKM&t=252s)、[08:34 成本](https://www.youtube.com/watch?v=IgkP0Q0mfKM&t=514s)、[15:23 分镜](https://www.youtube.com/watch?v=IgkP0Q0mfKM&t=923s)、[19:26 GPU](https://www.youtube.com/watch?v=IgkP0Q0mfKM&t=1166s) 和 [22:51 口型](https://www.youtube.com/watch?v=IgkP0Q0mfKM&t=1371s)。作者明确提及 Codex 和 Astra，复用了已有绑定及面部控制。
2. **动作与摄影**　同一作者的 [Full Character Animation](https://www.youtube.com/watch?v=KgOw8kmjKnA)。比较 [06:25 无参考挥手](https://www.youtube.com/watch?v=KgOw8kmjKnA&t=385s) 和 [08:26 加入动作参考](https://www.youtube.com/watch?v=KgOw8kmjKnA&t=506s)。再看 [04:32 MCP 连接](https://www.youtube.com/watch?v=KgOw8kmjKnA&t=272s) 和 [12:43 滑板跟拍](https://www.youtube.com/watch?v=KgOw8kmjKnA&t=763s)。观察手腕何时跟上手肘，以及相机是否掩盖人物滑步。
3. **能打开检查的工程**　[Conceptual Smooth Rigging 图库](https://github.com/gokayfem/conceptual-smooth-rigging#rigging-gallery) 提供 [3:42 配乐研究片](https://github.com/gokayfem/conceptual-smooth-rigging/releases/download/v0.1.0/Warrior-Scored.mp4)、[Warrior.blend](https://github.com/gokayfem/conceptual-smooth-rigging/releases/download/v0.1.0/Warrior.blend) 和 [重建脚本](https://github.com/gokayfem/conceptual-smooth-rigging/tree/main/examples/orc)。其中连续跑酷段约 40 秒。按作者建议，对比第 1241、2241 帧，绕到侧面看髋部和大腿。针对这个角色拟合的修复参数不能直接套到其他骨架上。项目支持 Codex，演示片的完整制作归属未核实。

## 创作者记录

| 来源 | 可借鉴之处 | 证据边界 |
| --- | --- | --- |
| [Karan M V · 45 秒对话短片](https://www.linkedin.com/posts/mvkaran_i-turned-an-idea-of-mine-into-a-finished-activity-7503352964523188224-2bLe) | 复用三维资产，分开调整对白、表情、灯光和音乐 | 作者负责导演与反馈，另有图像模型参与 |
| [fal 的 X 原帖](https://x.com/fal/status/2131547952401309803) · [镜像](https://teapaw.org/fal/status/2131547952401309803) | 概念图、建模、绑定到游戏角色动画 | 厂商演示，涉及外部服务，调用费用另计 |
| [Owen 的 X 主页](https://x.com/owenyuwono) · [公开镜像](https://teapaw.org/owenyuwono) | 9 月 17–18 日记录 Tripo3D 网格、Blender 清理、Mixamo 绑定、下巴变形修复 | 仅定位到作者动态，未核到单帖永久链接 |
| [Procedural Animation 影片与制作方法](https://github.com/remi-kailli/blender-procedural-animation-skill) | Octet、Noir Braise、Colibri，学习如何拆解场景、灯光和动画 | 作者将这三部演示标记为 Claude Opus 5.6 制作 |

依据公开的作者自述、视频章节、仓库文档和部分 X 镜像汇总。未逐帧观看全部外部作品，未在本项目实测插件。没有证据保证长篇双人舞、复杂接触或细腻情绪能够一次自动完成。

## 工具选择

| 工具 | 解决什么问题 | 何时用 |
| --- | --- | --- |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) · [动画指南](https://github.com/ahujasid/mcp-for-blender/blob/main/src/blender_mcp/guides/animation.md) | 连接 Blender，检查场景，操作骨骼、曲线、相机与预览 | 首选社区控制桥 |
| [Conceptual Smooth Rigging](https://github.com/gokayfem/conceptual-smooth-rigging) | 多视角检查接触、体积和关节变形 | 首选项目级 Skill |
| [Codex Blender](https://github.com/bestmaa/codex-blender) · [Skill](https://github.com/bestmaa/codex-blender/blob/master/skills/blender/SKILL.md) | 结构化命令，先读取实际骨骼名称再动画 | 备选桥，避免同时接入 |
| [Blender Animation Retargeting](https://github.com/venkateshannabathina/Blender-animation-retargeting) | 把 Mixamo 动作迁移至已有骨架并烘焙 | 第二阶段，先核对骨架支持，不能保证锁脚或布料 |
| [FreeClipMoCap](https://github.com/rnsfh/FreeClipMoCap) | 从自拍动作提取姿态 | 需要全身动作时评估，开发中，先读隐私说明 |
| [Remotion](https://github.com/remotion-dev/skills) · [Cinetic](https://github.com/Leonxlnx/cinetic) · [HyperFrames](https://github.com/heygen-com/hyperframes) | 编排镜头、卡点、字幕和后期合成 | 多镜头阶段再选，首片不依赖 |

## 人物、动作与授权

- [Blender Studio 角色库](https://studio.blender.org/characters/) 的 [Rain v4](https://studio.blender.org/characters/rain/v4/) 有面部控制，页面标注 Blender 5.2 LTS 和 CC BY。若使用，应保留作者要求的署名 “Rain Rig (CC) Blender Foundation | studio.blender.org”，并写明来源、许可链接及修改内容。
- [Snow v2](https://studio.blender.org/characters/snow/v2/) 可作备选，先检查版本与授权。[Storm](https://studio.blender.org/characters/storm/v1/) 需要 Blender 5.0 或以上，获取权限与当前价格以资产页为准。开放许可与免费下载是两个条件。
- [Mixamo](https://www.mixamo.com/) 的 [Adobe FAQ](https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html) 列有个人 Adobe ID 和地区限制，包括中国区账号。首次样片不依赖它。

## 性能和费用如何衡量

[Blender 系统要求](https://www.blender.org/download/requirements/) · [GPU 渲染手册](https://docs.blender.org/manual/en/latest/render/cycles/gpu_rendering.html) · [软件许可](https://www.blender.org/about/)

先用 EEVEE 评估近景、半身和最复杂一帧，记录分辨率、显存峰值、冷启动时间和稳定单帧耗时。按平均每帧 5 秒计算，240 帧约 20 分钟，尚未计入载入与编码。这只是算例。8 GB 显存不保证任意场景都流畅。超出预算时，先减背景贴图、阴影和采样，再降预览分辨率，保留人物表情和帧率。

首轮不购买素材、API 或云 GPU。电脑用电、Codex 已有额度与人工修改时间仍有成本。记录每次修改的原因，比较调整一处表情需要重渲哪些帧。
