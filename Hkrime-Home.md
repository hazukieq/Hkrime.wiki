# Hkrime 用户指南

本指南提供可直接套用的配置模板，帮助你完成加词、编写 `.toml` 方案与 `.tsv` 词典、定制 JSON 主题配色及设计 Kotlin DSL 键盘布局。

---

## 目录

1. [第一部分：基础说明](#第一部分基础说明)
2. [第二部分：方案与词典编写指南](#第二部分方案与词典编写指南)
3. [第三部分：主题、配色与符号自定义指南](#第三部分主题配色与符号自定义指南)
4. [第四部分：自定义键盘布局指南（Kotlin DSL）](#第四部分自定义键盘布局指南kotlin-dsl)
5. [第五部分：桌面端与跨设备同步指南](#第五部分桌面端与跨设备同步指南)

---

## 第一部分：基础说明

本指南提供可直接套用的配置模板，帮助你完成加词、编写输入方案与词典、定制主题配色及设计键盘布局。

---

### 目录

| 指南 | 内容 |
|---|---|
| [方案与词典](#第二部分方案与词典编写指南) | 添加词条、编写 `.toml` 方案与 `.tsv` 词库、词典分层权重、模型加载与完整参数一览表 |
| [主题与配色](#第三部分主题配色与符号自定义指南) | 调整键盘高度、圆角与字号，制作浅色/深色配色，自定义符号分类 |
| [键盘布局](#第四部分自定义键盘布局指南kotlin-dsl) | 使用可视化配置工坊导出 Kotlin DSL、配置侧边栏与多键音素集 |
| [桌面端与跨设备同步](#第五部分桌面端与跨设备同步指南) | Linux / Windows 桌面端快捷键、托盘切换、公开模型源、自定义目录与三端无损同步 |

---

### 基础说明

#### 1. 数据目录结构

数据默认位于 `/sdcard/hkrime`（Linux 桌面为 `~/.config/ibus/hkrime`，Windows 桌面为 `%APPDATA%\hkrime`，桌面端均支持在设置中更换目录），分为引擎数据与外观数据两类：

**引擎数据（修改后在设置中点击「部署」生效）**
- `schemas/*.toml`：输入方案（支持 `[phonology]`、`[double_pinyin]`、`[table]`）
- `dicts/*.tsv`：纯文本词典（每行 `词条<Tab>读音/编码[<Tab>词频]`）
- `dicts/custom_phrase.tsv`：自定义短语（可在 **设置 → 转换与联想 → 管理自定义短语** 直接编辑）
- `conv/*.tsv` / `assoc/*.tsv`：繁简转换表与 Emoji / 颜文字联想表
- `models/*.klm` / `models/zh-hans_tlm.bin` / `models/hkhw.bin`：公开 KenLM 语法模型、端侧轻量 Transformer 精排模型与手写识别模型（统一由 [hazukieq/hkrime-model](https://github.com/hazukieq/hkrime-model) 分发）
- `userdb/*.hkudb` / `userdb/neural_cache.bin`：个人词频学习库与在线缓存（支持 Android / Linux / Windows 跨设备目录无损同步）

**外观与符号数据（切配色或重启输入法生效，无需部署）**
- `theme.json` / `themes/*.json`：尺寸、圆角、字号与 `#RRGGBB` 语义色板
- `symbols/*.txt`：符号/表情/颜文字分类词库（新增 `.txt` 自动增加标签页）

> [!TIP]
> **外设物理键盘与桌面端**：连接蓝牙/磁吸键盘或使用 Linux `hkrime-ibus` / Windows `hkrime-win` 时，支持全部 26 键方案及声明 `physic` 的方案。按快捷键（Android/Windows `Ctrl + Shift + /`，Linux `Ctrl + Alt + /` 或 `F4`）可实时切换方案、横/竖排候选窗与每页候选数（横排 `←/→` 选词、`↑/↓` 与 `-`/`=`、`[`/`]` 翻页；竖排 `↑/↓` 选词、`←/→` 与 `-`/`=`、`[`/`]` 翻页）；非组字态下中文模式按 `/`、`\`、`[`、`]`、`~` 会弹出歧义中文标点候选菜单，未在方案中使用的字母（如客语 `w/y/x`）会原样进入预编辑并支持 `Enter` 直接上屏。桌面端按日日志位于 `~/.config/ibus/hkrime/logs/ibus-YYYYMMDD.log`（Linux）或 `%APPDATA%\hkrime\logs\`（Windows）。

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

本指南介绍如何添加词条、编写 `schemas/<id>.toml` 输入方案与 `dicts/*.tsv` 词典，以及词典分层权重、语言模型加载与全部支持的参数说明。

---

### 一、文件分工

- **词典（`dicts/*.tsv`）**：纯文本词条表，每行记录 `词条<Tab>读音/编码[<Tab>词频]`。
- **方案（`schemas/*.toml`）**：声明方案元数据、键盘适配、音系/双拼/码表规则及词典与语言模型。
- **自定义短语（`dicts/custom_phrase.tsv`）**：固定短语或快捷编码，匹配时优先置顶。
- **语言模型（`models/*.klm`、`models/zh-hans_tlm.bin`、`models/hkhw.bin`）**：可选的 KenLM 统计语法模型、端侧轻量神经精排模型与手写识别模型（公开模型统一由 [hazukieq/hkrime-model](https://github.com/hazukieq/hkrime-model) 分发）。

---

### 二、添加词条

#### 方法 A：添加常用短语 / 邮箱 / 固定句

打开 **设置 → 转换与联想 → 管理自定义短语** 直接增删改并自动生效；也可手动编辑 `/sdcard/hkrime/dicts/custom_phrase.tsv`（Linux 桌面为 `~/.config/ibus/hkrime/dicts/custom_phrase.tsv`，Windows 桌面为 `%APPDATA%\hkrime\dicts\custom_phrase.tsv`），每行按 `文字<Tab>编码<Tab>权重` 填写：

```text
我的邮箱@example.com	yx	100
高峰客家话	gfkh	100
```

权重越大越靠前，手动保存后点击 **「部署」** 生效。

#### 方法 B：向词典批量加词

打开对应 `.tsv` 词典（如 `dicts/hakka_words.tsv` 或 `dicts/cn_dicts/words.tsv`），按 `词条<Tab>读音[<Tab>词频]` 追加：

```text
食朝	sit zau	500
转屋家	zon vuk ga	800
```

音节之间用英文空格分隔，词频列可省略。保存后点击 **「部署」**，引擎自动增量重建 `build/*.hkdict`。

> [!NOTE]
> 多音读法直接分行写入不同读音即可；日常手动拼出并选中的新词会自动记录到 `userdb/<id>.hkudb`。

---

### 三、方案结构与键盘适配

每个方案文件（`schemas/<id>.toml`）由 **3 个区块**构成：

```toml
[schema]        # 方案 ID、名称、底字简繁、范式（phonology / double_pinyin / table）与适配键盘
[phonology]     # 核心范式区块（[phonology] / [double_pinyin] / [table] 三选一）
[lexicon]       # TSV 词典来源、用户词库、整句开关与模型配置
```

#### 一语言一方案与物理键盘适配

在 `[schema]` 的 `layouts` 中列出方案支持的键盘类型，即可在同一方案内无缝切换：

```toml
[schema]
id = "hakka"
name = "高峰客语"
script = "hans"
paradigm = "phonology"
layouts = ["12key", "qwerty", "physic"]
# default_layout = "my_custom_12key"  # 可选：仅当同一 type 下有多个布局实现时填写
```

- **移动端触屏**：`layouts` 填键盘类型名（支持内置类型 `12key`、`9key`、`qwerty`、`wubi`、`stroke`、`bopomofo`、`english`，也支持任意自定义键盘布局在 `BuiltinKeyboards.typingCatalog` 中注册的自定义 `type`，如 `14key`）。首项即默认触屏布局，**通常无需填写 `default_layout`**；仅当同一 `type` 下注册了多个具体布局 ID 需要消除歧义时，才可选填 `default_layout` 指定默认布局 ID。
- **外设与桌面端（Linux IBus / Windows TSF）**：
  - 包含 `physic`、`qwerty`、`wubi`、`bopomofo`、`english` 任一项时，直接支持物理键盘；
  - 仅声明非 26 键（如 `9key`、`12key`、`number`）的音码方案，在桌面端会被强制禁用；
  - 仅声明非 26 键但属于 `table` 码表且键位为可打印 ASCII 字符（如笔画 `hspnz`）的方案，在桌面端标注为「勉强可用」并允许通过物理键映射输入。
- 模糊音与手误纠错直接在 **设置 → 语音与纠错** 中按需勾选，无需改写方案文件。

---

### 四、`[lexicon].sources` 词典分层与权重配比

`[lexicon].sources` 支持两种写法，可自由混用：

```toml
[lexicon]
sources = [
  "my_base.tsv",                                              # 简写：等价于 tier = "core"，使用默认 mix
  { file = "hakka_chars.tsv", tier = "core", mix = 0.50 },    # 完整对象：显式指定分层与混合权重
  { file = "hakka_words.tsv", tier = "dialect", mix = 0.32 },
  { file = "cn_dicts/words.tsv", tier = "ext", mix = 0.18 },
]
```

#### 1. 路径查找规则

- `file` 为相对于 `dicts/` 目录的路径（支持子目录，如 `cn_dicts/words.tsv`）。
- 引擎按 **用户目录优先、共享目录兜底** 的顺序查找（Android 为 `/sdcard/hkrime/dicts/`，Linux 桌面为 `~/.config/ibus/hkrime/dicts/`，Windows 桌面为 `%APPDATA%\hkrime\dicts\`）。
- 找不到的词典文件会记录告警并跳过，不会导致整套部署中断；若所有来源均为空，则部署失败。

#### 2. 三类分层（`tier`）与默认值

| `tier` 取值 | 适用词库 | 省略词频列时的默认词频 | 未指定 `mix` 时的默认权重 |
|---|---|---|---|
| `"core"` | 核心单字表、基础常用词表（默认） | `10` | `0.55` |
| `"dialect"` | 方言专有词、领域核心词表 | `10` | `0.30` |
| `"ext"` | 通用大词库、补充扩展词表 | `2` | `0.15` |

#### 3. 多源概率融合原理（Linear Opinion Pool）

不同来源词典的词频量级往往相差很大（例如通用词库词频动辄百万，自建方言词表只有几百）。为避免大词库直接淹没小词库，编译 `.hkdict` 时执行两步归一化：

1. **单文件内部平滑归一化**：对每个词典文件 `s` 独立计算词条概率
   `P_s(词, 读音) = (词频 + 0.5) / (该文件总词频 + 0.5 × 该文件词条数)`。
2. **跨文件按 `mix` 加权融合**：将所有非空来源的 `mix` 按总和归一化为权重 `w_s`（因此 `mix` 只需填写相对比例，不强制总和严格等于 `1.0`），最终概率为 `P = Σ w_s × P_s`。
   - 同一词条 + 读音同时出现在多个词典文件时，概率以 `LogSumExp` 叠加，越被多库共同收录越靠前；
   - 同一词典文件内的重复行保留较高概率的一条。

> [!TIP]
> 调优建议：单字基础表通常放 `core`（`mix` 约 `0.45~0.55`），方言/专有词放 `dialect`（约 `0.30~0.35`），通用百科大词库放 `ext`（约 `0.15~0.25`）。

#### 4. 音系过滤与指纹增量编译

- **音节合法性校验**：音码方案编译 `.hkdict` 时，会依据 `[phonology]` 的声母、韵母、韵尾与成音节辅音规则校验每一条词的读音，不符合方案音系的词条自动过滤。
- **零拷贝增量重建**：引擎对「音系配置 + `sources` 列表（含 `tier`/`mix`）+ 各 `.tsv` 文件内容」计算 64 位指纹并写入 `build/<id>.hkdict`。下次部署若指纹未变则直接 `mmap` 复用，改动任意词典或 `mix` 配比后自动增量重建。

---

### 五、语言模型与端侧神经精排加载

整句解码支持 **KenLM 统计语法模型** 与 **端侧 INT8 GRU 神经精排模型** 两层协同，均存放于数据目录下的 `models/`：

- **Android**：`/sdcard/hkrime/models/`
- **Linux 桌面（IBus）**：`~/.config/ibus/hkrime/models/`
- **Windows 桌面（TSF）**：`%APPDATA%\hkrime\models\`

#### 1. KenLM 统计语法模型（`grammar_models`）

在 `[lexicon]` 中通过 `grammar_models` 声明 `.klm` 文件名列表：

```toml
[lexicon]
grammar_models = ["zh-hans.klm", "hakka.klm"]
```

- **顺序含义**：最多同时挂载 2 个模型——**第 1 个为基础通用模型（base）**，**第 2 个为方言/领域模型（domain）**。单语方案只写 1 个即可（如 `["zh-hans.klm"]`）。
- **按需加载与自动降级**：模型使用 `LAZY mmap` 按需映射，启动快、内存占用低；若 `models/` 下未安装对应 `.klm` 文件，引擎自动跳过并降级为纯词典 + 用户词库解码，不影响正常打字。
- **双拼继承**：`[double_pinyin]` 方案若未单独设置 `grammar_models` 或 `neural_lang_id`，会自动继承 `base_phonology` 所指向音码方案的对应配置。
- **运行时开关**：可在设置中随时关闭「整句语法模型」，或对双模型方言方案开启「使用普通话底座」（临时停用第 2 个领域模型）。

#### 2. 端侧神经精排模型（`neural_model`）

- **声明式按需加载**：在 `[lexicon]` 中通过 `neural_model = "zh-hans_tlm.bin"` 指定 `models/` 下的端侧精排模型文件名（公开模型来自 [hazukieq/hkrime-model](https://github.com/hazukieq/hkrime-model)）；文件不存在时零开销自动降级。
- **多语言分桶（`neural_lang_id`）**：在 `[lexicon]` 中用 `neural_lang_id` 区分不同语言/方言的学习分桶：
  - `0`（默认）：普通话 / 通用中文；
  - `1`：方言 / 客语；
  - 支持 `0~255` 整数，为自定义方言方案隔离独立的神经学习记忆。
- **在线自适应与隐私隔离**：个人在线偏移权重与上下文纠错缓存持久化在 `userdb/neural_cache.bin`。仅当方案开启整句（`sentence = true`）且允许神经精排时启用；切换至隐私/无痕模式时暂停读取与写入，不留痕迹。

---

### 六、hkrime 方案规范全部参数一览表

以下表格覆盖引擎与前端解析的全部 TOML 参数（未列出的自定义键会被忽略）。

#### 1. `[schema]` 基础元数据与键盘适配

| 参数 | 类型与默认值 | 说明 |
|---|---|---|
| `id` | `string`（**必填**） | 方案唯一标识，须与文件名 `schemas/<id>.toml` 一致 |
| `name` | `string`（默认 `id`） | 方案显示名称 |
| `version` | `string`（默认 `"1.0"`） | 方案版本号，展示在方案列表与详情页 |
| `author` | `string[]`（可选） | 作者列表，展示在方案详情页 |
| `description` | `string`（可选） | 方案简介，展示在方案详情页 |
| `script` | `"hans"` / `"hant"`（默认 `"hans"`） | 词库底字简繁标识 |
| `paradigm` | `"phonology"` / `"double_pinyin"` / `"table"`（默认 `"phonology"`） | 解码范式：音码、双拼或形码码表 |
| `layouts` | `string[]`（可选） | 兼容键盘类型列表，首项为默认触屏布局；内置类型含 `12key`、`9key`、`qwerty`、`wubi`、`stroke`、`bopomofo`、`english`、`physic`，**也支持填入任意自定义键盘布局注册的 `type`**（如 `"14key"`） |
| `default_layout` | `string`（可选，通常省略） | 仅在**同一 `type` 下存在多个具体布局实现**时用于指定默认布局 ID（例如自定义了多个 `12key` 布局时填具体 ID）；单一布局直接靠 `layouts` 首项自动匹配即可 |

#### 2. `[phonology]` 音码音系规则

仅当 `paradigm = "phonology"` 时配置，引擎会自动据此推导可输入字母表、切分音节并校验词典。

| 参数 | 类型与默认值 | 说明 |
|---|---|---|
| `multigraph_initials` | `string[]`（默认 `[]`） | 多字母组合声母（如 `["zh", "ch", "sh"]` 或 `["th", "nz", "ng"]`），切分与侧边栏保持整体不拆分 |
| `initial_only_tokens` | `string[]`（默认 `[]`） | 仅可作声母、不可单独成音节的组合单元（多键面板与简拼判定使用） |
| `single_initials` | `string[]`（默认 `[]`） | 单字母声母列表 |
| `zero_vowels` | `string[]`（默认 `[]`） | 允许零声母开头的元音字母列表（如 `["a", "e", "o"]`） |
| `vowels` | `string[]`（默认 `[]`） | 韵母/元音组成字母全集（用于校验词典音节合法性） |
| `syllabic_consonants` | `string[]`（默认 `[]`） | 可独立成音节的辅音（如客语 `["m", "ng"]`） |
| `codas` | `string[]`（默认 `[]`） | 合法韵尾列表（如 `["n", "ng"]` 或客语 `["m", "n", "ng", "p", "t", "k"]`） |
| `suffix_only` | `string[]`（默认 `[]`） | 仅允许出现在末尾的后缀音节（如儿化 `["r"]`），不参与首/中段简拼 |
| `delimiter` | `string`（默认 `"'"`） | 手动音节分隔符（取首字符） |
| `abbrev_mode` | `"initial"` / `"none"`（默认 `"initial"`） | 简拼模式：`"initial"` 开启声母简拼，`"none"` 仅允许全拼 |
| `abbrev_include_zero_vowels` | `bool`（引擎默认 `true`，建议显式填写） | 是否允许零声母元音单字母作为简拼（普通话通常 `true`，客语通常 `false`） |
| `ignore_unused_alpha` | `bool`（默认 `true`） | 编码中按键若不在音系字母表内（如客语里的 `w/x/y`），是否吸收忽略而非中断上屏 |
| `display_map` | 键值表（`"字母" = "显示串"`） | 预编辑与左栏音节展示映射（如普通话 `{ "v" = "ü" }`） |
| `tones` | `string[]`（默认 `[]`） | 可选原生声调标识列表（如 `["1", "2", "3", "4"]`）；非空即启用 `.hkdict v4` 标调存储、声调展示与 26 键引导筛调 |
| `tone_optional` | `bool`（默认 `true`） | 不敲声调时是否全声调召回（仍展示带调拼音）；设为 `false` 则强制输入声调 |
| `tone_default_trigger` | `string`（默认 `";"`） | 26 键引导筛调默认触发键（三端支持按方案覆盖为 `;` / `Tab` / `\` / `/`；连按两次直接输出原符号） |
| `tone_mark_mode` | `"diacritic"` / `"suffix"` / `"off"`（默认 `"suffix"`） | 声调展示样式：`"diacritic"` 元音变音符（`ā á ǎ à`，入声标前元音如 `āp`）、`"suffix"` 数字上标（`¹ ² ³ ⁴`）、`"off"` 关闭 |
| `tone_vowel_priority` | `string[]`（默认 `["a","o","e","i","u","v"]`） | `diacritic` 模式下元音标调优先级 |
| `tone_iu_ui_mark_last` | `bool`（默认 `true`） | `iu` / `ui` 复韵母是否按拼音规范标在后一个元音上 |
| `tone_syllabic_mark` | `"first"` / `"last"`（默认 `"first"`） | 成音节辅音（如 `mh` / `nh` / `ngh`）的标调位置 |
| `tone_diacritics` | 键值表（`"调号" = "组合符"`） | `diacritic` 模式各声调对应的 Unicode 组合变音符（如 `"1" = "\u0304"`、`"2" = "\u0301"`、`"3" = "\u030C"`、`"4" = "\u0300"`） |
| `tone_display` | 键值表（`"调号" = "上标串"`） | `suffix` 模式各声调的显示字符（如 `"1" = "¹"`、`"2" = "²"`、`"3" = "³"`、`"4" = "⁴"`） |

> **声调方案与三端交互约定**：
> - **一库两用**：`.tsv` 词典只需在读音末尾附带调号（如 `你\tni3\t50000`），词组词典可保持无调；引擎解码时精确带调词永远优先于无调回退词，不污染原有统计与用户学习权重。
> - **26 键引导筛调与多键展示**：26 键 / 物理键盘支持「音节 + 引导键 + 调号」（如 `nihau;3`）精准筛调；12 键 / 9 键等触屏多键布局不占用引导键，直接展示带调预编辑与候选注音。
> - **分方案设置与总开关优先级**：Android、Linux、Windows 均按方案独立保存声调显示样式与引导键，且受「候选拼音提示（Comment）总开关」约束——关闭候选提示时候选栏绝对不显示拼音，预编辑栏仍按配置显示声调。

#### 3. `[double_pinyin]` 双拼规则

仅当 `paradigm = "double_pinyin"` 时配置，字母表自动设为 `a~z`（若映射表含 `;` 则自动加入 `;`）。

| 参数 | 类型与默认值 | 说明 |
|---|---|---|
| `base_phonology` | `string`（可选） | 复用指定音码方案的词典（`.hkdict`）、`grammar_models` 与 `neural_lang_id`（如 `"rime_ice"`） |
| `zero_initial_rule` | `"repeat_or_o"` / `"self"` / `"o"`（默认 `"repeat_or_o"`） | 零声母规则：`"self"` 首字母引导（小鹤/自然码）、`"o"` 固定 `o` 引导（微软/搜狗）、`"repeat_or_o"` 两者兼认 |
| `[double_pinyin.initials]` | 键值表（`"声母" = "键"`） | 多字母声母到单键的映射（如 `"zh" = "v"`、`"ch" = "i"`、`"sh" = "u"`） |
| `[double_pinyin.finals]` | 键值表（`"韵母" = "键"`） | 韵母到单键的映射（如 `"iu" = "q"`、`"ang" = "h"`、`"ing" = "k"`） |

#### 4. `[table]` 码表 / 形码规则

仅当 `paradigm = "table"` 时配置。

| 参数 | 类型与默认值 | 说明 |
|---|---|---|
| `alphabet` | `string`（**必填**） | 允许输入的编码字符集（五笔为 `"abcdefghijklmnopqrstuvwxy"`，笔画为 `"hspnz"`） |
| `max_code_length` | `int`（默认 `0`） | 最大码长；`0` 表示不限，大于 `0` 时满码再击下一键自动顶屏 |
| `auto_select` | `bool`（默认 `false`） | 满码且仅唯一匹配时是否自动上屏（顶功） |
| `completion` | `bool`（默认 `true`） | 是否显示更长编码的补全候选 |
| `ignore_unused_alpha` | `bool`（默认 `true`） | 不在 `alphabet` 中的小写字母是否吸收忽略（如五笔的 `z` 键） |
| `display_map` | 键值表（`"码" = "显示串"`） | 预编辑编码展示映射（如笔画 `{ "h" = "一", "s" = "丨", "p" = "丿", "n" = "丶", "z" = "乙" }`） |
| `rail_mode` | `"completion"` / `"component"` / `"auto"`（可选，Android） | 移动端展开面板左列导航模式：按补全后缀、按字根部首或自动推导 |

#### 5. `[lexicon]` 词库与模型配置

| 参数 | 类型与默认值 | 说明 |
|---|---|---|
| `sources` | `(string \| { file, tier?, mix?, scale? })[]`（**必填**，复用 `dict_name`/`base_phonology` 时可省略） | `.tsv` 词典来源列表；可选 `scale`（`> 0.0`）对单个词典源做概率缩放 |
| `dict_name` | `string`（默认等于 `schema.id`） | 共用编译词典标识（生成/复用 `build/<dict_name>.hkdict`），如 `hakka_general` 设为 `"hakka"`、`double_pinyin_flypy` 设为 `"rime_ice"` |
| `user_dict` | `bool`（音码/双拼默认 `true`，码表默认 `false`） | 是否启用个人动态词频与造词库（`userdb/<user_dict_name>.hkudb`） |
| `user_dict_name` | `string`（默认等于 `schema.id`；双拼设了 `base_phonology` 时自动继承） | 共用用户词库标识，使关联方案共享个人学习记录与词频 |
| `sentence` | `bool`（音码/双拼默认 `true`，码表默认 `false`） | 是否启用整句维特比解码（码表方案设为 `false`） |
| `grammar_models` | `string[]`（默认 `[]`） | `models/` 下的 KenLM `.klm` 文件名列表，最多 2 个：`[基础模型, 领域模型]` |
| `neural_model` | `string`（可选） | `models/` 下的端侧神经精排模型文件名（如 `"zh-hans_tlm.bin"`），缺省时跳过 |
| `neural_lang_id` | `int`（`0~255`，默认 `0`） | 端侧神经模型分桶 ID：`0` 普通话/通用，`1` 方言/客语 |

---

### 七、方案与词典模板

也可通过可视化配置工坊 `tools/config-studio/index.html` → **「输入方案 (TOML)」** 填表生成。

#### 模板 1：音码 / 方言方案

参考 [hakka.toml](https://github.com/hazukieq/hkrime-builtin-schemas/blob/main/schemas/hakka.toml) 与 [rime_ice.toml](https://github.com/hazukieq/hkrime-builtin-schemas/blob/main/schemas/rime_ice.toml)：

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
# default_layout = "my_custom_12key"  # 可选：仅当同一 type 下有多个布局实现时填写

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
abbrev_mode = "initial"
abbrev_include_zero_vowels = false
ignore_unused_alpha = true

[lexicon]
sources = [
  { file = "my_hakka_chars.tsv", tier = "core", mix = 0.50 },
  { file = "my_hakka_words.tsv", tier = "dialect", mix = 0.32 },
  { file = "my_hakka_general.tsv", tier = "ext", mix = 0.18 },
]
user_dict = true
sentence = true
grammar_models = ["zh-hans.klm", "hakka.klm"]
neural_lang_id = 1
```

#### 模板 2：带声调音码方案（如带调客语 / 声调拼音）

```toml
[schema]
id = "hakka_tone"
name = "高峰客语·带调"
version = "1.0.0"
author = ["你的名字"]
description = "支持元音变音符与 26 键引导筛调的客语方案"
script = "hans"
paradigm = "phonology"
layouts = ["12key", "qwerty", "physic"]

[phonology]
multigraph_initials = ["th", "nz", "ng"]
initial_only_tokens = ["th", "nz", "ng"]
single_initials = ["b", "c", "d", "f", "g", "h", "j", "k", "l", "m", "n", "p", "q", "s", "t", "v", "z"]
zero_vowels = ["a", "e", "i", "o", "u"]
vowels = ["a", "e", "i", "o", "u"]
syllabic_consonants = ["m", "ng", "mh", "nh", "ngh"]
codas = ["m", "n", "ng", "p", "t", "k"]
suffix_only = ["r"]
delimiter = "'"
abbrev_mode = "initial"
abbrev_include_zero_vowels = false
ignore_unused_alpha = true
tones = ["1", "2", "3", "4"]
tone_optional = true
tone_default_trigger = ";"
tone_mark_mode = "diacritic"
tone_vowel_priority = ["a", "o", "e", "i", "u"]
tone_iu_ui_mark_last = true
tone_syllabic_mark = "first"
tone_diacritics = { "1" = "\u0304", "2" = "\u0301", "3" = "\u030C", "4" = "\u0300" }
tone_display = { "1" = "¹", "2" = "²", "3" = "³", "4" = "⁴" }

[lexicon]
sources = [
  { file = "hakka_tone_chars.tsv", tier = "core" },
  { file = "hakka_words.tsv", tier = "dialect" },
]
user_dict = true
sentence = true
```

#### 模板 3：双拼方案（以小鹤双拼为例）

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
zero_initial_rule = "self"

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
layouts = ["wubi", "physic"]             # 笔画方案填 ["stroke"]，可加 default_layout = "stroke_9key"

[table]
alphabet = "abcdefghijklmnopqrstuvwxy"   # 笔画填 "hspnz"
max_code_length = 4
auto_select = true
completion = true
ignore_unused_alpha = true
# display_map = { "h" = "一", "s" = "丨", "p" = "丿", "n" = "丶", "z" = "乙" }

[lexicon]
sources = [{ file = "my_wubi.tsv", tier = "core" }]
user_dict = true
sentence = false
```

#### 模板 4：TSV 词典文件（`dicts/my_hakka.tsv`）

```text
# 格式：词条<Tab>读音/编码[<Tab>词频]
你	ngi	1000
好	ho	1000
你好	ngi ho	1200
客家话	hak ga fa	900
```

---

### 八、启用新方案

1. 将 `<id>.toml` 放入 `schemas/`，将 `.tsv` 词典放入 `dicts/`，如需模型将 `.klm` 放入 `models/`。
2. **Android**：打开 **hkrime 设置 → 输入方案**（或键盘快捷面板「管理方案」），勾选新方案并保存，等待自动校验与部署完成。
3. **Linux 桌面（IBus）**：打开 **首选项 → 方案** 勾选启用并点击 **「应用」**（配置统一保存于 `~/.config/ibus/hkrime/config.toml`）。
4. **Windows 桌面（TSF）**：打开 **HkrimeSettings → 方案** 勾选启用并点击 **「使用」**，或通过托盘右键「切换方案」直接切换（配置统一保存于 `%APPDATA%\hkrime\config.toml`）。

---

### 九、常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 勾选提示「拒绝加载不合规方案」 | 缺少 `[schema]` / `[lexicon]`，或 `[phonology]` / `[double_pinyin]` / `[table]` 未三选一 | 按第六节参数表核对，或用 `tools/config-studio/index.html` 校验导出 |
| 方案列表找不到新方案 | 文件名与 `[schema].id` 不一致，或后缀不是 `.toml` | 确认 `id = "abc"` 对应 `schemas/abc.toml` |
| 桌面端方案呈灰色无法启用 | `layouts` 仅含触屏非 26 键（如 `9key`/`12key`） | 若支持物理键盘输入，在 `layouts` 中补充 `"qwerty"` 或 `"physic"` |
| 打字无候选 | `[lexicon].sources` 路径错误、列间用了空格而非 Tab，或读音被 `[phonology]` 过滤 | 核对 `dicts/` 路径、Tab 分隔符及声韵母定义 |
| 通用词压过方言词 | `ext` 权重过高或未拆分 `tier` | 将方言词独立为 `tier = "dialect"` 并调高 `mix`（如 `0.32`）、调低 `ext` |
| 模型放进 `models/` 未生效 | 文件名与 `grammar_models` / `neural_model` 不一致，或未触发部署 | 确认文件名精确匹配后点击 **「部署」**（Linux 重启 IBus，Windows 在托盘点击「重新部署词典」） |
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

在 `/sdcard/hkrime/` 新建 `theme.json`（参考 [theme.sample.json](https://github.com/hazukieq/hkrime/blob/dev/app/src/main/assets/app/theme.sample.json)），仅填写需要修改的字段：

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
> 如需自定义新键位（如 14 键方言多键或 5 行带数字行 26 键），请查看 [键盘布局指南](keyboard-guide.md)，或直接使用 `tools/config-studio/index.html` 可视化拖拽生成。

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
> 可用浏览器直接打开项目自带的可视化配置工坊 **`tools/config-studio/index.html`**，切换到 **「键盘构建 (DSL)」** 拖拽编辑按键并一键导出 Kotlin DSL 与注册代码。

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

---

## 第五部分：桌面端与跨设备同步指南

本部分说明 Linux（`hkrime-ibus`）、Windows 10/11（`hkrime-win`）桌面端与 Android 之间的跨设备同步、自定义配置目录、多方案共用词库、公开模型源与常见问题排查。

### 一、内置方案与多方案共用词库

三端统一打包来自 [hazukieq/hkrime-builtin-schemas](https://github.com/hazukieq/hkrime-builtin-schemas) 的 **全部 8 套公开方案**：

- 音码与双拼：`hakka`（高峰客语）、`hakka_general`（高峰客语·通用）、`rime_ice`（雾凇拼音）、`double_pinyin_flypy`（小鹤双拼）
- 形码与音标：`wubi86`（五笔 86）、`stroke`（五笔画）、`radical_pinyin`（部件拆字）、`ipa_yunlong`（雲龍國際音標）

**共用词典与用户词库机制**（`[lexicon].dict_name` / `user_dict_name`）：
- `hakka` 与 `hakka_general` 共用同一份编译词典（`build/hakka.hkdict`）与用户词库（`userdb/hakka.hkudb`）。
- `rime_ice` 与 `double_pinyin_flypy` 共用同一份编译词典（`build/rime_ice.hkdict`）与用户词库（`userdb/rime_ice.hkudb`）。

在任一关联方案中学习的新词与词频，切换至同组另一方案时自动生效，无需重复学习。

### 二、公开离线模型源（`hazukieq/hkrime-model`）

全部公开模型统一托管于 [hazukieq/hkrime-model](https://github.com/hazukieq/hkrime-model/releases)，由桌面端设置引导页按需下载并校验 SHA-256（不随前端安装包分发）：

| 文件 | 用途 | 约体积 |
|---|---|---|
| `hakka.klm` | 高峰客语 KenLM 统计语法模型 | 1.2 MB |
| `zh-hans.klm` | 通用汉语 KenLM 统计语法模型 | 14 MB |
| `zh-hans_tlm.bin` | 通用汉语端侧轻量 Transformer 精排模型 | 7.6 MB |
| `hkhw.bin` | 离线手写识别模型 | 6.1 MB |

所有解码、词频学习与手写识别均在本地离线运行，零云端上报。

### 三、跨设备无损同步（Android / Linux / Windows）

`hkrime-core` 内置统一的跨设备目录同步接口（`hk_engine_sync_dir`），通过 Syncthing、Nextcloud、OneDrive、WebDAV 本地挂载文件夹或 U 盘即可在多台设备间无损合并个人词库。

- **按设备目录隔离，无冲突覆盖**：每台设备在共享同步目录下拥有独立的 `<同步目录>/<device_id>/` 子目录。
- **幂等无损合并**：同步时自动合并其他设备的 `*.hkudb`（跨平台二进制格式完全一致）、`custom_phrase.tsv` 与更新较新的 `themes/*.json`，再原子写回本机快照。
- **空白新设备迁移**：在新设备上将同步目录指向同一共享目录并点击一次「立即同步」，即可无缝继承旧设备的全部学习词库与短语。

| 平台 | 默认用户配置目录 | 同步设置入口 | 触发同步 |
|---|---|---|---|
| **Android** | `/sdcard/hkrime` | 设置 → 配置 → **跨设备同步目录**（默认 `/sdcard/hkrime/sync`） | 设置 → 配置 → **同步用户数据** |
| **Linux (`hkrime-ibus`)** | `~/.config/ibus/hkrime`（支持更换） | `hkrime-setup` → 常规 → **目录与跨设备同步** | 设置页 **立即同步** 或顶栏托盘 **同步词库** |
| **Windows (`hkrime-win`)** | `%APPDATA%\hkrime`（支持更换） | `HkrimeSettings` → 常规 → **目录与跨设备同步** | 设置页 **立即同步** 或托盘右键 **同步词库** |

> [!TIP]
> 同步目录**不能**与本机用户配置目录设为同一个目录，请选择独立的共享文件夹。

### 四、桌面端快捷键、托盘与自定义目录

| 功能 | Linux (`hkrime-ibus`) | Windows (`hkrime-win`) |
|---|---|---|
| 中 / 英文切换 | 单击 `Shift` | 单击 `Shift` |
| 快捷设置菜单（可在「常规」中关闭） | `Ctrl+Alt+/` 或 `F4` | `Ctrl+Shift+/`、`F4` 或 `Ctrl+\`` |
| 候选选词与翻页 | 横排 `←→` 选词、`↑↓ / - = / , .` 翻页；竖排 `↑↓` 选词、`←→ / - =` 翻页 | 同左 |
| 手写板 / 符号表情 / 剪切板历史 | `Ctrl+Alt+;`（或 `Ctrl+Alt+H`）· `Ctrl+Alt+,` · `Ctrl+Alt+.` | `Ctrl+Shift+;` · `Ctrl+Shift+,` · `Ctrl+Shift+.` |

- **系统托盘切换方案**：点击顶栏/任务栏 HKRIME 图标 → **「切换方案」**，可直接单选切换全部已启用方案；Linux 托盘开关（繁简/Emoji）会自动持久化到 `config.toml`。
- **更换用户配置目录**：Linux（指针 `~/.config/ibus/hkrime-dir.conf`）与 Windows（注册表 `HKCU\Software\HKRIME\UserDataDir`）均支持在「常规 → 目录与跨设备同步」中无损迁移并一键恢复默认。

### 五、桌面端常见问题排查

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 按空格上屏偶发滞后、粘滞或连击 | 使用 **2.4GHz 无线键盘** 且接收器邻近 **USB 3.0 线缆/接口**（如手机数据线）产生射频干扰导致丢松键包 | 换用有线连接，或使用 USB 2.0 延长线将 2.4GHz 接收器远离 USB 3.0 线缆与端口 |
| Linux 候选窗主题或页码样式未生效 | 安装或更新 GNOME Shell 扩展 `hkrime-theme@hazukieq` 后，Wayland 会话需重新加载 | 在 Wayland 下注销并重新登录一次桌面会话 |
| Windows 托盘图标在资源管理器重启后消失 | 旧版未监听 `TaskbarCreated` | 升级至 `v1.6.1+`（已自动监听 `TaskbarCreated` 并定时重试） |
| 桌面端运行日志路径 | — | Linux：`~/.config/ibus/hkrime/logs/ibus-YYYYMMDD.log`；Windows：`%APPDATA%\hkrime\logs\` |
