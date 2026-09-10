# Cursor 保存 Canvas 方法

Canvas 不是聊天记录里的一张图，而是一个 **`.canvas.tsx` 文件**。Cursor 会把这个文件编译成可在聊天旁打开的实时界面。以后还能打开的前提，是 **这个文件还在、并且放在 Cursor 能识别的目录里**。

## 结论：最好怎么存

**把 `.canvas.tsx` 原文件备份出来，需要时再拷回对应工作区的 `canvases/` 目录。**

不要只依赖：

- 聊天历史（对话还在，但 Canvas 文件可能已被覆盖或清理）
- 截图 / PDF（能看，但不能再当 Canvas 打开）
- 把文件随便放到工程目录里（Cursor **不会**把它识别成 Canvas）

## Canvas 实际存在哪

每个工作区有独立目录：

```text
~/.cursor/projects/<工作区标识>/canvases/<名字>.canvas.tsx
```

本机 ShinePhone 对应路径示例：

```text
/Users/hut/.cursor/projects/Users-hut-Desktop-Shinephone/canvases/
```

规则：

- 必须是 **该目录下的一级文件**
- 扩展名必须是 **`.canvas.tsx`**
- **子文件夹、改扩展名、放到工程源码里** 都不会被识别为 Canvas

`<工作区标识>` 一般由工程绝对路径把 `/` 换成 `-` 得到。换电脑、换工程路径后，这个目录名会变。

## 推荐工作流

### 1. 日常使用（还能在 Cursor 里直接打开）

文件留在 `canvases/` 里即可。打开方式：

1. 在聊天里点 Agent 给出的 Canvas 链接  
2. 用 Cursor 打开上述 `.canvas.tsx` 文件  
3. 在资源管理器中进入该 `canvases/` 目录，点文件

只要文件还在这个目录，换一次聊天也能再打开。

### 2. 长期保存（换聊天、换分支、换电脑后还能恢复）

把 `.canvas.tsx` **整文件复制**到你自己的备份位置，例如：

```text
~/Documents/cursor-canvases/
  Shinephone/
    2026-08-21-device-time-picker.canvas.tsx
```

建议文件名带日期和主题，不要只叫 `canvas.tsx`。

需要再看时：

1. 打开目标工程（例如 ShinePhone）
2. 把备份文件 **原样拷回** 该工程的 `canvases/` 目录  
3. 用 Cursor 打开这个拷回去的 `.canvas.tsx`

拷回去时注意：

- 不要改扩展名  
- 不要放进 `canvases/子目录/`  
- 文件内容不要拆成多个 tsx / 不要加相对 import（Canvas 只能 `import` `cursor/canvas`）

### 3. 想跟代码一起进 Git（可选）

Canvas 默认 **不在** 工程仓库里，提交代码不会带走它。

如果希望和需求/方案一起版本管理：

1. 在仓库里建一个备份目录，例如 `docs/canvases/`
2. **复制**（不要移动）一份 `.canvas.tsx` 进去并提交
3. 以后要在 Cursor 里打开时，再从 `docs/canvases/` **复制回** `~/.cursor/projects/.../canvases/`

不要只把仓库里的那份当日常打开入口，Cursor 只识别 `~/.cursor/projects/.../canvases/`。

## 不推荐的做法

| 做法 | 结果 |
|------|------|
| 只靠聊天记录 | 对话在，Canvas 文件可能已不在 |
| 截图 / 导出 PDF | 能看，不能当 Canvas 再打开 |
| 把 `.canvas.tsx` 移到工程根目录 | 不再被识别为 Canvas |
| 改成 `.tsx` / `.md` / `.html` | 无法作为 Canvas 打开 |
| 拆成多个组件文件 | Canvas 约定是单文件，会打不开或报错 |

## 恢复检查清单

打开失败时按下面查：

1. 文件是否在 `~/.cursor/projects/<当前工作区>/canvases/` **这一层**
2. 文件名是否以 `.canvas.tsx` 结尾
3. 是否还是单文件，且只从 `cursor/canvas` 导入
4. 当前打开的是不是 **同一个工程路径**（路径变了，工作区目录名也会变）

## 一句话

**Canvas 的本体是 `.canvas.tsx`。备份这个文件，用的时候拷回 `canvases/`，就能在 Cursor 里继续打开。**
