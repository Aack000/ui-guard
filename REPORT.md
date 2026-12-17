# ui-guard 可行性验证报告

日期：2026-12-17 · 版本：v0.0.42（demo） · 结论：**可行，建议进入下一阶段**

## 最新结果（2026-12-17，v0.0.42）

P4 教师/管理端（Vue 3 + Element Plus）登录态扫描，修掉两个新误报：

- **样本与范围**：P4 构建产物，管理端 `admin/dashboard、users、depts、tasks、audit、notices、settings` 与教师端 `teacher/dashboard、achievements、history、profile`，视口 375 / 1440；状态为 baseline + 1440 下新增用户/部门/任务/公告与审核弹窗。375 下点击“新增用户/新增部门”因按钮被裁到视口外而超时，本身作为响应式缺陷记录。只读扫描，未改被扫描项目；原始报告 `datasets/raw/P4-*.json`、截图 `shots/p4-*`（本地不提交）。
- **真阳性（硬错误）**：
  - 管理端 7 个路由 @375 H1c：固定 260px 侧栏只给主区留 115px，`main-content` 的 `overflow-x:hidden` 裁掉顶栏 `.user-actions`（520px > 375px，截图核对）；S4 顶栏用户名 26px/3 字竖排，dashboard 统计标签/快捷入口标题与说明竖排（×2~×3），tasks 页面标题 40px/6 字竖排。
  - 管理端 dashboard @375 S3：四列统计卡片挤压后相邻 `stat-value` 重叠 31%、`stat-label` 重叠 49%（warn，DOM 坐标核对）；users/depts/audit/notices/settings @375 H4-partial：查询/重置按钮被裁切，3/4 或 4/5 采样点不可命中（warn，截图核对）。
  - 教师端 dashboard @375 H1c：`left-col`/`right-col` 宽 400px 被 `content-wrapper` 裁切（416px > 375px，截图确认卡片/按钮右侧被切）；点击公告后 H3：弹窗 600px > 375px，关闭按钮在视口外（截图核对）。
  - 管理端/教师端 @1440 全部 0 硬错误（含打开的 5 个弹窗）。
- **真阳性（疑似）**：Element Plus 默认红色/绿色/黄色 tag、按钮、分页当前页、select placeholder 对比度 2.04~2.90:1（375/1440 均有）；teacher dashboard 日期徽标 4.40:1、步骤说明 2.56:1、S6 公告标题省略号 317px > 303px 无 title/tooltip、S7 “全部” 26×19；admin 徽标 2.90:1、面包屑 14px 高。
- **误报修复**：
  - **H4 透明加载遮罩**：teacher-history @375/@1440 在 Element Plus `.el-loading-mask` 淡出（`opacity: 0`）期间命中测试仍返回遮罩，导致卡片/表格操作按钮被报 H4 全覆盖；H4 现沿 `elementsFromPoint` 栈跳过 `opacity: 0` 与 `pointer-events: none` 节点。新增 `transparent-overlay.html`，两视口 0 报错；复测 teacher-history 双视口 0 硬错误。
  - **H1c 负 margin 栅格**：teacher-profile @375 中 Element Plus `.el-row` 因 `margin: 0 -10px` 超出 `el-tabs__content` 10px，实际表单项内容全部在裁剪区内，被 H1c 误报；H1c 现对无直接文本且非交互的容器，要求至少有一个后代文本/控件真正越过裁剪右缘才报，同时消息改为报告裁剪边界而非视口。新增 `gutter-clip.html`，复测 teacher-profile 双视口 0 硬错误。
- **漏报**：本轮未发现新的规则漏报；管理端 375 弹窗因触发按钮被裁切无法用 Playwright 打开，记录为布局不可达而不是弹窗漏报。
- **标签与评估**：`labels.jsonl` 追加 14 条（11 真阳性 + 3 验证负样本：teacher-history H4 遮罩 ×2、teacher-profile H1c 栅格 ×1，`expectsAbsent: true`）；真实标签 50 条，**TP 36 / TN 7 / FP 0 / FN 0**，precision 1.0 / recall 1.0（7 条历史负样本仍未验证存在性）；合成 TP 105 / TN 20。`raw-manifest.json` 更新为 31 个原始报告。
- **回归**：fixtures **233/233**、MCP **17/17**；未新增规则，只修 H4 / H1c 误报。

## 上一阶段结果（2026-12-15，v0.0.41）

登录态 OA 页面（P1，Vue 3 + Element Plus）连续扫描，补齐移动端弹窗与 Element Plus 表格组件带来的 3 处误报/漏报：

- **样本与范围**：P1 OA 路由 `dashboard / task / notice / leave`，视口 375 / 1440，状态 baseline + 打开弹窗（任务创建、公告详情、请假申请）。只读扫描，未改被扫描项目代码；截图本地存 `shots/oa-*`，原始报告本地存 `datasets/raw/P1-oa-*.json`（不提交）。
- **真阳性（硬错误）**：
  - dashboard@375 H1：文档 526px > 375px，统计卡与 AI 卡片右侧被裁切（截图核对）；S4 ×2：统计标签 26px/3 字、AI 标题 27px/5 字竖排（截图核对）。
  - task / notice / leave@375 打开弹窗 H3 ×3：`.el-overlay-dialog` 外壳 480px > 375px，提交/关闭按钮完全在视口外（截图核对）。
- **真阳性（疑似）**：S5 侧边栏页脚 2.25:1（375/1440）、欢迎日期 2.37:1；H4-partial 搜索输入框在 375 被卡片右缘裁掉（3/4 采样点不可命中，`#el-id-*` 动态 id 不入标签）；S7 顶栏用户触发器 87×17。
- **误报修复**：
  - **S6**：Element Plus 表格省略号单元格是 `div.cell.el-tooltip`，1440 hover 实测 tooltip 显示完整文本；新增 `.el-tooltip` / `.el-tooltip__trigger` 与 `aria-describedby` 豁免；新增 `ellipsis-tooltip.html`（仅无提示入口的省略号报 1 条）。task/notice/leave 的 S6 误报全部消失。
  - **S2**：弹窗打开时背景 toolbar 按钮被与弹窗关闭按钮拼成同一视觉行（leave/notice@375 click）；S2 现在与 H4/H5 一致只检查活动模态内部；新增 `modal-s2.html`。曾尝试叠加“仅视口内按钮”过滤，导致 `labels-suite` 的 S2 期望从 14 掉到 5，已回退该过滤，避免回归。
