# CHANGELOG

## 4.5.3 — 2026-12-15

- 兼容 DSH 0.3.0-rc.2（最新版）：`engines.dsh` 放宽到 `>=0.2.2-rc.1 <0.4.0`。
## 4.5.2 — 修复自检区块出现在所有插件详情页（P0）

- **现象**：`plugins.detail.section` 是每个插件详情页都会渲染的座位，本插件没做 subject 过滤，
  于是 boxes / broadcast / stars 等页面顶部都多出一块记事本的自检。
- **修法**：新增 `subjectPluginName(subject)` 与 `isOwnDetailPage(subject)`：
  `{kind:'bundle', pkg:{name}}` 取 `pkg.name`；`{kind:'item', id}` 剥掉 `include:` 前缀后比对；
  与包名 `dsh-notepad-card`（**不是目录名 dsh-notepad**）相等才渲染。
- **过滤位置**：放在无 hooks 的包装组件里返回 `null`，而不是在 `SelfTestSection` 内部提前 return——
  后者会让同一个组件实例在“有 hooks / 无 hooks”之间切换，违反 hooks 规则。
- 测试 64 → 69：bundle 页渲染、item 页渲染、其它插件（bundle/item 两种）返回 null、畸形 subject 不抛异常、旧目录名不匹配。

## 4.5.1 — settle 拆成纯函数

拖动释放的判定从组件里的 `settle()` 抽成纯函数 `resolveRelease(pos, size, box)`：不读 DOM、不碰 localStorage，返回
`{ kind: 'peek' | 'snap' | 'free', side, pos }`。`settle()` 只剩「取几何 → 调纯函数 → 应用结果」三步。

- 行为不变：仍是最深越界 >40px 收把手 → 否则 ≤64px 贴边 → 否则原地夹进视口；边距平局按 left/right/top/bottom 顺序取先者。
- 新增 `test/release.test.mjs` 11 个用例：左边/右边贴边、更近者胜、平局规则（含镜像用例）、越界 40 与 41 的边界、
  四条边都能收把手、中间不动、纯性（不改入参、每次返回新对象）、三个角落互相独立。
- 顺带用测试固化了两条**实际行为**，避免以后被误记：尺寸没有 80% 规则（上限是 `MAX_W/MAX_H` 与「视口 − 16」取小）；
  也不存在边盒编号（`side` 只是边名，不分配 id）。
- 测试 53 → 64，原有用例零改动。

## 4.5.0 — 自检区块

按《插件自检区块规范》在自己的插件详情页新增「自检」区块。

- 槽位 `plugins.detail.section`，`id: dsh-notepad.selftest`，`order: 90`；槽位缺失时静默跳过。
- **只在点击时运行**：挂载不探测、不发请求；每条检查 2s 超时（`AbortController`），超时算失败并写明。
- 四项检查：① `window.dshNotepad` 协议（version 1 + `listSessionNotes()` 返回数组）；② localStorage 读写探针（临时键，结束即删）；
  ③ 主笔记键 `dsh-notepad:v1` 可读（存在与否都通过）；④ 会话行菜单槽位是否由宿主声明（注册被接受即通过）。
- 汇总（`3 通过 · 1 失败` / `未运行`）+ `复制结果`（Markdown：`- [x] 标签 — 通过` / `- [ ] 标签 — 失败：原因`）。
- 失败不抛异常：一律转成 `{ ok: false, detail }`，单项失败不影响其它项。
- 测试：44 → 53。新增 `test/selftest.test.mjs`（注册元数据、全通过、单项失败隔离、抛错转失败、2s 超时与其它项不受影响、
  非约定返回值算失败、汇总文案、Markdown 形状、无字典时的兜底文案）。`loadPure` 顺带支持同时导出常量。

## 4.4.2 — 修复记事本整体不显示

- **现象**：升级到 4.4.0 后记事本彻底看不见（悬浮卡片、底栏、收起态都没有）。
- **根因**：`load()` 重建 store 状态时漏了 `target` / `reveal` / `hint` / `degraded` 四个字段，
  两个界面渲染时读 `shared.target.kind` 抛异常 → 槽位条目崩溃 → 整块不可见。
