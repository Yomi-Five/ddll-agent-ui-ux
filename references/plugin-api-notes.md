# Plugin API 技术细节

写 Figma 脚本前读。具体能力与参数以当前工具文档和 figma-use 为准，两者冲突时以它们为准。本文件只记长期有效的行为，不记项目 ID 与报错流水。工具分工另见 [工具与流程](figma-workflow-tools.md)。

## 脚本与原子性

- 脚本仅在**未捕获**异常时整体回滚。对每项加 try/catch 后，捕获前的修改会保留，留下半迁移节点。多步修改不要吞异常继续，除非恢复路径明确。
- 可选覆盖先判断再设，如 `if (x !== undefined)`；把 `characters` 设为 undefined 会抛错。
- 每次写入返回创建／修改的节点 ID，长任务把导入的 key、样式 ID、节点 ID 和未决缺口记到任务记录。
- 写入失败或超时可能已部分完成，先从稳定根查，再补缺。
- 编辑或切换实例内被隐藏的层时，脚本顶部设 `figma.skipInvisibleInstanceChildren = false`，否则 `findOne/findAll/children` 会跳过 `visible=false` 的层，表现为查不到。
- **双 MCP 兼容与稳定分工**：`figma.createAutoLayout()` 仅官方 `use_figma` 支持，Console（`figma_execute`）会报错，建自动布局统一用 `figma.createFrame()` + `layoutMode`；远程 `importComponentByKeyAsync` / `importStyleByKeyAsync` / `importVariableByKeyAsync` 在 Console 易超时，应固定走官方 `use_figma`，Console 只做本机字体恢复与原生截图。
- **循环内切组件防 ID 失效**：在 `findAll` / `findAllWithCriteria` 循环中调用 `swapComponent` 或 `setProperties` 会使同批后续嵌套子节点 ID 失效；改为直接遍历 `.children`、单次命中即 `break`，或变更后重新定位。
- **绝对禁止 `detachInstance()`**：任何脚本中一律禁止调用 `detachInstance()`。需要调整实例结构时，优先切变体、改 `componentProperties`、填 `Slot` 或回源改母组件；跨文件遇到未发布本地母组件（`importComponentByKeyAsync` 报 `not found`）时，用 Figma 原生复制粘贴随源画板一起搬入，禁止改用 `createFrame()` 照抄重画。

## 字体

