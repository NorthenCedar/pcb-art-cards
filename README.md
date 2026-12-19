# PCB Art Cards · 二次元白油局部沉金 PCB 收藏卡

用**嘉立创 EDA 专业版**绘制的 90 × 60 mm（R2 圆角、1.6 mm 板厚）白色阻焊 + 黑色丝印 + 局部沉金二次元角色收藏卡合集。

> 💡 **打样与费用说明**：嘉立创 **2～6 层沉金板限每月免费打样 1 次**（要求沉金露铜面积 **≤ 整板面积的 20%**；上月实付 ≥ 20 元且已发货可领「通用券」，否则仅限嘉立创 EDA 原生工程用的「EDA 专用券」）。同时官方规则明确**开源文件、克隆工程不适用免费打样券**，直接下载本仓库工程或 Gerber 下单时，实际费用请以嘉立创下单页计价为准。
>
> 🔗 博客图文介绍与在线正反面交互预览：[北杉札记 · 用嘉立创免费沉金券，把喜欢的角色画成 PCB 收藏卡](https://northcedar.top/posts/pcb-art-cards/)

---

## 作品一览

| 角色与版本 | 状态 | 正面预览 | 背面预览 | 嘉立创 EDA 源工程 | Gerber 制板文件 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **《明日方舟》多萝西 · Dorothy**（Fine 精细版） | 实物已到货实测 | [Front.png](Dorothy/Front.png) · [SVG](Dorothy/Front.svg) | [Back.png](Dorothy/Back.png) · [SVG](Dorothy/Back.svg) | [Dorothy-01-Fine.epro2](Dorothy/Dorothy-01-Fine.epro2) | [Dorothy-01-Fine-Gerber.zip](Dorothy/Dorothy-01-Fine-Gerber.zip) |
| **《龙与虎》逢坂大河 · Taiga**（Clean 清简版） | 可直接打样 | [Front.png](Taiga/Front.png) · [SVG](Taiga/Front.svg) | [Back.png](Taiga/Back.png) · [SVG](Taiga/Back.svg) | [Taiga-01-Clean.epro2](Taiga/Taiga-01-Clean.epro2) | [Taiga-01-Clean-Gerber.zip](Taiga/Taiga-01-Clean-Gerber.zip) |
| **《紫罗兰永恒花园》薇尔莉特 · Violet**（Fine 精细版 / Guard 保护版） | 可直接打样 | [Front.png](Violet/Front.png) · [SVG](Violet/Front.svg) | [Back.png](Violet/Back.png) · [SVG](Violet/Back.svg) | [Fine](Violet/Violet-01-Fine.epro2) · [Guard](Violet/Guard/Violet-01-Guard.epro2) | [Fine](Violet/Violet-01-Fine-Gerber.zip) · [Guard](Violet/Guard/Violet-01-Guard-Gerber.zip) |

> 注：每份 `Gerber.zip` 均已包含完整正反面图层，**无需另行镜像背面**；`Preview.html` 可在浏览器本地打开查看双面与分层预览。

---

## 实物效果（多萝西 Fine 精细版）

目前《明日方舟》多萝西已通过嘉立创打样到货，白油底色 + 精细黑丝印 + 局部沉金开窗反光效果非常耐看：

<p>
  <img src="Dorothy/RealPhotos/dorothy-real-pair.jpg" alt="多萝西 PCB 收藏卡正反面实物实拍" width="48%" />
  <img src="Dorothy/RealPhotos/dorothy-real-stack.jpg" alt="多萝西 PCB 收藏卡叠放沉金反光实拍" width="48%" />
</p>

---

## 嘉立创下单打样参考参数

直接上传对应目录下的 `*-Gerber.zip` 到嘉立创下单助手，核心参数按下面勾选即可：

| 参数项 | 推荐设置 | 说明 |
| :--- | :--- | :--- |
| 板子层数 | **2 层** | 双面丝印 + 双面阻焊开窗露铜沉金 |
| 板子尺寸 | **90 × 60 mm**（R2 圆角） | 在常见 100 × 100 mm 打样规格内，Gerber 已含板框 |
| 板材类型 | **FR-4** | 常规玻纤板 |
| 板子厚度 | **1.6 mm** | 拿在手里接近实体金属/收藏卡手感 |
| 阻焊颜色 | **白色** | 搭配黑色丝印形成干净的黑白金视觉 |
| 字符颜色 | **黑色** | 白色阻焊默认即配黑色字符 |
| 表面处理 | **沉金（ENIG）** | 开源文件不适用免费打样券（2～6 层沉金每月限免 1 次且需沉金面积 ≤ 20%），实际费用以下单页计价为准 |
| 客编位置 | **建议选「不加客编」或「指定位置」** | 避免厂商编码印在正面图案上（注：多萝西背面左下角已留出小块区域，也可按需加免费/付费去客编） |

> ⚠️ **工艺与配色提醒**：
> - 三款均包含较细线条，多萝西精细版与薇尔莉特精细版部分丝印靠近开窗（薇尔莉特精细版丝印至开窗最短约 `0.03 mm`；若工厂生产稿裁切瞳孔或细线，可改用开窗间距 `≥ 0.155 mm` 的 `Guard` 开窗保护版）。下单前请在嘉立创预览图里核对生产稿；模拟图中的金色仅作示意，实际反光与色调以实物为准。
> - **薇尔莉特瞳色小贴士**：本仓库默认提供白油黑字 + 局部沉金方案（眼睛以沉金点缀）；**如果想还原薇尔莉特标志性的蓝色眼睛，可以在源工程中自行改成彩色丝印工艺**。

---

## 目录结构

```text
pcb-art-cards/
├── Dorothy/
│   ├── Front.png / Back.png          # 2880×1920 模拟沉金正反面效果图
│   ├── Front.svg / Back.svg          # 矢量预览图
│   ├── Preview.html                  # 双面与分层本地预览页
│   ├── Dorothy-01-Fine.epro2         # 嘉立创 EDA 专业版源工程
│   ├── Dorothy-01-Fine-Gerber.zip    # 制板 Gerber 压缩包
│   └── RealPhotos/                   # 嘉立创沉金实物实拍图
├── Taiga/
│   ├── Front.png / Back.png          # 3600×2400 模拟沉金正反面效果图
│   ├── Front.svg / Back.svg          # 矢量预览图
│   ├── Preview.html                  # 双面与分层本地预览页
│   ├── Taiga-01-Clean.epro2          # 嘉立创 EDA 专业版源工程
│   └── Taiga-01-Clean-Gerber.zip     # 制板 Gerber 压缩包
└── Violet/
    ├── Front.png / Back.png          # 3600×2400 精细版模拟沉金正反面效果图
    ├── Front.svg / Back.svg          # 矢量预览图
    ├── Front-v1.png / Back-v7.png    # 原始平面设计稿
    ├── Preview.html / Compare.html   # 分层预览与原稿/两版制板对照页
    ├── README.md                     # 精细版与开窗保护版参数细则
    ├── Violet-01-Fine.epro2          # 精细版源工程（保留四眼沉金）
    ├── Violet-01-Fine-Gerber.zip     # 精细版制板 Gerber 压缩包
    └── Guard/                        # 开窗保护版（丝印与开窗间距 ≥ 0.155 mm）
        ├── Preview.html
        ├── Violet-01-Guard.epro2
        └── Violet-01-Guard-Gerber.zip
```

---

## 出处与非商用声明

- **角色与原作版权归属原作者/版权方所有**：
  - 多萝西（Dorothy Franks）出自《明日方舟》（Arknights / 鹰角网络 Hypergryph）
  - 逢坂大河（Aisaka Taiga）出自《龙与虎》（Toradora! / 竹宫悠由子・J.C.STAFF）
  - 薇尔莉特・伊芙加登（Violet Evergarden）出自《紫罗兰永恒花园》（晓佳奈・京都动画）
- 本仓库仅分享个人同人向 PCB 工程排版与打样经验，**仅供个人学习、交流与自用打样，严禁用于任何形式的商业盈利或贩售**。
