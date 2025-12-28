# Cursor Talk to Figma MCP

本项目实现了 Cursor AI 和 Figma 之间的模型上下文协议（MCP）集成，允许 Cursor 与 Figma 通信，以编程方式读取设计并修改它们。

https://github.com/user-attachments/assets/129a14d2-ed73-470f-9a4c-2240b2a4885c

## 项目结构

- `src/talk_to_figma_mcp/` - 用于 Figma 集成的 TypeScript MCP 服务器
- `src/cursor_mcp_plugin/` - 用于与 Cursor 通信的 Figma 插件
- `src/socket.ts` - 促进 MCP 服务器和 Figma 插件之间通信的 WebSocket 服务器

## 快速开始

1. 如果还没有安装 Bun，请先安装：

```bash
curl -fsSL https://bun.sh/install | bash
```

2. 运行设置，这也会在您的 Cursor 活动项目中安装 MCP

```bash
bun setup
```

3. 启动 WebSocket 服务器

```bash
bun socket
```

4. **新增** 从 [Figma 社区页面](https://www.figma.com/community/plugin/1485687494525374295/cursor-talk-to-figma-mcp-plugin) 安装 Figma 插件，或[本地安装](#figma-plugin)

## 快速视频教程

[视频链接](https://www.linkedin.com/posts/sonnylazuardi_just-wanted-to-share-my-latest-experiment-activity-7307821553654657024-yrh8)

## 设计自动化示例

**批量文本内容替换**

感谢 [@dusskapark](https://github.com/dusskapark) 贡献了批量文本替换功能。这里是[演示视频](https://www.youtube.com/watch?v=j05gGT3xfCs)。

**实例覆盖传播**

这是 [@dusskapark](https://github.com/dusskapark) 的另一个贡献
通过单个命令将组件实例的覆盖从源实例传播到多个目标实例。在处理需要类似自定义的组件实例时，此功能大大减少了重复的设计工作。查看我们的[演示视频](https://youtu.be/uvuT8LByroI)。

## 开发设置

要进行开发，请更新您的 mcp 配置以指向本地目录。

```json
{
  "mcpServers": {
    "TalkToFigma": {
      "command": "bun",
      "args": ["/path-to-repo/src/talk_to_figma_mcp/server.ts"]
    }
  }
}
```

## 手动设置和安装

### MCP 服务器：与 Cursor 集成

在 `~/.cursor/mcp.json` 中将服务器添加到您的 Cursor MCP 配置：

```json
{
  "mcpServers": {
    "TalkToFigma": {
      "command": "bunx",
      "args": ["cursor-talk-to-figma-mcp@latest"]
    }
  }
}
```

### WebSocket 服务器

启动 WebSocket 服务器：

```bash
bun socket
```

### Figma 插件

1. 在 Figma 中，转到 Plugins > Development > New Plugin
2. 选择 "Link existing plugin"
3. 选择 `src/cursor_mcp_plugin/manifest.json` 文件
4. 插件现在应该可以在您的 Figma 开发插件中使用

## Windows + WSL 指南

1. 通过 powershell 安装 bun

```bash
powershell -c "irm bun.sh/install.ps1|iex"
```

2. 在 `src/socket.ts` 中取消注释主机名 `0.0.0.0`

```typescript
// uncomment this to allow connections in windows wsl
hostname: "0.0.0.0",
```

3. 启动 websocket

```bash
bun socket
```

## 使用方法

1. 启动 WebSocket 服务器
2. 在 Cursor 中安装 MCP 服务器
3. 打开 Figma 并运行 Cursor MCP Plugin
4. 通过使用 `join_channel` 加入频道，将插件连接到 WebSocket 服务器
5. 使用 Cursor 通过 MCP 工具与 Figma 通信

## MCP 工具

MCP 服务器提供以下工具用于与 Figma 交互：

### 文档和选择

- `get_document_info` - 获取当前 Figma 文档的信息
- `get_selection` - 获取当前选择的信息
- `read_my_design` - 获取当前选择的详细节点信息（无需参数）
- `get_node_info` - 获取特定节点的详细信息
- `get_nodes_info` - 通过提供节点 ID 数组获取多个节点的详细信息
- `set_focus` - 通过选择节点并滚动视口来设置焦点
- `set_selections` - 设置多个节点的选择并滚动视口以显示它们

### 注释

- `get_annotations` - 获取当前文档或特定节点中的所有注释
- `set_annotation` - 创建或更新支持 markdown 的注释
- `set_multiple_annotations` - 高效地批量创建/更新多个注释
- `scan_nodes_by_types` - 扫描特定类型的节点（用于查找注释目标）

### 原型和连接

- `get_reactions` - 从节点获取所有原型反应，带有视觉高亮动画
- `set_default_connector` - 将复制的 FigJam 连接器设置为创建连接的默认连接器样式（必须在创建连接之前设置）
- `create_connections` - 根据原型流程或自定义映射，在节点之间创建 FigJam 连接线

### 创建元素

- `create_rectangle` - 创建具有位置、大小和可选名称的新矩形
- `create_frame` - 创建具有位置、大小和可选名称的新框架
- `create_text` - 创建具有可自定义字体属性的新文本节点

### 修改文本内容

- `scan_text_nodes` - 使用智能分块扫描大型设计的文本节点
- `set_text_content` - 设置单个文本节点的文本内容
- `set_multiple_text_contents` - 高效地批量更新多个文本节点

### 自动布局和间距

- `set_layout_mode` - 设置框架的布局模式和换行行为（NONE, HORIZONTAL, VERTICAL）
- `set_padding` - 为自动布局框架设置内边距值（上、右、下、左）
- `set_axis_align` - 设置自动布局框架的主轴和对齐轴对齐方式
- `set_layout_sizing` - 设置自动布局框架的水平和垂直大小模式（FIXED, HUG, FILL）
- `set_item_spacing` - 设置自动布局框架中子元素之间的距离

### 样式

- `set_fill_color` - 设置节点的填充颜色（RGBA）
- `set_stroke_color` - 设置节点的描边颜色和粗细
- `set_corner_radius` - 设置节点的圆角半径，可选择每个角的控制

### 布局和组织

- `move_node` - 将节点移动到新位置
- `resize_node` - 使用新尺寸调整节点大小
- `delete_node` - 删除节点
- `delete_multiple_nodes` - 高效地一次删除多个节点
- `clone_node` - 创建现有节点的副本，可选择位置偏移

### 组件和样式

- `get_styles` - 获取本地样式的信息
- `get_local_components` - 获取本地组件的信息
- `create_component_instance` - 创建组件的实例
- `get_instance_overrides` - 从选定的组件实例中提取覆盖属性
- `set_instance_overrides` - 将提取的覆盖应用到目标实例

### 导出和高级功能

- `export_node_as_image` - 将节点导出为图像（PNG、JPG、SVG 或 PDF）- 目前对图像的支持有限，返回 base64 文本

### 连接管理

- `join_channel` - 加入特定频道以与 Figma 通信

### MCP 提示

MCP 服务器包含几个辅助提示，用于指导您完成复杂的设计任务：

- `design_strategy` - 使用 Figma 设计的最佳实践
- `read_design_strategy` - 阅读 Figma 设计的最佳实践
- `text_replacement_strategy` - 在 Figma 设计中替换文本的系统方法
- `annotation_conversion_strategy` - 将手动注释转换为 Figma 原生注释的策略
- `swap_overrides_instances` - 在 Figma 中的组件实例之间传输覆盖的策略
- `reaction_to_connector_strategy` - 使用 `get_reactions` 的输出将 Figma 原型反应转换为连接线的策略，并指导按顺序使用 `create_connections`

## 开发

### 构建 Figma 插件

1. 导航到 Figma 插件目录：

   ```
   cd src/cursor_mcp_plugin
   ```

2. 编辑 code.js 和 ui.html

## 最佳实践

使用 Figma MCP 时：

1. 在发送命令之前始终加入频道
2. 首先使用 `get_document_info` 获取文档概览
3. 在修改之前使用 `get_selection` 检查当前选择
4. 根据需要使用适当的创建工具：
   - `create_frame` 用于容器
   - `create_rectangle` 用于基本形状
   - `create_text` 用于文本元素
5. 使用 `get_node_info` 验证更改
6. 尽可能使用组件实例以保持一致性
7. 适当处理错误，因为所有命令都可能抛出异常
8. 对于大型设计：
   - 在 `scan_text_nodes` 中使用分块参数
   - 通过 WebSocket 更新监控进度
   - 实施适当的错误处理
9. 对于文本操作：
   - 尽可能使用批量操作
   - 考虑结构关系
   - 通过有针对性的导出验证更改
10. 对于转换遗留注释：
    - 扫描文本节点以识别编号标记和描述
    - 使用 `scan_nodes_by_types` 查找注释引用的 UI 元素
    - 使用路径、名称或邻近度将标记与其目标元素匹配
    - 使用 `get_annotations` 适当地分类注释
    - 使用 `set_multiple_annotations` 批量创建原生注释
    - 验证所有注释都正确链接到其目标
    - 成功转换后删除遗留注释节点
11. 将原型连线可视化为 FigJam 连接器：

- 使用 `get_reactions` 提取原型流程，
- 使用 `set_default_connector` 设置默认连接器，
- 使用 `create_connections` 生成连接线，以实现清晰的视觉流程映射。

## 许可证

MIT