- **漏报修复**：H3 新增模态外壳横向溢出检查（`role=dialog` / `aria-modal=true` 且 `scrollWidth > clientWidth`），此前固定外壳铺满视口导致内部 480px 弹窗被漏报；新增 `broken-dialog-overflow.html`（窄视口报 H3、宽视口通过）。
- **取消路径修复**：MCP 取消发生在 `browser.newPage` 或导航阶段时，浏览器关闭错误曾以普通错误回包；现统一映射为 AbortError 并静默丢弃，MCP 取消测试恢复确定性通过。
- **标签与评估**：`labels.jsonl` 追加 13 条（9 真阳性 + 4 验证负样本：2 条 S6 tooltip 豁免、2 条 S2 模态背景豁免，`expectsAbsent: true`）；真实标签 36 条，**TP 25 / TN 4 / FP 0 / FN 0**，precision 1.0 / recall 1.0（仍有 7 条历史负样本未验证存在性）；合成 TP 105 / TN 20。`raw-manifest.json` 更新为 17 个原始报告。
- **回归**：fixtures **187/187**、MCP **17/17**；未新增规则，仅修既有规则误报/漏报。

## 上一阶段结果（2026-11-16，v0.0.40）

全修 review 中的可程序化问题：

- **引擎**：S5 先认实色背景再因图片跳过；H4 sticky 头仅在页面可滚动时豁免；H4 滚动容器只豁免完全不可见元素；S2 改为视觉行聚类（不再要求同父）；H5 中心复核已回退，避免把真实重叠误豁免。
- **测试**：labels-suite / labels-negative 接入 fixtures，runner 支持 `errorCounts` / `warnCounts`；当前 fixtures **141/141**、MCP **17/17**。
- **评估**：无验证负样本时 real precision 输出 `null`；evidence 限定同一快照；P1 的 evidence 从 click:register 修正为 baseline；raw manifest 校验 13 个 JSON；未标注 finding 拆分 `duplicate=28 / new=1`。
- **CLI/MCP**：baseline URL/路径/大小在扫描前校验；CLI 运行时错误 exit 3、用法错误 exit 2；tmpdir 过期报告清理；probe 失败补齐完整 JSON 字段；package 版本统一到 **0.0.40**；`npm test` 自动跑 fixtures + MCP。
- **隐私**：登录态截图与 A/B 材料移到 `shots/`（gitignore）；REPORT 真实项目名替换为 P1–P5 代号。
- 真实评估：**TP 16 / FN 0**、recall 1.0；**precision 为 null**（TN=0，7 条负样本仍未验证存在性）；合成 TP 105 / TN 20。
- 未修：R4 首屏外 H4、R8 aria-hidden 子树、R11 渐变 S5、H5 30% 阈值本身；自动化 `view` 仍只返回 id，状态未知。

## 上一阶段结果（2026-11-13，v0.0.39）

维护检查：

- fixtures **118/118**、MCP **12/12**；评估真实 **TP 16 / FN 0 / TN 0**（7 条负样本仍未证明元素存在），合成 TP 105 / TN 20。
- 两个仓库均与 `origin/main` 同步、工作区干净；无 `.tmp*` 残留；`datasets/raw` 本地约 2.4MB。
- README 对齐实际测试数（118 / MCP 12）与 `ui_probe` 字段；MCP `serverInfo.version` 改为读取 `package.json`，不再硬编码 0.0.2。
- 自动化任务 `view` 仍只返回 id，无法确认实际运行；未重建，避免重复调度。
- 未改规则、未新增数据、未改其他项目。

## 上一阶段结果（2026-11-13，v0.0.38）

A 最终收口：

- `real-006` 不是引擎漏报：375 二手商品页实测 S5 **2.43:1 ×862**；之前 raw 是登录态快照，没有这条。补 `P3-products375.json` 后真实 **TP 16 / FN 0**，recall **1.0**。
- 但 **TN=0**：7 条真实负样本仍无法证明“元素确实存在且被正确豁免”，不能计算有意义的 precision；不要对外说“precision 1.0”。
- `unlabeledFindings=26` 已输出明细，主要是 P1/P2 的 1280 S5、P3 各路由重复的 nav/logo、P3/P4 footer S5；它们不是未发现的规则，而是尚未逐条归档的重复 finding。
- 规则收口：S5 图片背景、H1c 内层裁剪、H4 sticky 侧栏、S2 行分组均有 fixture；fixtures **118/118**，MCP **12/12**。
- B 暂缓，不接模型。
- 未修：H4 滚动容器、H5 30% 阈值、R4 首屏外 H4、R8 aria-hidden 子树、R11 渐变 S5；负样本存在性证明仍需人工截图/bbox 证据。

## 上一阶段结果（2026-11-13，v0.0.37）

A 路线收尾：

- **S5 图片背景**：文字中心用 `elementsFromPoint` 找下方 `img/video/canvas`，命中则跳过而不是回退白底；新增 `image-hero.html`（深色图上的白字，不报 S5）。
- **H1c 内层裁剪**：隐藏溢出检测不再被 `docOverflow` 短路；根裁剪交给 H1，内层 wrapper 的 H1c 仍报；新增 `inner-root-overflow.html`（H1 + H1c）。
- **H4 sticky 侧栏**：只有宽度 ≥50% 视口、靠近顶部的 sticky 头才豁免；窄 sticky 侧栏盖住按钮仍报 H4；新增 `sticky-sidebar-cover.html`。
- **S2**：行分组不再扩张包围盒，避免跨行合并误报。
- **评估**：精确 selector + state + finding 一次性匹配；失败/未测不计 TN；补 `P4-footer` 证据修正 `real-009`；真实 **TP 15 / FN 1 / TN 0**，recall **0.938**（唯一 FN：`real-006` 375 商品按钮 S5 缺失，1280 有 count 862，疑似引擎漏报）；7 条负样本仍未证明元素存在，不计 TN；`unlabeledFindings=26` 已输出明细。
- **验证**：fixtures **118/118**、MCP **12/12**；B 暂缓，不接模型。
- 未修：H4 滚动容器、H5 30% 阈值、R4 首屏外 H4、R8 aria-hidden 子树、R11 渐变 S5。

