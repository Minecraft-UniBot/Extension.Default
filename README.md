<p align="center">
  <img src=".github/images/icon.svg" alt="Default" width="140" />
</p>

<h1 align="center">默认模板 & 资源 · Default</h1>

<p align="center">
  UniBot 图片模式的默认外观方案：为内置指令提供开箱即用的渲染模板与素材
</p>

<p align="center">
  <code>🎨 模板</code>
  <code>🖼️ 资源</code>
  <code>⚙️ 可配置</code>
  <code>📦 市场就绪</code>
</p>

---

集**图片模板（template）与静态资源（resources）**于一身，是 UniBot 图片模式下内置指令的默认外观方案。

- **类型**：`template` + `resources`（无代码，纯模板与素材）
- **依赖**：无（仅依赖框架渲染体系：Jinja2 + html2pic）
- **版本对应**：兼容 UniBot `>= 2.0.0rc0`

> 💡 本扩展为无代码资源型扩展，无需 `__init__.py`，结构与清单均符合插件市场校验要求，可直接打包上传。

## ✨ 功能一览

| 能力 | 说明 |
|------|------|
| 🎨 **内置模板** | 为 6 个内置指令提供渲染模板（列表 / 服务器 / 运势 / 绑定 / 帮助 / 关于） |
| 🖼️ **方块纹理库** | 内置海量 Minecraft 方块纹理背景图，支持随机切换 |
| 🔤 **默认字体** | 内置渲染字体 `Font.ttf`，无需额外配置 |
| ⚙️ **主题配置** | 主色调、强调色、卡片圆角、背景均可通过 WebUI 或配置文件调整 |

---

## 📦 安装

支持两种安装方式：

**通过 UniBot 插件市场安装**：

1. 在 WebUI 的「插件市场」中搜索 `Default`。
2. 选择最新版本并点击安装，之后在「扩展管理」中启用。

**手动安装**：

将扩展目录放入 `Extensions/Default/`，然后在 `Config/Extensions.toml` 中启用：

```toml
[Default]
enabled = true
```

> 作为内置默认方案通常随 UniBot 自带；安装其他模板扩展后，可在「渲染设置」中随时切回本模板。

## 🎨 使用

### 启用图片模式

在 `Config.toml` 中开启图片模式并指定本模板包：

```toml
[image]
mode = true
template = "Default"
```

开启后，内置指令的文本输出将渲染为图片卡片。

### 覆盖的指令模板

| 模板 | 对应指令 | 渲染内容 |
|------|---------|----------|
| `List` | `/list` | 在线玩家列表（含玩家头像） |
| `Server` | `/server` | 服务器连接状态 |
| `Luck` | `/luck` | 每日运势卡片 |
| `Bound` | `/bound` | 白名单绑定信息 |
| `Help` | `/help` | 帮助信息 |
| `About` | `/about` | 关于页面 |

> 模板随图片模式自动生效；切换模板包即时生效，无需重启机器人。

## ⚙️ 配置

配置可由 WebUI 扩展管理面板修改，或直接编辑 `Config/Extensions/Default.toml`：

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `primary_color` | `#8fbc8f` | 主色调 |
| `accent_color` | `#f0e6d2` | 强调色，标题与强调文字颜色 |
| `card_radius` | `12` | 卡片圆角像素（0–48） |
| `background` | `{{ random("Default", "Backgrounds") }}` | 页面背景，CSS `background-image` 属性值，支持 `random("资源扩展id", "目录")` 随机语法 |

`background` 示例：

```toml
# 从资源扩展 Default 的 Backgrounds 目录随机取一张方块纹理
background = '{{ random("Default", "Backgrounds") }}'

# 指定某张纹理
background = 'url("{{ resource_url("Default", "Backgrounds/dirt.png") }}")'

# 使用 CSS 渐变
background = 'linear-gradient(150deg, #2e4a30 0%, #1d3524 55%, #12241a 100%)'
```

## 🧩 模板开发（自定义模板扩展）

本扩展的 `Templates/` 目录注册为模板主题（key 为 `Default`）。编写自定义模板扩展时，可参考以下机制：

### Jinja 全局函数

模板与配置字符串中可直接调用：

| 函数 | 说明 |
|------|------|
| `random(extension_id, directory)` | 从指定资源扩展目录随机选一张图片，返回可直接用于 CSS `background-image` 的 `url("...")` |
| `resource_path(id, path)` | 资源文件的磁盘绝对路径 |
| `resource_url(id, path)` | 资源文件的 `file://` URL（供 CSS `url()` 引用） |
| `resource_text(id, path)` | 以文本形式读取资源内容（上限 2 MiB） |
| `resource_bytes(id, path)` | 以字节形式读取资源内容（上限 2 MiB） |

### 配置注入

配置中含 `{{ }}` 的字符串字段会在渲染前预渲染，可引用其他字段或资源函数；模板通过 `config.xxx` 读取（如 `config.background`）。渲染框架同时注入 `width` / `height` / `font_uri` 等上下文变量。

### 公共布局

`Base.html` + `Base.css` 提供页面骨架与公共样式（字体、容器、标题区、水印），各命令模板通过 `{% extends "Base.html" %}` 继承：

```jinja2
{% extends "Base.html" %}

{% block content %}
<div class="header">
    <h1 class="title">标题</h1>
</div>
{% endblock %}
```

## 📁 目录结构

```
Extensions/Default/
├── Extension.toml      # 清单：声明类型、配置 schema 与资源/模板根目录
└── Extension/
    ├── Templates/       # 模板主题：About / Bound / Help / List / Luck / Server
    │   ├── Base.html    # 公共页面骨架
    │   ├── Base.css     # 公共样式（字体、容器、水印等）
    │   └── <Name>/      # 各指令模板（<Name>.html + <Name>.css）
    └── Resources/       # 资源根目录
        ├── Font.ttf     # 默认渲染字体
        └── Backgrounds/ # Minecraft 方块纹理背景图库
```

## 🛠 故障排查

| 现象 | 可能原因 | 处理 |
|------|---------|------|
| 图片模式报「模板扩展不存在」 | `Config.toml` 的 `[image] template` 指向未安装的模板包 | 确认本扩展已启用，或切回 `Default` |
| 图片报「默认字体未找到」 | 资源扩展未加载或 `Font.ttf` 缺失 | 确认本扩展已启用，或在 `[image]` 配置 `font` 指定字体路径 |
| 背景不生效 / 报「目录中没有图片」 | `Backgrounds` 目录为空或路径写错 | 检查 `background` 配置中的资源扩展 id 与目录名 |
| 配置修改不生效 | 修改后未重启 | 修改启停/配置后需重启机器人 |
