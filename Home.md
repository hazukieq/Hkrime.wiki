# Hkrime 用户 Wiki（零基础完整指南）

> 本文面向普通用户与进阶定制者，用最直白的语言和可直接复制修改的模板，带你学会自己加词、编写方言/拼音/双拼/形码方案、调整键盘外观配色、自定义符号词库，以及通过可视化配置工坊与 Kotlin DSL 定制键盘布局。

---

## 目录

1. [第一部分：开始前的 3 个基础常识](#第一部分开始前的-3-个基础常识)
2. [第二部分：零基础方案与词典编写指南](#第二部分零基础方案与词典编写指南)
   - [2.1 先搞懂：方案、词典、短语分别管什么](#21-先搞懂方案词典短语分别管什么)
   - [2.2 最常用需求：怎么给自己加词](#22-最常用需求怎么给自己加词不需要改方案)
   - [2.3 认识 hkrime v2 声明式方案](#23-认识-hkrime-v2-声明式方案像填表一样写方案)
   - [2.4 4 套可直接复制套用的完整模板](#24-4-套可直接复制套用的完整模板)
   - [2.5 把新方案放进输入法并启用](#25-把新方案放进输入法并启用4-步搞定)
   - [2.6 新手常见踩坑与排查](#26-新手常见踩坑与排查)
3. [第三部分：零基础主题、配色与符号自定义指南（v6 JSON 规范）](#第三部分零基础主题配色与符号自定义指南v6-json-规范)
   - [3.1 主题与面板文件在哪与生效方式](#31-主题与面板文件在哪改完怎么生效)
   - [3.2 5 分钟上手：调整键盘高度、圆角与字号](#32-5-分钟上手调整键盘高度圆角与字号)
   - [3.3 零门槛做一套自己的配色方案](#33-零门槛做一套自己的配色方案)
   - [3.4 内置键盘布局与自定义符号词库](#34-内置键盘布局与自定义符号词库)
   - [3.5 常见问题排查](#35-常见问题排查)
4. [第四部分：自定义键盘布局指南（Kotlin DSL 与配置工坊）](#第四部分自定义键盘布局指南kotlin-dsl-与配置工坊)
   - [4.1 自定义键盘的 3 个核心文件](#41-自定义键盘的-3-个核心文件)
   - [4.2 可视化构建工作流（配置工坊）](#42-可视化构建工作流配置工坊)
   - [4.3 KeyboardSpec Kotlin DSL 语法速查](#43-keyboardspec-kotlin-dsl-语法速查)
   - [4.4 完整示例（14 键方言多键 & 26 键带数字行）](#44-完整示例14-键方言多键--26-键带数字行)
   - [4.5 编译验证与常见问题排查](#45-编译验证与常见问题排查)

---

## 第一部分：开始前的 3 个基础常识

### 1. 配置文件按「引擎数据」与「App 外观/面板」清晰分治

打开手机「文件管理」→ 内部存储 → **`hkrime`**（完整路径通常是 `/sdcard/hkrime`）。  
你会看到两类文件，各司其职、互不干扰：

**① Rime 引擎数据（YAML / TXT / 模型，改完点「部署」生效）**
- `schemas/*.schema.yaml`：**输入方案**（v2 声明式规范，支持音码 `phonology:`、双拼 `double_pinyin:`、形码 `table:` 与 `physic` 外设标识）
- `dicts/*.dict.yaml`：**词典文件**（里面是一行一行的“汉字 + 拼音/编码”）
- `dicts/custom_phrase.txt`：**自定义短语**（可在 **设置 → 键盘 → 管理自定义短语** 中直接图形化增删改并自动增量部署）
- `models/*.klm` / `models/hkrime_bilingual_lm.bin`：**语言模型与可选端侧双语神经精排模型**（APK 已内置公开版 `hakka.klm` / `zh-hans.klm`；将 Release 附带的 `hkrime_bilingual_lm.bin` 放入 `models/` 即可热加载端侧 INT8 神经精排与独立记忆桶自学习）
- `default.custom.yaml`：**启用方案清单**（决定菜单里显示哪些输入方案）

**② App 外观与面板数据（纯 JSON / TXT，不经引擎、切配色或重启即生效）**
- `theme.json` / `themes/*.json`：**主题与配色**（内置 8 套配色、圆角、高度、自定义 `#RRGGBB` 色板）
- `symbols/*.txt`：**符号/表情/颜文字分类词库**（新增 `.txt` 即自动新增底部标签页）

> [!TIP]
> **外设物理键盘提示**：支持全部 26 键/全键盘方案及显式声明 `physic` 的方案；按 `Ctrl + Shift + /` 可实时切换方案、神经模型底座、横/竖排候选窗与每页候选数（横排 `←/→` 选词、`↑/↓` 翻页；竖排 `↑/↓` 选词、`←/→` 翻页）。
> **修改前先备份！** 不确定会不会改坏时，把原文件复制一份重命名为 `xxx.yaml.bak` 放在旁边，改坏了把名字改回来就能秒还原。

### 2. 用什么软件编辑这些文件？

这些 `.yaml`、`.json` 和 `.txt` 文件本质上都是**纯文本文件**，不需要任何专业开发软件：

- **手机上**：MT 管理器、QuickEdit、Acode、ES 文件浏览器自带编辑器等（保存时确认编码是 **UTF-8**）。
- **电脑上**：Windows 记事本、VS Code、Notepad++、macOS 文本编辑（纯文本模式），改完传回手机 `/sdcard/hkrime/` 即可。

### 3. 改完文件怎么让输入法生效？

| 你修改了什么 | 怎么让它生效 |
|---|---|
| 方案（`schemas/*.schema.yaml`）、词典（`dicts/*.dict.yaml`）、自定义短语（`dicts/custom_phrase.txt`） | 打开 **hkrime 设置**，点击右上角 **「部署」**（或在 **数据与高级** 中触发部署），等待提示完成即可 |
| 主题与配色（`theme.json` / `themes/*.json`） | 在输入法快捷面板重新点一下配色，或在系统里重启输入法即可生效（无需部署引擎） |
| 符号分类（`symbols/*.txt`） | 重新打开键盘符号面板即可生效 |

---

## 只需要记住的 3 条 YAML 格式铁律

`.yaml` 文件看起来像一张带缩进的清单，只要守住下面 3 条规则就永远不会写错：

1. **冒号后面必须有一个英文空格**  
   - 正确：`name: 高峰客语`  
   - 错误：`name:高峰客语`（缺空格）或 `name：高峰客语`（用了中文冒号）
2. **缩进一律用英文空格（建议每层 2 个空格），千万不要按 Tab 键**  
   - 同一层级的项目左对齐；属于上一层的子项向右多缩进 2 个空格。
3. **`#` 号后面的内容是注释**  
   - 引擎会忽略 `#` 后面的文字，你可以放心地用 `#` 给自己写中文备忘。

---

## 第二部分：零基础方案与词典编写指南

## 2.1 先搞懂：方案、词典、短语分别管什么？

打个比方，输入法就像一家餐厅：

- **词典（`*.dict.yaml`）** = **菜单库**：里面记录了所有「字/词」和它对应的「拼音」（例如 `客家话	hak ga fa`）。
- **方案（`*.schema.yaml`）** = **点菜规则**：告诉输入法这门语言有哪些声母和韵母、支持 12 键/9 键/26 键里的哪几种键盘、要不要开启简拼和整句联想。
- **自定义短语（`custom_phrase.txt`）** = **快捷口令**：自己加几个常用词或固定句子，一打编码直接置顶出现。

---

## 2.2 最常用需求：怎么给自己加词？（不需要改方案）

### 方法 A：加少量常用词 / 邮箱 / 地址（推荐，最简单）

1. 用文本编辑器打开 `/sdcard/hkrime/dicts/custom_phrase.txt`。
2. 在文件末尾另起一行，按 **「文字」+「Tab 键」+「编码」+「Tab 键」+「权重数字」** 的格式添加：
   ```text
   我的邮箱@example.com	yx	100
   高峰客家话	gfkh	100
   ```
   - 权重数字越大，排得越靠前（一般写 `100` 就够了）。
3. 保存文件 → 打开 **hkrime 设置 → 点击「部署」**，完成！

### 方法 B：批量给方言/拼音词典加字加词

1. 打开对应的词典文件，比如客语主词典 `/sdcard/hkrime/dicts/hakka.dict.yaml`。
2. 拉到文件末尾，照着上面的格式另起一行添加（注意**词、读音、词频之间用 Tab 键分隔**，音节之间用**空格**分隔）：
   ```text
   食朝	sit zau	500
   转屋家	zon vuk ga	800
   ```
3. 保存文件 → 打开 **hkrime 设置 → 点击「部署」**，引擎会自动重新建表。

> [!NOTE]
> 如果你只知道词、不知道该写多少词频，可以省略第三列，或者统一写 `100`。

---

## 2.3 认识 hkrime v2 声明式方案（像填表一样写方案）

在 hkrime 里，一个方案文件（例如 `my_dialect.schema.yaml`）只需要填 **4 个区块**：

```yaml
schema:        # 1. 方案身份证（英文 ID、中文显示名、作者、简介）
keyboard:      # 2. 适配什么键盘（12键 / 9键 / 26键 / 五笔 / 笔画）
phonology:     # 3. 语音规则（这门语言有哪些声母、韵母、声调、简拼）
lexicon:       # 4. 词典与智能功能（挂哪本词典、简繁、整句、用户学习）
```

### 「一语言一方案」设计（强烈推荐）

在老输入法里，同一个语言往往要拆成「XX 12 键」「XX 26 键」两个方案，切键盘还要切方案。  
在 hkrime 里，**只需要写一个方案**，在 `keyboard:` 里把兼容的键盘类型都写进 `compatible_types` 即可：

```yaml
keyboard:
  type: 12key                               # 默认打开哪种触屏键盘
  default: hakka_12key                      # （可选）默认键盘布局名
  compatible_types: [12key, qwerty, physic] # 允许自由切换 12 键 / 26 键，并显式声明外设物理键盘支持
```

> [!TIP]
> **外设物理键盘规范（`physic` 与全 26 键支持）**：
> - 所有 26 键/全键盘类型（`qwerty`、`wubi`、`bopomofo`、`english`——涵盖音码、双拼、五笔、仓颉、拆字、注音、英文等）在连接蓝牙/磁吸物理键盘时**全部自动支持**桌面级外设悬浮候选窗；
> - 也可在 `compatible_types` 中显式写入 **`physic`**（兼容 `physical`）明确标记该方案支持外设物理键盘接手模式；
> - 仅纯触屏多键方案（`12key`、`9key`、`stroke`、`number` 且未声明 `qwerty`/`physic`）不会进入外设接手模式。

---

## 2.4 4 套可直接复制套用的完整模板

### 模板 1：音码/方言方案（客语、粤语、闽南语、普通话通用）

下面是一个真实可用的客语方案示例（参考内置 [hakka.schema.yaml](https://github.com/hazukieq/Hkrime/blob/dev/app/src/main/assets/rime/schemas/hakka.schema.yaml)）：

```yaml
# encoding: utf-8

schema:
  schema_id: my_hakka          # 必须和文件名 my_hakka.schema.yaml 一致，只能用英文/数字/下划线
  name: 我的客语               # 方案菜单里显示给用户看的中文名
  version: "2.0.0"
  author:
    - 你的名字
  description: 自定义客语音码方案（支持 12 键与 26 键）

keyboard:
  type: 12key                  # 默认键盘：12key / 9key / qwerty
  default: hakka_12key         # 默认布局：12键用 hakka_12key，9键用 pinyin_9key，26键用 letter
  compatible_types: [12key, qwerty, physic]

phonology:
  initials:
    # 多字母声母：按整体处理，不会拆成两个单字母（如客语 th/nz/ng，普通话 zh/ch/sh）
    multigraphs: [th, nz, ng]
    # 单字母声母
    singles: [b, c, d, f, g, h, j, k, l, m, n, p, q, s, t, v, z]
    # 允许零声母开头的元音（没有声母直接以元音拼写的音节）
    zero_vowels: [a, e, i, o, u]
  finals:
    # 所有元音字母
    vowels: [a, e, i, o, u]
    # 可以独立成音节的鼻音（如客语的 m、ng，没有就写 []）
    syllabic_consonants: [m, ng]
    # 只能出现在词尾的后缀音（如儿化 r，没有就写 []）
    suffix_only: [r]
    # 韵尾字母（入声 -p/-t/-k、鼻尾 -m/-n/-ng 等）
    codas: [m, n, ng, p, t, k]
  tones:
    mode: none                 # none=不打声调；optional=声调可选；required=必须打声调
    representation: suffix     # 声调写在音节末尾
    symbols: []                # 不打声调就留空 []
  abbrev:
    enabled: true              # 是否允许只打声母（简拼）
    mode: initial              # 按声母简拼
    include_zero_vowels: false # 零声母音节是否参与单字母简拼
    exclude: [r]               # 不参与简拼的特殊后缀
  constraints:
    initial_only_tokens: auto  # 自动约束只作声母的单元（如 th/nz）不出现在韵尾

lexicon:
  dictionary: my_hakka         # 对应词典文件名 my_hakka.dict.yaml（不写 .dict.yaml 后缀）
  script: hans                 # 词典底字是简体填 hans，繁体填 hant（简繁转换会自动适配）
  user_dict: true              # 开启个人用词习惯学习
  sentence: true               # 开启整句联想
  max_homophones: 24           # 单个音节参与造句的同音字数上限（建议 12~24）
  # 语法模型由引擎自动发现 models/*.klm（KenLM）或 *.gram（Octagram）
```

#### 如果你的方言需要「可选声调」或「拼写别名」怎么填？

1. **可选声调**（比如打 `ma` 或 `ma1` 都能出字）：
   ```yaml
   tones:
     mode: optional
     representation: suffix
     symbols:
       - { id: tone1, mark: "1", input: "1" }
       - { id: tone2, mark: "2", input: "2" }
       - { id: tone3, mark: "3", input: "3" }
       - { id: tone4, mark: "4", input: "4" }
   ```
2. **拼写别名**（比如普通话里 `lv` 自动等价于 `lü`、`nve` 等价于 `nue`）：
   ```yaml
   aliases:
     - { from: ve, to: ue, after: [n, l], bidirectional: true, display: from }
     - { from: u, to: v, after: [j, q, x, y], match: prefix, bidirectional: true, display: from }
   ```

---

### 模板 2：双拼方案（如自然码 / 小鹤双拼）

不需要写复杂的双拼推导正则，只需把 `phonology:` 换成 `double_pinyin:` 键位表即可：

```yaml
# encoding: utf-8

schema:
  schema_id: my_double_pinyin
  name: 我的双拼
  version: "2.0.0"
  description: 声明式双拼方案

keyboard:
  type: qwerty
  compatible_types: [qwerty, physic]

double_pinyin:
  # 零声母规则：小鹤/自然码填 self，微软/搜狗填 o
  zero_initial: self
  expand_preedit: true
  # 声母映射：真实声母 -> 按键字母
  initials:
    zh: v
    ch: i
    sh: u
  # 韵母映射：真实韵母 -> 按键字母
  finals:
    iu: q
    ei: w
    uan: r
    ue: t
    ve: t
    un: y
    uo: o
    ie: p
    ong: s
    iong: s
    ai: d
    en: f
    eng: g
    ang: h
    an: j
    ing: k
    uai: k
    iang: l
    uang: l
    ou: z
    ia: x
    ua: x
    ao: c
    ui: v
    in: b
    iao: n
    ian: m

lexicon:
  dictionary: rime_ice
  script: hans
  user_dict: true
  sentence: true
```

---

### 模板 3：形码 / 五笔 / 笔画方案

不需要 `phonology:`，改用 `table:` 区块声明编码字母表和最大码长：

```yaml
# encoding: utf-8

schema:
  schema_id: my_wubi
  name: 我的五笔
  version: "2.0.0"
  description: 声明式形码方案

keyboard:
  type: wubi                       # 五笔填 wubi，笔画填 stroke
  compatible_types: [wubi, physic] # 显式声明外设物理键盘支持；笔画填 [stroke]

table:
  alphabet: "abcdefghijklmnopqrstuvwxy"   # 允许输入的按键字母（笔画方案填 "hspnz"）
  max_code_length: 4                      # 最大码长（五笔 4 码，笔画可填 0 表示不限）
  auto_select: true                       # 满码顶功自动上屏（也可在 App 方案详情页实时开关）
  enable_completion: true                 # 是否显示编码补全提示
  # display_xlit:                         # （可选）把字母转成笔画符号显示在预览栏
  #   from: "hspnz"
  #   to: "一丨丿丶乙"

lexicon:
  dictionary: my_wubi
  script: hans
  user_dict: true
  sentence: false
```

---

### 模板 4：配套词典文件头部（`my_hakka.dict.yaml`）

每个新方案都需要至少一本同名（或 `lexicon.dictionary` 指定的）词典文件。新建 `my_hakka.dict.yaml`，把下面这段粘在最前面，下面接着写词条：

```yaml
# encoding: utf-8
---
name: my_hakka
version: "1.0"
sort: by_weight
use_preset_vocabulary: false
...

你	ngi	1000
好	ho	1000
你好	ngi ho	1200
客家话	hak ga fa	900
```

> [!IMPORTANT]
> `...` 那一行**绝对不能少**！它是 YAML 文件头和下方词条正文的分界线。

---

## 2.5 把新方案放进输入法并启用（4 步搞定）

1. 把写好的 `my_hakka.schema.yaml` 放进 `/sdcard/hkrime/schemas/`，把 `my_hakka.dict.yaml` 放进 `/sdcard/hkrime/dicts/`。
2. 打开 **hkrime 设置 → 输入方案**（或在键盘快捷面板点「管理方案」）。
3. 勾选你刚放进去的新方案，点击保存（系统会自动校验格式并部署）。
4. 在键盘左下角/快捷面板切换到你的新方案即可开始打字！

---

## 2.6 新手常见踩坑与排查

| 现象 | 常见原因 | 解决办法 |
|---|---|---|
| 勾选方案时提示「格式校验未通过」 | 写了老式 Rime 字段（如 `speller`、`engine`、`xlit`、`derive/[abc]/2/`） | hkrime v2 严禁混写旧版手工 `speller/engine/xlit`，按本文模板精简成 4 个区块即可 |
| 部署后方案列表里找不到新方案 | 文件名与 `schema_id` 不一致，或后缀不是 `.schema.yaml` | 确认 `schema_id: abc` 对应的文件名严格叫 `abc.schema.yaml` |
| 打字完全不出候选字 | `lexicon.dictionary` 写错，或词典里缺少 `...` 分界线，或用了空格代替 Tab | 检查词典文件名，确认词条的「字、音、频」之间用 **Tab 键**隔开 |
| 某些多字母声母（如 `th`、`ng`）老是被拆错 | 漏写进 `phonology.initials.multigraphs` | 把所有多字母声母统一写进 `multigraphs: [...]` |
| 部署报错 YAML syntax error | 用了中文冒号 `：`、冒号后漏了空格、或者混用了 Tab 缩进 | 全部换成英文冒号加空格（`: `）和 2 格英文空格缩进 |

---

## 第三部分：零基础主题、配色与符号自定义指南（v6 JSON 规范）

## 3.1 主题与面板文件在哪？改完怎么生效？

| 自定义项 | 文件路径（均在 `/sdcard/hkrime/` 下） | 生效方式 |
|---|---|---|
| 全局尺寸、默认配色与自定义配色 | `theme.json`（可选） | 切一下配色或重启输入法（**无需部署引擎**） |
| 独立单套配色文件 | `themes/<名称>.json`（可选，放进去自动识别） | 切一下配色或重启输入法 |
| 符号 / 表情 / 颜文字分类 | `symbols/<序号>_<分类名>.txt` | 重新打开符号面板即生效 |

> [!TIP]
> **零配置开箱即用**：什么文件都不建时，App 内置 **8 套配色**（`default` 苹果浅色、`dark` 苹果深色、`classic` 暖纸护眼、`sakura` 樱花浅粉、`matcha` 抹茶青绿、`classic_blue` 经典白蓝、`github` GitHub、`md3` Material 3，浅色方案在系统深色模式下均会自动派生高对比度深色色板），以及 `客语 · 十二键`（`hakka_12key`）、`26键·标准拼音`、`9键·标准拼音`、`五笔·26键`、`笔画·五笔划`、`注音·大千键位`、`英文26键`、`数字` 全部 8 套内置键盘布局。  
> **支持注释与尾随逗号**：`theme.json` 和 `themes/*.json` 均支持 `//` 单行注释、`/* */` 块注释以及末尾多余逗号，手写容错极高！

---

## 3.2 5 分钟上手：调整键盘高度、圆角与字号

先看一眼键盘各区域对应的 `metrics`（尺寸）与 `palette`（语义色）参数位置：

![键盘 UI 尺寸与语义色参数速查图](images/keyboard-ui-metrics-palette.png)

在 `/sdcard/hkrime/` 新建 `theme.json`（也可直接参考内置模板 [theme.sample.json](https://github.com/hazukieq/Hkrime/blob/dev/app/src/main/assets/app/theme.sample.json)），只写你想改的字段即可，其余自动沿用 Classic Apple 默认值：

```json
{
  // 修改键盘尺寸与圆角（单位：dp / sp）
  "metrics": {
    "heightPortrait": 250,   // 竖屏键盘总高度（建议 220~290）
    "heightLandscape": 200,  // 横屏键盘总高度（建议 180~230）
    "gapX": 4,               // 按键左右间距
    "gapY": 7,               // 按键上下间距
    "cornerRadius": 7,       // Classic Apple 按键圆角（7 = 经典 iOS，10 = 柔和圆角）
    "keyTextSize": 24,       // 主字符字号
    "longTextSize": 18,      // 多字标签字号
    "symbolTextSize": 10     // 角落长按小提示字号
  }
}
```

> [!NOTE]
> **空格键显示方案名**：可在 **设置 → 输入与按键 → 空格键显示方案名** 随时开关（默认开启，自动缩放字号、过长省略号截断，关闭后为空白极简空格键）。

---

## 3.3 零门槛做一套自己的配色方案

### 1. 直接写标准 `#RRGGBB` 色号（再也不用转 `0xff`！）

网上任意取色器复制出来的 `#RRGGBB`（或带透明度的 `#AARRGGBB`）都可以直接填进 JSON：

| 颜色 | 写法 | 说明 |
|---|---|---|
| 纯白 | `#FFFFFF` | 浅色普通键帽 |
| Classic Apple 浅灰底板 | `#D1D5DB` | 浅色键盘底板 |
| Classic Apple 深灰底板 | `#1C1C1E` | 深色键盘底板 |
| iOS 系统蓝 | `#007AFF` / `#0A84FF` | 浅/深色回车键与首候选高亮 |

### 2. 只需定义 10 个核心语义色，其余自动派生

在 `/sdcard/hkrime/theme.json` 的 `schemes` 里加一段，或单独存为 `/sdcard/hkrime/themes/ocean.json`：

```json
{
  "id": "ocean",
  "name": "海洋浅蓝",
  "lightScheme": "ocean",
  "darkScheme": "dark",
  "palette": {
    "canvas": "#DCE7F5",       // 键盘底板背景色
    "bar": "#EBF2FA",          // 顶部候选栏 / 工具栏底色
    "preedit": "#FFFFFF",      // 左下角悬浮编码条底色
    "border": "#C5D6EC",       // 极细分割线颜色
    "key": "#FFFFFF",          // 普通字符/音素键帽底色
    "functional": "#CFDDF0",   // 功能键（退格/符号/123/标点列）底色
    "accent": "#0066CC",       // 主强调色（回车键、首位候选、选中态）
    "accentInk": "#FFFFFF",    // 强调键上的文字/图标色
    "ink": "#162A42",          // 主文字与 SF 图标颜色
    "secondaryInk": "#5C7596"  // 候选读音注释与长按小字颜色
  }
}
```

保存后打开输入法快捷面板 → **配色**（或 **设置 → 外观与配色**），就能看到「海洋浅蓝」并一键切换！按键的按压反馈色、1dp 底部键帽立体投影、0.5dp 顶部高光以及展开面板/编辑/符号/剪切板/快捷面板配色都会**全部自动派生同步**。

---

## 3.4 内置键盘布局与自定义符号词库

### 1. 内置键盘布局类型（`keyboard/type` 匹配表）

在方案的 `*.schema.yaml` 中声明 `keyboard/type` 与 `compatible_types`，系统会自动匹配对应的内置布局（严禁跨类型混选）：

| `type` 取值 | 内置布局 ID | 说明 |
|---|---|---|
| `12key` | `hakka_12key`（旧别名 `jiugong_simp`） | 12 键多键音码（左侧固定标点/音节推进侧边栏） |
| `9key` | `pinyin_9key` | 9 键 T9 多键拼音（左侧固定标点/音节推进侧边栏） |
| `qwerty` | `letter` | 26 键全键盘（全拼、双拼、通用方案默认类型） |
| `wubi` | `wubi_qwerty` | 五笔 26 键形码键盘 |
| `stroke` | `stroke_9key` | 五笔画键盘（横竖撇捺折 + 通配） |
| `bopomofo` | `bopomofo_kbd` | 注音大千键位 |
| `english` / `number` | `english` / `number` | 内置工具键盘（自动锁定英文/数字直出模式） |

### 2. 自定义符号 / 表情 / 颜文字分类

在 `/sdcard/hkrime/symbols/` 目录新建 `<序号>_<分类名>.txt`（例如 `09_常用短语.txt`），每行写一个符号或短语，重新打开键盘符号面板就会自动出现新标签页；也可以在 **设置 → 符号表情** 中管理符号分类。

---

## 3.5 常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 改完 `theme.json` 没变化 | 放错目录或 JSON 括号未闭合 | 确认路径为 `/sdcard/hkrime/theme.json`，保存后重选配色或重启输入法 |
| 配色列表里没出现新配色 | 色号格式不对或放在 `themes/` 下但后缀不是 `.json` | 确认色号为 `#RRGGBB` / `#AARRGGBB`，文件后缀为 `.json` |
| 老版本里的 `hakka.trime.yaml` 改了无效 | v6 已彻底迁移到 JSON 主题与内置 Kotlin DSL 布局 | 请改用 `/sdcard/hkrime/theme.json` 或 `/sdcard/hkrime/themes/*.json` |

---

## 第四部分：自定义键盘布局指南（Kotlin DSL 与配置工坊）

> hkrime 的键盘布局采用**强类型 Kotlin DSL（`KeyboardSpec`）**在工程内编译声明，单遍直排渲染、零运行时解析开销；外观配色与尺寸继续由 `/sdcard/hkrime/theme.json` 管理，两者彻底解耦。
>
> **不想手写代码？** 可直接用浏览器打开项目自带的可视化配置工坊 **[`tools/config-studio/index.html`](https://github.com/hazukieq/Hkrime/blob/dev/tools/config-studio/index.html)**，切换到 **「键盘构建 (DSL)」** 标签页，通过拖拽按键、调整权重与左侧保留列参数，一键导出可直接编译的 Kotlin DSL 与注册代码。

### 4.1 自定义键盘的 3 个核心文件

| 步骤 | 文件位置 | 作用 |
|---|---|---|
| **1. 定义布局 DSL** | `app/src/main/java/com/hazukieq/hkrime/ui/keyboard/BuiltinKeyboardSpecs.kt` | 用 `keyboard(...) { ... }` 声明行、按键、权重、音素集与侧边栏，并在 `byId()` 中注册映射 |
| **2. 注册布局目录** | `app/src/main/java/com/hazukieq/hkrime/ime/keyboard/BuiltinKeyboards.kt` | 在 `typingCatalog` 中登记 `LayoutInfo(id, name, type)`，让设置页与方案自动发现 |
| **3. 方案绑定类型** | `/sdcard/hkrime/schemas/<你的方案>.schema.yaml` | 在 `keyboard:` 节点声明 `type` 与 `default_layout`，即可自动匹配该键盘 |

### 4.2 可视化构建工作流（配置工坊）

1. 用任意现代浏览器打开 **`tools/config-studio/index.html`**，点击顶部 **「键盘构建 (DSL)」**。
2. 从 8 套内置模板任选一套作为起点（客语 12 键 / 9 键拼音 / 26 键拼音 / 五笔 / 五笔画 / 注音 / 英文 / 数字）。
3. 从左侧 **组件面板 (Palette)** 点击或直接拖拽按键到任意行；在手机等比画布中拖拽排序、跨行移动，在右侧 **Inspector** 编辑 `label`、`weight`、`atoms`、`click`、`long`、`composing`、`hint`、`role` 与 `SyllableSidebarSpec` 左侧保留列。
4. 画布下方实时输出通过规范校验的 **Kotlin DSL**，并可切换 **「接入注册代码」** 查看 `byId`、`typingCatalog` 与 `*.schema.yaml` 绑定片段，一键复制或下载 `.kt` 文件。

### 4.3 `KeyboardSpec` Kotlin DSL 语法速查

![单键字段解剖、role 键帽角色与行宽权重对照图](images/keyboard-key-anatomy-roles.png)

- **顶层属性**：`id`、`name`、`type`、`asciiMode`、`resetAsciiMode`、`asciiKeyboard`、`horizontalGap`、`verticalGap`、`roundCorner`、`syllableSidebar = SyllableSidebarSpec(enabled = true, startRow = 0, endRow = 2, widthPercent = 15f)`。
- **行与按键构建函数**（`row(heightWeight = 1f) { ... }`，同行 `weight` 自动归一化为 100%）：
  - `atoms(label, atoms, long, weight, role)`：多键音素键（推荐，如 `atoms("abc", "a,b,c", long = "2", weight = 17.5f)`）
  - `key(click, long, composing, hint, weight, role, textSize, sendBindings)`：普通字符或预设键（`PRIMARY`）
  - `func(click, long, composing, hint, weight, sendBindings)`：功能灰底键（`FUNCTIONAL`）
  - `accent(click, long, composing, weight)`：主强调蓝键（`ACCENT`，如回车/发送）
  - `ghost(click, long, weight)`：透明无底色按键（`GHOST`，可点击）
  - `space(weight)`：空格键简写；`spacer(weight)`：横向留白占位（`SPACER`，不响应点击）
- **常用内置预设键**：`space`、`BackSpace`、`Return`、`Shift_L`、`Escape`、`delimiter`、`Keyboard_symbols`、`Keyboard_number`、`Keyboard_en`/`Keyboard_cn`/`Keyboard_cn_en`、`Keyboard_default`、`Keyboard_edit`、`Keyboard_clipboard`、`Menu`、`IME_switch`、`t9_1`..`t9_9`、`stroke_h/s/p/n/z/wild`、`num_0`..`num_9`、`bopo_*` 以及 `[]{Left}` / `(){Left}` 等组合宏。

### 4.4 完整示例（14 键方言多键 & 26 键带数字行）

#### 示例 1：自定义 14 键方言多键键盘（含左侧系统保留侧边栏）

```kotlin
/** 客语 · 十四键扩展（左侧 14% 保留侧边栏 + 4 行自定义音素网格） */
val hakka14Key: KeyboardSpec by lazy {
    keyboard(id = "hakka_14key", name = "客语 · 十四键", type = "14key") {
        horizontalGap = 5
        verticalGap = 8
        syllableSidebar = SyllableSidebarSpec(enabled = true, startRow = 0, endRow = 2, widthPercent = 14f)
        row {
            atoms("nz", "nz", long = "@", weight = 14.5f)
            atoms("q", "q", long = "`", weight = 14.5f)
            atoms("t", "t", long = "~", weight = 14.5f)
            atoms("abc", "a,b,c", long = "Keyboard_edit", weight = 14.5f)
            atoms("def", "d,e,f", long = "#", weight = 14.5f)
            func("BackSpace", weight = 13.5f)
        }
        row {
            atoms("ng", "ng", long = "'", weight = 14.5f)
            atoms("ghi", "g,h,i", long = "=", weight = 14.5f)
            atoms("k", "k", long = "_", weight = 14.5f)
            atoms("l", "l", long = "+", weight = 14.5f)
            atoms("mno", "m,n,o", long = "*", weight = 14.5f)
            func("！", long = "/", weight = 13.5f)
        }
        row {
            atoms("th", "th", long = "copy", weight = 17.5f)
            atoms("ps", "p,s", long = "paste", weight = 17.5f)
            atoms("vur", "v,u,r", long = "cut", weight = 17.5f)
            atoms("zj", "z,j", long = "[]{Left}", weight = 17.5f)
            func("、", long = "Escape", weight = 16f)
        }
        row {
            func("Keyboard_symbols", long = "Menu", weight = 14f)
            func("Keyboard_number", weight = 16f)
            space(weight = 38f)
            func("Keyboard_en", composing = "delimiter", long = "IME_switch", weight = 16f)
            accent("Return", weight = 16f)
        }
    }
}
```

接入方式：
1. 在 `BuiltinKeyboardSpecs.byId` 添加 `"hakka_14key" -> hakka14Key`；
2. 在 `BuiltinKeyboards.typingCatalog` 添加 `KeyboardLayoutResolver.LayoutInfo("hakka_14key", "客语 · 十四键", "14key")`；
3. 在方案 YAML 添加：
```yaml
keyboard:
  type: 14key
  default_layout: hakka_14key
  compatible_types: [14key, 12key, qwerty]
```

#### 示例 2：带顶部独立数字行的 26 键键盘

```kotlin
val qwertyWithNumbers: KeyboardSpec by lazy {
    keyboard(id = "qwerty_numrow", name = "26键·带数字行", type = KeyboardLayoutResolver.TYPE_QWERTY) {
        horizontalGap = 4
        verticalGap = 6
        row(heightWeight = 0.82f) {
            for (d in listOf("1", "2", "3", "4", "5", "6", "7", "8", "9", "0")) {
                func("num_$d")
            }
        }
        row {
            key("q", long = "`"); key("w", long = "@"); key("e", long = "#")
            key("r", long = "$"); key("t", long = "%"); key("y", long = "^")
            key("u", long = "&"); key("i", long = "*"); key("o", long = "(){Left}")
            key("p", long = "|")
        }
        row {
            spacer(0.5f)
            key("a", long = "!"); key("s", long = "~"); key("d", long = "-")
            key("f", long = "_"); key("g", long = "\\"); key("h", long = "[]{Left}")
            key("j", long = "{}{Left}"); key("k", long = ":"); key("l", long = ";")
            spacer(0.5f)
        }
        row {
            func("Shift_L", weight = 13f, sendBindings = false)
            key("z", long = "?", weight = 10f); key("x", long = "cut", weight = 10f)
            key("c", long = "copy", weight = 10f); key("v", long = "paste", weight = 10f)
            key("b", long = "/", weight = 10f); key("n", long = "\"", weight = 10f)
            key("m", long = "'", weight = 10f)
            func("BackSpace", weight = 17f)
        }
        row {
            func("Keyboard_number", long = "Keyboard_symbols", weight = 14f)
            key(",", long = "Keyboard_edit", weight = 10f)
            space(weight = 35f)
            key(".", long = ">", weight = 10f)
            func("Keyboard_en", long = "Menu", weight = 14f)
            accent("Return", weight = 17f)
        }
    }
}
```

### 4.5 编译验证与常见问题排查

```bash
cd hkrime
JAVA_HOME=$HOME/openjdk/openjdk17 ./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/trime-3.2.7-debug.apk
```

- **设置页看不到新布局**：检查 `BuiltinKeyboards.typingCatalog` 注册与方案 YAML 的 `keyboard/type` / `compatible_types` 是否完全一致（全小写）。
- **多键按不出音节**：多键音素键必须用 `atoms("标签", "a,b,c")`，严禁旧式数字 `click`。
- **左侧保留列挤变形**：开启 `syllableSidebar` 后，`startRow..endRow` 的 `row { ... }` 中不要再手动放左侧标点键，系统会自动留出 `widthPercent` 槽位。