## 上一阶段结果（2026-11-13，v0.0.36）

Review 后的评估/工具契约修复：

- **评估匹配**：不再用 `includes/endsWith`；改为 selector 后缀按段 `tag/id/class` 精确匹配，强制 `state`，一个 raw finding 只能匹配一个 label；失败/未测 scope 不计 TN。
- **真实数据修正**：`real-008` source 从 P3 改为 P4（status-chip 证据在 P4）；`real-007` state 改为 `products`。当前真实 **TP 14 / FN 2 / TN 0**，recall **0.875**；**precision 不再宣称 1.0**（TN=0，7 条负样本因未证明元素存在而不计入）。2 个 FN 为 `real-006`（375 商品按钮 S5 缺失，1280 有 count 862，疑似引擎漏报）与 `real-009`（P4 footer S5 缺失）。
- **B0 `ui_probe`**：删除伪 `confidence`；`evidence` 改按规则列出真实测量来源；每个候选加 `requiresVerification: true`；补 `schemaVersion/url/viewports/measured/abstain/limitations`；扫描失败也返回同一 JSON 契约（`abstain:true`）。
- **安全**：`ui_verify` baseline 限制在系统临时目录、`ui-guard-*.json`、≤20MB，解析失败不回显文件内容；selector 截断并剥离控制字符。
- **规则**：H1c 表格豁免收窄（不再跳过含 table 的整张卡片）；S2 行分组不再扩张包围盒。
- 验证：fixtures **69/69**、MCP **12/12**、评估 148/148 覆盖（141 可评估 + 7 负样本未验证）；`unlabeledFindings=26` 仍待人工归类。
- 未修：S5 图片/兄弟节点背景合成、H1c `docOverflow` 时内层裁剪、H4 滚动容器/sticky 侧栏、负样本元素存在性证明。

## 上一阶段结果（2026-11-13，v0.0.35）

A 标签归因 + B0 盲测：

- **A FN 归因**：5 个真实 FN 中 3 个是 selector 写太具体（引擎实际已报，已修 `real-005/021/022`），2 个是页面状态已变、当前快照没有该元素的 stale 标签（`real-006/008` 标记 stale，不进入指标）。当前 **148/148 评估，uncovered 0**；真实 **TP 14 / FN 0 / TN 7**，precision **1.0**、recall **1.0**（样本仍小，不能外推）；证据 **raw 14 / scan 7 / stale 2**。
- **B0 盲测**：同一屏幕截图、两组材料（`ui_scan` 结论 vs `ui_probe` 证据），两个子代理独立判断。两组都确认“弹窗右侧越界”；A 组无法从截图确认 `#refresh` 被遮，B 组只部分采信 H4，并正确指出 `confidence/abstain` 不是 verdict。两组都没有明显胜负，B0 **未证明增益**。
- **方法论问题**：第一轮 A/B 材料放在工作区内，子代理读到了注入脚本源码，直接识破 synthetic 缺陷——说明材料必须盲化、注入用例必须带 provenance。
- **决策**：B0 保留为可选证据工具，暂不进入 VLM/微调；先补 per-candidate 复核字段，再做更多真实 agent 试用。

## 上一阶段结果（2026-11-13，v0.0.34）

A 真实覆盖补齐：

- 重扫 P1 注册（375）、P4 登录提交（375）、P3 商品 1280、P5 `#manage` 锚点（1440）；评估 **148/148，uncovered 0**。
- 真实：**TP 11 / FN 5 / TN 7**，precision **1.0**、recall **0.688**；合成：TP 105 / TN 20。
- 证据：**raw 11 / scan 12 / note 0**（23/23 真实标签都有 raw 或 scan 证据）。
- 剩余 5 个 FN 是历史/状态标签在当前扫描未复现，需逐条判断是标签状态错、引擎漏报还是当时数据已变；不能直接算引擎召回。
- **B0 `ui_probe`** 仍为 evidence-only；MCP **8/8**。下一步是 agent A/B 和 5 个 FN 的归因。

## 上一阶段结果（2026-11-13，v0.0.33）

A/B 并行推进：

- **A 评估门禁**：`npm run eval` 对合成集增加回归门禁（任何 synthetic FP/FN 退出非 0）；当前 148 标签、真实覆盖 18/23、合成 TP 105 / TN 20。
- **B0 证据工具**：新增 MCP `ui_probe`，只返回候选证据（bbox、selector、kind、confidence、suggestedCheck）与 `abstain`/`limitations`，明确不返回 pass/fail；MCP 端到端 **8/8**。
- **B 结论**：先做规则证据工具，暂不训练模型；网页场景 DOM 已提供高精度定位，视觉小模型只在 canvas/图片/截图差异等视觉补充场景有价值。已有 Playwright MCP、UI Verify、OmniParser、UI-TARS、ShowUI、Florence-2 微调等可复用/需避让。
- 下一步：用 agent A/B 验证 `ui_probe` 是否真的提升复核效率；无增益就停，不进入 VLM/微调。

## 上一阶段结果（2026-11-13，v0.0.32）

标签集与评估脚本：

- **148 条标签**：真实 23（16 真 / 7 假）+ 合成 125（105 正 / 20 负）；合成覆盖 H4/H5/H4-partial/S2/H1c/H2/H3，负例覆盖 sticky、disabled、sr-only、渐变文字、关闭抽屉、表格、换行按钮、滚动容器、装饰浮层等 20 种刻意设计。
- **评估**：新增 `npm run eval`；合成 **TP 105 / TN 20 / FP 0 / FN 0**（构造性验证，不代表真实准确率）；真实 raw 覆盖 **18/23**，**TP 8 / FN 6 / TN 4**，precision **1.0**、recall **0.571**；5 条未覆盖（P4 login、P3 1280、P5 anchor、P1 register）。
- **证据**：`datasets/evidence.json` 23/23 有记录，其中 **8 条 raw + 15 条状态/历史注记**；raw 覆盖率仍只有 8/23。
- **合成集发现两个真实引擎 bug**：S2 行分组的 `x.height` 未定义导致 S2 永不报告；sticky 头部带 16px 页面 padding 时 H4 误报。均已修，回归 **69/69**。
- **结论**：验证可以开始，但 125/148 是合成数据，真实覆盖只有 8 条 raw；**现在不能训练/调阈值**，需先补 5 个真实状态与更多真实正例。

