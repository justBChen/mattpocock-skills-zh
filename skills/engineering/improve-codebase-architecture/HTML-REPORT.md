# HTML 报告格式

架构评审的结果要渲染成一个自包含的 HTML 文件，放在操作系统的临时目录里。Tailwind 和 Mermaid 都从 CDN 加载。Mermaid 能可靠地画出图结构（graph）的图表；手工搭的 div 和内联 SVG 负责更有编排感的视觉图（体量图、剖面图）。两种手段要混着用：不要什么都靠 Mermaid，那样报告会显得千篇一律。

## 页面骨架

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Architecture review for {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* small custom layer for things Tailwind doesn't cover cleanly:
         dashed seam lines, hand-drawn-feeling arrow heads, etc. */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## 页头

仓库名、日期，加一个紧凑的图例：实线框表示模块，虚线表示接缝，红色箭头表示泄漏，深色粗框表示深模块。不要写引言段落，直接进入候选项。

## 候选卡片

图是主体。文字要少、要直白，直接使用术语表里的词（来自 `codebase-design` 技能），不要绕弯子。

每个候选项是一个 `<article>`：

- **标题**：短，点出这次做深的动作（例如"收拢订单接收流水线"）。
- **徽章行**：推荐强度（`Strong` 用 emerald 祖母绿，`Worth exploring` 用 amber 琥珀色，`Speculative` 用 slate 石板灰），外加一个依赖类别标签（`in-process`、`local-substitutable`、`ports & adapters`、`mock`）。
- **文件**：等宽字体列表，`font-mono text-sm`。
- **改造前 / 改造后图**：核心内容。两栏并排。图式见下文。
- **问题**：一句话。痛点是什么。
- **方案**：一句话。改动是什么。
- **收益**：列表项，每条不超过 6 个词，例如"测试只打一个接口"、"定价逻辑不再外漏"、"删掉 4 个浅包装"。
- **ADR 提示**（如适用）：琥珀色底纹框里的一行字。

不要写大段解释。如果一张图需要一整段话才能看懂，那就重画这张图。

## 图式

按候选项的特点选图式，可以混用。不要让每张图长得一样，变化本身就是要求之一。

### Mermaid 图（画依赖和调用流的主力）

当要表达的重点是"X 调 Y、Y 调 Z，看看这一团乱麻"时，用 Mermaid 的 `flowchart` 或 `graph`。把它包进一个 Tailwind 样式的卡片里，别让它显得突兀。用 classDef 上色：泄漏的边标红，深模块标深色。时序图适合表达"改造前 6 次往返，改造后 1 次"。

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[OrderHandler] --> B[OrderValidator]
      B --> C[OrderRepo]
      C -.leak.-> D[PricingClient]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```

### 手工画框和箭头（Mermaid 布局不听话时）

模块用带边框和标签的 `<div>`。箭头用内联 SVG 的 `<line>` 或 `<path>`，绝对定位盖在相对定位的容器上。当你想让"改造后"的图呈现为一个粗边框的深模块、内部结构淡化显示时，就用这种画法，因为 Mermaid 画不出这种粗细对比。

### 剖面图（适合表现一层层的浅）

用水平条带（`h-12 border-l-4`）叠起来，表示一次调用穿过的各层。改造前：6 个薄层，每层什么都不干。改造后：1 个厚条带，标注合并后的职责。

### 体量图（适合表现"接口和实现一样宽"）

每个模块画两个矩形：一个表示接口面积，一个表示实现面积。改造前：接口矩形和实现矩形差不多高（浅）。改造后：接口矩形矮，实现矩形高（深）。

### 调用图收拢

改造前：函数调用树，用嵌套框渲染。改造后：同一棵树收拢成一个框，原来的内部调用在框里淡化显示。

## 样式指引

- 走编排风格，不要企业仪表盘风格。留白要足。标题可选用衬线字体（`font-serif` 配 stone/slate 色系效果好）。
- 颜色要克制：一个主色（emerald 祖母绿或 indigo 靛蓝），加泄漏用的红色和警示用的琥珀色。
- 图表高度控制在 320px 左右，让改造前 / 改造后并排放得下，不用滚动。
- 图里的模块标签用 `text-xs uppercase tracking-wider`，让它们看起来是示意图标注，不是界面元素。
- 全页只有两段脚本：Tailwind CDN 和 Mermaid ESM 导入。除此之外报告是静态的：没有应用代码，除了 Mermaid 自身的渲染没有任何交互。

## 首选推荐区

一张更大的卡片。候选项名称、一句话理由、跳回它那张卡片的锚点链接。就这些。

## 语气

文字平实、简洁，但架构方面的名词和动词必须直接取自 `codebase-design` 技能的词汇表。简洁不是用词跑偏的借口。

**必须使用的词**：module（模块）、interface（接口）、implementation（实现）、depth（深度）、deep（深）、shallow（浅）、seam（接缝）、adapter（适配器）、leverage（杠杆）、locality（局部性）。

**绝不许替换的词**：component（组件）、service（服务）、unit（单元）不得替代 module（模块）；API、signature（签名）不得替代 interface（接口）；boundary（边界）不得替代 seam（接缝）；layer（层）、wrapper（包装器）不得替代 module（模块，当你想说的就是模块时）。

**符合风格的写法**：

- "订单接收模块太浅：接口和实现几乎一样复杂。"
- "定价逻辑越过接缝往外漏。"
- "做深：一个接口，一处测试。"
- "两个适配器证明这条接缝值得留：生产环境走 HTTP，测试走内存。"

**收益列表项**要用词汇表里的词写出好处：*"局部性：bug 集中在一个模块里"*、*"杠杆：一个接口，N 个调用点"*、*"接口收窄，实现把包装层吸收掉"*。不要写*"更容易维护"*或*"代码更干净"*，因为这些词不在词汇表里，不够格写进报告。

不要含糊其辞，不要铺垫开场，不要写"值得注意的是……"。一句话能变成列表项就变成列表项；一个列表项能删就删；一个词不在 `codebase-design` 的词汇表里，就先从词汇表里找，别自己发明新词。
