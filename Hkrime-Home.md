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
3. [第三部分：零基础主题、配色与键位自定义指南](#第三部分零基础主题配色与键位自定义指南)
   - [3.1 主题文件在哪与生效方式](#31-主题文件在哪与生效方式)
   - [3.2 调整键盘大小、圆角与字号](#32-调整键盘大小圆角与字号)
   - [3.3 零门槛做一套自己的配色方案](#33-零门槛做一套自己的配色方案)
   - [3.4 进阶：自定义键盘布局（12 键 / 9 键 / 26 键）](#34-进阶自定义键盘布局12-键--9-键--26-键)
   - [3.5 全部内置功能键名速查表](#35-全部内置功能键名速查表)
   - [3.6 自定义双态键盘切换键与内置英数保护](#36-自定义双态键盘切换键与内置英数保护)
   - [3.7 主题常见踩坑与排查](#37-主题常见踩坑与排查)

---

## 第一部分：开始前的 3 个基础常识

### 1. 所有配置文件都在手机的同一个文件夹里

打开手机「文件管理」→ 内部存储 → **`hkrime`**（完整路径通常是 `/sdcard/hkrime`）。你会看到这些常见文件：

- `*.schema.yaml`：**输入方案**（决定“按什么字母拼出什么音”）
- `*.dict.yaml`：**词典文件**（里面是一行一行的“汉字 + 拼音”）
- `custom_phrase.txt`：**自定义短语**（比如打 `yx` 直接出你的邮箱、打 `dz` 出地址）
- `hakka.trime.yaml`：**主题与配色**（决定键盘长什么样、是什么颜色）
- `default.custom.yaml`：**启用方案清单**（决定菜单里显示哪些输入方案）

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
| 主题与配色（`hakka.trime.yaml`） | 在输入法快捷面板重新点一下配色，或在系统里重启输入法即可生效 |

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

## 第三部分：零基础主题、配色与键位自定义指南

### 3.1 主题文件在哪与生效方式

- **文件路径**：`/sdcard/hkrime/hakka.trime.yaml`
- **生效方式**：保存文件后，在输入法的快捷面板里重新点一下配色，或在系统设置中重启输入法，新的高度、字号、圆角、配色和键位就会立刻生效。
- **备份习惯**：改之前先复制一份 `hakka.trime.yaml.bak`，万一改错随时还原。

> [!NOTE]
> `hakka.trime.yaml` 采用了 **v5.1 极简结构**：内置的常见键盘（12 键、9 键、26 键、英文、数字、符号、编辑面板）和默认颜色回退链都由 App 自动兜底。你**只需要改你关心的那几行**，不用面对几千行天书！

### 3.2 调整键盘大小、圆角与字号

打开 `hakka.trime.yaml`，最上面就是外观参数，直接改数字就行：

```yaml
keyboard:
  height: 250               # 竖屏键盘总高度（数字越大键盘越高，建议 220~290）
  height_land: 200          # 横屏键盘总高度（建议 180~230）
  horizontal_gap: 4         # 按键左右间距（0 = 紧贴无留白）
  vertical_gap: 8           # 按键上下间距
  round_corner: 12          # 按键圆角弧度（0 = 直角，12 = 苹果风圆角）
  text_size: 24             # 按键主字符字号（嫌字小可以改 26 或 28）
  long_text_size: 18        # 按键多字标签字号（比如“空格”“回车”）
  symbol_text_size: 10      # 按键右上角长按小符号字号

candidate:
  height: 28                # 顶部候选栏高度
  text_size: 22             # 候选词字号
  padding: 5                # 每个候选词左右的留白
  spacing: 0.5              # 候选词之间的间距
  comment_text_size: 20     # 注音字号
  comment_height: 20        # 注音区域高度
  comment_on_top: true      # 注音是否显示在候选词上方（false 则在右侧）
```

### 3.3 零门槛做一套自己的配色方案

#### 1. 先学会看颜色代码：`0xffRRGGBB`

hkrime 里的颜色写法固定是 **`0xff` + 6 位十六进制颜色码**（网上的任意在线取色器都会给你 `#RRGGBB`，只要把 `#` 换成 `0xff` 就行！）：

| 网上取色器给的色号 | 填进 `hakka.trime.yaml` 的写法 | 对应颜色 |
|---|---|---|
| `#FFFFFF` | `0xffffffff` | 纯白 |
| `#000000` | `0xff000000` | 纯黑 |
| `#1A73E8` | `0xff1a73e8` | 科技蓝 |
| `#2E7D64` | `0xff2e7d64` | 墨绿 |
| `#FAF7F0` | `0xfffaf7f0` | 暖纸米白 |
| `#1B1B1F` | `0xff1b1b1f` | 深夜灰黑 |

> [!TIP]
> 想要**完全透明**（比如隐形留白键），直接写 `0` 或 `0x00000000`。

#### 2. 复制一段配色块，改名字和颜色

在 `hakka.trime.yaml` 的 `colors:` 下面，已经内置了 `default`（简约浅色）、`dark`（简约深色）、`classic`（暖纸护眼）。你可以在 `classic:` 下面另起一段新增自己的配色（缩进 2 个空格）：

```yaml
colors:
  # ... 原有的 default / dark / classic ...

  sakura:                           # 配色英文代号（不能和上面的重复）
    name: 樱花浅粉                   # 在配色列表里显示的中文名字
    light_scheme: sakura            # 系统处于浅色模式时用哪套
    dark_scheme: dark               # 系统切到深色模式时自动跟随哪套
    keyboard_back_color: 0xfffceef2 # 整个键盘底板背景色
    back_color: 0xffffffff          # 候选栏 / 浮窗背景色
    border_color: 0xfff0cfd9        # 边框与分隔线颜色
    key_back_color: 0xffffffff      # 普通字母按键背景色
    key_text_color: 0xff3a242b      # 普通字母按键文字色
    key_symbol_color: 0xff9e7482    # 按键角落长按小字颜色
    off_key_back_color: 0xfff7dce4  # 功能键（退格/回车/切数字等）背景色
    off_key_text_color: 0xff3a242b  # 功能键文字色
    hilited_key_back_color: 0xffd85c84      # 按键按下时的高亮底色（同时也是主强调色）
    hilited_key_text_color: 0xffffffff      # 按键按下时的文字色
    candidate_text_color: 0xff3a242b        # 候选词普通文字色
    hilited_candidate_text_color: 0xffc23b68 # 首位/高亮候选词文字色
    comment_text_color: 0xff9e7482          # 候选词注音颜色
```

保存后打开输入法快捷面板 → **配色**，即可一键切换（外设物理键盘的悬浮候选窗与光标「中/英」胶囊也会自动同步你的新配色）。

### 3.4 进阶：自定义键盘布局（12 键 / 9 键 / 26 键）

#### 1. 先记住 3 个关键词（别混淆！）

每个按键写在 `- { ... }` 里，最核心的属性只有 3 个：

| 属性 | 作用 | 示例 |
|---|---|---|
| `label` | **按钮表面画给用户看的字**（只管显示，不管输入什么） | `label: abc`、`label: ng` |
| `atoms` | **按下后真正发给引擎的拼音/音素列表**（多键布局核心） | `atoms: [a, b, c]`、`atoms: [ng]` |
| `click` | **按下后执行的功能键或直接上屏的标点** | `click: BackSpace`、`click: "，"` |

此外还有两个常用可选属性：
- `long_click`：长按触发什么（比如 `long_click: "！"`、`long_click: paste`）
- `width`：这个按键占整行宽度的**百分比**（一整行所有按键的 `width` 加起来应该正好等于 **`100`**！）

> [!CAUTION]
> **严禁使用老式写法！**  
> 在老版 Trime 主题里常见 `send: "2"`、`click: "5"` 这种拿数字冒充字母的写法。hkrime 已经全面升级为**原生 Token-Set（`atoms`）规范**，旧式数字占位键会被直接拦截拒绝。多键输入键请一律写 `atoms: [...]`！

#### 2. 一眼看懂：一行按键是怎么排版的

假设你要排 12 键的第一行（6 个键：左侧标点 `16` + 4 个拼音键各 `17` + 右侧退格 `16` = `100`）：

```yaml
keyboards:
  my_custom_12key:
    name: 我的自定义12键
    type: 12key                 # 必须与方案的 keyboard/type 或 compatible_types 匹配
    ascii_mode: 0
    reset_ascii_mode: true
    ascii_keyboard: english
    full_shape: 0
    width: 17                   # 每个按键的默认宽度百分比
    height: 55                  # 每行按键高度
    horizontal_gap: 5
    vertical_gap: 0
    keys:
      # 顶部留白行（透明占位，width: 100 独占一行）
      - { key_back_color: 0, width: 100, height: 7 }
      # 第 1 行：， | nz | qt | abc | def | 退格
      - { click: "，", long_click: "-", key_back_color: 0, width: 16 }
      - { label: nz, atoms: [nz], long_click: "@" }
      - { label: qt, atoms: [q, t], long_click: "`" }
      - { label: abc, atoms: [a, b, c], long_click: Keyboard_edit }
      - { label: def, atoms: [d, e, f], long_click: "~" }
      - { click: BackSpace, width: 16, key_back_color: off_key_back_color, key_text_color: off_key_text_color }
```

> [!TIP]
> 在 `/sdcard/hkrime/hakka.trime.yaml` 文件的下半部分，已经为你准备好了**完整的 12 键布局模板**和**完整的 9 键布局模板**，把行首的 `# ` 删掉就能直接改！

### 3.5 全部内置功能键名速查表

#### A. 核心打字与翻页键

| 键名 | 默认标签 | 功能说明 |
|---|---|---|
| `space` | 空格 | 上屏首选词或输入空格 |
| `BackSpace` | 退格 | 删除前一个字符或编码（支持长按连删） |
| `Return` | 回车 | 换行、搜索、确认或发送 |
| `Shift_L` | 锁定 | 大小写切换 / 锁定 |
| `Escape` | 取消 | 清空当前未上屏的编码（常改 `label: 重输`） |
| `delimiter` | 分词 | 插入分词符 `'`（也可写在普通键的 `composing: delimiter` 中，仅输入中生效） |
| `Page_Up` | 上页 | 候选翻上一页 |
| `Page_Down` | 下页 | 候选翻下一页 |
| `Tab1` | Tab | 发送制表符（Tab） |
| `num_0` ～ `num_9` | `0` ～ `9` | 数字键盘专用直出数字键（绕过引擎直接上屏，验证码框必用） |

#### B. 光标与剪贴板编辑键

| 键名 | 默认标签 | 功能说明 |
|---|---|---|
| `Left` | ← | 光标左移（支持长按连移） |
| `Right` | → | 光标右移（支持长按连移） |
| `Up` | ↑ | 光标上移 |
| `Down` | ↓ | 光标下移 |
| `Home` | 行首 | 跳到行首 |
| `End` | 行尾 | 跳到行尾 |
| `select_all` | 全选 | 全选输入框文字（`Ctrl+A`） |
| `copy` | 复制 | 复制选中文字（`Ctrl+C`） |
| `cut` | 剪切 | 剪切选中文字（`Ctrl+X`） |
| `paste` | 粘贴 | 粘贴剪贴板文字（`Ctrl+V`） |
| `undo` | 撤销 | 撤销上一步编辑（`Ctrl+Z`） |
| `redo` | 重做 | 重做编辑（`Ctrl+Y`） |

#### C. 键盘、面板与模式切换键

| 键名 | 默认标签 | 功能说明 |
|---|---|---|
| `Keyboard_default` | 返回 | 返回当前方案的默认主键盘 |
| `Keyboard_last` | 后退 | 返回上一个使用过的键盘 |
| `Keyboard_cn_en` | 中文 / 英文 | **中英双态切换键**（主键盘 ↔ 英文键盘来回切换，自动显示另一个标签；只允许修改 `label1`/`label2`，最多 4 字） |
| `Keyboard_en` | 英文 | 中英切换键（同 `Keyboard_cn_en`，只允许修改 `label`，最多 4 字） |
| `Keyboard_cn` | 中文 | 中英切换键（同 `Keyboard_cn_en`，只允许修改 `label`，最多 4 字） |
| `Keyboard_number` | 123 | 切换到内置九宫格数字键盘 |
| `Keyboard_edit` | 编辑 | 打开内置文字编辑面板（方向键、全选、复制粘贴） |
| `Keyboard_clipboard` | 剪贴板 | 打开剪贴板历史面板 |
| `Keyboard_<xxx>` | 自动取键盘名 | **调用任意用户自建键盘**（在 `keyboards:` 新建 `xxx` 后自动生成 `Keyboard_xxx`） |
| `Mode_switch` | 中文/英文 | 切换引擎 `ascii_mode` 中英文状态 |
| `IME_switch` | ime | 弹出系统输入法切换器 |
| `Menu` | 菜单 | 打开内置快捷菜单（方案、布局、开关、配色） |
| `Color_switch` | 配色 | 直接弹出配色切换面板 |

#### D. 符号 / 表情 / 颜文字面板键

| 键名 | 默认标签 | 功能说明 |
|---|---|---|
| `Keyboard_bcfh` | 符 | **标准符号表情键**：打开内置符号表情面板 |
| `Keyboard_bqfh` | 符 | **`Keyboard_bcfh` 别名**：打开内置符号表情面板 |
| `Keyboard_symbols` | 符 | 打开内置符号表情面板（英文语义名） |
| `Keyboard_symbolsnum` | 符号 | 打开内置符号表情面板（数字键盘用“符号”标签） |
| `Keyboard_emoji` | 🙂 | 直接打开符号面板并定位到 **Emoji 表情**页签 |
| `Keyboard_kaomoji` | `^_^` | 直接打开符号面板并定位到 **颜文字**页签 |
| `Keyboard_bqrw` | 符 | 历史兼容键名（同 `Keyboard_bcfh`） |

### 3.6 自定义双态键盘切换键与内置英数保护

如果你想做一个按钮在**两个键盘布局之间来回切换**（例如「12 键 ↔ 26 键」或「主键盘 ↔ 自建数字键盘」），可以在 `preset_keys:` 中定义：

```yaml
preset_keys:
  # 示例 1：在 12 键客语与 26 键之间来回切换
  my_layout_toggle:
    keyboard1: jiugong_simp   # 键盘 1（也可写 ".default" 代表当前方案主键盘）
    keyboard2: letter         # 键盘 2（任意内置或自建键盘 ID）
    label1: "12键"            # 切回键盘 1 时显示的标签（最多 4 个字，超长自动截断）
    label2: "26键"            # 切到键盘 2 时显示的标签（最多 4 个字，超长自动截断）

  # 示例 2：修改中英切换键的显示文字（中英切换是双态键的特殊形式，仅允许改标签，不可改目标）
  Keyboard_cn_en:
    label1: "客语"
    label2: "EN"
```

- **自动反向显示**：当前在 `keyboard1` 时，按键自动显示 `label2`（提示点一下切去 `keyboard2`）；切到 `keyboard2` 后，按键自动变成 `label1`。
- **字数与字号**：标签最多支持 **4 个字**（超出自动截断），按键绘制时会按按键宽度自动缩小字号，绝不溢出边框。
- **内置英文/数字键盘保护与 `type` 规范**：
  - 内置 `english` 与 `number` 键盘**不接受在 `keyboards:` 中覆写布局**（只支持 `preset_keys` 按键重置与主题色覆盖）。
  - 如果你想完全重排数字或英文键盘，请在 `keyboards:` 下起一个新名字（例如 `my_num`、`my_en`），并且**必须写明 `type: number` 或 `type: english`**（系统会自动锁定 `ascii_mode: 1` 与 `reset_ascii_mode: true`，防止数字/英文按键被 Rime 引擎误拦截组字），然后用 `click: Keyboard_my_num` / `click: Keyboard_my_en` 调用即可。
  - 符号表情面板为原生内置组件，**不开放**自定义键盘布局，直接用 `Keyboard_bcfh`（或别名 `Keyboard_bqfh`）呼出即可。

### 3.7 主题常见踩坑与排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 改完 `hakka.trime.yaml` 键盘没任何变化 | 没有刷新主题，或改错目录 | 确认改的是 `/sdcard/hkrime/hakka.trime.yaml`，保存后重新切换配色或重启输入法 |
| 配色列表里没出现新配色 | 缩进不对，或者颜色代码漏了 `0xff`（写成了 `#ffffff`） | 确保配色块在 `colors:` 下缩进 2 格，所有色号都是 `0xff` 开头 |
| 自定义键盘按键挤成一团或掉到下一行 | 这一行所有按键的 `width` 加起来超过了 `100` | 把每行按键的 `width` 算一遍，加起来等于 `100` 即可 |
| 自己新建的布局没有生效 | 布局的 `type` 与方案不匹配，或没在快捷面板选中 | 确认布局 `type`（如 `12key`）与方案兼容，并在快捷面板 → 布局里选中它 |