## 上一阶段结果（2026-11-13，v0.0.31）

真实后端登录态（P3 二手，SQLite + FastAPI）：

- 直接读库：8 个用户（buyer1–3 已验证）、29 件商品；启动 FastAPI 8001 + Vite 5174，用 buyer2/3 真实登录。
- 扫描 6 个买家路由 × 375/1440：**1440 全部 0 硬错误**；375 每页 1 个硬错误 = `nav.nav-links` 621px 被 `overflow-x:hidden` 裁掉、且没有横向滚动 → 真实导航不可达。
- **真阳性**：S6 商品标题省略号无 `title`（×2/×3）；S5 select 占位 2.30:1、警告按钮 2.07:1、购物车按钮 2.43:1；S4 logo 竖排。
- **引擎修正**：H1c 跳过表格内部（Element Plus 表头随 body 横向滚动）；同一裁剪区嵌套元素只报最外层；S2 按垂直重叠分排，换行按钮不再误报。新增 `wrapped-buttons.html`；回归 **69/69**。
- 原始报告 `datasets/raw/P3-logged.json` + 截图（本地，gitignore）；`labels.jsonl` 追加 5 条真阳性 + 2 条误报负样本。
- P1/P2/P4 未启动：P1 需要 Redis/RabbitMQ（当前不可用），P2/P4 需要确认 MySQL 库与账号。

## 上一阶段结果（2026-11-13，v0.0.30）

独立 review 后的修复：

- **取消**：`scan` 在所有退出路径归一化为 `AbortError`；`page.close` / `browser.close` 容错；MCP 在取消后**不写 baseline、不回包**。单视口取消实测 `scanResponded=false`、`pingResponded=true`。
- **MCP 参数**：`actions` 只允许 `click|hover`、selector 必填；`viewports` 必须为正整数，未知类型不再能触发页面方法。
- **H1c**：改为检查最近的 `overflow-x: hidden|clip` 祖先；排除右侧离屏、祖先 transform/filter、inline 元素；新增 `inner-hidden-overflow.html`（报 H1c）与 `swiper-hidden.html`（不报）。
- **S3**：模态自身是 fixed，不再连带豁免模态内部文本。
- **R9**：多个 `aria-modal` 同时可见时取最后一个（最顶层），不再锁到背景抽屉。
- **测试**：`noWarns` 改为检查所有 findings（原来对 error 级规则恒真）；回归 **67/67**、MCP **6/6**。
- **面板**：`readBody` 在 `aborted/close` 时 reject，安装中断不会永久卡住 `installing`；第二个标签页在安装中刷新不再渲染混合状态。
- 未改：`docOverflow` 为真时的内层裁剪、滚出视口的真模态、H5 头像堆叠阈值，继续记录为已知边界。

## 上一阶段结果（2026-11-13，v0.0.29）

R2 隐藏溢出闭环：

- 实测确认：`html/body{overflow-x:hidden}` 会把 `doc.scrollWidth` 压回视口宽度，H1 静默通过（0 硬错误）。
- 新增保守检测：只检查 static/relative、无 transform、非滚动容器、带文本或控件的元素；发现内容右缘超出视口时报 **H1c**（文案注明 `overflow-x: hidden`）。
- 新增 `hidden-overflow.html` fixture，回归 **46/46**；四个真实项目复测 **无新增 H1/H1c**。
- R3（H5 头像堆叠 / stretched-link）不改 30% 阈值：贸然调整可能把真实覆盖漏掉，继续记录为已知误报风险。

## 上一阶段结果（2026-11-13，v0.0.28）

MCP 取消 + R9 常驻模态：

- **MCP 取消**：`scan` 支持 `AbortSignal`，取消时关闭浏览器中止进行中的扫描；`notifications/cancelled` 按 requestId abort；被取消的调用不再回写响应。实测 `scanResponded=false`、`pingResponded=true`。
- **R9 修复**：只有与视口相交的 `aria-modal` 才算活动模态；关闭态抽屉（transform 移出）不再让 H4/H5/S3 只检查它内部。新增 `persistent-modal.html`（背景覆盖按钮仍报 H4），回归 **45/45**。
- MCP **6/6**。

## 上一阶段结果（2026-11-13，v0.0.27）

闭环收尾：

- **面板 toast**：dialog 打开时把 toast 移入 dialog（top layer），实测父节点为 dialog、视口内可见；关闭后自动回 body。
- **安装中第二标签页保护**：`/api/status` 返回 `installing`，另一个标签页也会禁用 APPLY / REINSTALL 并提示“安装器正在运行”（实测 true / true / title）。
- **训练集原始数据**：4 个真实项目的扫描报告保存到 `datasets/raw/`（4 份 JSON，覆盖 8 个视口结果；已 gitignore，全部 0 硬错误）；`datasets/labels.jsonl` 保留 16 条脱敏标签。
- **验证**：MCP **6/6**、fixtures **44/44**；面板 initial / check / refresh / install / error / toast / installing 全部通过。
- **剩余边界**：MCP 取消通知不会真正中断正在跑的扫描；安装中 `/api/status` 未做完整快照（前端禁用写 + 服务端 `installing` 标记）；引擎 R2/R3/R4/R5/R8/R9/R11 记录在 README 已知局限。

## 上一阶段结果（2026-11-13，v0.0.26）

MCP / CLI / 面板安装态修复：

