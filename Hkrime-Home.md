# Hkrime 用户 Wiki（零基础完整指南）

> 本文面向**无编程基础**的普通用户，用最直白的语言和可直接复制修改的模板，带你学会自己加词、编写方言/拼音/双拼/形码方案、调整键盘外观配色以及自定义按键布局。

---

## 目录

1. [第一部分：开始前的 3 个基础常识](#第一部分开始前的-3-个基础常识)
2. [第二部分：零基础方案与词典编写指南](#第二部分零基础方案与词典编写指南)
   - [2.1 方案、词典、短语分别管什么](#21-方案词典短语分别管什么)
   - [2.2 最常用需求：怎么给自己加词](#22-最常用需求怎么给自己加词)
   - [2.3 认识 hkrime v2 声明式方案](#23-认识-hkrime-v2-声明式方案)
   - [2.4 4 套可直接复制套用的完整模板](#24-4-套可直接复制套用的完整模板)
   - [2.5 把新方案放进输入法并启用](#25-把新方案放进输入法并启用)
   - [2.6 方案常见踩坑与排查](#26-方案常见踩坑与排查)
3. [第三部分：零基础主题、配色与键位自定义指南（v6 JSON 规范）](#第三部分零基础主题配色与键位自定义指南v6-json-规范)
   - [3.1 主题文件在哪与生效方式](#31-主题文件在哪与生效方式)
   - [3.2 调整键盘大小、圆角与字号](#32-调整键盘大小圆角与字号)
   - [3.3 零门槛做一套自己的配色方案](#33-零门槛做一套自己的配色方案)
   - [3.4 进阶：自定义键盘布局（行式 JSON）](#34-进阶自定义键盘布局行式-json)
   - [3.5 全部内置功能键名速查表](#35-全部内置功能键名速查表)
   - [3.6 主题常见踩坑与排查](#36-主题常见踩坑与排查)

---

## 第一部分：开始前的 3 个基础常识

### 1. 配置文件按「引擎数据」与「App 外观/面板」清晰分治

打开手机「文件管理」→ 内部存储 → **`hkrime`**（完整路径通常是 `/sdcard/hkrime`）。你会看到两类文件，各司其职、互不干扰：

**① Rime 引擎数据（YAML / TXT，改完点「部署」生效）**
- `*.schema.yaml`：**输入方案**（决定“按什么字母拼出什么音”）
- `*.dict.yaml`：**词典文件**（里面是一行一行的“汉字 + 拼音”）
- `custom_phrase.txt`：**自定义短语**（比如打 `yx` 直接出你的邮箱、打 `dz` 出地址）
- `default.custom.yaml`：**启用方案清单**（决定菜单里显示哪些输入方案）

**② App 外观、布局与面板数据（纯 JSON / TXT，不经引擎、重启或切配色即生效）**
- `theme.json` / `themes/*.json`：**主题与配色**（Classic Apple 浅/深色、圆角、高度、自定义配色，直接写 `#RRGGBB` 色号）
- `keyboards/*.json`：**自定义键盘布局**（按行 `rows` 声明，自动按权重均分宽度）
- `symbols/*.txt`：**符号/表情/颜文字分类词库**（新增 `.txt` 即自动新增底部标签页）

> [!TIP]
> **修改前先备份！** 不确定会不会改坏时，把原文件复制一份重命名为 `xxx.yaml.bak` 放在旁边，改坏了把名字改回来就能秒还原。

### 2. 用什么软件编辑这些文件？

这些 `.yaml` 和 `.txt` 文件本质上都是**纯文本文件**，不需要任何专业开发软件：

- **手机上**：MT 管理器、QuickEdit、Acode、ES 文件浏览器自带编辑器等（保存时确认编码是 **UTF-8**）。
- **电脑上**：Windows 记事本、VS Code、Notepad++、macOS 文本编辑（纯文本模式），改完传回手机 `/sdcard/hkrime/` 即可。

### 3. 改完文件怎么让输入法生效？

| 你修改了什么 | 怎么让它生效 |
|---|---|
| 方案（`*.schema.yaml`）、词典（`*.dict.yaml`）、自定义短语（`custom_phrase.txt`） | 打开 **hkrime 设置 → 配置/数据 → 点击「部署」**，等待提示完成即可 |
| 主题与配色（`theme.json` / `themes/*.json`）、自定义布局（`keyboards/*.json`） | 在输入法快捷面板重新点一下配色，或在系统里重启输入法即可生效（无需部署引擎） |

### 4. 只需要记住的 3 条 YAML 格式铁律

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

> 如果你以前听说过 Rime 的「正则表达式」「speller」「translator」「engine」觉得头大——好消息是：**在 hkrime v2 方案规范里，这些全部不用你写！**  
> 你只需要像填一份表格一样，填好「方案名、键盘类型、声母韵母、词典名」，引擎会自动帮你编译好全部规则。

### 2.1 方案、词典、短语分别管什么

打个比方，输入法就像一家餐厅：

- **词典（`*.dict.yaml`）** = **菜单库**：里面记录了所有「字/词」和它对应的「拼音」（例如 `客家话	hak ga fa`）。
- **方案（`*.schema.yaml`）** = **点菜规则**：告诉输入法这门语言有哪些声母和韵母、支持 12 键/9 键/26 键里的哪几种键盘、要不要开启简拼和整句联想。
- **自定义短语（`custom_phrase.txt`）** = **快捷口令**：自己加几个常用词或固定句子，一打编码直接置顶出现。

### 2.2 最常用需求：怎么给自己加词

#### 方法 A：加少量常用词 / 邮箱 / 地址（推荐，最简单）

1. 用文本编辑器打开 `/sdcard/hkrime/custom_phrase.txt`。
2. 在文件末尾另起一行，按 **「文字」+「Tab 键」+「编码」+「Tab 键」+「权重数字」** 的格式添加：
   ```text
   我的邮箱@example.com	yx	100
   高峰客家话	gfkh	100
   ```
   - 权重数字越大，排得越靠前（一般写 `100` 就够了）。
3. 保存文件 → 打开 **hkrime 设置 → 点击「部署」**，完成！

#### 方法 B：批量给方言/拼音词典加字加词

1. 打开对应的词典文件，比如客语主词典 `/sdcard/hkrime/hakka.dict.yaml`。
2. 拉到文件末尾，照着上面的格式另起一行添加（注意**词、读音、词频之间用 Tab 键分隔**，音节之间用**空格**分隔）：
   ```text
   食朝	sit zau	500
   转屋家	zon vuk ga	800
   ```
3. 保存文件 → 打开 **hkrime 设置 → 点击「部署」**，引擎会自动重新建表。

> [!NOTE]
> 如果你只知道词、不知道该写多少词频，可以省略第三列，或者统一写 `100`。

### 2.3 认识 hkrime v2 声明式方案

在 hkrime 里，一个方案文件（例如 `my_dialect.schema.yaml`）只需要填 **4 个区块**：

```yaml
schema:        # 1. 方案身份证（英文 ID、中文显示名、作者、简介）
keyboard:      # 2. 适配什么键盘（12键 / 9键 / 26键 / 五笔 / 笔画）
phonology:     # 3. 语音规则（这门语言有哪些声母、韵母、声调、简拼）
lexicon:       # 4. 词典与智能功能（挂哪本词典、简繁、整句、用户学习）
```

#### 「一语言一方案」设计（强烈推荐）

在老输入法里，同一个语言往往要拆成「XX 12 键」「XX 26 键」两个方案，切键盘还要切方案。  
在 hkrime 里，**只需要写一个方案**，在 `keyboard:` 里把兼容的键盘类型都写进 `compatible_types` 即可：

```yaml
keyboard:
  type: 12key                      # 默认打开哪种触屏键盘
  default: jiugong_simp            # （可选）默认键盘布局名
  compatible_types: [12key, qwerty] # 允许用户在快捷面板自由切换 12 键 / 26 键
```

> [!TIP]
> 只要 `compatible_types` 里包含 `qwerty`（或 `wubi`），这个方案在平板/手机连接**蓝牙或磁吸物理键盘**时就会自动支持**桌面级外设悬浮候选窗**！

### 2.4 4 套可直接复制套用的完整模板

#### 模板 1：音码/方言方案（客语、粤语、闽南语、普通话通用）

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
  default: jiugong_simp        # 默认布局：12键用 jiugong_simp，9键用 pinyin_9key，26键用 letter
  compatible_types: [12key, qwerty]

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
  max_homophones: 7            # 单个音节参与造句的同音字数上限（建议 5~7）
  # grammar: hakka-zh-hans     # （可选）挂载语法模型文件 hakka-zh-hans.gram
```

**如果你的方言需要「可选声调」或「拼写别名」怎么填？**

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

#### 模板 2：双拼方案（如自然码 / 小鹤双拼）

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
  compatible_types: [qwerty]

double_pinyin:
  zero_initial_key: o
  initials:
    u: sh
    i: ch
    v: zh
  finals:
    q: [iu]
    w: [ei]
    e: [e]
    r: [uan]
    t: [ue, ve]
    y: [un]
    u: [u]
    i: [i]
    o: [o, uo]
    p: [ie]
    a: [a]
    s: [ong, iong]
    d: [ai]
    f: [en]
    g: [eng]
    h: [ang]
    j: [an]
    k: [ing, uai]
    l: [iang, uang]
    z: [ou]
    x: [ia, ua]
    c: [ao]
    v: [ui, v]
    b: [in]
    n: [iao]
    m: [ian]

lexicon:
  dictionary: rime_ice
  script: hans
  user_dict: true
  sentence: true
```

#### 模板 3：形码 / 五笔 / 笔画方案

不需要 `phonology:`，改用 `table:` 区块声明编码字母表和最大码长：

```yaml
# encoding: utf-8

schema:
  schema_id: my_wubi
  name: 我的五笔
  version: "2.0.0"
  description: 声明式形码方案

keyboard:
  type: wubi                   # 五笔填 wubi，笔画填 stroke
  compatible_types: [wubi]     # 笔画填 [stroke]

table:
  alphabet: "abcdefghijklmnopqrstuvwxy"   # 允许输入的按键字母（笔画方案填 "hspnz"）
  max_code_length: 4                      # 最大码长（五笔 4 码，笔画可填 0 表示不限）
  auto_select: false                      # 满码唯一时是否自动上屏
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

#### 模板 4：配套词典文件头部（`my_hakka.dict.yaml`）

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

### 2.5 把新方案放进输入法并启用

1. 把写好的 `my_hakka.schema.yaml` 和 `my_hakka.dict.yaml` 放进 `/sdcard/hkrime/`。
2. 打开 **hkrime 设置 → 方案管理**（或在键盘快捷面板点「管理方案」）。
3. 勾选你刚放进去的新方案，点击保存（系统会自动校验格式并部署）。
4. 在键盘左下角/快捷面板切换到你的新方案即可开始打字！

### 2.6 方案常见踩坑与排查

| 现象 | 常见原因 | 解决办法 |
|---|---|---|
| 勾选方案时提示「格式校验未通过」 | 写了老式 Rime 字段（如 `speller`、`engine`、`xlit`、`derive/[abc]/2/`） | hkrime v2 严禁混写旧版手工 `speller/engine/xlit`，按本文模板精简成 4 个区块即可 |
| 部署后方案列表里找不到新方案 | 文件名与 `schema_id` 不一致，或后缀不是 `.schema.yaml` | 确认 `schema_id: abc` 对应的文件名严格叫 `abc.schema.yaml` |
| 打字完全不出候选字 | `lexicon.dictionary` 写错，或词典里缺少 `...` 分界线，或用了空格代替 Tab | 检查词典文件名，确认词条的「字、音、频」之间用 **Tab 键**隔开 |
| 某些多字母声母（如 `th`、`ng`）老是被拆错 | 漏写进 `phonology.initials.multigraphs` | 把所有多字母声母统一写进 `multigraphs: [...]` |
| 部署报错 YAML syntax error | 用了中文冒号 `：`、冒号后漏了空格、或者混用了 Tab 缩进 | 全部换成英文冒号加空格（`: `）和 2 格英文空格缩进 |

---

## 第三部分：零基础主题、配色与键位自定义指南（v6 JSON 规范）
> 本文面向**无编程基础**的用户。hkrime 已采用 **Classic Apple Style** 纯 Canvas 渲染引擎与统一的 **SF Symbols 风格矢量图标**，主题与键盘布局全部由 App 本地通过**强类型 JSON** 管理，彻底脱离旧版 `hakka.trime.yaml` 与 Rime 引擎。

---

### 3.1 主题文件在哪与生效方式

| 自定义项 | 文件路径（均在 `/sdcard/hkrime/` 下） | 生效方式 |
|---|---|---|
| 全局尺寸、默认配色与自定义配色 | `theme.json`（可选） | 切一下配色或重启输入法（**无需部署引擎**） |
| 独立单套配色文件 | `themes/<名称>.json`（可选，放进去自动识别） | 切一下配色或重启输入法 |
| 自定义键盘布局（12 键/9 键/26 键等） | `keyboards/<布局ID>.json`（可选） | 重启输入法并在快捷面板 → 布局中选择 |
| 符号 / 表情 / 颜文字分类 | `symbols/<序号>_<分类名>.txt` | 重新打开符号面板即生效 |

> [!TIP]
> **零配置开箱即用**：什么文件都不建时，App 内置了 Classic Apple 浅色（`苹果浅色`）、Classic Apple 深色（`苹果深色`）、`暖纸护眼` 三套配色，以及 `客语 · 十二键`（`hakka_12key`）、`26键·标准拼音`、`9键·标准拼音`、`五笔·26键`、`笔画·五笔划`、`注音·大千键位`、`英文26键`、`数字` 全部 8 套键盘布局。  
> **支持注释与尾随逗号**：`theme.json` 和 `keyboards/*.json` 均支持 `//` 单行注释、`/* */` 块注释以及末尾多余逗号，手写容错极高！

---

### 3.2 调整键盘大小、圆角与字号

先看一眼键盘各区域对应的 `metrics`（尺寸）与 `palette`（语义色）参数位置：

![键盘 UI 尺寸与语义色参数速查图](images/keyboard-ui-metrics-palette.png)

在 `/sdcard/hkrime/` 新建 `theme.json`（也可直接参考内置模板 [theme.sample.json](https://github.com/hazukieq/hkrime/blob/dev/app/src/main/assets/app/theme.sample.json)），只写你想改的字段即可，其余自动沿用 Classic Apple 默认值：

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
> **空格键显示方案名**：可在 **设置 → 键盘 → 空格键显示方案名** 随时开关（默认开启，自动缩放字号、过长省略号截断，关闭后为空白极简空格键）。

---

### 3.3 零门槛做一套自己的配色方案

#### 1. 直接写标准 `#RRGGBB` 色号（再也不用转 `0xff`！）

网上任意取色器复制出来的 `#RRGGBB`（或带透明度的 `#AARRGGBB`）都可以直接填进 JSON：

| 颜色 | 写法 | 说明 |
|---|---|---|
| 纯白 | `#FFFFFF` | 浅色普通键帽 |
| Classic Apple 浅灰底板 | `#D1D5DB` | 浅色键盘底板 |
| Classic Apple 深灰底板 | `#1C1C1E` | 深色键盘底板 |
| iOS 系统蓝 | `#007AFF` / `#0A84FF` | 浅/深色回车键与首候选高亮 |

#### 2. 只需定义 10 个核心语义色，其余自动派生

在 `/sdcard/hkrime/theme.json` 的 `schemes` 里加一段，或单独存为 `/sdcard/hkrime/themes/sakura.json`：

```json
{
  "id": "sakura",
  "name": "樱花浅粉",
  "lightScheme": "sakura",
  "darkScheme": "dark",
  "palette": {
    "canvas": "#FCEEF2",       // 键盘底板背景色
    "bar": "#FDF5F7",          // 顶部候选栏 / 工具栏底色
    "preedit": "#FFFFFF",      // 左下角直角悬浮编码条底色
    "border": "#F0CFD9",       // 极细分割线颜色
    "key": "#FFFFFF",          // 普通字符/音素键帽底色
    "functional": "#F5D9E2",   // 功能键（退格/符号/123/标点列）底色
    "accent": "#D85C84",       // 主强调色（回车键、首位候选、选中态）
    "accentInk": "#FFFFFF",    // 强调键上的文字/图标色
    "ink": "#3A242B",          // 主文字与 SF 图标颜色
    "secondaryInk": "#9E7482"  // 候选读音注释与长按小字颜色
  }
}
```

保存后打开输入法快捷面板 → **配色**，就能看到「樱花浅粉」并一键切换！按键的按压反馈色、1dp 底部键帽立体投影、0.5dp 顶部高光以及展开面板/编辑/符号/剪切板/快捷面板配色都会**全部自动派生同步**。

---

### 3.4 进阶：自定义键盘布局（行式 JSON）

告别旧版 Trime 一维数组手算 `width` 凑 100% 和插假 `spacer` 撑行距！  
现在只需在 `/sdcard/hkrime/keyboards/<布局ID>.json` 按 **`rows`（行）** 写按键，**每行权重自动归一化为 100%**（完整模板见 [keyboard.sample.json](https://github.com/hazukieq/hkrime/blob/dev/app/src/main/assets/app/keyboard.sample.json)）：

#### 1. 全部支持的键盘类型（`type` 完整清单）

每个自定义布局都必须声明 `type`，系统按 `type` 严格匹配对应方案（严禁跨类型混选）：

| `type` 取值 | 类别 | 默认内置 ID | 说明与规范 |
|---|---|---|---|
| `12key` | 打字键盘 | `hakka_12key`（旧别名 `jiugong_simp`） | 12 键多键音码（如客语），按键必须写 `atoms`，配套方案须 `multi_key: true` |
| `9key` | 打字键盘 | `pinyin_9key` | 9 键 T9 多键拼音，按键必须写 `atoms`，配套方案须 `multi_key: true` |
| `qwerty` | 打字键盘 | `letter` | 26 键全键盘（全拼、双拼、通用方案默认类型） |
| `wubi` | 打字键盘 | `wubi_qwerty` | 五笔 26 键形码键盘 |
| `stroke` | 打字键盘 | `stroke_9key` | 五笔画键盘（横竖撇捺折 + 通配） |
| `bopomofo` | 打字键盘 | `bopomofo_kbd` | 注音大千键位（41 键 + 底行） |
| `english` | 工具键盘 | `english`（保护不可覆写） | 自建英文键盘须新起 ID（如 `my_en`），系统自动锁定 `asciiMode: 1` 与 `resetAsciiMode: true` |
| `number` | 工具键盘 | `number`（保护不可覆写） | 自建数字键盘须新起 ID（如 `my_num`），系统自动锁定 `asciiMode: 1` 与 `resetAsciiMode: true` |
| `<自定义type>` | 自定义 | 无（如 `chord`、`cangjie`） | 可自由发明新类型名，只需与配套 `*.schema.yaml` 的 `keyboard/type` 一致即可自动匹配 |

#### 2. 布局文件顶层字段完整参考

| 字段 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `id` | 是 | — | 布局唯一英文 ID（不可与内置 `english`/`number` 重名），注册后自动生成切换键 `Keyboard_<id>` |
| `name` | 否 | 同 `id` | 在快捷面板「键盘布局」里显示的中文名称 |
| `type` | 是 | — | 见上表 9 类 `type` 取值 |
| `rows` | 是 | — | 二维数组（每项为一行按键数组，或 `{ "heightWeight": 1, "keys": [...] }`） |
| `asciiMode` | 否 | `0` | `0` = 中文组字模式，`1` = 英文/数字直出模式 |
| `resetAsciiMode` | 否 | `true` | 切到此键盘时是否重置中英文状态 |
| `asciiKeyboard` | 否 | `"english"` | 中文盘按中英切换键时跳往的英文键盘 ID |
| `fullShape` | 否 | `0` | `0` = 半角，`1` = 全角 |
| `horizontalGap` | 否 | 跟随主题 | 覆盖当前键盘按键左右间距（dp） |
| `verticalGap` | 否 | 跟随主题 | 覆盖当前键盘按键上下间距（dp） |
| `roundCorner` | 否 | 跟随主题 | 覆盖当前键盘按键圆角半径（dp） |

#### 3. 单个按键字段完整参考

单键各字段在键帽上的对应位置、5 种 `role` 键帽角色以及行宽 `weight` 归一化示意如下：

![单键字段解剖、role 键帽角色与行宽权重对照图](images/keyboard-key-anatomy-roles.png)

| 字段 | 作用 | 示例 |
|---|---|---|
| `label` | 按钮表面显示的文字 | `"abc"`、`"ng"` |
| `atoms` | **多键音素集合**（`12key`/`9key` 必填，严禁数字占位） | `["a", "b", "c"]` 或 `"a,b,c"` |
| `click` | 功能键名或直出标点（单字符可直接简写为字符串 `"q"`） | `"BackSpace"`、`"，"` |
| `long`（或 `longClick`） | 长按动作或符号 | `"！"`、`"paste"` |
| `composing` | 仅在输入编码中生效的动作（空闲态走 `click`） | `"delimiter"` |
| `hint` | 底部辅助提示小字 | `"1"` |
| `role` | 键帽语义外观角色（默认 `primary`，详见下表） | `"primary"` / `"functional"` / `"accent"` / `"ghost"` / `"spacer"` |
| `weight` | 同行相对宽度权重（默认 `1`，自动归一化为 100%） | `15`、`17`、`34` |
| `textSize` | 单独覆盖该按键文字字号（sp） | `20` |
| `sendBindings` | 是否向引擎发送修饰键绑定（Shift 键常用 `false`） | `false` |

#### `role` 键帽外观角色完整说明

`role` 用于将按键的语义外观与底层主题配色解耦，渲染器会自动映射到当前主题（含自动深色模式）的对应色槽：

| `role` 取值 | 别名 | 渲染样式与色槽 | 交互行为 | 典型用途 |
|---|---|---|---|---|
| `primary`（默认） | — | 主键帽底色 `key` + 主文字 `ink` + 底部投影 | 正常点击/长按 | 字母键、多键音素键、空格键 |
| `functional` | `func` | 功能键灰底 `funcKey` + 主文字 `ink` + 底部投影 | 正常点击/长按 | 退格、Shift、123、符号/地球、左右标点列 |
| `accent` | — | 强调色底 `accent` + 高对比文字 `accentInk`（如 iOS 蓝底白字） | 正常点击/长按 | 回车（`Return`）、发送、搜索 |
| `ghost` | `transparent` | **无底色、无投影**，仅显示文字或图标 | **可正常点击** | 极简透明按钮、自定义无框图标键 |
| `spacer` | — | 完全空白，不绘制背景与文字 | **不响应点击** | 26 键第二行左右缩进、对称排版留白（配合 `weight`） |

#### 4. 示例：客语 · 十二键（`hakka_12key` Classic Apple 方案 B）

```json
{
  "id": "custom_hakka_12key",
  "name": "客语 · 自定义十二键",
  "type": "12key",
  "horizontalGap": 5,
  "verticalGap": 7,
  "rows": [
    [
      { "click": "，", "long": "-", "role": "functional", "weight": 15 },
      { "label": "nz", "atoms": ["nz"], "long": "@", "weight": 17 },
      { "label": "qt", "atoms": ["q", "t"], "long": "`", "weight": 17 },
      { "label": "abc", "atoms": ["a", "b", "c"], "long": "Keyboard_edit", "weight": 17 },
      { "label": "def", "atoms": ["d", "e", "f"], "long": "~", "weight": 17 },
      { "click": "BackSpace", "role": "functional", "weight": 17 }
    ],
    [
      { "click": "。", "long": "#", "role": "functional", "weight": 15 },
      { "label": "ng", "atoms": ["ng"], "long": "'", "weight": 17 },
      { "label": "ghi", "atoms": ["g", "h", "i"], "long": "=", "weight": 17 },
      { "label": "kl", "atoms": ["k", "l"], "long": "_", "weight": 17 },
      { "label": "mno", "atoms": ["m", "n", "o"], "long": "*", "weight": 17 },
      { "click": "！", "long": "/", "role": "functional", "weight": 17 }
    ],
    [
      { "click": "？", "long": "：", "role": "functional", "weight": 15 },
      { "label": "th", "atoms": ["th"], "long": "copy", "weight": 17 },
      { "label": "ps", "atoms": ["p", "s"], "long": "paste", "weight": 17 },
      { "label": "vur", "atoms": ["v", "u", "r"], "long": "cut", "weight": 17 },
      { "label": "zj", "atoms": ["z", "j"], "long": "[]{Left}", "weight": 17 },
      { "click": "、", "role": "functional", "weight": 17 }
    ],
    [
      { "click": "Keyboard_bqrw", "long": "Menu", "role": "functional", "weight": 15 },
      { "click": "Keyboard_number", "role": "functional", "weight": 17 },
      { "click": "space", "weight": 34 },
      { "click": "Keyboard_en", "composing": "delimiter", "long": "IME_switch", "role": "functional", "weight": 17 },
      { "click": "Return", "role": "accent", "weight": 17 }
    ]
  ]
}
```

> [!CAUTION]
> **内置英文 / 数字保护与 `type` 规范**：
> - `12key`/`9key` 多键布局必须使用 `atoms`，严禁旧式 `send: "2"` 数字占位写法。
> - 内置 `english` / `number` 不允许同名覆写；如需自定义，请新建 ID（如 `my_num`、`my_en`）并声明 `"type": "number"` 或 `"type": "english"`，通过 `Keyboard_my_num` 调用。

---

### 3.5 全部内置功能键名速查表

#### A. 核心打字与翻页键

| 键名 | 显示样式 | 功能说明 |
|---|---|---|
| `space` | 方案名 / 留白 | 上屏首选词或输入空格（可在设置中开关显示方案名） |
| `BackSpace` | SF 退格图标 | 删除前一个字符或编码（支持长按连删） |
| `Return` | SF 回车图标 / 动作文字 | 换行、搜索、确认或发送（`accent` 角色自动高亮蓝色） |
| `Shift_L` | SF Shift 图标（三态） | 大小写切换 / 锁定 |
| `Escape` | 重输 | 清空当前未上屏编码 |
| `delimiter` | 分词 | 插入分词符 `'`（也可写在 `composing: "delimiter"`） |
| `num_0` ～ `num_9` | `0` ～ `9` | 数字键盘专用直出数字键（绕过引擎直接上屏） |

#### B. 光标与剪贴板编辑键

| 键名 | 功能说明 |
|---|---|
| `Left` / `Right` / `Up` / `Down` | 光标方向移动（左右支持长按连移） |
| `Home` / `End` | 跳到行首 / 行尾 |
| `select_all` / `copy` / `cut` / `paste` / `undo` / `redo` | 全选 / 复制 / 剪切 / 粘贴 / 撤销 / 重做 |

#### C. 键盘、面板与模式切换键

| 键名 | 显示样式 | 功能说明 |
|---|---|---|
| `Keyboard_default` / `Keyboard_last` | 返回 / 后退 | 返回主键盘 / 上一个键盘 |
| `Keyboard_cn_en` / `Keyboard_en` / `Keyboard_cn` | SF 地球图标 | 中英双态切换（输入态若设 `composing: "delimiter"` 自动切「分词」） |
| `Keyboard_number` | 123 | 切换到内置数字键盘 |
| `Keyboard_edit` | 编辑 | 打开内置文字编辑面板 |
| `Keyboard_clipboard` | 剪贴板 | 打开剪贴板历史面板 |
| `Keyboard_bcfh` / `Keyboard_symbols` / `Keyboard_bqrw` | SF 表情符号图标 | 打开内置符号/表情面板 |
| `Keyboard_emoji` / `Keyboard_kaomoji` | 🙂 / `^_^` | 打开符号面板并直达 Emoji / 颜文字页签 |
| `Keyboard_<xxx>` | 自动取布局名 | 切换到用户在 `keyboards/<xxx>.json` 新建的自定义键盘 |
| `Menu` / `Color_switch` / `IME_switch` | 菜单 / 配色 / 切输入法 | 呼出快捷面板 / 配色面板 / 系统输入法切换器 |

---

### 3.6 主题常见踩坑与排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 改完 `theme.json` 没变化 | 放错目录或 JSON 括号未闭合 | 确认路径为 `/sdcard/hkrime/theme.json`，保存后重选配色或重启输入法 |
| 配色列表里没出现新配色 | 色号格式不对或放在 `themes/` 下但后缀不是 `.json` | 确认色号为 `#RRGGBB` / `#AARRGGBB`，文件后缀为 `.json` |
| 自定义布局没有出现在布局列表 | 缺少 `id` / `type` / `rows`，或 `type` 与当前方案不匹配 | 确认 JSON 顶层含 `id`、`type`（如 `"12key"`）和 `rows` 数组，并在快捷面板 → 布局里选中 |
| 老版本里的 `hakka.trime.yaml` 改了无效 | v6 已彻底迁移到 JSON 主题与 Kotlin DSL | 请改用 `/sdcard/hkrime/theme.json` 与 `/sdcard/hkrime/keyboards/*.json` |
