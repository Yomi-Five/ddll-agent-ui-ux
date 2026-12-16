# 局部改稿轻量执行清单（省 Token 快速通道）

适用于：改字、改选项、增删局部交互/状态、既有画板微调。**本清单已合并核心硬门禁，局部改稿无需再加载 `plugin-api-notes.md`、`figma-workflow-tools.md`、`design-error-prevention.md` 或 `content-preservation.md`。**（仅当涉及整页新设计、表格创建、建库或复杂迁移时才按 `SKILL.md` 路由表加载完整文档。）

## 1. 边界与锁定协议
- **只改点名项**：未提及的文案、样式、结构、布局全部锁定，禁止自动美化或重构。
- **来源优先级**：用户最新要求定边界；样式与未改内容 `旧稿 > PRD > HTML`；业务/字段/状态以 PRD 为准。无双需求不出设计稿。
- **删废弃层**：废弃或替换的非实例图层直接 `remove()`，禁止用 `visible = false` 留作垃圾层。

## 2. 组件、样式与排版红线
- **改源母组件，严禁解组**：绝对禁止 `detachInstance()` 或把实例退化为 `FRAME` 手画。组件变更追溯至源文件母组件；未发布组件通过原生复制保留实例关联。
- **先查资产再写**：新增/改样式先从同画板参考节点反查真实组件 `key`、颜色变量/Paint Style ID、`textStyleId`；禁止写 RGB 死色或裸 `fontSize`。
- **布局规则**：普通内容流用自动布局（Console 建自动布局用 `figma.createFrame()` + `layoutMode`，不用 `createAutoLayout()`）；图文直接父容器交叉轴设 `CENTER`；禁止创建「弹性区域」空层；绝对定位浮层放进自动布局父级时必设 `layoutPositioning = 'ABSOLUTE'`。
- **金额规范**：本轮人民币补 `¥`，负数为 `-¥金额`，不重复符号。

## 3. 工具与字体直写（核心省 Token 路径）
- **优先检测本机 Console Bridge**：先用 `figma_get_status` 看目标 `fileKey` 是否在 `connectedFiles` 中：
  - **已连接**：局部改稿直接用 `figma_execute(fileKey)` 一步加载目标本机字体（如 `PingFang SC`）写入内容并保留/恢复 `textStyleId`，**无需加载官方 `figma-use`/`figma-generate-design` 或两阶段换字**（写完即终稿字体）。注意不改动用户当前选区/视口。
  - **未连接**：改走官方 MCP `use_figma`，新增/编辑文字暂用 `Noto Sans SC` 并记录原 `textStyleId`，待连上 Console 后统一恢复。

## 4. 合并验收与控量截图
- **读写合并**：在写入脚本末尾一并返回变更节点 ID、文本/字体/样式读回及受影响画板/行间距重叠检查，减少多轮往返。
- **控量截图**：默认仅在**最终修改完成后**对关键改动画板截 1 次图（`maxDimension: 1000`），避免中途反复全页高清截图；仅当返修时补截受影响单张画板。
- **交付链接**：统一附 `skip_desktop_redirect=1`。