- **MCP**：未知工具与缺参在扫描前拒绝（-32601 / -32602）；坏 JSON 返回 -32700；`tools/call` 串行队列，避免并发启动多个 Chromium；固定协议版本；baseline URL 不匹配直接报错；空 `viewports` 回退默认。
- **CLI**：`--out` 自动建目录、写失败 exit 2；`--viewports` 非法值 exit 2；baseline 损坏 exit 2；未捕获扫描异常 exit 2（不再伪装成“发现硬错误”）。
- **面板**：安装中取消按钮禁用并显示“运行中…”，REFRESH 被阻止；未保存勾选提示显示、刷新后保留、安装成功后清除；错误态清空 doctor / ug 残留并禁用写按钮。
- **实测**：MCP **6/6**、fixtures **44/44**；面板 initial / check / refresh / install / error 五个状态全部符合预期（安装中 `运行中…` + disabled，成功后 `完成` + 取消恢复）。
- 未做：MCP 取消通知真正中断扫描、面板 toast 在 top layer 的替代（已用按钮状态反馈）、安装中 status 快照。

## 上一阶段结果（2026-11-13，v0.0.25）

三个子代理并行审查后的高严重度修复 + 训练集：

- **verify 语义**：扫描失败（页面打不开 / 浏览器崩溃）不再 PASS；baseline 有、本次没测的 viewport/state 记为 `skipped` 并 FAIL；扫描错误的 scope 不再算 fixed。CLI 与 MCP 同步；MCP 还校验 baseline URL、空 viewports 回退默认。
- **面板降级**：sessionStorage 被禁用时不再中断（降级为无 token，开场仍能结束并移除）；错误态清空 doctor/ug 残留、`current` 置空、禁用写按钮但保留未保存勾选；写接口缺参数返回 400；REINSTALL 摘要去重、未安装时禁用。
- **训练集**：`datasets/README.md` + `datasets/labels.jsonl`（16 条脱敏标签，含真阳性与误报负样本）；原始数据只放本地 `datasets/raw/`（gitignore），不提交其他项目数据。
- 未修：CLI 参数错误码/`--out` 失败（A3/A4）、MCP 并发/协议（A6/A7）、面板 toast 顶层/安装中状态（B2/B3/B4）、引擎 R2/R3/R4/R5/R8/R9/R11（README 已知局限）。
- 自动化任务 view 只返回 id，无法确认实际运行。

## 上一阶段结果（2026-11-13，v0.0.24）

子代理独立审查（R1–R12）后的误报修复：

- **R6 祖先 disabled**：`fieldset[disabled]` 与 `aria-disabled` 容器内的控件不再参与 H4/H5/S7。
- **R10 sr-only**：1px 视觉隐藏文本不再触发 H1c/H2/S5；新增 `sr-only.html`。
- **R12 透明文字**：`color: transparent` / 渐变文字不再被 S5 误报；新增 `gradient-text.html`。
- **R1 显式关闭态**：`data-state=closed` / `pointer-events:none` 的 fixed 抽屉不再报 H3；新增 `drawer-closed.html`。
- **S7 视口外控件**：关闭抽屉 / 首屏下方控件不再要求 24px。
- 新增 4 个 fixture，回归 **44/44**；README 规则表补齐 H4-partial / S7 / S8、豁免条件与已知局限（R2/R3/R4/R5/R8/R9/R11 记录未修）。
- 自动化任务 view 只返回 id，无法确认实际运行状态（见汇报）。

## 上一阶段结果（2026-11-13，v0.0.23）

二手长列表性能与滚动底部：

- **375**：FPS 144.8，长任务 3 个、最大 **234ms**；页面高度 381,221px（862 卡单列），滚动到底部 y=380,321。
- **1280**：FPS 144.4，长任务 2 个、最大 **215ms**；页面高度 95,689px。
- 长任务超过 P1 的 150ms 阈值——真实低端机可能更差；这是数据规模（862 张卡）造成的性能风险，不修改项目。
- 滚动到底部后 **0 硬错误**；真实问题仍是 S5 商品按钮 2.43:1（×862）、S4 375 logo 竖排。
- 无代码改动。

## 上一阶段结果（2026-11-13，v0.0.22）

登录空提交状态：

- **P1**：空表单提交直接请求后端，toast “请求失败”（无前端必填校验）；375/1280 **0 硬错误**，S5 仍为 2 条（2.37:1）。
- **P2**：空表单提交无错误提示；375/1280 **0 硬错误**，S5 仍为 3 条（1.40 / 2.85 / 2.64）。
- 两者都属于体验/业务校验观察，不修改项目；本轮无代码改动。

## 上一阶段结果（2026-11-13，v0.0.21）

真实状态补充：

- **P2 注册空提交**：375/1280 均 0 硬错误；S5 仍为 3 条（黄色标题 1.40:1、灰色副标题 2.85:1、未选中 tab 2.64:1），未出现新的前端校验提示。
- **二手列表加载中**：点击后 250ms 已渲染 862 张卡片，未出现空白/空测量；0 硬错误，真实问题仍是 S5 商品按钮 2.43:1（×862）、S4 375 logo 竖排。
- 无代码改动。

## 上一阶段结果（2026-11-12，v0.0.20）

加载中 / 网络中断状态：

- 加载中（`/api/status` 延迟 2.2s）：3 个骨架、HUD `STANDBY`、无路由行，**0 findings**。
- 加载完成：HUD `DEGRADED`、路由正常，**0 findings**。
- 网络中断（`route.abort`）：HUD / 侧栏 `ERROR`、错误文案、toast 显示，**0 findings**。
- 修复一个真实 S6：375 加载中统计卡 `#stat-components-hint` 被省略号截断且无 `title`（135px > 132px）→ 四个统计卡 hint 全部补 `title`，复测 0。
- 375 / 1440 均通过。

## 上一阶段结果（2026-11-12，v0.0.19）

面板边界复核：

- 375 / 1440 APPLY 弹窗：375 下 341×277、无滚动溢出、确认按钮在视口内；1440 下 540×277；`overflow-y: auto`。
- 注入超长路径 / 超长模型名：无水平溢出，**0 findings**。
- 无代码改动。

## 上一阶段结果（2026-11-12，v0.0.18）

二手商品列表深层探测：

