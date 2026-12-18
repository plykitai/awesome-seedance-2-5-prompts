# Seedance 2.5 精选提示词与实战工作流

[English](README.md) | [简体中文](README.zh-CN.md)

Seedance 2.5 支持文生视频、图生视频与首尾帧过渡，可在 4–30 秒之间按 1 秒步进精确调时，提供 480p、默认 720p 与 1080p 画质及六种主流画幅，原生音轨默认开启并可随时静音。480p 4 秒 440 积分起（默认 720p 5 秒有声 1,100 积分），提交前明码报价，新账号赠 120 体验积分，成片默认私有且技术失败全额自动退分。

- **Plykit 对应页面**：https://plykit.ai/zh/seedance-2-5?utm_source=github&utm_medium=readme&utm_campaign=option_a_model_repo
- **状态 / 模式**：`text-to-video, image-to-video, reference-to-video`
- **积分与计费说明**：Plykit 工作台运行前透明展示预估积分；技术或安全拦截失败 100% 自动退还积分。

> 提示：在 iOS 应用内浏览器（WebView）中打开时，请切换至 Safari / Chrome 或使用邮箱验证码登录。

## 已验证提示词索引（共 16 条）

| ID | 提示词标题 | 模式 | 文件 |
|---|---|---|---|
| `sd25-01` | 护肤品臂距自拍口播 UGC 广告 | `ecommerce_ad` | [查看提示词](prompts/sd25-01.md) |
| `sd25-02` | 黄金时刻曼哈顿顶层高奢香水广告 | `ecommerce_ad` | [查看提示词](prompts/sd25-02.md) |
| `sd25-03` | 30s 咖啡机竖屏分时分段 UGC 测评广告 | `ecommerce_ad` | [查看提示词](prompts/sd25-03.md) |
| `sd25-04` | 木质调香水玻璃瓶与喷雾拟音对比广告 | `ecommerce_ad` | [查看提示词](prompts/sd25-04.md) |
| `sd25-05` | 粉彩家居毛毯悬浮质感动态生活方式广告 | `ecommerce_ad` | [查看提示词](prompts/sd25-05.md) |
| `sd25-06` | 巴黎顶层公寓五套时装无缝循环变装 Lookbook | `ecommerce_ad` | [查看提示词](prompts/sd25-06.md) |
| `sd25-07` | 饼干广告局部编辑无缝替换成雪糕（多图参考 V2V） | `ecommerce_ad` | [查看提示词](prompts/sd25-07.md) |
| `sd25-08` | 官方首发示范：30s 一镜到底推穿红幕进入后台化妆间 | `cinematic_camera` | [查看提示词](prompts/sd25-08.md) |
| `sd25-09` | Three.js 3D 胶囊白模精准运镜 137 套电影镜头工程库 | `cinematic_camera` | [查看提示词](prompts/sd25-09.md) |
| `sd25-10` | 35mm 悬崖翼装跳伞环海一镜到底（3,811 字超精细物理与声场提示词） | `cinematic_camera` | [查看提示词](prompts/sd25-10.md) |
| `sd25-11` | 悉尼歌剧院、拆解机械表与巨龙攻城空间穿越评测 | `cinematic_camera` | [查看提示词](prompts/sd25-11.md) |
| `sd25-12` | 30s 9:16 维多利亚玻璃温室银镖穿花一镜到底 | `cinematic_camera` | [查看提示词](prompts/sd25-12.md) |
| `seedance-2-5-qs-1` | 黄昏街景新品登场 | `text-to-video` | [查看提示词](prompts/seedance-2-5-qs-1.md) |
| `seedance-2-5-qs-2` | 护肤瓶身微光推镜 | `image-to-video` | [查看提示词](prompts/seedance-2-5-qs-2.md) |
| `seedance-2-5-qs-3` | 首尾帧光影渐变 | `first-last-frame` | [查看提示词](prompts/seedance-2-5-qs-3.md) |
| `seedance-2-5-qs-4` | 21:9 云海天桥航拍 | `first-last-frame` | [查看提示词](prompts/seedance-2-5-qs-4.md) |

## Agent Skill

面向 AI 助手的精简规格与边界说明见 [`skills/seedance-2-5/SKILL.md`](skills/seedance-2-5/SKILL.md)。

## 能力边界与独立声明

策展灵感案例均保留原作者署名与来源；如需更新署名或下架，请联系 hello@plykit.ai（24 小时内处理）。

Plykit 为独立多模型在线平台，与 ByteDance 无隶属或官方背书关系。署名或反馈请联系 `hello@plykit.ai`。
