# Lark MCP (飞书 MCP 服务器)

[English](#english) | [中文](#中文)

---

## 中文

### 简介

Lark MCP 是一个用于飞书（Lark/Feishu）的 Model Context Protocol (MCP) 服务器，允许 AI 助手（如 Claude）通过标准化接口与飞书 API 进行交互。

### 功能特性

- **文档管理**
  - 多维表格（Base）：创建应用、表格、字段，搜索和更新记录
  - 文档操作：导入文档、搜索文档、获取文档内容
  - Wiki 操作：搜索 Wiki、获取节点信息
  - 权限管理：添加协作者权限

- **通讯功能**
  - 群聊管理：创建群聊、获取群列表、获取群成员
  - 消息管理：发送消息、获取聊天历史

- **用户管理**
  - 通过邮箱或手机号获取用户 ID

### 安装配置

#### 前置要求

- Node.js 18+ 或支持 npx 的环境
- 飞书开放平台应用凭证（App ID 和 App Secret）

#### 获取飞书应用凭证

1. 访问 [飞书开放平台](https://open.feishu.cn/app)
2. 创建企业自建应用或获取现有应用
3. 在应用详情页获取：
   - **App ID**（应用 ID）
   - **App Secret**（应用密钥）
4. 配置应用权限（根据需要的功能开启相应权限）

#### 配置方法

### 方法一：使用 Claude Code CLI（推荐）

```bash
# 添加 MCP 服务器
claude mcp add lark-mcp -- npx -y @larksuiteoapi/lark-mcp mcp -a YOUR_APP_ID -s YOUR_APP_SECRET

# 验证配置
claude mcp list
```

##### 方法二：手动配置

在 Claude 配置文件中添加（通常位于 `~/.claude/settings.json` 或 `~/.config/claude/mcp_config.json`）：

```json
{
  "mcpServers": {
    "lark-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@larksuiteoapi/lark-mcp",
        "mcp",
      "-a",
        "YOUR_APP_ID",
        "-s",
        "YOUR_APP_SECRET"
      ]
    }
  }
}
```

##### 方法三：环境变量配置

```bash
# 设置环境变量
export LARK_APP_ID="your_app_id"
export LARK_APP_SECRET="your_app_secret"

# 使用环境变量启动
npx -y @larksuiteoapi/lark-mcp mcp -a $LARK_APP_ID -s $LARK_APP_SECRET
```

### 使用示例

配置完成后，你可以在 Claude 中直接使用飞书功能：

```
# 创建群聊
请帮我创建一个名为"项目讨论组"的飞书群聊

# 发送消息
向群聊 [chat_id] 发送消息："会议将在下午3点开始"

# 搜索文档
搜索飞书文档中包含"季度报告"的文件

# 创建多维表格
创建一个新的多维表格用于任务管理
```

### 可用工具列表

<details>
<summary>点击展开完整工具列表</summary>

#### 文档相关
- `bitable_v1_app_create` - 创建多维表格应用
- `bitable_v1_appTable_create` - 创建数据表
- `bitable_v1_appTable_list` - 列出所有表格
- `bitable_v1_appTableField_list` - 列出字段
- `bitable_v1_appTableRecord_create` - 创建记录
- `bitable_v1_appTableRecord_search` - 搜索记录
- `bitable_v1_appTableRecord_update` - 更新记录
- `docx_builtin_import` - 导入文档
- `docx_builtin_search` - 搜索文档
- `docx_v1_document_rawContent` - 获取文档内容
- `drive_v1_permissionMember_create` - 添加权限
- `wiki_v1_node_search` - 搜索 Wiki
- `wiki_v2_space_getNode` - 获取 Wiki 节点

#### 通讯相关
- `im_v1_chat_create` - 创建群聊
- `im_v1_chat_list` - 获取群列表
- `im_v1_chatMembers_get` - 获取群成员
- `im_v1_message_create` - 发送消息
- `im_v1_message_list` - 获取消息历史

#### 用户相关
- `contact_v3_user_batchGetId` - 批量获取用户 ID

</details>

### 权限配置

使用不同功能需要在飞书开放平台配置相应的权限：

- **消息与群组**：`im:message`, `im:chat`
- **文档与云空间**：`docs:doc`, `drive:drive`, `wiki:wiki`
- **通讯录**：`contact:user`

### 故障排查

#### 连接失败

```bash
# 检查 MCP 服务器状态
claude mcp list

# 查看详细日志
claude mcp get lark-mcp
```

#### 权限错误

确保在飞书开放平台为应用开启了所需的 API 权限，并且应用已发布或在测试范围内。

#### 凭证错误

验证 App ID 和 App Secret 是否正确：
- App ID 格式：`cli_xxxxxxxxxxxxxxxx`
- App Secret 格式：32 位字符串

### 安全建议

- ⚠️ **不要**将 App ID 和 App Secret 提交到版本控制系统
- 使用环境变量或密钥管理工具存储凭证
- 定期轮换 App Secret
- 遵循最小权限原则，仅开启必要的 API 权限

### 相关链接

- [飞书开放平台文档](https://open.feishu.cn/document)
- [MCP 协议规范](https://modelcontextprotocol.io)
- [Claude Code 文档](https://docs.anthropic.com/claude/docs)

### 许可证
本项目基于原始 [@larksuiteoapi/lark-mcp](https://www.npmjs.com/package/@larksuiteoapi/lark-mcp) 包，遵循其原始许可证。

---

## English

### Introduction

Lark MCP is a Model Context Protocol (MCP) server for Lark/Feishu, enabling AI assistants like Claude to interact with Lark APIs through a standardized interface.

### Features

- **Document Management**
  - Base (Bitable): Create apps, tables, fields; search and update records
  - Document operations: Import, search, and retrieve document content
  - Wiki operations: Search Wiki and get node information
  - Permission management: Add collaborator permissions

- **Communication**
  - Chat management: Create chats, list chats, get chat members
  - Messaging: Send messages, retrieve chat history

- **User Management**
  - Get user IDs by email or phone number

### Installation & Configuration

#### Prerequisites

- Node.js 18+ or environment with npx support
- Lark Open Platform app credentials (App ID and App Secret)

#### Obtaining Lark App Credentials

1. Visit [Lark Open Platform](https://open.larksuite.com/app)
2. Create a custom app or use an existing one
3. Get from app details page:
   - **App ID**
   - **App Secret**
4. Configure app permissions (enable required scopes)

#### Configuration Methods

##### Method 1: Using Claude Code CLI (Recommended)

```bash
# Add MCP server
claude mcp add lark-mcp -- npx -y @larksuiteoapi/lark-mcp mcp -a YOUR_APP_ID -s YOUR_APP_SECRET

# Verify configuration
claude mcp list
```

##### Method 2: Manual Configuration

Add to Claude config file (typically `~/.claude/settings.json` or `~/.config/claude/mcp_config.json`):

```json
{
  "mcpServers": {
    "lark-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@larksuiteoapi/lark-mcp",
        "mcp",
      "-a",
        "YOUR_APP_ID",
        "-s",
        "YOUR_APP_SECRET"
    ]
    }
  }
}
```

### Method 3: Environment Variables

```bash
# Set environment variables
export LARK_APP_ID="your_app_id"
export LARK_APP_SECRET="your_app_secret"

# Start with environment variables
npx -y @larksuiteoapi/lark-mcp mcp -a $LARK_APP_ID -s $LARK_APP_SECRET
```

### Usage Examples

After configuration, you can use Lark features directly in Claude:

```
# Create a chat
Create a Lark chat named "Project Discussion"

# Send a message
Send message to chat [chat_id]: "Meeting starts at 3 PM"

# Search documents
Search Lark documents containing "quarterly report"

# Create a bitable
Create a new bitable for task management
```

### Available Tools

<details>
<summary>Click to expand full tool list</summary>

#### Document Related
- `bitable_v1_app_create` - Create bitable app
- `bitable_v1_appTable_create` - Create table
- `bitable_v1_appTable_list` - List tables
- `bitable_v1_appTableField_list` - List fields
- `bitable_v1_appTableRecord_create` - Create record
- `bitable_v1_appTableRecord_search` - Search records
- `bitable_v1_appTableRecord_update` - Update record
- `docx_builtin_import` - Import document
- `docx_builtin_search` - Search documents
- `docx_v1_document_rawContent` - Get document content
- `drive_v1_permissionMember_create` - Add permissions
- `wiki_v1_node_search` - Search Wiki
- `wiki_v2_space_getNode` - Get Wiki node

#### Communication Related
- `im_v1_chat_create` - Create chat
- `im_v1_chat_list` - List chats
- `im_v1_chatMembers_get` - Get chat members
- `im_v1_message_create` - Send message
- `im_v1_message_list` - Get message history

#### User Related
- `contact_v3_user_batchGetId` - Batch get user IDs

</details>

### Permission Configuration

Different features require corresponding permissions in Lark Open Platform:

- **Messaging & Groups**: `im:message`, `im:chat`
- **Documents & Drive**: `docs:doc`, `drive:drive`, `wiki:wiki`
- **Contacts**: `contact:user`

### Troubleshooting

#### Connection Failed

```bash
# Check MCP server status
claude mcp list

# View detailed logs
claude mcp get lark-mcp
```

#### Permission Errors

Ensure required API permissions are enabled in Lark Open Platform and the app is published or within test scope.

#### Credential Errors

Verify App ID and App Secret format:
- App ID format: `cli_xxxxxxxxxxxxxxxx`
- App Secret format: 32-character string

### Security Recommendations

- ⚠️ **Never** commit App ID and App Secret to version control
- Use environment variables or secret management tools
- Rotate App Secret regularly
- Follow principle of least privilege for API permissions

### Related Links

- [Lark Open Platform Documentation](https://open.larksuite.com/document)
- [MCP Protocol Specification](https://modelcontextprotocol.io)
- [Claude Code Documentation](https://docs.anthropic.com/claude/docs)

### License

This project is based on the original [@larksuiteoapi/lark-mcp](https://www.npmjs.com/package/@larksuiteoapi/lark-mcp) package and follows its original license.