- 未登录 / 无后端时列表渲染 862 个 `.product-card`，但**没有图片**，数据为占位（商家 `#undefined`、¥0.00、库存“请先登录”），购买按钮 `disabled`，**没有详情入口**。
- 375 / 1280 均 **0 硬错误**；真实问题仍是 S5 商品按钮 2.43:1（×862）、S4 在 375 下 logo 竖排。
- 限制：无后端 / 账号时商品详情不可达，记录为样本边界，不修改项目。

## 上一阶段结果（2026-11-12，v0.0.17）

安装失败分支 + Toast 生命周期：

- **安装失败**：拦截 `/api/install` 返回 500 → 日志 `✗ boom`、按钮恢复为可点的“重试”、取消可关闭，无卡死。
- **Toast**：显示“已复制”、3.2s 后自动消失、连续点击复用同一元素不堆叠；显示期间页面 **0 findings**（固定浮层豁免有效）。
- 无代码改动。

## 上一阶段结果（2026-11-12，v0.0.16）

面板安装链路实测：

- **并发安装**：同时发两次 `POST /api/install`，一个 **200**、一个 **409**（`another install is already running`），串行锁生效。
- **完整弹窗流程**：APPLY → 确认 → 安装完成 → 按钮变为可点的“完成”（`disabled=false`），日志有输出；点击后弹窗关闭；安装后页面 **0 findings**。
- 无代码改动，验证既有修复。

## 上一阶段结果（2026-11-12，v0.0.15）

面板交互复核：

- **无 token 时 REINSTALL 仍可点**（点完才 403）→ 已修：与 APPLY 一起禁用，加 title 与禁用视觉。
- 键盘：打开 APPLY 弹窗焦点落在“取消”，Esc 关闭并回到 APPLY，取消按钮正常。
- 复制：剪贴板内容正确、有“已复制”提示；REFRESH 后 HUD / 侧栏 / 统计保持正确。
- 无 token：banner 显示、APPLY / REINSTALL 均禁用。

## 上一阶段结果（2026-11-12，v0.0.14）

禁用控件豁免：

- **H4 / H5 / S7 统一跳过 `disabled` 与 `aria-disabled="true"` 控件**：二手商品列表的“缺货”按钮被徽标/裁剪覆盖时不再误报；小尺寸禁用按钮也不再要求 24px 触控目标。
- 新增 `disabled-controls.html` fixture（禁用小按钮 + 被覆盖的禁用按钮，期望 0/0），回归 **40/40**。
- 被扫描项目源码未改动。

## 上一阶段结果（2026-11-12，v0.0.13）

面板视觉复核（6 个状态截图）：

- 1440 静态、APPLY 弹窗、REINSTALL 弹窗、无 token 375、错误态 1440、开屏 1440 逐张核对：布局、弹窗位置、错误态重置、开屏遮罩均正常；本轮 0 findings。
- 修一个移动端视觉问题：375 下品牌 `MODEL-ROUTER` 被挤成两行 → 改为 `nowrap` + `flex: 0`，导航继续横向滚动；复测单行。
- 无引擎改动。

## 上一阶段结果（2026-11-12，v0.0.12）

真实注册 / 商品列表状态 + 渐变 S5 回退：

- **P1 注册空提交**：0 硬错误；2 条 S5（副标题 / 分隔符 2.37:1）。
- **二手商品列表**：0 硬错误；S5 商品按钮白字紫底 2.43:1（×862）、S4 在 375 下 logo 竖排；首屏商品按钮 disabled（缺货），无法进入详情，未强测。
- **渐变 S5 回退**：尝试支持渐变后，真实页面 `.products h2` 报 1.22:1 误报（渐变被卡片 / 遮罩覆盖，computed 颜色不是可见色）。按“误报优先”回退到纯色背景；删除渐变 fixtures；回归 **39/39**。
- 被扫描项目源码未改。

## 上一阶段结果（2026-11-12，v0.0.11）

S5 渐变背景支持（保守实现）：

- 不再“遇渐变直接跳过”：从 computed `backgroundImage` 提取所有**不透明**颜色 stop，取与文字对比度最差的一档；图片或含半透明 stop 的渐变仍跳过，避免合成误判。
- 新增 `gradient-contrast.html`（报 S5）与 `ok-gradient.html`（通过）；回归 **42/42**。
- 真实页面复测 P1 / P2：S5 仍为 2 / 3 条，与实现前一致，**无新增误报**；两页背景均为纯色。
- 已知局限：图片背景、半透明渐变、多层背景叠加仍跳过。

## 上一阶段结果（2026-11-12，v0.0.10）

面板全状态回归 + H4 吸顶修正：

- **面板 17 个测量状态全部 0 errors / 0 warnings**：静态（375/768/1440）、APPLY 弹窗、REINSTALL 弹窗、开屏、`#manage` / `#doctor` 锚点、500 错误态、无 token。
- **H4 修正**：吸顶头部（sticky）覆盖的控件不再判“永久不可点”——滚动即可到达；新增 `sticky-cover.html`，回归 **39/39**。此前跳到 `#manage` 时命令卡 COPY 被 HUD 盖住会误报 H4。
- **S7 商品列表**：二手列表 375/1280 均 0 命中；**S8** 已在 v0.0.9 修复。
- **已知局限**：S5 对比度对渐变/图片背景仍直接跳过（未实现解析，避免误报）。

## 上一阶段结果（2026-11-12，v0.0.9）

S7 商品列表 + S8 真实锚点：

- **S8 真实命中**：面板 `#routing` 在 375px 下 HUD 换行后高 65px，`scroll-margin-top: 64px` 不足，目标标题被压住 6px → S8 报出；把移动端 `scroll-margin-top` 调到 76px 后复测 **0**。1440px 通过（52px HUD / 64px margin）。
- **S7 商品列表**：二手点击进入商品列表后 375/1280 均 **0 命中**（商品按钮 ≥24px），零噪声。
- 被扫描项目源码未改动；只改面板自身 CSS。

## 上一阶段结果（2026-11-12，v0.0.8）

S8 锚点遮挡 + S7 真实项目验证：