- 本机 Console 路径可用本机字体；官方 MCP `use_figma` 使用云端运行环境，仅安装在电脑上的字体不能据此视为可用。账号侧字体及其他可用字体按当前官方文档与实际加载结果确认，不固化为“仅 Google Fonts”。
- 新需求设计与既有稿修改的新增或需编辑文字先用 `Noto Sans SC`；family 固定，style／字重取实际字体列表中的可加载值，不猜写名称或自行改用其他 family。`await figma.loadFontAsync(fontName)` 后设临时 `fontName` 并写内容；同时保留目标字体／文本样式、文字区间与原绑定对应关系。临时用字范围沿[工具与流程](figma-workflow-tools.md#字体默认值与可见差异)，不改未授权文字或共享库定义。
- 设计与改稿阶段保持 `Noto Sans SC` 可编辑，不在每次写完后立即套回目标字体／样式；保留目标字号、行高及分段样式。**注意：给文本赋 `fontName` 会清空 `textStyleId`**，因此切临时字前须先记录逐段 `textStyleId` 映射；阶段检查通过后，在 Console 后台加载目标字体并按分段调 `setRangeTextStyleIdAsync` 恢复（禁止对富文本整段调 `setTextStyleIdAsync` 冲掉局部加粗或高亮色），再复核受影响布局与换行；终稿不留未说明的临时字体。
- 组件文字优先通过已绑定的 TEXT 属性设置。字体不可用导致属性写入失败时，仅在已授权临时用字的目标副本内按段处理实际文本，保留 `componentPropertyReferences`、实例关联和覆盖；完成后读回属性与显示一致，不直接修改库母组件或打散实例绕过限制。
- 固定宽按钮内的文字：按钮固定宽，文字 FILL 宽并居中；Hug 宽文字用回退字体测宽，换真实字体后会偏。
- 主组件内改 `textAutoResize` 后，需对各实例受影响文本重设 characters，否则宽度滞后而溢出。
- `swapComponent` 保留的文本覆盖不需要再加载字体。

## 布局

- `resize(w, h)` 会把自动布局尺寸模式重置为 FIXED，之后重新设 `primaryAxisSizingMode` 与 `layoutSizing*`，否则节点塌缩。
- `layoutSizingHorizontal/Vertical` 的 FILL／HUG 要在 `appendChild` 进自动布局父级**之后**设。需要撑开剩余宽时，把 FILL 设在真实文案或控件上，**不要创建名为「弹性区域」的空 Frame**。
- 文本节点没有内边距：外包自动布局框，给框设内边距。
- `figma.createFrame()` 默认 `clipsContent = true`；无滚动、遮罩等理由时设为 `false`。
- 头部或底部描边设 `strokesIncludedInLayout = false`，避免 1px 描边把 56 的栏撑成 57。
- 自动布局流内的 1px 强调线夹在有边框的行之间会显得约 2px：改为 `layoutPositioning = 'ABSOLUTE'`，压在共享边框上（`y = 行底 - 0.5`）。
- 手搭表格插列时，要同步右移插入点右侧所有绝对定位子层（说明、覆盖矩形），改前改后各截图。

## 节点、克隆与 Section

- Section 内框架 `clone()` 可能落到页面根：始终 `section.appendChild(clone)`，重设相对 Section 的 x/y，并读 `clone.parent.id` 确认。
- Section 截图只含它的**子节点**，需要时先重新归入 Section。
- Section 没有自动适应尺寸：自行算子节点包围盒再设位置和尺寸。
- 新克隆框架上 `findOne` 对实例内部可能返回 null，直接遍历 `.children`；节点名重复时从具体容器内查找。
- 把文本层移入组件内新框架会丢失其 `componentPropertyReferences`：重新绑定，并核实例仍显示各自覆盖的文本。
- 不要把带布局特定覆盖的实例（如仅上下描边、圆角 0 的通栏提示）克隆到别的场景，改为新建该变体的实例。
- 未发布组件不能按 key 导入，可取现有实例的主组件或克隆现有实例。

## 变量与绑定

### 标准调用范式（写节点前先查、写时直接绑）

1. **优先从同文件参考节点反查真实资产**（比盲搜库更准；同时输出语义名称与 ID，避免盲猜 ID 绑错语义色）：
```js
// 从参考画板/节点提取组件 key+变体属性+尺寸、颜色变量/样式(含语义名)、文本样式(含名)、间距/圆角变量(含名)
const ref = await figma.getNodeByIdAsync(REF_ID);
const used = {
  components: new Map(), colorVars: new Map(), paintStyles: new Map(),
  textStyles: new Map(), layoutVars: new Map()
};
const recordVar = async (map, id) => {
  if (!id || map.has(id)) return;
  const v = await figma.variables.getVariableByIdAsync(id);
  map.set(id, v?.name || id);
};
const recordStyle = async (map, id) => {
  if (!id || map.has(id)) return;
  const s = await figma.getStyleByIdAsync(id);
  map.set(id, s?.name || id);
};
for (const n of ref.findAll()) {
  if (n.type === 'INSTANCE') {
    const main = await n.getMainComponentAsync();
    if (main?.key && !used.components.has(main.key)) {
      const props = {};
      for (const [k, v] of Object.entries(n.componentProperties || {})) props[k] = v.value;
      used.components.set(main.key, {
        name: main.name, size: `${Math.round(n.width)}x${Math.round(n.height)}`, props
      });
    }
  }
  for (const [prop, styleProp] of [['fills', 'fillStyleId'], ['strokes', 'strokeStyleId']]) {
    if (prop in n && Array.isArray(n[prop])) {
      for (const p of n[prop]) if (p.boundVariables?.color?.id) await recordVar(used.colorVars, p.boundVariables.color.id);
    }
    if (styleProp in n && typeof n[styleProp] === 'string' && n[styleProp]) {
      await recordStyle(used.paintStyles, n[styleProp]);
    }
  }
  if (n.boundVariables) {
    for (const k of ['itemSpacing', 'paddingLeft', 'paddingRight', 'paddingTop', 'paddingBottom', 'topLeftRadius']) {
      if (n.boundVariables[k]?.id) await recordVar(used.layoutVars, n.boundVariables[k].id);
    }
  }
  if (n.type === 'TEXT') {
    for (const seg of n.getStyledTextSegments(['textStyleId', 'fillStyleId', 'fills'])) {
      if (seg.textStyleId) await recordStyle(used.textStyles, seg.textStyleId);
      if (seg.fillStyleId) await recordStyle(used.paintStyles, seg.fillStyleId);
      if (Array.isArray(seg.fills)) {
        for (const p of seg.fills) if (p.boundVariables?.color?.id) await recordVar(used.colorVars, p.boundVariables.color.id);
      }
    }
  }
}
```

2. **组件实例化、颜色（变量 / Paint Style）、文本样式与间距绑定的标准写法**（禁止手写 RGB 死色、裸 `fontSize` 或沿用错误默认变体）：
```js
// ① 导入远程组件、创建实例，并按源稿对齐变体属性与尺寸
const comp = await figma.importComponentByKeyAsync(COMP_KEY);
const inst = comp.createInstance();
inst.setProperties(SOURCE_PROPS); // 按源稿 componentProperties 设置，不盲信默认变体
// 如源稿有固定框架尺寸：inst.resize(SOURCE_W, SOURCE_H);

// ②-A 绑定颜色变量到填充 / 描边（适用于变量体系）
const colorVar = await figma.variables.getVariableByIdAsync(VAR_ID);
const paint = figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', colorVar);
node.fills = [paint]; // 描边同理：node.strokes = [paint]

// ②-B 绑定颜色样式 Paint Style（适用于 Davinci 4.0 等样式体系；远程样式先 importStyleByKeyAsync）
await node.setFillStyleIdAsync(PAINT_STYLE_ID);       // 描边：setStrokeStyleIdAsync
// 富文本分段着色：await textNode.setRangeFillStyleIdAsync(start, end, PAINT_STYLE_ID);

// ③ 绑定文本样式（远程样式先 importStyleByKeyAsync；富文本分段用 setRangeTextStyleIdAsync）
await textNode.setTextStyleIdAsync(TEXT_STYLE_ID);

// ④ 绑定间距 / 内边距 / 圆角变量
const spaceVar = await figma.variables.getVariableByIdAsync(SPACE_VAR_ID);
frame.setBoundVariable('itemSpacing', spaceVar);
frame.setBoundVariable('paddingLeft', spaceVar);
frame.setBoundVariable('topLeftRadius', radiusVar);
```

### 绑定注意事项

- 绑定到渐变停靠点的变量会把该停靠点 alpha 强制为 1；绑定的描边、效果颜色同样强制 alpha 1，所以不能用它们做柔和光圈。
- 变量绑定的填充上，paint 级 `opacity` 在主组件里正常，在实例里会显示为实心（API 仍读到原值）。需要浅色底时，用子层加图层 `opacity`；渐变则绑到「主色 → 白」并用 paint opacity 控制强度，底下垫白色变量实心。
- 实例上只绑定被覆盖的字段（看 `instance.overrides`）；重绑未覆盖的子层会产生新覆盖。
- 第三方品牌色（如支付卡标）无 token 时保留原色，批量重绑时排除，并在交付中说明。

## 写后综合只读审计脚本（零容忍）

每批绘制、改样式或终稿字体收口后运行以下只读脚本（可按需传入页面或目标画板 ID）。除明确登记的例外（第三方品牌色、设计阶段暂用 `Noto Sans SC` 且已登记待恢复的 `textStyleId`、用户明确指定的非居中对齐）外，所有违规数组须为 `0` 方可进入截图验收与交付：

```js
// TARGET_ID 可传当前画板、Section 或页面 ID；isFinal = true 表示终稿收口验收
const root = await figma.getNodeByIdAsync(TARGET_ID);
const audit = {
  rawColors: [],          // 1. 未绑定颜色变量且无颜色样式的填充/描边（含富文本分段与实例覆盖）
  rawTexts: [],           // 2. 未绑定 textStyleId 的裸文本（含富文本分段与实例覆盖）
  spacerFrames: [],       // 3. 违禁「弹性区域」或无内容空占位 Frame
  uncenteredIconText: [], // 4. 图文直接自动布局父容器交叉轴非 CENTER
  whiteSections: [],      // 5. 纯白或无填充/未绑变量的 Section
  tempFonts: [],          // 6. 终稿仍残留 Noto Sans SC 的文本（含富文本分段）
  unicodeIcons: [],       // 7. 用 Unicode 符号替代真实图标组件的可疑文本
  handBuiltControls: [],  // 8. 疑似手搓的标准控件 Frame（非 INSTANCE）
  clippedOrStretched: [], // 9. 被 clipsContent 父层裁切越界，或图片 scaleMode=STRETCH 拉伸变形
  unboundLayoutTokens: [],// 10. 自建布局非 0 间距/内边距/圆角未绑定变量（无对应库变量时登记例外）
  hiddenLayers: []        // 11. 非实例内部被 visible=false 隐藏的疑似废弃/错误图层（须直接 remove() 删除）
};

const isIconLike = n => n.type === 'VECTOR' || n.type === 'BOOLEAN_OPERATION' ||
  (n.type === 'INSTANCE' && Math.max(n.width, n.height) <= 32);
const UNICODE_ICON_RE = /[☑☐✓✔✕✖✘▾▴▸◂▼▲▶◀→←↑↓•◦○●★☆⚠ℹ🔍⚙✎✏🗑]/;
const CONTROL_NAME_RE = /(按钮|Button|标签|Tag|徽标|Badge|输入框|Input|下拉|Select|开关|Switch|复选|Checkbox|单选|Radio|分页|Pagination|弹窗|Modal|Toast|Tooltip)/i;

// 只遍历祖先全部可见的节点，避免隐藏容器下的子节点触发误报；同时捕获非实例隐藏垃圾层
const allVis = [];
const walk = (node, inComponentDef = false) => {
  if (typeof node.name === 'string' && node.name.startsWith('[未迁移]')) return; // 画板外流程辅助标签豁免业务 Token 审计
  const isCompDef = inComponentDef || node.type === 'COMPONENT' || node.type === 'COMPONENT_SET';
  if ('visible' in node && !node.visible) {
    // 实例内部子层或母组件定义内受布尔属性控制的可选层不误报，其余非实例隐藏层一律上报
    if (!node.id.includes(';') && !isCompDef) {
      audit.hiddenLayers.push({ id: node.id, name: node.name, type: node.type });
    }
    return;
  }
  allVis.push(node);
  if ('children' in node) for (const c of node.children) walk(c, isCompDef);
};
walk(root);

// 记录实例内实际被覆盖的字段（仅审计被覆盖项，不对旧库母组件内部未改属性误报）
const overriddenFieldsMap = new Map();
for (const n of allVis) {
  if (n.type === 'INSTANCE' && Array.isArray(n.overrides)) {
    for (const ov of n.overrides) {
      if (ov.overriddenFields?.length) overriddenFieldsMap.set(ov.id, new Set(ov.overriddenFields));
    }
  }
}

for (const n of allVis) {
  if (n === root && root.type !== 'SECTION') continue;
  const isInstanceChild = n.id.includes(';');
  const ovFields = isInstanceChild ? overriddenFieldsMap.get(n.id) : null;
  if (isInstanceChild && !ovFields) continue; // 跳过未覆盖的实例内部子节点

  // 1. 颜色变量/样式审计（非富文本）
  for (const [prop, styleProp] of [['fills', 'fillStyleId'], ['strokes', 'strokeStyleId']]) {
    if (isInstanceChild && !ovFields.has(prop) && !ovFields.has(styleProp)) continue;
    if (prop in n && Array.isArray(n[prop])) {
      const hasRaw = n[prop].some(p => p.visible !== false && p.type === 'SOLID' && !p.boundVariables?.color);
      const hasStyle = typeof n[styleProp] === 'string' && n[styleProp] !== '';
      if (hasRaw && !hasStyle) audit.rawColors.push({ id: n.id, name: n.name, prop });
    }
  }

  // 2. 文本样式 & 1-B. 富文本分段颜色 & 6. 终稿临时字 & 7. Unicode 假图标审计
  if (n.type === 'TEXT' && n.characters.length > 0) {
    const segs = n.getStyledTextSegments(['textStyleId', 'fillStyleId', 'fills', 'fontName']);
    if ((!isInstanceChild || ovFields.has('textStyleId') || ovFields.has('fontName')) && segs.some(s => !s.textStyleId)) {
      audit.rawTexts.push({ id: n.id, name: n.name, chars: n.characters.slice(0, 16) });
    }
    if ((!isInstanceChild || ovFields.has('fills') || ovFields.has('fillStyleId')) &&
        segs.some(s => !s.fillStyleId && Array.isArray(s.fills) && s.fills.some(p => p.visible !== false && p.type === 'SOLID' && !p.boundVariables?.color))) {
      if (!audit.rawColors.some(r => r.id === n.id && r.prop === 'fills')) {
        audit.rawColors.push({ id: n.id, name: n.name, prop: 'fills(segment)' });
      }
    }
    if (isFinal && segs.some(s => s.fontName?.family === 'Noto Sans SC')) {
      audit.tempFonts.push({ id: n.id, name: n.name, chars: n.characters.slice(0, 16) });
    }
    if (!isInstanceChild && UNICODE_ICON_RE.test(n.characters)) {
      audit.unicodeIcons.push({ id: n.id, name: n.name, chars: n.characters.slice(0, 16) });
    }
  }

  if (isInstanceChild) continue; // 以下布局与 Section 规则只审自有节点

  // 3. 禁止「弹性区域」空占位图层
  if (n.type === 'FRAME' && (n.name.includes('弹性区域') || (n.children.length === 0 && (!Array.isArray(n.fills) || n.fills.length === 0)))) {
    audit.spacerFrames.push({ id: n.id, name: n.name });
  }

  // 4. 图文直接自动布局父容器交叉轴 CENTER 审计
  if ('layoutMode' in n && (n.layoutMode === 'HORIZONTAL' || n.layoutMode === 'VERTICAL') && 'children' in n) {
    const vis = n.children.filter(c => c.visible);
    const hasText = vis.some(c => c.type === 'TEXT');
    const hasIcon = vis.some(isIconLike);
    if (hasText && hasIcon && n.counterAxisAlignItems !== 'CENTER') {
      audit.uncenteredIconText.push({ id: n.id, name: n.name, align: n.counterAxisAlignItems });
    }
  }

  // 5. Section 背景审计（不得纯白或无填充）
  if (n.type === 'SECTION') {
    const fills = Array.isArray(n.fills) ? n.fills.filter(p => p.visible !== false && p.type === 'SOLID') : [];
    const isWhite = fills.length === 0 || fills.some(p => p.color.r > 0.98 && p.color.g > 0.98 && p.color.b > 0.98);
    if (isWhite) audit.whiteSections.push({ id: n.id, name: n.name });
  }

  // 8. 疑似手搓标准控件（非 INSTANCE 的 FRAME 命中控件关键词）
  if (n.type === 'FRAME' && CONTROL_NAME_RE.test(n.name) && !n.findOne(c => c.type === 'INSTANCE')) {
    audit.handBuiltControls.push({ id: n.id, name: n.name });
  }

  // 9. 图片拉伸变形 & clipsContent 父层子项越界裁切
  if ('fills' in n && Array.isArray(n.fills) && n.fills.some(p => p.visible !== false && p.type === 'IMAGE' && p.scaleMode === 'STRETCH')) {
    audit.clippedOrStretched.push({ id: n.id, name: n.name, reason: 'IMAGE_STRETCH' });
  }
  if (n.type === 'FRAME' && n.clipsContent && n.absoluteBoundingBox && 'children' in n) {
    const pb = n.absoluteBoundingBox;
    for (const c of n.children) {
      if (!c.visible || !c.absoluteBoundingBox) continue;
      const cb = c.absoluteBoundingBox;
      if (cb.x < pb.x - 2 || cb.y < pb.y - 2 || cb.x + cb.width > pb.x + pb.width + 2 || cb.y + cb.height > pb.y + pb.height + 2) {
        audit.clippedOrStretched.push({ id: c.id, name: c.name, parent: n.name, reason: 'CLIPPED_OVERFLOW' });
      }
    }
  }

  // 10. 自建布局非 0 间距/内边距/圆角（含四角独立圆角）未绑定变量
  if (n.type === 'FRAME') {
    const bv = n.boundVariables || {};
    const missing = [];
    if (n.layoutMode !== 'NONE') {
      if (n.itemSpacing > 0 && !bv.itemSpacing) missing.push(`gap:${n.itemSpacing}`);
      for (const p of ['paddingLeft', 'paddingRight', 'paddingTop', 'paddingBottom']) {
        if (n[p] > 0 && !bv[p]) missing.push(`${p}:${n[p]}`);
      }
    }
    for (const r of ['topLeftRadius', 'topRightRadius', 'bottomLeftRadius', 'bottomRightRadius']) {
      if (n[r] > 0 && !bv[r]) missing.push(`${r}:${n[r]}`);
    }
    if (missing.length > 0) audit.unboundLayoutTokens.push({ id: n.id, name: n.name, missing });
  }
}

return audit;
```

### 源稿 vs 目标稿实例保真对账

基于旧稿/源画板改稿后，运行以下只读对账（源画板在跨文件时先读源稿的 `sourceInstances` 清单再对比目标画板），检查源稿中原本是 `INSTANCE` 的模块是否在目标画板中消失或退化为同名 `FRAME`：

```js
// 统计某画板顶层及非嵌套实例的 mainComponent 名称与数量
const collectInstances = async (frameId) => {
  const root = await figma.getNodeByIdAsync(frameId);
  const instMap = new Map();
  const frameNames = new Set();
  const walk = async (n) => {
    if ('visible' in n && !n.visible) return;
    if (n.type === 'INSTANCE') {
      const m = await n.getMainComponentAsync();
      const key = m?.name || n.name;
      instMap.set(key, (instMap.get(key) || 0) + 1);
      return; // 不展开实例内部，只统计业务层挂载的实例
    }
    if (n.type === 'FRAME') frameNames.add(n.name);
    if ('children' in n) for (const c of n.children) await walk(c);
  };
  await walk(root);
  return { instances: Object.fromEntries(instMap), frameNames: [...frameNames] };
};
// 比对：若源稿有的实例在目标稿数量减少，且目标稿出现同名或相近 FRAME，即判定疑似解组/手画替代
return await collectInstances(TARGET_ID);
```

## 截图与验收

- 设计与改稿阶段使用官方截图核 `Noto Sans SC` 下的实际结果；目标字体尚未恢复时不作为最终字体证据。阶段检查通过后统一换字体，再使用 Console 后台节点导出截图核本机实际渲染，不激活窗口、改选区或截取用户桌面；云端截图不能替代不可用本机字体的最终验收。
- 部分云端渲染对个别实例（如表格单元格）仍会空白：如实说明，请用户在 Figma 中确认，不据此宣称完成。
- 图片填充 hash 非空不证明可见，核真实填充、比例与渲染。
