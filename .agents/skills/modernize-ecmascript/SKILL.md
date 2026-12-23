---
name: modernize-ecmascript
description: 当 Agent 编写或修改 JavaScript、TypeScript，用户要求按指定环境、输出版本、ES20xx 或具体语法编写代码，询问某项 ECMAScript 语法、标准内置 API 或提案能否采用，或者要求审查仓库中可简化、可现代化的写法时，应使用本 Skill。结合近期 ECMAScript 能力速览与目标文件真实的解析器、转换器和运行基线，安全采用现代语法与标准内置 API，并按需读取 TC39 Atlas 提案详情。
---

# 现代化 ECMAScript

在项目兼容基线内优先采用能减少样板代码、明确意图且行为等价的现代 ECMAScript 语法与标准内置 API。不单凭框架名称或 TypeScript `lib` 盲目推断运行时支持。

## 按任务意图选择模式

### 1. 日常编码（默认：编写或修改 JS / TS）

- **纯类型静默退出**：仅改动 `type`、`interface`、泛型或 `.d.ts` 等编译擦除内容且不影响运行时行为时，直接静默结束。
- **扫一眼近期速览**：涉及运行时代码时，只关注本次新写或正修改的区域（不顺手重构无关老代码），扫一眼下方「近期 ECMAScript 能力速览」，识别可替代手写样板逻辑的 Stage 4 语法或标准内置 API。
- **轻量核对环境基线**：准备采用近期新特性时，快速查看目标文件所属包的真实配置与运行基线（如 `package.json` 的 `engines` / `browserslist`、`tsconfig.json`、构建脚本或目标 Node / 浏览器环境；注意区分浏览器产物、Node 直跑脚本、SSR / Worker 与对外发布库）：
  - **纯语法**：现有 TypeScript / Lint / 构建转换器能解析并安全转换，或保留语法受目标运行时原生支持 → 直接采用。
  - **新标准内置 API 与协议**（如 `Object.groupBy`、`Promise.withResolvers`、`Promise.try`、`RegExp.escape`、`Set` 集合方法、`Iterator` 辅助方法、`Map` Upsert、`Error.isError`、`Uint8Array` Base64、`using` / `await using` 等）：确认目标运行时已原生支持（或项目已配置对应 polyfill） → 直接采用；若同时引入新语法与运行时协议（如 `using` / `await using`），须同时满足上方解析/转换门槛与运行时协议（或对应 polyfill）支持（polyfill 不能替代语法解析）。
  - **基线不足或含糊**：目标环境不支持、面向低基线消费者的公开库或运行目标不明时，静默沿用传统稳妥写法——不擅自添加 polyfill、不升级依赖或构建目标，也不在回复中额外汇报跳过原因。

### 2. 定向编写或能力咨询（用户指定环境 / ES 版本或询问具体能力）

- 用户仅询问某项语法、内置 API 或提案能否使用时，只核查并回答，不改代码；明确要求应用时仅在指定范围内修改。
- 分别核对解析转换链与目标运行时（含是否已配 polyfill）；若转换链或运行基线缺失影响结论，或用户要求与当前工具链/运行基线冲突，先不擅自添加 polyfill、升级依赖或提高构建/运行基线，合并为一次询问并给出证据与可行选项（换写法 / 配转换插件 / 引 polyfill / 调高基线）。Stage 3 及更早提案须经用户明确确认并说明实验风险。

### 3. 显式代码审查（用户要求扫描可现代化的写法）

- 在用户指定的文件、包或仓库范围内定位旧语法与手写辅助逻辑，再结合该范围的实际转换链与运行基线过滤出安全候选（环境缺失影响结论时集中一次询问）。
- 仅要求审查时只输出分析；明确要求落盘修改时，先简明说明扫描范围、转换链/运行基线、采用项与排除项，再执行修改并运行目标包已有的类型、Lint、测试或构建检查。

## 近期 ECMAScript 能力速览（自动滚动近 4 年）

日常写 JS / TS 时快速扫过下列近 4 年定版能力；对具体 API 签名或边界拿不准时，再按需点开对应年度文件阅读摘要与线上提案链接：

<!-- edition-references:start -->
- **[ES2027](./references/es2027.md)**：Atomics.pause（Atomics.pause：JavaScript 中的微等待）、Dynamic Code Brand Checks（动态代码品牌检查）、Explicit Resource Management（显式资源管理）、Iterator Includes（迭代器 includes）、Iterator Join（迭代器 join）、Joint Iteration（联合迭代）、Temporal、iterator chunking（迭代器分块）
- **[ES2026](./references/es2026.md)**：Array.fromAsync、Error.isError（Error.isError 提案）、Intl Era and MonthCode Proposal（Intl 纪元和 MonthCode 提案）、Intl Locale Info（Intl 区域设置信息）、Iterator Sequencing（迭代器序列化）、JSON.parse source text access（JSON.parse 源文本访问）、Math.sumPrecise（Math.sumPrecise：精确求和）、Uint8Array to/from Base64（Uint8Array 与 Base64 之间的转换）、Upsert
- **[ES2025](./references/es2025.md)**：Duplicate named capture groups（重复命名捕获组）、Float16 on TypedArrays, DataView, Math.f16round（Float16Array：在 TypedArrays、DataView 和 Math.f16round 中支持半精度浮点数）、Import Attributes（导入属性）、Intl.DurationFormat（Intl.DurationFormat 提案）、JSON Modules（JSON 模块）、New Set methods（新的 Set 方法）、Promise.try、Redeclarable global eval-introduced vars（可重新声明的全局 eval 引入的变量）、RegExp Modifiers（正则表达式修饰符）、RegExp.escape、Sync Iterator helpers（同步迭代器辅助方法）
- **[ES2024](./references/es2024.md)**：Array Grouping（数组分组）、ArrayBuffer transfer（ArrayBuffer 转移）、Atomics.waitAsync（Atomics.waitAsync（异步原子等待））、Promise.withResolvers、RegExp v flag with set notation + properties of strings（带有集合表示法和字符串属性的 RegExp `v` 标志）、Resizable and growable ArrayBuffers（可调整大小和可增长的 ArrayBuffer）、Well-Formed Unicode Strings（良构 Unicode 字符串）
- 历史版本（`ES2016`–`ES2023`）：日常编码无需展开；仅在用户明确询问特定旧版或项目锁定旧基线时，按需读取 `./references/es<年份>.md`。
<!-- edition-references:end -->

## 按需查阅线上 TC39 Atlas

- 线上总索引：`https://bosens-china.github.io/tc39-atlas/llms.txt`
- 查询尚未进入年度标准的活跃提案（如 Stage 1–3）、确认最新阶段变化，或需要深入核对提案细节与官方 GitHub 仓库时，先读 `llms.txt` 定位提案 Markdown 链接再按需读取（不要自行猜测拼接 URL）。
- 提案页提到的 polyfill、shim 或转换插件仅作调查线索，不代表目标项目已安装或兼容；确需引入新依赖前须查验其官方文档并取得用户确认。