- **S8**：URL 带 hash 时，若目标元素被吸顶 / 固定头部盖住（target top < header bottom），报疑似并提示加 `scroll-margin-top`；新增 `anchor-sticky.html`（报 S8）与 `ok-anchor.html`（`scroll-margin-top` 通过）。回归 **38/38**。
- **S3 扩展**：sticky 吸顶元素与正文的叠加不再重复报文本重叠（S8 已经报过根因）。
- **S7 真实项目**：P1 / P2 / P4 / P3 四个登录页，375/1280 全部 **0 命中、0 误报**——这些页面按钮均 ≥24px；S7 只在故意 18×18 的 fixture 上命中。
- 被扫描项目源码未改动。

## 上一阶段结果（2026-11-12，v0.0.7）

触控目标规则 + 面板错误态实测：

- **S7**：可见交互控件小于 24×24 报疑似；checkbox / radio 用关联 label 的尺寸，inline 文本链接豁免。新增 `broken-touch.html`；正常 fixture 的 23px 默认按钮补到 26px；回归 **35/35**。
- **面板错误态**：拦截 `/api/status` 返回 500，375/1440 下 HUD / 侧栏变 ERROR、统计卡重置为 —、错误文案正确，**0 findings**；COPY 按钮从 23px 补到 26px，开场 SKIP 同步补高。
- **S3 修正**：固定浮层（toast / tooltip）覆盖正文不再被当成文本重叠误报。
- 被扫描项目源码未改动；只改 ui-guard 引擎与测试，以及面板自身的按钮尺寸。

## 上一阶段结果（2026-11-12，v0.0.6）

重复报告聚合 + 两个真实交互状态：

- **新增状态**：P4 登录空提交（错误提示 / message）、P3 商品列表（点击进入）。两者均为 0 硬错误。
- **S5 聚合**：同 `规则 + selector` 的重复发现合并为一条并标 `×N`；二手商品列表从 20+ 条重复变成 1 条（**×862**），P4 错误提示变成 **×2**。报告体积显著下降，兑现“只回结论、不塞上下文”的约束。
- **真实问题（只记录，不修改项目）**：P4 footer 2.43–2.54:1、表单错误 2.78–2.90:1、message 2.61:1；二手商品按钮白字紫底 2.43:1（×862）、375 下 logo 竖排、状态 chip 竖排（×3）。全部为 S4 / S5 真阳性。
- 回归 **33/33**，无新增硬错误。

## 上一阶段结果（2026-11-12，v0.0.5）

真实登录 / 注册态扩展，修掉一个 H5 误报：

- **新增真实状态**：P1 登录页、P1 注册弹窗（375/1280/1440）；P2 登录页、注册标签（375/1280）。修正后全部 **0 硬错误**。
- **H5 模态豁免**：P1 注册弹窗打开时，背景登录框的 input 与弹窗 footer 按钮在几何上重叠（83% / 37%），H5 原先把它们当成真实碰撞。修复：模态打开时只比较模态内部控件；新增 `modal-overlap.html` fixture（关闭态报 H5、打开态不报），回归 **33/33**。
- **真实问题（只记录，不修改这些项目）**：P1 登录页副标题 / 分隔符对比度 2.37:1；P2 登录页黄色标题 1.40:1、灰色副标题 2.85:1、tab 2.64:1。均为 S5 真阳性，对比度规则有效。
- 本轮只改 ui-guard 引擎与测试，被扫描项目源码一行未动。

## 第四阶段结果（2026-11-12，v0.0.4）

面向真实交付的验收与面板自检完成：

- **面板自身验收**：7 视口静态 + 开屏 + 应用弹窗 + 重装弹窗全部 0 错误 0 警告；新增 `REINSTALL` 入口（按当前安装状态重装，不改变勾选），弹窗标题/摘要与 `APPLY` 区分。
- **第 4 个真实样本 P1（Vue 3 + Vite）**：构建后扫描 375/1280/1440，**0 硬错误**；S5 抓到 2 处真实低对比度文本（登录页副标题与“或”分隔符，2.37:1，截图核对），说明对比度规则在真实页面上不是噪声。
- 真实项目样本从 3 个扩到 4 个，硬错误误报仍为 0；未新增规则。
- 已安装副本（`~/.claude/plugins/model-router`）已重装，包含最新面板、`/ui-check`、`ui-auditor`。

## 0. 第三阶段结果（2026-11-12，v0.0.3）

agent 工作流接口完成，**MCP 6/6 断言通过**：

- **零依赖 MCP stdio server**（`ui-guard mcp`）：暴露 `ui_scan` / `ui_verify` 两个工具，几何数据落盘到系统临时目录，回给 agent 的只有精简摘要 + 报告路径（兑现上下文成本约束）。
- **验收协议内嵌在工具描述里**：扫描 → 修复 → verify 回归 → 最多 3 轮，未收敛则停止并把完整报告交还人类。轮数兜底不再依赖 agent 自觉。
- **端到端模拟 agent 调用**：JSON-RPC 握手、tools/list、ui_scan 检出 H3 并返回真实 baseline 路径、ui_verify 对未修复页判 FAIL（1 persisting）、对修复页判 PASS（1 fixed）全部通过。
- **真实项目打开态实测**：P3 点击"注册"后进入"选择登录入口"页，375/1280 双视口扫描零硬错误、零警告，截图人工核对确认渲染完整——交互扫描在真实 SPA 上不产生误报。
- 修复一个真实 bug：CLI 重构后 `mcp` 分支继续执行 URL 校验导致启动崩溃，被 MCP 测试第一时间抓到（说明测试链路有效）。

**下一步**：P5 / DMR 审查阶段集成（编排层薄引用，检测逻辑不进 router 仓库）。

---

## 0.1 第二阶段结果（2026-11-12，v0.0.2）

新增两项能力，**25/25 断言全绿**：

- **声明式交互**：`--actions "click:#btn;hover:.tip"`，每个动作产生独立测量状态。`broken-interactive` 中气泡/提示仅打开态越界——baseline 干净、打开后 H3 精确检出；`ok-interactive` 全状态零误报。证明"只测默认态会漏报"的问题已解决。
- **回归对比（verify 命令）**：按 `视口|状态|规则|selector` 指纹对比两次扫描，输出 `N new / M persisting / K fixed` 增量摘要，只打印 new+persisting 明细（控制 agent 上下文膨胀）。CLI 端到端验证：未修复 → `VERIFY FAIL (1 persisting)`；修复后 → `VERIFY PASS (1 fixed)`。agent 修复闭环的引擎侧已就绪。
- 过程中修复一个流程缺陷：交互状态间污染（前序打开的抽屉遮挡后续 hover 目标导致超时）→ 每个交互状态从干净页面重载开始。
- 一个有意义的检出：`ok-interactive` fixture 自身因 `content-box` 导致抽屉超视口 32px，被 H3 正确抓到（修的是 fixture，引擎判断准确）。

