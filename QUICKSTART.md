# 快速开始指南 / Quick Start Guide

## 中文版

### 5分钟快速配置

#### 步骤 1: 获取飞书应用凭证

1. 访问 https://open.feishu.cn/app （国内版）或 https://open.larksuite.com/app （国际版）
2. 点击"创建企业自建应用"
3. 填写应用名称和描述
4. 创建完成后，在"凭证与基础信息"页面找到：
   - **App ID**: 格式类似 `cli_a1b2c3d4e5f6g7h8`
   - **App Secret**: 32位字符串

#### 步骤 2: 配置应用权限
在应用管理页面，进入"权限管理"，根据需要开启以下权限：

**基础权限（推荐全部开启）：**
- ✅ 获取与发送单聊、群组消息 (`im:message`)
- ✅ 获取群组信息 (`im:chat`)
- ✅ 获取通讯录基本信息 (`contact:user.base`)
- ✅ 以应用身份读取通讯录 (`contact:user`)

**文档权限（按需开启）：**
- ✅ 查看、评论、编辑和管理云空间中的文件 (`drive:drive`)
- ✅ 查看、评论和编辑文档 (`docs:doc`)
- ✅ 查看、评论和编辑多维表格 (`bitable:app`)
- ✅ 查看、评论和编辑知识库 (`wiki:wiki`)

#### 步骤 3: 发布应用

1. 在应用管理页面，点击"版本管理与发布"
2. 创建版本并提交审核（企业内部应用通常可快速通过）
3. 或者添加测试用户/测试部门进行测试

#### 步骤 4: 配置 MCP 服务器

**使用 Claude Code CLI（最简单）：**

```bash
claude mcp add lark-mcp -- npx -y @larksuiteoapi/lark-mcp mcp -a cli_YOUR_APP_ID -s YOUR_APP_SECRET
```

**或者手动配置：**

编辑 `~/.claude/settings.json`，添加：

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
        "cli_YOUR_APP_ID",
     "-s",
        "YOUR_APP_SECRET"
      ]
    }
  }
}
```

#### 步骤 5: 验证配置

```bash
# 检查 MCP 服务器状态
claude mcp list

# 应该看到类似输出：
# lark-mcp: npx -y @larksuiteoapi/lark-mcp mcp -a cli_xxx -s xxx - ✓ Connected
```

### 常见问题

**Q: 提示权限不足？**
A: 检查应用是否已发布，或者当前用户是否在测试范围内。

**Q: 连接失败？**
A: 确认 App ID 和 App Secret 是否正确，注意不要有多余的空格。

**Q: 找不到群聊？**
A: 确保机器人已被添加到群聊中，可以在飞书群聊中 @机器人 来添加。

---

## English Version

### 5-Minute Quick Setup

#### Step 1: Get Lark App Credentials

1. Visit https://open.feishu.cn/app (China) or https://open.larksuite.com/app (International)
2. Click "Create Custom App"
3. Fill in app name and description
4. After creation, find in "Credentials & Basic Info":
   - **App ID**: Format like `cli_a1b2c3d4e5f6g7h8`
   - **App Secret**: 32-character string

#### Step 2: Configure App Permissions

In app management, go to "Permission Management" and enable:

**Basic Permissions (Recommended):**
- ✅ Send and receive messages (`im:message`)
- ✅ Get group info (`im:chat`)
- ✅ Get contact basic info (`contact:user.base`)
- ✅ Read contacts as app (`contact:user`)

**Document Permissions (Optional):**
- ✅ Manage files in drive (`drive:drive`)
- ✅ Edit documents (`docs:doc`)
- ✅ Edit bitables (`bitable:app`)
- ✅ Edit wiki (`wiki:wiki`)

#### Step 3: Publish App

1. Go to "Version Management & Release"
2. Create version and submit for review
3. Or add test users/departments for testing

#### Step 4: Configure MCP Server

**Using Claude Code CLI (Easiest):**

```bash
claude mcp add lark-mcp -- npx -y @larksuiteoapi/lark-mcp mcp -a cli_YOUR_APP_ID -s YOUR_APP_SECRET
```

**Or Manual Configuration:**

Edit `~/.claude/settings.json`:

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
        "cli_YOUR_APP_ID",
        "-s",
      "YOUR_APP_SECRET"
      ]
    }
  }
}
```

#### Step 5: Verify Setup

```bash
# Check MCP server status
claude mcp list

# Should see output like:
# lark-mcp: npx -y @larksuiteoapi/lark-mcp mcp -a cli_xxx -s xxx - ✓ Connected
```

### FAQ

**Q: Permission denied error?**
A: Check if app is published or current user is in test scope.

**Q: Connection failed?**
A: Verify App ID and App Secret are correct without extra spaces.

**Q: Can't find chat?**
A: Ensure bot is added to the chat. Mention @bot in Lark chat to add it.
