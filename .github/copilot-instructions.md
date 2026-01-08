# Copilot Instructions for Nova Creator CLI

SillyTavern 角色卡自动化创作 CLI 工具。将 `to-do.md` 需求转换为完整的角色卡 JSON。

## 核心架构

```
to-do.md → 作品/[项目名]/ (源文件) → YAML配置 → build-card.js → JSON角色卡
```

- **源文件目录**: `作品/[项目名]/` - 所有可编辑内容的单一真相来源
- **模板参考**: `基础模板/` - 角色、背景、开场白模板；`MVU组件包/` - 动态变量系统文档
- **绝不直接编辑 JSON** - 使用 `unpack-card.js` 解包后编辑源文件

## 创建角色卡流程

1. **分析 `to-do.md`** - 理解角色需求、变量设计、特殊机制
2. **创建目录** - `作品/[作品名称]/`
3. **生成源文件**:
   - `角色设定_xxx.xyaml` - 参考 `基础模板/Z.2.人物模板.md`
   - `背景设定.xyaml` - 参考 `基础模板/Z.1.背景模板.md`
   - `开场白.md` - 参考 `基础模板/Z.3.开场白.md`
   - MVU 组件（如需要）：`变量结构.js`, `[initvar]变量初始化.xyaml`, `[mvu_update]变量更新规则.xyaml`, `状态栏.html`
4. **创建 YAML 配置** - 基于 `config.example.yaml`，路径从仓库根目录起算
5. **构建**: `node build-card.js 作品/[项目名]/[项目名].yaml`

## MVU Zod 变量系统

动态状态管理系统，完整文档见 `MVU组件包/0.MVU系统说明.md`。

| 模块 | 文件 | 用途 |
|------|------|------|
| 1.0 变量结构 | `变量结构.js` | Zod 4.x Schema 定义（`z` 和 `_` 已全局可用） |
| 1.1 初始化 | `[initvar]变量初始化.xyaml` | YAML 初始值，条目设为 `enabled: false` |
| 2 更新规则 | `[mvu_update]变量更新规则.xyaml` | 变量触发条件，`position: at_depth`, `depth: 1` |
| 5 状态栏 | `状态栏.html` | jQuery/lodash 驱动的 HTML 展示层 |

**状态栏关键模式**:
```javascript
const all_variables = getAllVariables();
const value = _.get(all_variables, 'stat_data.角色名.属性', '默认值');
```

## Character Book 条目配置

`config.yaml` 中的 `entries` 数组，每个条目支持：

```yaml
- comment: "条目名称"           # 显示名，[initvar] 前缀自动设为 constant: false
  content: 作品/.../file.xyaml  # 相对于仓库根目录的路径
  enabled: true                  # 是否启用
  position: after_char           # before_char|after_char|at_depth|before_an|after_an
  insertion_order: 1             # 同位置内的排序
  depth: 4                       # at_depth 时的插入深度
  role: 0                        # 0=系统, 1=用户, 2=助手
```

## 多角色作品模式

当作品包含多个主要角色时：
- `fields.description` 留空（设为 `""`）
- 各角色设定作为独立 Character Book 条目，放入 `entries` 数组
- 每个角色使用 `position: after_char`，通过 `insertion_order` 控制顺序

```yaml
fields:
  description: ""  # 多角色时留空
entries:
  - comment: "角色设定_角色A"
    content: 作品/xxx/角色设定_角色A.xyaml
    position: after_char
    insertion_order: 1
  - comment: "角色设定_角色B"
    content: 作品/xxx/角色设定_角色B.xyaml
    position: after_char
    insertion_order: 2
```

## 分阶段角色设定

基于 MVU 变量动态切换角色表现，参考 `MVU组件包/4.1.分阶段角色设定.md`。

**核心模式**：使用 EJS 条件判断 + YAML 结构
```yaml
<%_ if (getvar('stat_data.角色名.好感度') < 20) { _%>
冷漠疏离:
  行为指导:
    - "保持距离，言语简短"
<%_ } else if (getvar('stat_data.角色名.好感度') >= 20) { _%>
逐渐熟悉:
  行为指导:
    - "偶尔主动搭话"
<%_ } _%>
```

**设计原则**：
- 每阶段内容自洽，AI 仅凭当前阶段信息即可表演
- 新阶段引入独特行为，非前一阶段的简单增强
- 严禁在 EJS 块内声明局部变量

## 常用命令

```bash
node build-card.js 作品/项目名/项目名.yaml   # 构建角色卡
node unpack-card.js 角色卡.json              # 解包为源文件
node tavern_sync.mjs                          # 同步到 SillyTavern
```

## SillyTavern 同步配置

`tavern_sync.yaml` 配置同步目标：
```yaml
配置:
  配置名称:
    类型: 预设              # 或 "世界书"
    酒馆中的名称: "预设名"   # SillyTavern 中显示的名称
    本地文件路径: ./预设/xxx
```

同步命令：`node tavern_sync.mjs push 配置名称 -e`

## 文件命名约定

- `.xyaml` - 角色设定、世界书条目（文本内容，不解析为 YAML）
- `.md` - 开场白、描述性文本
- `.js` - Zod Schema 脚本（变量结构设计）
- `.html` - 状态栏模板
- `[initvar]` 前缀 - 初始化条目，自动设为非常驻
- `[mvu_update]` 前缀 - 更新规则条目