**下一阶段入口**：agent 工作流封装（验收子代理 + 最大轮数兜底，引擎已提供所需的退出码与增量输出）→ 扩大真实项目样本 → P5/DMR 集成。

---

## 1. 验证对象与定位

## 1. 验证对象与定位

面向 AI 生成前端的**确定性布局验收引擎**：不依赖模型肉眼，用浏览器几何测量在交付前判断"页面是否客观存在布局错误"。职责边界：引擎判断对错，agent 负责修复；硬错误要求零误报，疑似问题只出证据。

## 2. 验证方法

- **受控测试集**：8 个带标注 fixture，`ok.html` 埋入 10 种刻意设计（badge 重叠、省略号、line-clamp、横向滚动区、两种关闭态抽屉、居中按钮组、重叠头像、装饰光晕、装饰裁剪、刻意竖排）作为误报陷阱；`modal.html` 验证模态背景豁免；6 个 bug 页各登记期望检出的规则，逐视口精确断言。
- **真实项目实测**：本机 3 个真实前端项目的构建产物（P3、P2-Data-System、P4_Management_System），375 / 1280 双视口扫描，**全部 finding 与页面截图逐条人工核对**。

## 3. 结果

### 受控测试集：16/16 断言通过

| 规则 | 内容 | 检出 |
|---|---|---|
| H1 | 页面级水平溢出 | ✓（375 报、1280 自动通过） |
| H1c | 文本横向裁剪（非省略号） | ✓ |
| H2 | 文本纵向裁剪（非 line-clamp） | ✓ |
| H3 | 浮层/气泡越出视口 | ✓ |
| H4 | 按钮被遮挡不可点（命中测试实测） | ✓ |
| H5 | 可交互元素互相重叠 | ✓ |
| S1 | 字体加载失败（疑似层） | ✓ |
| S4 | 文本挤压成单字竖排（疑似层） | ✓ |

误报陷阱全部正确豁免，正常页双视口零硬错误、零警告。

### 真实项目：误报与漏报各抓到一类，修复后收敛

| 项目 | 初测 | 截图核对结论 | 修复后 |
|---|---|---|---|
| P3 | 375: 3 errors；1280: 2 errors | **全部误报**（装饰光晕越界 ×2、hero 装饰裁剪 ×1） | 双视口 **0 errors**；S4 抓到**真实缺陷** 4 处 |
| P2-Data-System | 0 findings | 登录页渲染完整，真通过 | 0 findings |
| P4_Management_System | 0 findings | 登录页渲染完整，真通过 | 0 findings |

**关键证据**：P3 在 375 视口下 logo 被 flex 挤压成单字竖排、状态标签文字竖排（截图确认，1280 下正常）——初测引擎漏报，新增 S4 规则后精确捕获 4 处（logo 22px 宽/4 字、状态标签 17px 宽/3 字 ×3），且 1280 无误报。这正好覆盖用户最初提出的"换行、挤占错位"痛点。

### 验证过程中修复的引擎缺陷

1. `elementsFromPoint` 返回该点全栈而非仅栈顶，导致遮挡判断恒真 → 改为判定栈顶是否为自身/子元素。
2. H3 未豁免纯装饰 fixed 元素（ambient glow 是业界常见写法）→ 无文本且无可交互后代的 fixed 元素不报。
3. H1c 对无文本容器（hero 装饰裁剪）误报 → 与 H2 统一限定"含直接文本节点"。

## 4. 已知局限（下一阶段必须面对）

- 真实项目仅覆盖 SPA 首页/登录页静态态，**气泡/抽屉打开态需要声明式交互触发**（未实现）。
- 导航组整体换行（各成员仍横排）S4 抓不到，仅覆盖极端挤压形态。
- S2（对齐偏差）信噪比差，已在 bug 页观察到噪声，可能砍除。
- shadow DOM、iframe、canvas、动画中间态未覆盖。
- 样本量小（3 个真实项目），零误报结论需要更大样本持续验证。

## 5. 结论与建议

核心假设全部得到初步证明：**确定性几何测量能在真实 AI 生成页面上做到硬错误零误报，且疑似层能捕获真实响应式缺陷**。误报是最大风险这一预判被实测确认（初测 5 条硬错误全是误报），同时也证明误报可通过"意图豁免规则"系统性收敛。

建议按既定顺序推进：
1. 声明式交互（"点击 X 后测 Y"），覆盖气泡/抽屉打开态；
2. agent 验收闭环：子代理隔离 + 精简报告 + 修复后回归对比 + 最大轮数兜底；
3. 扩大真实项目样本，持续补意图豁免规则；
4. 以上稳定后再做 P5 / DMR 审查阶段集成。

## 6. 工程说明

- 扫描：`node bin/ui-guard.js scan --url <url> [--viewports 375,768,1280] [--actions "click:#btn"] [--out report.json]`，退出码 0=通过 / 1=有硬错误。
- 回归：`node bin/ui-guard.js verify --url <url> --baseline <report.json>`，退出码 0=无新增/残留错误。
- MCP：`node bin/ui-guard.js mcp`（stdio）。Claude Code 接法：`claude mcp add ui-guard -- node <绝对路径>/bin/ui-guard.js mcp`；其他宿主在对应的 MCP 配置里写同样的 command/args。
- 测试：`npm test`（fixtures 自动断言）+ `node test/run-mcp.js`（MCP 端到端）。
- 环境变量 `UI_GUARD_CHANNEL=chrome|msedge` 可直接使用本机浏览器，无需下载 Chromium。
- 目录：`src/`（引擎 + MCP）、`bin/`（CLI）、`fixtures/` + `test/`（回归测试集，**属于基础设施，保留**）。
