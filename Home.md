# Hkrime 用户 Wiki（零基础完整指南）

> 本文面向普通用户与进阶定制者，用最直白的语言和可直接复制修改的模板，带你学会自己加词、编写 **hkrime-core 原生 `.toml` 方案与极简 `.tsv` 词库**、调整 **v6 JSON** 键盘外观配色、自定义符号词库，以及通过可视化配置工坊与 Kotlin DSL 定制键盘布局。

---

## 目录

1. [第一部分：开始前的 3 个基础常识](#第一部分开始前的-3-个基础常识)
2. [第二部分：零基础方案与词典编写指南（原生 TOML + 极简 TSV）](#第二部分零基础方案与词典编写指南原生-toml--极简-tsv)
3. [第三部分：零基础主题、配色与符号自定义指南（v6 JSON 规范）](#第三部分零基础主题配色与符号自定义指南v6-json-规范)
4. [第四部分：自定义键盘布局指南（Kotlin DSL 规范）](#第四部分自定义键盘布局指南kotlin-dsl-规范)

---

## 第一部分：开始前的 3 个基础常识

欢迎来到 **hkrime** 用户指南！本套文档面向**没有编程基础**的普通用户，用尽量直白的语言和可直接复制修改的模板，带你学会自己加词、编写方言/拼音/双拼/形码方案、调整键盘外观和配色，以及可视化定制键盘布局。

---

### 目录导航

| 指南 | 你能学到什么 | 适合人群 |
|---|---|---|
| [方案与词典编写指南](#第二部分零基础方案与词典编写指南原生-toml--极简-tsv) | 给词典加词、编写原生 `.toml` 方言/拼音/双拼/形码方案与极简 `.tsv` 词库、配置 12 键/9 键/26 键与物理键盘 | 想加词、改方言拼音、移植自己方案的用户 |
| [主题与配色自定义指南](#第三部分零基础主题配色与符号自定义指南v6-json-规范) | 调整键盘高度/字号/圆角、制作自己的浅色/深色配色、自定义符号分类词库 | 想换颜色、调手感、扩充符号面板的用户 |
| [自定义键盘布局指南（Kotlin DSL）](#第四部分自定义键盘布局指南kotlin-dsl-规范) | 使用可视化配置工坊拖拽设计键盘并导出 Kotlin DSL、配置侧边栏与多键音素集、编译接入方案 | 想定制键位、设计多键方言键盘或 5 行全键盘的用户 |

---

### 开始前的 3 个基础常识

#### 1. 配置文件按「引擎数据」与「App 外观/面板」清晰分治

打开手机「文件管理」→ 内部存储 → **`hkrime`**（完整路径通常是 `/sdcard/hkrime`）。  
你会看到两类文件，各司其职、互不干扰（不再需要旧版 `default.yaml` / `default.custom.yaml` / `*.schema.yaml` / `*.dict.yaml`）：

**① `hkrime-core` 原生引擎数据（TOML / TSV / 模型，改完点「部署」生效）**
- `schemas/*.toml`：**输入方案**（原生声明式规范，支持音码 `[phonology]`、双拼 `[double_pinyin]`、形码 `[table]` 与 `physic` 外设标识）
- `dicts/*.tsv`：**极简纯文本词典**（每行 `词条<Tab>读音/编码[<Tab>词频]`，无繁琐文件头）
- `dicts/custom_phrase.tsv`：**自定义短语**（可在 **设置 → 键盘 → 管理自定义短语** 中直接可视化增删改并自动增量部署）
- `conv/*.tsv` / `assoc/*.tsv`：**繁简转换表**与 **Emoji / 颜文字联想表**
- `models/*.klm` / `models/hkrime_bilingual_lm.bin`：**KenLM 语法模型与可选端侧双语神经精排模型**（APK 已内置公开版 `hakka.klm` / `zh-hans.klm`；将 `hkrime_bilingual_lm.bin` 放入 `models/` 即可热加载端侧 INT8 神经精排与独立记忆桶自学习）
- `userdb/*.hkudb` / `userdb/neural_cache.bin`：**个人学习词库与在线神经缓存**（由引擎自动读写，换机时备份 `userdb/` 即可带走词频记忆）

**② App 外观与面板数据（纯 JSON / TXT，不经引擎、切配色或重启即生效）**
- `theme.json` / `themes/*.json`：**主题与配色**（内置 8 套配色、圆角、高度、自定义 `#RRGGBB` 色板）
- `symbols/*.txt`：**符号/表情/颜文字分类词库**（新增 `.txt` 即自动新增底部标签页）

> [!TIP]
> **外设物理键盘提示**：连接蓝牙或磁吸键盘时，支持全部 26 键/全键盘方案及显式声明 `physic` 的方案；按 `Ctrl + Shift + /` 可实时切换方案、神经模型底座、横/竖排候选窗与每页候选数（横排 `←/→` 选词、`↑/↓` 翻页；竖排 `↑/↓` 选词、`←/→` 翻页）。
> **修改前先备份！** 不确定会不会改坏时，把原文件复制一份重命名为 `xxx.toml.bak` 或 `xxx.tsv.bak` 放在旁边，改坏了改回原名即可秒还原。

#### 2. 用什么软件编辑这些文件？

这些 `.toml`、`.tsv`、`.json` 和 `.txt` 文件本质上都是**纯文本文件**，不需要任何专业开发软件：

- **可视化生成（最省心）**：用电脑浏览器直接打开项目自带的 `tools/config-studio/index.html`，填表即可实时预览并一键导出 `theme.json`、`KeyboardSpec` Kotlin DSL、原生 `*.toml` 方案和 `*.tsv` 词典模板。
- **手机上编辑**：MT 管理器、QuickEdit、Acode、ES 文件浏览器自带编辑器等（保存时确认编码是 **UTF-8**）。
- **电脑上编辑**：Windows 记事本、VS Code、Notepad++、macOS 文本编辑（纯文本模式），改完传回手机 `/sdcard/hkrime/` 即可。

#### 3. 改完文件怎么让输入法生效？

| 你修改了什么 | 怎么让它生效 |
|---|---|
| 方案（`schemas/*.toml`）、词典（`dicts/*.tsv`）、自定义短语（`dicts/custom_phrase.tsv`） | 打开 **hkrime 设置**，点击右上角 **「部署」**（或在 **数据与高级** 中触发部署），引擎会自动将 `.tsv` 重建为 `build/*.hkdict` 并生效 |
| 主题与配色（`theme.json` / `themes/*.json`） | 在输入法快捷面板重新点一下配色，或在系统里重启输入法即可生效（无需部署引擎） |
| 符号分类（`symbols/*.txt`） | 重新打开键盘符号面板即可生效 |

---

### 只需要记住的 3 条 TOML & TSV 格式铁律

`.toml` 方案文件像一张分组清楚的表格，`.tsv` 词典则是极简制表符清单，只要守住下面 3 条规则就永远不会写错：

1. **TOML 字符串一律用英文双引号 `""`，列表用英文方括号 `[]`**  
   - 正确：`name = "高峰客语"`、`layouts = ["12key", "qwerty", "physic"]`  
   - 错误：`name = 高峰客语`（漏引号）或 `name = “高峰客语”`（用了中文引号）
2. **TSV 词典列与列之间用 Tab 键分隔，音节之间用英文空格分隔**  
   - 正确：`客家话	hak ga fa	900`（词条、读音、词频之间是 Tab 键，无需 YAML 文件头）
3. **`#` 号后面的内容是注释**  
   - 引擎在 `.toml` 与 `.tsv` 中都会自动忽略 `#` 后面的文字，你可以放心地写中文备忘。

---

## 第二部分：零基础方案与词典编写指南（原生 TOML + 极简 TSV）

> 本文面向**无编程基础**的用户。在 **hkrime-core 原生引擎**中，彻底淘汰了老式 Rime 繁琐的 `speller`、`engine`、`translator`、正则表达式以及带 YAML 文件头的 `.dict.yaml`——  
> 你只需要像填表一样写一份极简的 **`schemas/<id>.toml`** 和纯文本 **`dicts/<词库>.tsv`**，引擎就能原生编译出高性能词典（`build/*.hkdict`），开箱支持 12 键 / 9 键 / 26 键 / 外设物理键盘、整句联想、模糊音与自动学习闭环。

---

### 一、先搞懂：方案、词典、短语分别管什么？

打个比方，输入法就像一家餐厅：

- **词典（`dicts/*.tsv`）** = **菜单库**：极简纯文本，每行记录「词条 + Tab + 读音/编码（+ 可选 Tab + 词频）」，无需任何 YAML 头部。
- **方案（`schemas/*.toml`）** = **点菜规则**：告诉引擎这门语言有哪些声母和韵母、适配 12 键/9 键/26 键/物理键盘中的哪几种、挂哪几本 `.tsv` 词典和 `.klm` 语言模型。
- **自定义短语（`dicts/custom_phrase.tsv`）** = **快捷口令**：自己加几个常用词、邮箱或固定句子，一打编码直接置顶出现。

---

### 二、最常用需求：怎么给自己加词？（不需要改方案）

#### 方法 A：加少量常用词 / 邮箱 / 地址（推荐，最简单）

直接在 App 内打开 **设置 → 输入与按键 → 管理自定义短语** 即可图形化增删改并自动增量部署；也可以手动编辑 `/sdcard/hkrime/dicts/custom_phrase.tsv`：

1. 在文件末尾另起一行，按 **「文字」+「Tab 键」+「编码」+「Tab 键」+「权重数字」** 的格式添加：
   ```text
   我的邮箱@example.com	yx	100
   高峰客家话	gfkh	100
   ```
   - 权重数字越大，排得越靠前（一般写 `100` 就够了）。
2. 保存文件 → 打开 **hkrime 设置 → 点击「部署」**，完成！

#### 方法 B：批量给方言/拼音词典加字加词

1. 打开对应的 `.tsv` 词典文件，比如客语核心词表 `/sdcard/hkrime/dicts/hakka_words.tsv` 或普通话词表 `/sdcard/hkrime/dicts/cn_dicts/words.tsv`。
2. 拉到文件末尾另起一行添加（**词、读音、词频之间用 Tab 键分隔**，音节之间用**英文空格**分隔；以 `#` 开头的行自动视为注释）：
   ```text
   食朝	sit zau	500
   转屋家	zon vuk ga	800
   ```
3. 保存文件 → 打开 **hkrime 设置 → 点击「部署」**，引擎会自动检测文件指纹并重新编译 `build/*.hkdict`。

> [!NOTE]
> 如果你只知道词和读音、不知道该填多少词频，**可以省略第三列**（仅写两列 `词条<Tab>读音`），或统一写 `100`。若需要给文读/白读等不同读音分别入库，直接多写一行不同读音即可；平时手动拼出并选中的新组合也会通过 `userdb/*.hkudb` 自动学习并置前。

---

### 三、认识 hkrime-core 原生 TOML 方案（像填表一样写方案）

一个标准方案文件 `schemas/<id>.toml` 只需要 **3 个区块**：

```toml
[schema]        # 1. 方案身份证、底字简繁、范式（phonology / double_pinyin / table）与兼容键盘 layouts
[phonology]     # 2. 核心范式区块（[phonology] / [double_pinyin] / [table] 三选一）
[lexicon]       # 3. TSV 词典列表、用户词库、整句开关与 KenLM 语法模型
```

#### 「一语言一方案」设计（强烈推荐）

无需把同一种语言拆成「XX 12 键」「XX 26 键」两个方案。只需在 `[schema]` 的 `layouts` 中列出该方案支持的全部键盘类型，用户即可在键盘上随时一键切换：

```toml
[schema]
id = "hakka"
name = "高峰客语"
script = "hans"
paradigm = "phonology"
layouts = ["12key", "qwerty", "physic"]   # 首项为默认触屏类型；包含 qwerty/physic 即支持外设物理键盘
default_layout = "hakka_12key"            # （可选）默认布局 ID
```

> [!TIP]
> **外设物理键盘规范（`physic` 与全 26 键支持）**：
> - `layouts` 中包含 **`physic`** 或任意 26 键全键盘类型（`qwerty`、`wubi`、`bopomofo`、`english`）的方案，在连接蓝牙/磁吸键盘时自动进入桌面级外设悬浮候选窗模式；
> - 仅纯触屏多键方案（如单独声明 `["12key"]` / `["9key"]` / `["stroke"]`）不会接管外设物理键盘。
> **运行时模糊音与纠错**：无需手改方案文件，直接在 **设置 → 语音与纠错** 中勾选声母/韵尾模糊音（如 `z/zh`、`c/ch`、`s/sh`、`n/l`、`in/ing` 等）与常见手误纠错，引擎会实时编译规则生效。

---

### 四、4 套可直接复制套用的完整模板

也可以直接用浏览器打开可视化配置工坊 `tools/config-studio/index.html` → **「输入方案 (TOML)」** 填表一键生成。

#### 模板 1：音码 / 方言方案（客语、粤语、闽南语、普通话通用）

参考内置 [hakka.toml](https://github.com/hazukieq/Hkrime/blob/dev/app/src/main/assets/rime/schemas/hakka.toml) 与 [rime_ice.toml](https://github.com/hazukieq/Hkrime/blob/dev/app/src/main/assets/rime/schemas/rime_ice.toml)：

```toml
[schema]
id = "my_hakka"
name = "我的客语"
version = "2.0.0"
author = ["你的名字"]
description = "自定义客语音码方案（支持 12 键与 26 键）"
script = "hans"
paradigm = "phonology"
layouts = ["12key", "qwerty", "physic"]
default_layout = "hakka_12key"

[phonology]
## 多字母声母：按整体处理，不会拆成两个单字母（客语 th/nz/ng，普通话 zh/ch/sh）
multigraph_initials = ["th", "nz", "ng"]
## 仅作声母的单元（不会出现在韵尾）
initial_only_tokens = ["th", "nz", "ng"]
## 单字母声母
single_initials = ["b", "c", "d", "f", "g", "h", "j", "k", "l", "m", "n", "p", "q", "s", "t", "v", "z"]
## 允许零声母开头的元音
zero_vowels = ["a", "e", "i", "o", "u"]
## 所有元音字母
vowels = ["a", "e", "i", "o", "u"]
## 可独立成音节的鼻音（没有就写 []）
syllabic_consonants = ["m", "ng"]
## 韵尾字母（入声 -p/-t/-k、鼻尾 -m/-n/-ng 等）
codas = ["m", "n", "ng", "p", "t", "k"]
## 只能出现在词尾的后缀音（如儿化 r，没有就写 []）
suffix_only = ["r"]
delimiter = "'"
abbrev_mode = "initial"              # "initial" 开启声母简拼，"none" 关闭
abbrev_include_zero_vowels = false   # 零声母是否参与单字母简拼
ignore_unused_alpha = true
## display_map = { "v" = "ü" }        # （可选）展示映射，如普通话把 v 显示为 ü

[lexicon]
sources = [
  { file = "my_hakka_chars.tsv", tier = "core", mix = 0.50 },
  { file = "my_hakka_words.tsv", tier = "dialect", mix = 0.32 },
  { file = "my_hakka_general.tsv", tier = "ext", mix = 0.18 },
]
user_dict = true
sentence = true
max_homophones = 24
grammar_models = ["zh-hans.klm", "hakka.klm"]
neural_lang_id = 1                   # 0 = 普通话/通用槽位，1 = 客语/方言槽位
```

---

#### 模板 2：双拼方案（以小鹤双拼为例）

无需写推导正则，用 `[double_pinyin]` 声明映射表，并通过 `base_phonology = "rime_ice"` 直接复用雾凇词库与语言模型：

```toml
[schema]
id = "double_pinyin_flypy"
name = "小鹤双拼"
version = "2.0.0"
description = "原生声明式小鹤双拼方案"
script = "hans"
paradigm = "double_pinyin"
layouts = ["qwerty", "physic"]

[double_pinyin]
base_phonology = "rime_ice"          # 直接继承 rime_ice 的词库与模型
zero_initial_rule = "self"           # 小鹤/自然码填 "self"，微软/搜狗填 "o"
ignore_unused_alpha = true

[double_pinyin.initials]
"zh" = "v"
"ch" = "i"
"sh" = "u"

[double_pinyin.finals]
"iu" = "q"
"ei" = "w"
"e" = "e"
"uan" = "r"
"ue" = "t"
"ve" = "t"
"un" = "y"
"u" = "u"
"i" = "i"
"uo" = "o"
"o" = "o"
"ie" = "p"
"a" = "a"
"ong" = "s"
"iong" = "s"
"ai" = "d"
"en" = "f"
"eng" = "g"
"ang" = "h"
"an" = "j"
"ing" = "k"
"uai" = "k"
"iang" = "l"
"uang" = "l"
"ou" = "z"
"ia" = "x"
"ua" = "x"
"ao" = "c"
"ui" = "v"
"v" = "v"
"in" = "b"
"iao" = "n"
"ian" = "m"

[lexicon]
sources = [
  { file = "cn_dicts/chars.tsv", tier = "core", mix = 0.52 },
  { file = "cn_dicts/words.tsv", tier = "ext", mix = 0.48 },
]
user_dict = true
sentence = true
max_homophones = 10
grammar_models = ["zh-hans.klm"]
```

---

#### 模板 3：形码 / 五笔 / 笔画方案

改用 `[table]` 区块声明字母表、最大码长、自动上屏与补全提示（可在 App 方案详情页实时微调）：

```toml
[schema]
id = "my_wubi"
name = "我的五笔"
version = "2.0.0"
description = "原生声明式形码方案"
script = "hans"
paradigm = "table"
layouts = ["wubi", "physic"]         # 笔画方案填 ["stroke"]，并可加 default_layout = "stroke_9key"

[table]
alphabet = "abcdefghijklmnopqrstuvwxy"   # 笔画方案填 "hspnz"
max_code_length = 4                      # 0 表示不限码长
auto_select = true                       # 满码唯一或顶功时是否自动上屏
completion = true                        # 是否开启编码补全提示
ignore_unused_alpha = true
## 笔画方案可加上展示映射：
## display_map = { "h" = "⼀", "s" = "⼁", "p" = "⼃", "n" = "⼂", "z" = "⼄" }

[lexicon]
sources = [{ file = "my_wubi.tsv", tier = "core" }]
user_dict = true
sentence = false
max_homophones = 16
```

---

#### 模板 4：极简纯文本词典（`dicts/my_hakka.tsv`）

没有任何 YAML 文件头，直接写词条即可（UTF-8 编码，`#` 开头为注释）：

```text
## 格式：词条<Tab>读音/编码[<Tab>权重]
你	ngi	1000
好	ho	1000
你好	ngi ho	1200
客家话	hak ga fa	900
```

---

### 五、把新方案放进输入法并启用（4 步搞定）

1. 把写好的 `my_hakka.toml` 放进 `/sdcard/hkrime/schemas/`，把配套 `.tsv` 词典放进 `/sdcard/hkrime/dicts/`。
2. 打开 **hkrime 设置 → 输入方案**（或在键盘快捷面板点「管理方案」）。
3. 勾选你刚放进去的新方案并保存（App 会自动执行 TOML 规范预检并触发引擎编译 `build/*.hkdict`）。
4. 在键盘或快捷面板切换到你的新方案即可开始打字！

---

### 六、新手常见踩坑与排查

| 现象 | 常见原因 | 解决办法 |
|---|---|---|
| 勾选方案时提示「拒绝加载不合规方案」 | 缺少 `[schema]` / `[lexicon]`，或未在 `[phonology]` / `[double_pinyin]` / `[table]` 中三选一 | 对照本文模板或用 `tools/config-studio/index.html` 实时校验导出 |
| 放进去 `.schema.yaml` 看不到 | 已全面收敛至原生 `.toml` 方案，不再兼容旧版 `.schema.yaml` | 将方案改写为 `schemas/<id>.toml`，词典改为极简 `dicts/*.tsv` |
| 部署后方案列表里找不到新方案 | 文件名与 `[schema].id` 不一致，或后缀不是 `.toml` | 确认 `id = "abc"` 对应的文件名严格叫 `schemas/abc.toml` |
| 打字完全不出候选字 | `[lexicon].sources` 里的 `.tsv` 路径不对，或用了空格代替 Tab | 确认文件在 `/sdcard/hkrime/dicts/` 下，且词条与读音之间用 **Tab 键**隔开 |
| 多字母声母（如 `th`、`ng`）被拆错 | 漏写进 `[phonology].multigraph_initials` | 把所有多字母声母统一写进 `multigraph_initials = [...]` |
| 方案无法解析 | TOML 漏写英文双引号、用了中文引号或数组括号未闭合 | 确认所有字符串均用英文双引号 `""`，括号成对闭合 |

---

## 第三部分：零基础主题、配色与符号自定义指南（v6 JSON 规范）

> 本文面向**无编程基础**的用户。hkrime 采用 **Classic Apple Style** 纯 Canvas 渲染引擎与统一的 **SF Symbols 风格矢量图标**，主题与配色由 App 本地通过**强类型 JSON** 管理，彻底脱离旧版 `hakka.trime.yaml` 与 Rime 引擎；内置键盘布局则由 App Kotlin DSL 统一维护。

---

### 一、主题与面板文件在哪？改完怎么生效？

| 自定义项 | 文件路径（均在 `/sdcard/hkrime/` 下） | 生效方式 |
|---|---|---|
| 全局尺寸、默认配色与自定义配色 | `theme.json`（可选） | 切一下配色或重启输入法（**无需部署引擎**） |
| 独立单套配色文件 | `themes/<名称>.json`（可选，放进去自动识别） | 切一下配色或重启输入法 |
| 符号 / 表情 / 颜文字分类 | `symbols/<序号>_<分类名>.txt` | 重新打开符号面板即生效 |

> [!TIP]
> **零配置开箱即用**：什么文件都不建时，App 内置 **8 套配色**（`default` 苹果浅色、`dark` 苹果深色、`classic` 暖纸护眼、`sakura` 樱花浅粉、`matcha` 抹茶青绿、`classic_blue` 经典白蓝、`github` GitHub、`md3` Material 3，浅色方案在系统深色模式下均会自动派生高对比度深色色板），以及 `客语 · 十二键`（`hakka_12key`）、`26键·标准拼音`、`9键·标准拼音`、`五笔·26键`、`笔画·五笔划`、`注音·大千键位`、`英文26键`、`数字` 全部 8 套内置键盘布局。  
> **支持注释与尾随逗号**：`theme.json` 和 `themes/*.json` 均支持 `//` 单行注释、`/* */` 块注释以及末尾多余逗号，手写容错极高！

---

### 二、5 分钟上手：调整键盘高度、圆角与字号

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

### 三、零门槛做一套自己的配色方案

#### 1. 直接写标准 `#RRGGBB` 色号（再也不用转 `0xff`！）

网上任意取色器复制出来的 `#RRGGBB`（或带透明度的 `#AARRGGBB`）都可以直接填进 JSON：

| 颜色 | 写法 | 说明 |
|---|---|---|
| 纯白 | `#FFFFFF` | 浅色普通键帽 |
| Classic Apple 浅灰底板 | `#D1D5DB` | 浅色键盘底板 |
| Classic Apple 深灰底板 | `#1C1C1E` | 深色键盘底板 |
| iOS 系统蓝 | `#007AFF` / `#0A84FF` | 浅/深色回车键与首候选高亮 |

#### 2. 只需定义 10 个核心语义色，其余自动派生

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

### 四、内置键盘布局与自定义符号词库

#### 1. 内置键盘布局类型（`[schema].layouts` 匹配表）

在方案的 `schemas/*.toml` 中通过 `[schema]` 的 `layouts` 与 `default_layout` 声明键盘类型，系统会自动匹配对应的内置布局（严禁跨类型混选）：

| `layouts` 取值 | 内置布局 ID | 说明 |
|---|---|---|
| `12key` | `hakka_12key`（旧别名 `jiugong_simp`） | 12 键多键音码（左侧固定标点/音节推进侧边栏） |
| `9key` | `pinyin_9key` | 9 键 T9 多键拼音（左侧固定标点/音节推进侧边栏） |
| `qwerty` | `letter` | 26 键全键盘（全拼、双拼、通用方案默认类型） |
| `wubi` | `wubi_qwerty` | 五笔 26 键形码键盘 |
| `stroke` | `stroke_9key` | 五笔画键盘（横竖撇捺折 + 通配） |
| `bopomofo` | `bopomofo_kbd` | 注音大千键位 |
| `english` / `number` | `english` / `number` | 内置工具键盘（自动锁定英文/数字直出模式） |

> [!TIP]
> 需要自定义新键位（如 14 键方言多键或 5 行带数字行 26 键）？请阅读 [自定义键盘布局指南（Kotlin DSL）](#第四部分自定义键盘布局指南kotlin-dsl-规范)，并使用可视化配置工坊 `tools/config-studio/index.html` 拖拽构建并一键导出 Kotlin DSL。

#### 2. 自定义符号 / 表情 / 颜文字分类

在 `/sdcard/hkrime/symbols/` 目录新建 `<序号>_<分类名>.txt`（例如 `09_常用短语.txt`），每行写一个符号或短语，重新打开键盘符号面板就会自动出现新标签页；也可以在 **设置 → 符号表情** 中管理符号分类。

---

### 五、常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 改完 `theme.json` 没变化 | 放错目录或 JSON 括号未闭合 | 确认路径为 `/sdcard/hkrime/theme.json`，保存后重选配色或重启输入法 |
| 配色列表里没出现新配色 | 色号格式不对或放在 `themes/` 下但后缀不是 `.json` | 确认色号为 `#RRGGBB` / `#AARRGGBB`，文件后缀为 `.json` |
| 老版本里的 `hakka.trime.yaml` 改了无效 | v6 已彻底迁移到 JSON 主题与内置 Kotlin DSL 布局 | 请改用 `/sdcard/hkrime/theme.json` 或 `/sdcard/hkrime/themes/*.json` |

---

## 第四部分：自定义键盘布局指南（Kotlin DSL 规范）

> hkrime 的键盘布局采用**强类型 Kotlin DSL**（`KeyboardSpec`）在工程内编译声明，单遍直排渲染、零运行时解析开销；外观配色与尺寸则继续由 `/sdcard/hkrime/theme.json` 管理，两者彻底解耦。
>
> **不想手写代码？** 可直接用浏览器打开项目自带的可视化配置工坊 **[`tools/config-studio/index.html`](https://github.com/hazukieq/Hkrime/blob/dev/tools/config-studio/index.html)**，切换到 **「键盘构建 (DSL)」** 标签页，通过拖拽按键、调整权重与侧边栏参数，一键导出可直接编译的 Kotlin DSL 与注册代码。

---

### 一、快速了解：自定义键盘的 3 个核心文件

在 hkrime 中新增或定制一套键盘布局，只需要关注以下 3 处：

| 步骤 | 文件位置 | 作用 |
|---|---|---|
| **1. 定义布局 DSL** | `hkrime/app/src/main/java/com/hazukieq/hkrime/ui/keyboard/BuiltinKeyboardSpecs.kt` | 用 `keyboard(...) { ... }` 声明行、按键、权重、音素集与侧边栏，并在 `byId()` 中注册映射 |
| **2. 注册布局目录** | `hkrime/app/src/main/java/com/hazukieq/hkrime/ime/keyboard/BuiltinKeyboards.kt` | 在 `typingCatalog` 中登记 `LayoutInfo(id, name, type)`，让设置页与方案自动发现 |
| **3. 方案绑定类型** | `/sdcard/hkrime/schemas/<你的方案>.toml` | 在 `[schema]` 区块声明 `layouts` 与 `default_layout`，即可自动匹配该键盘 |

---

### 二、可视化构建工作流（推荐：配置工坊）

1. 用任意现代浏览器打开 **`hkrime/tools/config-studio/index.html`**，点击顶部 **「键盘构建 (DSL)」**。
2. 在画布上方任选一套内置模板作为起点（客语 12 键 / 9 键拼音 / 26 键拼音 / 五笔 / 五笔画 / 注音 / 英文 / 数字）。
3. **可视化编辑**：
   - 从左侧 **组件面板 (Palette)** 点击或直接拖拽按键到任意行；
   - 在手机等比画布中直接拖拽排序、跨行移动，点击任意键在右侧 **Inspector** 编辑 `label`、`weight`、`atoms`、`click`、`long`、`composing`、`hint`、`role`；
   - 非 26 键布局可在右侧 **布局属性** 中勾选 **「左侧系统保留列（`SyllableSidebarSpec`）」**，自定义起始行、结束行与宽度占比（`10% ~ 24%`）。
4. 画布下方实时输出通过规范校验的 **Kotlin DSL**，点击 **「接入注册代码」** 即可查看对应的 `byId`、`typingCatalog` 与 `schemas/*.toml` 绑定片段，支持一键复制或下载 `.kt` 文件。

---

### 三、`KeyboardSpec` Kotlin DSL 语法速查

完整 DSL 定义位于 `app/src/main/java/com/hazukieq/hkrime/ui/keyboard/KeyboardSpec.kt`。

#### 1. 顶层 `keyboard { ... }` 属性

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `id` | `String` | 必填 | 键盘唯一标识（小写字母/数字/下划线，禁止覆写 `english` / `number`） |
| `name` | `String` | 必填 | 设置页显示的中文名称 |
| `type` | `String` | 必填 | 键盘类型：内置常量 `TYPE_12KEY` / `TYPE_9KEY` / `TYPE_QWERTY` / `TYPE_WUBI` / `TYPE_STROKE` / `TYPE_BOPOMOFO` / `TYPE_PHYSIC`（显式外设物理键盘标识，仅用于方案 `layouts` 声明），或任意自定义字符串（如 `"14key"`） |
| `asciiMode` | `Int` | `0` | `0` = 中文/Rime 输入态，`1` = 英文/直出态 |
| `resetAsciiMode` | `Boolean` | `true` | 切回该键盘时是否重置 `ascii_mode` |
| `asciiKeyboard` | `String?` | `"english"` | 中英切换时对应的英文键盘 ID（`asciiMode = 1` 时设为 `null`） |
| `horizontalGap` | `Int?` | `null` | 覆盖主题的按键左右间距（dp），`null` 表示跟随 `theme.json` |
| `verticalGap` | `Int?` | `null` | 覆盖主题的按键上下间距（dp） |
| `roundCorner` | `Float?` | `null` | 覆盖主题的按键圆角（dp） |
| `syllableSidebar` | `SyllableSidebarSpec?` | `null` | 左侧系统保留列（空闲显示滚动标点，输入态自动切换为音节/首拼推进列），仅非 26 键生效 |

#### 2. 行与按键构建函数（`row(heightWeight = 1f) { ... }`）

同一行内所有按键的 `weight` 会**自动归一化为 100%**（开启 `syllableSidebar` 的行则自动按 `100% - widthPercent` 归一化），无需手算凑整数。

| 函数 | 默认 `KeyRole` | 典型用途与参数 |
|---|---|---|
| `atoms(label, atoms, long, weight, role)` | `PRIMARY` | **多键音素键（推荐）**：`atoms` 为逗号分隔的音素集合，如 `atoms("abc", "a,b,c", long = "2", weight = 17.5f)` |
| `key(click, long, composing, hint, weight, role, textSize, sendBindings)` | `PRIMARY` | 普通字符键、预设键或标点键，如 `key("q", long = "1")`、`key("t9_2", long = "2", weight = 23f)` |
| `func(click, long, composing, hint, weight, sendBindings)` | `FUNCTIONAL` | 功能键灰底帽，如 `func("BackSpace", weight = 15f)`、`func("Shift_L", weight = 13f, sendBindings = false)` |
| `accent(click, long, composing, weight)` | `ACCENT` | 主强调动作键（iOS 蓝底白字），如 `accent("Return", weight = 15f)` |
| `ghost(click, long, weight)` | `GHOST` | 透明无底色按键（仅显文字/图标，可点击） |
| `space(weight = 2f)` | `PRIMARY` | 空格键简写，等价于 `key(click = "space", weight = weight)` |
| `spacer(weight = 0.5f)` | `SPACER` | 纯横向留白占位（不绘制、不响应点击，用于 26 键第二行缩进） |

![键盘按键解剖与 5 种角色示意图](images/keyboard-key-anatomy-roles.png)

#### 3. 常用内置预设键 ID 速查

以下预设键已在 `BuiltinKeyboards.registerPresetKeys()` 中自动注册，可直接传给 `key(...)` / `func(...)` / `accent(...)`：

| 分类 | 可用 `click` / `long` / `composing` 标识 |
|---|---|
| **核心输入** | `space`、`BackSpace`、`Return`、`Shift_L`、`Escape`（重输）、`delimiter`（分词 `'`） |
| **键盘与面板切换** | `Keyboard_symbols` / `Keyboard_bqrw`（符号面板）、`Keyboard_emoji`、`Keyboard_kaomoji`、`Keyboard_number`（123 数字）、`Keyboard_en` / `Keyboard_cn` / `Keyboard_cn_en`（中英切换）、`Keyboard_default`（返回主键盘）、`Keyboard_edit`（编辑面板）、`Keyboard_clipboard`（剪贴板）、`Menu`（方案菜单）、`IME_switch`（切换输入法） |
| **光标与剪贴板** | `Left`、`Right`、`Up`、`Down`、`Home`、`End`、`select_all`、`copy`、`cut`、`paste`、`undo`、`redo` |
| **内置多键 / 笔画 / 数字** | `t9_1`..`t9_9`（T9 9 键）、`stroke_h` / `stroke_s` / `stroke_p` / `stroke_n` / `stroke_z` / `stroke_wild`（五笔画）、`num_0`..`num_9`（直出数字）、`bopo_*`（大千注音） |
| **组合宏写法** | `[]{Left}`、`(){Left}`、`{}{Left}`、`【】{Left}`（输入成对括号并自动左移光标） |

---

### 四、完整示例

#### 示例 1：自定义 14 键方言多键键盘（含左侧系统保留侧边栏）

适合想在 12 键基础上多拆出 2 个独立音素键、同时保留系统左侧「标点 / 音节推进」侧边栏的方言方案。

**第 1 步**：在 `BuiltinKeyboardSpecs.kt` 中新增属性并登记到 `byId`：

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

并在同文件底部的 `byId(canonicalId: String)` 中补充一行：

```kotlin
"hakka_14key" -> hakka14Key
```

**第 2 步**：在 `BuiltinKeyboards.kt` 的 `typingCatalog` 中新增一条元数据：

```kotlin
KeyboardLayoutResolver.LayoutInfo("hakka_14key", "客语 · 十四键", "14key"),
```

**第 3 步**：在方案文件 `/sdcard/hkrime/schemas/hakka.toml` 的 `[schema]` 区块中声明兼容类型（或设为默认布局）：

```toml
[schema]
layouts = ["14key", "12key", "qwerty", "physic"]
default_layout = "hakka_14key"
```

> [!TIP]
> **全方案自动适配多键引擎**：只要按键使用 `atoms(...)` 声明了多音素集合，hkrime 的通用多键管线（`core/multikey/`）与 `hkrime-core` 原生音节图解码器会自动按运行时 `token_atoms` 适配，无需修改任何 C++ 或多键控制器代码即可开箱获得逐段确认、侧边栏音节推进、长句加速与 DEL 逐级撤回能力！

---

#### 示例 2：带顶部独立数字行的 26 键键盘

适合喜欢 5 行全键盘、免切换输入数字的 26 键拼音或双拼用户：

```kotlin
/** 26 键 · 五行带数字行 */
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

同样在 `BuiltinKeyboardSpecs.byId` 注册 `"qwerty_numrow" -> qwertyWithNumbers`，并在 `BuiltinKeyboards.typingCatalog` 中登记 `LayoutInfo("qwerty_numrow", "26键·带数字行", KeyboardLayoutResolver.TYPE_QWERTY)`，编译安装后即可在 **设置 → 键盘布局** 中为任意 26 键方案一键切换！

---

### 五、编译与装机验证

修改 Kotlin DSL 后，在 `hkrime/` 目录下重新编译并安装即可立即生效：

```bash
cd hkrime
JAVA_HOME=$HOME/openjdk/openjdk17 ./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/trime-3.2.7-debug.apk
```

---

### 六、常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 设置页布局列表看不到新键盘 | 漏掉了 `BuiltinKeyboards.typingCatalog` 注册，或当前方案的 `[schema].layouts` 未包含该 `type` | 检查 `BuiltinKeyboards.kt` 中的 `type` 与方案 TOML 中的 `layouts` 是否完全一致（全小写） |
| 多键按键按下没出音节或报错 | 错把多键音素写进 `click`（如旧式数字 `1`..`9`）而不是 `atoms` | 多键音素键必须使用 `atoms("标签", "a,b,c")` 声明 |
| 左侧系统侧边栏把第一列按键挤变形 | 开启 `syllableSidebar` 后仍在 `row` 里手动放了左侧标点键 | 开启 `syllableSidebar` 时，`startRow..endRow` 的 `row { ... }` 里**不要**再放左侧标点键，系统会自动留出 `widthPercent` 槽位 |
| 某一行按键看起来太高或太矮 | 5 行键盘未适当调小数字行 `heightWeight` | 可通过 `row(heightWeight = 0.82f) { ... }` 微调单行相对高度 |
