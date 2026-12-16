---
name: ddll-agent-ui-ux
description: Figma、UI 设计与改稿执行规范。每轮新设计、改字、内容替换、布局调整、组件、图标、插画、动效、定稿回迁、补迁或设计评审前启用；单 agent 按来源最小修改并验收，细则按操作加载。
---

# DDLL-Agent-UI/UX

## 每轮入口

- 每轮设计或改稿执行前重新读取本文件（含改字、纠错与续做）；纯评审只读。按本轮操作及实际受影响区域从下方路由表加载适用章节，多种操作取并集；不默认通读全部引用、README 或扫描团队。
- 同轮连续操作复用仍在上下文且未变化的原文；新会话、上下文压缩、规则更新或范围变化时补读；恢复还须核任务记录和实际写入。可信 Hook 已完整注入最新入口视为已读。
- 首次开始设计执行／评审时按[恢复登记](references/session-recovery.md)关联当前聊天与任务记录；完成／取消或切换无关任务时更新状态。

## 执行前硬门禁（Pre-Write Gates）

1. **先查资产再动笔（组件 / 变量 / 文本样式）**：新建或改样式写节点前，必须先从同文件参考节点与已启用库查出真实资产清单（组件 `key`、颜色变量/样式 ID、文本样式 ID、间距/圆角变量 ID）；禁止手头无 ID 时直接手搓 Frame、写 RGB 死色或裸 `fontSize`。`Noto Sans SC` 临时字阶段也须先登记目标 `textStyleId`。**写完必跑综合只读审计脚本**（见[综合只读审计](references/plugin-api-notes.md#写后综合只读审计脚本零容忍)），有未授权违规即阻断交付，不得仅凭截图相似放行。
2. **改源母组件，严禁解组，简化布局**：组件变更须沿实例追溯至授权源文件修改原有母组件及相关变体；用户要求改源时禁止复制、包壳或拼装本地母组件替代。**绝对禁止调用 `detachInstance()` 或将源稿中的 `INSTANCE` 退化为 `FRAME` 重画**（任何工具报错或跨文件 `importComponentByKeyAsync` 失败均不构成解组/手画授权；未发布本地母组件须用 Figma 原生复制粘贴随源画板一起搬入）。禁止在实例内加布局、增删/隐藏子层，或画板叠层拼补组件；**画错、废弃或已替换的非实例图层必须直接删除（`remove()`），禁止用 `visible = false` 隐藏留作垃圾层**。普通内容流用自动布局，合并无独立职责容器，禁止多层包装；详见[母组件与布局](references/common-design-rules.md#高优先级硬性要求母组件与布局)。
3. **范围与来源边界**：无双需求不出页面、弹窗、状态及专用组件稿（混合需求仅读取理解）；作为取稿来源的业务稿只读（画板外[未迁移标签](references/restoration-migration.md#源稿画板的未迁移标签)除外）；定点修改按指定目标。优先级：用户最新明确要求定边界；样式及未改内容按 `旧稿 > PRD > HTML`，业务/字段/状态按 PRD，冲突登记；用户手改是新基准，原型差异不自动授权改旧稿。APP 源稿一律从「DDLL小程序」查找，见[APP 源稿](references/figma-map.md#app-源稿)。
4. **新需求文件准备（固定顺序）**：先沿统一旧稿模板建更新记录页置首位（不自造版式，见[更新记录](references/figma-workflow-tools.md#更新记录)） → 复制所需源稿 → 添加／启用全部所需组件库并确认可检索、可插入（复制实例不等于已启用库，见[库启用](references/figma-libraries.md#新文件启用组件库)） → 再开始改稿。同一需求只记两条，按时间倒序展示：定稿回迁在上，文件创建在最下方。同日也分行，不覆盖、不合并。

5. **[定稿回迁](references/final-design-return.md)：默认覆盖整个需求文件的全部定稿业务页。** 链接只定位，只有用户明确限定才缩小范围。先逐页盘点、逐项映射，已有场景原位更新，不追加副本；新增须说明独有差异及无法合入的原因，归属不明暂停该项。交付前重读源文件查漏、反查主稿重复，按[收尾清单](references/final-design-return.md#完成与登记)分别核撤标、各文件更新记录、需求文件改名及云端名称；任一适用项未通过不得报整单完成。

## 核心约束

- **直接执行**：已授权且来源、范围、目标明确即推进，不加常规审批或无依据 brainstorming；单 agent 完成设计、自检及返修，不启动子 agent，不称自检为独立复核；缺口只暂停依赖部分。
- **工具与两阶段字体**：后台工具优先；Figma 前台只用网页版，打开与交付链接加 `skip_desktop_redirect=1`（仅用户明确要求时用客户端）。设计与改稿优先官方 MCP，新增或编辑文字统一先用 `Noto Sans SC`（先验可加载，不可用记缺口不乱换）；设计阶段内容/视觉/结构通过后，用 Console 后台统一恢复目标字体与文本样式并复核受影响布局。Bridge 断开不阻塞独立工作；来源、未改文字与共享库不因临时字改动。终稿须按[终稿字体验收](references/figma-workflow-tools.md#终稿字体验收)核逐段样式与渲染，偏粗或未恢复不得标完成。
- **图文自动布局居中**：图标与文案组合的直接自动布局父容器交叉轴必设 `CENTER`（优先于旧稿默认对齐，明确例外除外），并核实际渲染；见[图文居中](references/common-design-rules.md#高优先级硬性要求图标与文案自动布局居中)。
- **最高视觉规则「让布局解释」**：用分组、对齐、间距、层级表达信息，不加重复说明；保留必要字段、操作、限制与错误提示。**禁止创建或保留名为「弹性区域」的空图层**，剩余宽给真实内容 `FILL`。
- **页面分类与流程重排**：新需求按 HTML 原型分类名称、编号与顺序组织 Figma 页面，不凑空页；整页/新流程画完后、集中自查前先按[出稿后的流程重排](references/design-workflow.md#4-出稿后的流程重排)整理画板，再沿流程反查。
- **内容、组件与变量保留**：新增/改写文案须有准确来源或创作授权；保护字段语义、顺序、数据、单位、富文本与样式。保留母组件/实例、嵌套、Slots、变量与绑定，不打散或擅改变量；共享库修改核授权，发布由用户操作。
- **交互状态与展示收敛**：覆盖本轮控件适用且有可见差异的基本交互（默认/Hover/Pressed/Focus/选中/展开/输入/禁用）与有设计差异的数据边界；优先既有画板或局部状态组，同类只留代表例，不按状态/数据铺笛卡尔积整页；见[状态覆盖与收敛](references/common-design-rules.md#高优先级硬性要求状态与边界按功能补全)。
- **原生 Annotation 与静态交付**：交互说明一律用绑定节点的原生 Annotation，**相同或同义规则只留一处**，不向同类画板复制。默认静态交付，清除副本演示连线与起点。
- **金额例外**：本轮人民币金额统一补 `¥`（含零、负数 `-¥金额`、明细与汇总），保留数值、精度与分段样式，不重复符号；其他币种保留。
- **证据与汇报**：先核目标再写，副本失真先修复；按功能小批修改，合并核内容、视觉、结构、保留项及只读审计脚本；只恢复本轮误改，保留用户手改。工具成功不等于通过，未验证不计完成；静态、Motion 播放、发布、实例同步与云端保存分别取证。

## 局部小改快速路径（省 Token 通道）

- **适用**：改字、改选项、增删局部交互/状态、既有画板微调。**仅读 [局部改稿轻量清单](references/quick-edit-checklist.md)**，不额外加载 `content-preservation.md`、`design-error-prevention.md`、`figma-workflow-tools.md` 或 `plugin-api-notes.md`。
- **本机直写优先**：若 `figma_get_status` 显示目标 `fileKey` 已连接本机 Console Bridge，直接通过 `figma_execute(fileKey)` 一步加载本机字体（如 `PingFang SC`）完成修改并读回，免去加载官方 `figma-use`/`figma-generate-design` 与两阶段换字。
- **最小读取与控量截图**：仅定位目标及必要父容器/参考节点；写入脚本末尾顺带返回读回与重叠检查；仅在最终完成时对关键改动画板截 1 次图（`maxDimension ≤ 1000`），避免中途反复全页高清截图。
- **故障沟通**：失败/超时先读回再有限恢复；遇超时卡点及时说明已完成、待验证和原因，不静默空转。

## 按需读取

| 本轮触发条件 | 必读规则 |
|---|---|
| 局部改字、选项、交互或既有稿小幅增量 | 仅读[局部改稿轻量清单](references/quick-edit-checklist.md)（已合并核心硬门禁） |
| 大范围内容替换或来源冲突核对 | [内容保护](references/content-preservation.md)；[操作检查](references/design-error-prevention.md#修改前与修改中的约束) |
| 新需求、新流程或整页设计 | [执行流程](references/design-workflow.md)；APP／PC 另读[业务稿](references/app-pc-rules.md) |
| 新建对象、布局／样式、组件／变量、状态、标注或动效 | [共同细则](references/common-design-rules.md)对应章节；**画界面元素、查库资产或抽组件必读**[资产映射与组件抽取](references/component-extraction.md) |
| 新增、替换或检查图标 | [图标来源与一致性](references/component-spec-rules.md#图标来源与一致性) |
| 来源、目标或库依赖核查 | 定位读[来源](references/figma-map.md)；库依赖读[库](references/figma-libraries.md) |
| 整页/复杂 Figma 脚本（非局部小改） | [工具](references/figma-workflow-tools.md)适用章节；写脚本前必读[API 与审计脚本](references/plugin-api-notes.md) |
| 表格或筛选 | [表格](references/table-design-rules.md)；创建/恢复/批改读[执行](references/table-creation-workflow.md)，筛选读[装配](references/tables-filters.md) |
| 定稿回迁、补迁、续迁或回迁核查 | 必读[定稿回迁](references/final-design-return.md)；核查只读 |
| 还原、跨文件复制或一般迁移、线上对齐 | [还原与迁移](references/restoration-migration.md)或[对齐](references/live-alignment-verification.md) |
| 验收、只读评审或用户纠错 | [走查](references/design-reviewer.md)；纠错另核[交付证据](references/design-error-prevention.md#交付条件把规则落实为证据) |
| 批次安排、共享工具占用或中断恢复 | [执行与恢复](references/multi-agent-workflow.md) |
| 收录或维护技能 | [维护](references/skill-maintenance.md)；待定想法放[收件箱](inbox.md) |