- **改法**：状态形状收敛到纯函数 `initialState(boot)`，`load()` 与初始字面量共用同一份定义，字段不可能再漂移。
- **回归测试**：新增 3 个用例，其中一个断言 state 的**键集合完全相等**——漏字段会立刻失败。
- **排查路径（留档）**：先用实时槽树确认 `shell.overlay` 里 `dsh-notepad` 仍为 active（排除「模块没加载」），
  再定位到「注册在、但渲染期抛异常」，最后查到 `load()` 的字段缺失。

## 4.4.1 — 落盘安全

- 修复：从主笔记切到会话笔记时，主文档的防抖写入定时器被清掉却没有落盘（最多丢 250ms 输入）；
  现在切换前先 `flushMain()` 落盘。
- 新增：页面隐藏/卸载（`visibilitychange` → hidden、`pagehide`）时立刻落盘两份文档。
- 行为细节：`flushMain()` 只在主笔记为当前文档且有待写入时才写，避免会话模式下误写主文档。

## 4.4.0 — 会话笔记与外链协议

新增「会话 × 笔记」互链：从会话行菜单记一笔，之后能找回来。

- **数据**：主文档 `dsh-notepad:v1` 键名与结构不变；新增 `dsh-notepad:session-notes:v1`，
  形状 `{ [sessionId]: { text, updatedAt } }`。读取容错（缺键 / 坏 JSON / 非对象 / 字段类型不符 → 空），
  写入 250ms 防抖。
- **入口**：`sidebar.workspaces.session.menu.item` 新增一行——空笔记显示「记一笔」，有内容显示「打开会话笔记」。
  选中后自动切到悬浮模式、展开卡片并载入该会话笔记，标题显示会话名。
- **切换**：标题旁新增「主笔记 / 会话笔记」胶囊按钮，两种笔记各自独立保存；收起、贴边、拖出窗外均不影响。
- **对外协议**（形状固定）：`window.dshNotepad = { version: 1, listSessionNotes(), openSessionNote(id), subscribe(fn) }`；
  `preview` 为压平后前 40 字；`subscribe` 在落盘后通知并返回取消函数；卸载时只摘掉自己安装的对象。
- **降级**：菜单位置不可用 → 不注册菜单，其余功能照常；localStorage 不可写 → 会话笔记退化为内存态并提示一次；
  图片仍属主文档附件库，会话笔记只存文字。
- **测试**：22 → 40 用例。新增 `test/session-notes.test.mjs`：坏数据容错、防抖与 `flush`、订阅通知与取消、
  列表排序与 `preview` 截断、存储失败退化为内存、会话键不写主文档键、`installGlobal` 的安装/卸载/接管三种情形。

## 4.3.1 — 测试补齐

- 从 `client.js` 切片真实函数体求值，覆盖编号续号、待办标记改写、吸附取边（22 用例）；新增 `npm test`。
- 切片器改为引号/模板/注释感知，并为其自身补 5 个用例（字符串里的 `{}` 不再截断）。
- 新增 `tools/push-via-api.mjs`：`github.com:443` 不可达时用 REST Git Data API 推送，
  逐字节复现提交并校验 sha，推送后同步 `refs/remotes/origin/<branch>`；支持 `--dry-run`。

## 4.3.0

- 待办面板：勾选框直接改写 `- [ ]`/`- [x]`，点文字跳到笔记对应行，支持「清除已完成」。
- 图片链接：缩略图 `#abcd` 标签插入 `[[img:abcd]]`，光标落在标记内时对应缩略图高亮；图片可复制到剪贴板。

## 4.2.0

- 一键重新编号（按缩进分组）与「清除已完成待办」。

## 4.1.0

- 自动编号（回车续号、空项结束、`1.`/`1)` 两种风格）与待办清单（列表、勾选、跳转）。

## 4.0.0

- 悬浮卡片与底部停靠双模式，一键切换并共享同一份内容。

## 3.2.0

- 可拖出窗口外收成贴边把手；保留窗口内四边吸附。

## 3.1.0

- 四条边都能拖动改尺寸，对边固定不动。

## 3.0.0

- 四边自动吸附的浮动卡片（拖动标题行、靠近边缘吸附）。

## 2.0.0

- 改为底部停靠（`shell.bottom` 真实占位），彻底消除遮挡。

## 1.1.0

- 图片支持（拖入 / 粘贴 / 选择，WebP 压缩，IndexedDB 存储）与抽屉式滑出。

## 1.0.0

- 首个版本：右侧常驻记事本，自动保存。
