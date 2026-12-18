# Hkrime 用户指南

本指南提供可直接套用的配置模板，帮助你完成加词、编写 `.toml` 方案与 `.tsv` 词典、定制 JSON 主题配色及设计 Kotlin DSL 键盘布局。

---

## 目录

1. [第一部分：基础说明](#第一部分基础说明)
2. [第二部分：方案与词典编写指南](#第二部分方案与词典编写指南)
3. [第三部分：主题、配色与符号自定义指南](#第三部分主题配色与符号自定义指南)
4. [第四部分：自定义键盘布局指南（Kotlin DSL）](#第四部分自定义键盘布局指南kotlin-dsl)

---

## 第一部分：基础说明

本指南提供可直接套用的配置模板，帮助你完成加词、编写输入方案与词典、定制主题配色及设计键盘布局。

---

### 目录

| 指南 | 内容 |
|---|---|
| [方案与词典](#第二部分方案与词典编写指南) | 添加词条、编写 `.toml` 方案（音码 / 双拼 / 形码）与 `.tsv` 词库、外设键盘配置 |
| [主题与配色](#第三部分主题配色与符号自定义指南) | 调整键盘高度、圆角与字号，制作浅色/深色配色，自定义符号分类 |
| [键盘布局](#第四部分自定义键盘布局指南kotlin-dsl) | 使用可视化配置工坊导出 Kotlin DSL、配置侧边栏与多键音素集 |

---

### 基础说明

#### 1. 数据目录结构

数据默认位于 `/sdcard/hkrime`，分为引擎数据与外观数据两类：

**引擎数据（修改后在设置中点击「部署」生效）**
- `schemas/*.toml`：输入方案（支持 `[phonology]`、`[double_pinyin]`、`[table]`）
- `dicts/*.tsv`：纯文本词典（每行 `词条<Tab>读音/编码[<Tab>词频]`）
- `dicts/custom_phrase.tsv`：自定义短语（可在 **设置 → 键盘 → 管理自定义短语** 直接编辑）
- `conv/*.tsv` / `assoc/*.tsv`：繁简转换表与 Emoji / 颜文字联想表
- `models/*.klm` / `models/hkrime_bilingual_lm.bin`：KenLM 语法模型与可选端侧双语神经精排模型
- `userdb/*.hkudb` / `userdb/neural_cache.bin`：个人词频学习库与在线缓存（换机备份此目录即可）

**外观与符号数据（切配色或重启输入法生效，无需部署）**
- `theme.json` / `themes/*.json`：尺寸、圆角、字号与 `#RRGGBB` 语义色板
- `symbols/*.txt`：符号/表情/颜文字分类词库（新增 `.txt` 自动增加标签页）

> [!TIP]
> **外设物理键盘**：连接蓝牙/磁吸键盘时，支持全部 26 键方案及声明 `physic` 的方案。按 `Ctrl + Shift + /` 可实时切换方案、神经底座、横/竖排候选窗与每页候选数（横排 `←/→` 选词、`↑/↓` 翻页；竖排 `↑/↓` 选词、`←/→` 翻页）。

#### 2. 编辑方式

- **可视化配置工坊（推荐）**：用电脑浏览器打开 `tools/config-studio/index.html`，填表实时预览并导出 `theme.json`、`KeyboardSpec` Kotlin DSL、`*.toml` 方案与 `*.tsv` 词典模板。
- **直接编辑**：用任意纯文本编辑器（UTF-8 编码）修改对应文件即可。修改前建议先复制一份备份。

#### 3. 改完文件怎么让输入法生效

| 修改内容 | 生效方式 |
|---|---|
| 方案与词典（`schemas/*.toml`、`dicts/*.tsv`） | 打开 **hkrime 设置** 点击 **「部署」**，等待提示完成 |
| 自定义短语（`dicts/custom_phrase.tsv`） | 设置页保存后自动增量部署，手动改文件则点击 **「部署」** |
| 主题与配色（`theme.json`、`themes/*.json`） | 在快捷面板重新选择配色，或重启输入法 |
| 符号分类（`symbols/*.txt`） | 重新打开键盘符号面板 |

---

### TOML 与 TSV 格式规范

1. **TOML 字符串用英文双引号 `""`，列表用英文方括号 `[]`**
   - 正确：`name = "高峰客语"`、`layouts = ["12key", "qwerty", "physic"]`
   - 错误：`name = 高峰客语` 或 `name = “高峰客语”`
2. **TSV 词典列间用 Tab 分隔，音节间用英文空格分隔**
   - 正确：`客家话	hak ga fa	900`（第三列词频可省略）
3. **`#` 开头为注释**
   - `.toml` 与 `.tsv` 均会自动忽略 `#` 后的注释内容。

---

## 第二部分：方案与词典编写指南

本指南介绍如何添加词条、编写 `schemas/<id>.toml` 输入方案与 `dicts/*.tsv` 词典。

---

### 一、文件分工

- **词典（`dicts/*.tsv`）**：纯文本词条表，每行记录 `词条<Tab>读音/编码[<Tab>词频]`。
- **方案（`schemas/*.toml`）**：声明方案信息、键盘适配、音系/双拼/码表规则及词典与语言模型。
- **自定义短语（`dicts/custom_phrase.tsv`）**：固定短语或快捷编码，匹配时优先置顶。

---

### 二、添加词条

#### 方法 A：添加常用短语 / 邮箱 / 固定句

打开 **设置 → 输入与按键 → 管理自定义短语** 直接增删改并自动生效；也可手动编辑 `/sdcard/hkrime/dicts/custom_phrase.tsv`，每行按 `文字<Tab>编码<Tab>权重` 填写：

```text
我的邮箱@example.com	yx	100
高峰客家话	gfkh	100
```

权重越大越靠前，保存后在设置中点击 **「部署」**。

#### 方法 B：向词典批量加词

打开对应 `.tsv` 词典（如 `/sdcard/hkrime/dicts/hakka_words.tsv` 或 `dicts/cn_dicts/words.tsv`），按 `词条<Tab>读音[<Tab>词频]` 追加：

```text
食朝	sit zau	500
转屋家	zon vuk ga	800
```

音节之间用英文空格分隔，词频列可省略。保存后点击 **「部署」**，引擎自动增量重建 `build/*.hkdict`。

> [!NOTE]
> 多音读法直接分行写入不同读音即可；日常手动拼出并选中的新词会自动记录到 `userdb/*.hkudb`。

---

### 三、方案结构（`schemas/<id>.toml`）

每个方案由 **3 个区块**构成：

```toml
[schema]        # 方案 ID、名称、底字简繁、范式（phonology / double_pinyin / table）与兼容键盘
[phonology]     # 核心范式区块（[phonology] / [double_pinyin] / [table] 三选一）
[lexicon]       # TSV 词典来源、用户词库、整句开关与 KenLM 语法模型
```

#### 一语言一方案与外设物理键盘

在 `[schema]` 的 `layouts` 中列出支持的全部键盘类型，即可在同一方案内自由切换：

```toml
[schema]
id = "hakka"
name = "高峰客语"
script = "hans"
paradigm = "phonology"
layouts = ["12key", "qwerty", "physic"]
default_layout = "hakka_12key"
```

- `layouts` 首项为默认触屏键盘类型。
- 包含 `physic` 或任意 26 键类型（`qwerty`、`wubi`、`bopomofo`、`english`）即支持外设物理键盘。
- 模糊音与手误纠错直接在 **设置 → 语音与纠错** 中按需勾选，无需改写方案文件。

---

### 四、方案与词典模板

也可通过可视化配置工坊 `tools/config-studio/index.html` → **「输入方案 (TOML)」** 填表生成。

#### 模板 1：音码 / 方言方案

参考 [hakka.toml](https://github.com/hazukieq/Hkrime/blob/dev/app/src/main/assets/rime/schemas/hakka.toml) 与 [rime_ice.toml](https://github.com/hazukieq/Hkrime/blob/dev/app/src/main/assets/rime/schemas/rime_ice.toml)：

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
multigraph_initials = ["th", "nz", "ng"]
initial_only_tokens = ["th", "nz", "ng"]
single_initials = ["b", "c", "d", "f", "g", "h", "j", "k", "l", "m", "n", "p", "q", "s", "t", "v", "z"]
zero_vowels = ["a", "e", "i", "o", "u"]
vowels = ["a", "e", "i", "o", "u"]
syllabic_consonants = ["m", "ng"]
codas = ["m", "n", "ng", "p", "t", "k"]
suffix_only = ["r"]
delimiter = "'"
abbrev_mode = "initial"              # "initial" 开启声母简拼，"none" 关闭
abbrev_include_zero_vowels = false
ignore_unused_alpha = true
## display_map = { "v" = "ü" }        # 可选展示映射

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
neural_lang_id = 1                   # 0 = 普通话/通用，1 = 方言/客语
```

#### 模板 2：双拼方案（以小鹤双拼为例）

通过 `base_phonology` 直接复用已有音码词库与模型：

```toml
[schema]
id = "double_pinyin_flypy"
name = "小鹤双拼"
version = "2.0.0"
description = "小鹤双拼方案"
script = "hans"
paradigm = "double_pinyin"
layouts = ["qwerty", "physic"]

[double_pinyin]
base_phonology = "rime_ice"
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

#### 模板 3：形码 / 五笔 / 笔画方案

```toml
[schema]
id = "my_wubi"
name = "我的五笔"
version = "2.0.0"
description = "形码方案"
script = "hans"
paradigm = "table"
layouts = ["wubi", "physic"]         # 笔画方案填 ["stroke"]，可加 default_layout = "stroke_9key"

[table]
alphabet = "abcdefghijklmnopqrstuvwxy"   # 笔画填 "hspnz"
max_code_length = 4                      # 0 表示不限码长
auto_select = true
completion = true
ignore_unused_alpha = true
## display_map = { "h" = "⼀", "s" = "⼁", "p" = "⼃", "n" = "⼂", "z" = "⼄" }

[lexicon]
sources = [{ file = "my_wubi.tsv", tier = "core" }]
user_dict = true
sentence = false
max_homophones = 16
```

#### 模板 4：TSV 词典文件（`dicts/my_hakka.tsv`）

```text
## 格式：词条<Tab>读音/编码[<Tab>权重]
你	ngi	1000
好	ho	1000
你好	ngi ho	1200
客家话	hak ga fa	900
```

---

### 五、启用新方案

1. 将 `<id>.toml` 放入 `/sdcard/hkrime/schemas/`，将 `.tsv` 词典放入 `/sdcard/hkrime/dicts/`。
2. 打开 **hkrime 设置 → 输入方案**（或键盘快捷面板「管理方案」）。
3. 勾选新方案并保存，等待自动校验与部署完成。
4. 在键盘或快捷面板切换到新方案即可使用。

---

### 六、常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 勾选提示「拒绝加载不合规方案」 | 缺少 `[schema]` / `[lexicon]`，或 `[phonology]` / `[double_pinyin]` / `[table]` 未三选一 | 按本文模板检查，或用 `tools/config-studio/index.html` 校验导出 |
| 方案列表找不到新方案 | 文件名与 `[schema].id` 不一致，或后缀不是 `.toml` | 确认 `id = "abc"` 对应 `schemas/abc.toml` |
| 打字无候选 | `[lexicon].sources` 路径错误，或列间用了空格而非 Tab | 核对 `dicts/` 下的路径与 Tab 分隔符 |
| 多字母声母（如 `th`、`ng`）被拆分 | 未写入 `multigraph_initials` | 在 `[phonology]` 的 `multigraph_initials = [...]` 中补全 |
| 方案解析失败 | 漏写英文双引号、误用中文引号或括号未闭合 | 确认所有字符串均使用英文 `""` 且括号成对闭合 |

---

## 第三部分：主题、配色与符号自定义指南

hkrime 使用纯 Canvas 渲染与 JSON 主题配置管理外观尺寸与色板，修改后无需部署引擎。

---

### 一、配置文件与生效方式

| 自定义项 | 路径（位于 `/sdcard/hkrime/` 下） | 生效方式 |
|---|---|---|
| 全局尺寸与配色 | `theme.json` | 重新选择配色或重启输入法 |
| 独立配色文件 | `themes/<名称>.json` | 重新选择配色或重启输入法 |
| 符号分类词库 | `symbols/<序号>_<分类名>.txt` | 重新打开符号面板 |

> [!TIP]
> 内置 **8 套配色**（`default`、`dark`、`classic`、`sakura`、`matcha`、`classic_blue`、`github`、`md3`，浅色配色开启跟随深色模式后会自动派生深色色板）及 8 套常用键盘布局，开箱即用。`theme.json` 与 `themes/*.json` 均支持 `//`、`/* */` 注释及尾随逗号。

---

### 二、调整键盘高度、圆角与字号

下图展示了各区域对应的 `metrics`（尺寸）与 `palette`（语义色）参数位置：

![键盘 UI 尺寸与语义色参数速查图](images/keyboard-ui-metrics-palette.png)

在 `/sdcard/hkrime/` 新建 `theme.json`（参考 [theme.sample.json](https://github.com/hazukieq/Hkrime/blob/dev/app/src/main/assets/app/theme.sample.json)），仅填写需要修改的字段：

```json
{
  // 键盘尺寸与圆角（单位：dp / sp）
  "metrics": {
    "heightPortrait": 250,   // 竖屏总高度（建议 220~290）
    "heightLandscape": 200,  // 横屏总高度（建议 180~230）
    "gapX": 4,               // 按键左右间距
    "gapY": 7,               // 按键上下间距
    "cornerRadius": 7,       // 按键圆角
    "keyTextSize": 24,       // 主字符字号
    "longTextSize": 18,      // 多字标签字号
    "symbolTextSize": 10     // 角落长按提示字号
  }
}
```

> [!NOTE]
> 可在 **设置 → 输入与按键 → 空格键显示方案名** 开关空格键上的方案名显示。

---

### 三、自定义配色方案

#### 1. 常用 `#RRGGBB` 色号示例

支持标准 `#RRGGBB` 与带透明度的 `#AARRGGBB`：

| 颜色 | 色号 | 用途 |
|---|---|---|
| 纯白 | `#FFFFFF` | 浅色普通键帽 |
| 浅灰底板 | `#D1D5DB` | 浅色键盘底板 |
| 深灰底板 | `#1C1C1E` | 深色键盘底板 |
| 强调蓝 | `#007AFF` / `#0A84FF` | 浅/深色回车键与首候选高亮 |

#### 2. 定义 10 个核心语义色

在 `/sdcard/hkrime/themes/ocean.json` 中写入（或在 `theme.json` 的 `schemes` 中追加）：

```json
{
  "id": "ocean",
  "name": "海洋浅蓝",
  "lightScheme": "ocean",
  "darkScheme": "dark",
  "palette": {
    "canvas": "#DCE7F5",       // 键盘底板背景色
    "bar": "#EBF2FA",          // 顶部候选栏 / 工具栏底色
    "preedit": "#FFFFFF",      // 悬浮编码条底色
    "border": "#C5D6EC",       // 分割线颜色
    "key": "#FFFFFF",          // 普通字符/音素键帽底色
    "functional": "#CFDDF0",   // 功能键底色
    "accent": "#0066CC",       // 主强调色（回车键、首位候选、选中态）
    "accentInk": "#FFFFFF",    // 强调键文字/图标色
    "ink": "#162A42",          // 主文字与图标色
    "secondaryInk": "#5C7596"  // 候选读音注释与长按提示色
  }
}
```

保存后在快捷面板 → **配色**（或 **设置 → 外观与配色**）即可切换，按键按压态、投影、高光与所有子面板颜色会自动同步派生。

---

### 四、内置键盘类型与符号分类

#### 1. 内置键盘布局类型（`[schema].layouts`）

| `layouts` 取值 | 内置布局 ID | 说明 |
|---|---|---|
| `12key` | `hakka_12key` | 12 键多键音码（左侧固定标点/音节推进列） |
| `9key` | `pinyin_9key` | 9 键多键拼音（左侧固定标点/音节推进列） |
| `qwerty` | `letter` | 26 键全键盘（全拼、双拼默认） |
| `wubi` | `wubi_qwerty` | 五笔 26 键形码键盘 |
| `stroke` | `stroke_9key` | 五笔画键盘 |
| `bopomofo` | `bopomofo_kbd` | 注音大千键位 |
| `english` / `number` | `english` / `number` | 英文 / 数字工具键盘 |

> [!TIP]
> 如需自定义新键位（如 14 键方言多键或 5 行带数字行 26 键），请查看 [键盘布局指南](#第四部分自定义键盘布局指南kotlin-dsl)，或直接使用 `tools/config-studio/index.html` 可视化拖拽生成。

#### 2. 自定义符号分类

在 `/sdcard/hkrime/symbols/` 下新建 `<序号>_<分类名>.txt`（如 `10_常用短语.txt`），每行一个符号或短语，重新打开符号面板即自动加载；也可在 **设置 → 符号表情** 中管理。

---

### 五、常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 改完 `theme.json` 未生效 | 路径不对或 JSON 括号未闭合 | 确认路径为 `/sdcard/hkrime/theme.json`，保存后重选配色或重启输入法 |
| 配色列表未出现新配色 | 色号格式有误或后缀不是 `.json` | 确认色号为 `#RRGGBB` / `#AARRGGBB`，文件位于 `themes/*.json` |

---

## 第四部分：自定义键盘布局指南（Kotlin DSL）

hkrime 的键盘布局采用强类型 Kotlin DSL（`KeyboardSpec`）声明，外观配色与尺寸由 `/sdcard/hkrime/theme.json` 独立控制。

> [!TIP]
> 可用浏览器直接打开项目自带的可视化配置工坊 **[`tools/config-studio/index.html`](https://github.com/hazukieq/Hkrime/blob/dev/tools/config-studio/index.html)**，切换到 **「键盘构建 (DSL)」** 拖拽编辑按键并一键导出 Kotlin DSL 与注册代码。

---

### 一、涉及的 3 个位置

| 步骤 | 文件路径 | 作用 |
|---|---|---|
| **1. 定义布局 DSL** | `hkrime/app/src/main/java/com/hazukieq/hkrime/ui/keyboard/BuiltinKeyboardSpecs.kt` | 用 `keyboard(...) { ... }` 声明行、按键、权重、音素集与侧边栏，并在 `byId()` 中注册 |
| **2. 注册布局目录** | `hkrime/app/src/main/java/com/hazukieq/hkrime/ime/keyboard/BuiltinKeyboards.kt` | 在 `typingCatalog` 中登记 `LayoutInfo(id, name, type)` |
| **3. 方案绑定类型** | `/sdcard/hkrime/schemas/<方案>.toml` | 在 `[schema]` 中声明 `layouts` 与 `default_layout` |

---

### 二、可视化构建流程（推荐）

1. 打开 `hkrime/tools/config-studio/index.html`，切到 **「键盘构建 (DSL)」**。
2. 选择任意内置模板作为起点，从左侧组件面板拖拽或点击添加按键。
3. 点击画布按键在右侧 **Inspector** 编辑 `label`、`weight`、`atoms`、`click`、`long`、`composing`、`hint`、`role`；非 26 键可勾选 **「左侧系统保留列（`SyllableSidebarSpec`）」** 并设置起止行与宽度占比（`10% ~ 24%`）。
4. 在下方复制或下载生成的 **KeyboardSpec DSL** 与 **接入注册代码**。

---

### 三、`KeyboardSpec` 语法速查

完整定义见 `app/src/main/java/com/hazukieq/hkrime/ui/keyboard/KeyboardSpec.kt`。

#### 1. 顶层 `keyboard { ... }` 属性

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `id` | `String` | 必填 | 键盘唯一标识（小写字母/数字/下划线，不可覆盖 `english` / `number`） |
| `name` | `String` | 必填 | 设置页显示名称 |
| `type` | `String` | 必填 | `TYPE_12KEY` / `TYPE_9KEY` / `TYPE_QWERTY` / `TYPE_WUBI` / `TYPE_STROKE` / `TYPE_BOPOMOFO`，或自定义字符串（如 `"14key"`） |
| `asciiMode` | `Int` | `0` | `0` = 中文/方案输入态，`1` = 英文直出态 |
| `resetAsciiMode` | `Boolean` | `true` | 切回该键盘时是否重置 `ascii_mode` |
| `asciiKeyboard` | `String?` | `"english"` | 中英切换对应的英文键盘 ID（`asciiMode = 1` 时为 `null`） |
| `horizontalGap` | `Int?` | `null` | 覆盖主题左右间距（dp），`null` 跟随 `theme.json` |
| `verticalGap` | `Int?` | `null` | 覆盖主题上下间距（dp） |
| `roundCorner` | `Float?` | `null` | 覆盖主题圆角（dp） |
| `syllableSidebar` | `SyllableSidebarSpec?` | `null` | 左侧系统保留列（空闲显示标点，输入态切换为音节推进列），仅非 26 键生效 |

#### 2. 行与按键构建函数（`row(heightWeight = 1f) { ... }`）

同一行内按键的 `weight` 会自动归一化为 100%（开启 `syllableSidebar` 的行按 `100% - widthPercent` 归一化）。

| 函数 | 默认 `KeyRole` | 用途与参数 |
|---|---|---|
| `atoms(label, atoms, long, weight, role)` | `PRIMARY` | 多键音素键：`atoms` 为逗号分隔音素集，如 `atoms("abc", "a,b,c", long = "2", weight = 17.5f)` |
| `key(click, long, composing, hint, weight, role, textSize, sendBindings)` | `PRIMARY` | 普通字符键、预设键或标点键，如 `key("q", long = "1")` |
| `func(click, long, composing, hint, weight, sendBindings)` | `FUNCTIONAL` | 功能键灰底帽，如 `func("BackSpace", weight = 15f)` |
| `accent(click, long, composing, weight)` | `ACCENT` | 主强调动作键，如 `accent("Return", weight = 15f)` |
| `ghost(click, long, weight)` | `GHOST` | 无底色透明按键（仅显文字/图标，可点击） |
| `space(weight = 2f)` | `PRIMARY` | 空格键简写 |
| `spacer(weight = 0.5f)` | `SPACER` | 纯横向留白占位（不绘制、不响应点击） |

![键盘按键解剖与 5 种角色示意图](images/keyboard-key-anatomy-roles.png)

#### 3. 常用内置预设键 ID

| 分类 | 可用标识 |
|---|---|
| **核心输入** | `space`、`BackSpace`、`Return`、`Shift_L`、`Escape`、`delimiter`（分词 `'`） |
| **键盘与面板** | `Keyboard_symbols`、`Keyboard_emoji`、`Keyboard_kaomoji`、`Keyboard_number`、`Keyboard_en`、`Keyboard_cn`、`Keyboard_default`、`Keyboard_edit`、`Keyboard_clipboard`、`Menu`、`IME_switch` |
| **光标与编辑** | `Left`、`Right`、`Up`、`Down`、`Home`、`End`、`select_all`、`copy`、`cut`、`paste`、`undo`、`redo` |
| **多键 / 笔画 / 数字** | `t9_1`..`t9_9`、`stroke_h` / `stroke_s` / `stroke_p` / `stroke_n` / `stroke_z` / `stroke_wild`、`num_0`..`num_9`、`bopo_*` |
| **成对符号宏** | `[]{Left}`、`(){Left}`、`{}{Left}`、`【】{Left}` |

---

### 四、完整示例

#### 示例 1：自定义 14 键方言多键键盘

**第 1 步**：在 `BuiltinKeyboardSpecs.kt` 中定义并登记到 `byId`：

```kotlin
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

在 `byId(canonicalId: String)` 中补充 `"hakka_14key" -> hakka14Key`。

**第 2 步**：在 `BuiltinKeyboards.kt` 的 `typingCatalog` 中登记：

```kotlin
KeyboardLayoutResolver.LayoutInfo("hakka_14key", "客语 · 十四键", "14key"),
```

**第 3 步**：在 `/sdcard/hkrime/schemas/hakka.toml` 的 `[schema]` 中绑定类型：

```toml
[schema]
layouts = ["14key", "12key", "qwerty", "physic"]
default_layout = "hakka_14key"
```

> [!TIP]
> 凡是通过 `atoms(...)` 声明多音素集合的布局，通用多键管线与核心解码器会自动按运行时 `token_atoms` 适配逐段确认、侧边栏推进与 DEL 逐级撤回，无需修改解码代码。

#### 示例 2：带独立数字行的 26 键键盘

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

同样在 `BuiltinKeyboardSpecs.byId` 与 `BuiltinKeyboards.typingCatalog` 注册即可。

---

### 五、编译与装机

```bash
cd hkrime
JAVA_HOME=$HOME/openjdk/openjdk17 ./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/trime-3.2.7-debug.apk
```

---

### 六、常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 设置页看不到新键盘 | 未登记到 `typingCatalog`，或方案 `[schema].layouts` 未包含该 `type` | 确认 `BuiltinKeyboards.kt` 的 `type` 与方案 TOML `layouts` 一致（全小写） |
| 多键按下不出音节 | 未用 `atoms` 声明音素集 | 多键音素键必须使用 `atoms("标签", "a,b,c")` |
| 侧边栏挤压第一列按键 | 开启 `syllableSidebar` 后仍在 `row` 里放了左侧标点键 | `startRow..endRow` 内不要手写左侧标点键，系统会自动预留槽位 |
| 数字行过高 | 未调整单行高度权重 | 使用 `row(heightWeight = 0.82f) { ... }` 微调 |
