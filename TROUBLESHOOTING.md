# 故障排查指南 / Troubleshooting Guide

## 常见问题 / Common Issues

### 1. 连接问题 / Connection Issues

#### 问题：MCP 服务器无法连接
**症状 / Symptoms:**
```
lark-mcp: npx -y @larksuiteoapi/lark-mcp mcp -a cli_xxx -s xxx - ✗ Failed
```

**解决方案 / Solutions:**

1. **检查网络连接 / Check network connection**
   ```bash
   # 测试网络连接
   ping open.feishu.cn
   # 或国际版
   ping open.larksuite.com
   ```

2. **验证凭证格式 / Verify credential format**
   - App ID 应该以 `cli_` 开头 / App ID should start with `cli_`
   - App Secret 应该是32位字符串 / App Secret should be 32 characters
   - 确保没有多余的空格或换行符 / Ensure no extra spaces or newlines

3. **检查 Node.js 版本 / Check Node.js version**
   ```bash
   node --version  # 应该 >= 18.0.0 / Should be >= 18.0.0
   ```

4. **清除 npm 缓存 / Clear npm cache**
   ```bash
   npm cache clean --force
   npx clear-npx-cache
   ```

---

### 2. 权限问题 / Permission Issues

#### 问题：API 调用返回权限错误
**错误码 / Error Code:** `99991663` 或 `99991668`

**解决方案 / Solutions:**

1. **检查应用权限配置 / Check app permissions**
   - 登录飞书开放平台 / Login to Lark Open Platform
   - 进入应用管理 → 权限管理 / Go to App Management → Permissions
   - 确认所需权限已开启 / Confirm required permissions are enabled

2. **检查应用发布状态 / Check app publish status**
   - 应用必须已发布或在测试范围内 / App must be published or in test scope
   - 确认当前用户在可用范围内 / Confirm current user is in available scope

3. **检查机器人是否在群聊中 / Check if bot is in chat**
   ```
   # 在飞书群聊中 @机器人名称 来添加机器人
   # Mention @bot_name in Lark chat to add bot
   ```

4. **权限范围对照表 / Permission scope reference**
   | 功能 / Feature | 所需权限 / Required Permission |
   |-------------|------------------|
   | 发送消息 / Send message | `im:message` |
   | 获取群信息 / Get chat info | `im:chat` |
   | 读取通讯录 / Read contacts | `contact:user` |
   | 操作文档 / Manage docs | `docs:doc`, `drive:drive` |
   | 操作多维表格 / Manage bitable | `bitable:app` |
   | 操作Wiki / Manage wiki | `wiki:wiki` |

---

### 3. 消息发送失败 / Message Send Failure

#### 问题：无法发送消息到群聊
**错误 / Error:** `Resource not found` 或 `Invalid chat_id`

**解决方案 / Solutions:**

1. **验证 chat_id 格式 / Verify chat_id format**
   ```bash
   # chat_id 应该以 oc_ 开头
   # chat_id should start with oc_
   # 示例 / Example: oc_a5b4c3d2e1f0
   ```

2. **确认机器人在群聊中 / Confirm bot is in chat**
   ```bash
   # 获取机器人所在的群聊列表
   # Get list of chats where bot is a member
   claude mcp list
   # 然后使用 im_v1_chat_list 工具
   ```

3. **检查消息格式 / Check message format**
   ```json
   // 正确的文本消息格式 / Correct text message format
   {
     "receive_id": "oc_xxx",
     "receive_id_type": "chat_id",
     "msg_type": "text",
     "content": "{\"text\":\"Hello\"}"  // 注意：content 是 JSON 字符串
   }
   ```

4. **检查消息内容大小 / Check message size**
   - 文本消息：最大 150 KB / Text: max 150 KB
   - 卡片消息：最大 30 KB / Card: max 30 KB

---

### 4. 文档操作失败 / Document Operation Failure

#### 问题：无法读取或修改文档
**错误 / Error:** `Permission denied` 或 `Document not found`

**解决方案 / Solutions:**

1. **检查文档 token 格式 / Verify document token format**
   ```bash
   # 不同类型文档的 token 前缀
   # Token prefixes for different document types:
   # - 文档 / Doc: doxcn...
   # - 电子表格 / Sheet: shtcn...
   # - 多维表格 / Bitable: bascn... 或 appbcn...
   # - Wiki: wikcn...
   ```

2. **确认应用有文档访问权限 / Confirm app has document access**
   - 方法1：将应用添加为文档协作者 / Method 1: Add app as collaborator
   - 方法2：使用用户身份访问（需要用户授权）/ Method 2: Use user identity (requires user auth)

3. **检查文档是否存在 / Check if document exists**
   ```bash
   # 使用搜索功能验证文档存在
   # Use search to verify document exists
   ```

---

### 5. 多维表格操作问题 / Bitable Operation Issues

#### 问题：记录创建或更新失败
**错误 / Error:** `Invalid field value` 或 `Field not found`

**解决方案 / Solutions:**

1. **检查字段类型匹配 / Check field type matching**
   ```javascript
   // 字段类型与值的对应关系
   // Field type to value mapping:
   {
     "文本": "string",       // Text: string
   "数字": 123,             // Number: number
     "单选": "选项1",         // Single select: option name
   "多选": ["选项1", "选项2"], // Multi select: array of options
     "日期": 1710000000000,     // Date: timestamp in milliseconds
     "复选框": true,             // Checkbox: boolean
     "人员": [{"id": "ou_xxx"}] // Person: array of user objects
   }
   ```

2. **先获取字段列表 / Get field list first**
   ```bash
   # 使用 bitable_v1_appTableField_list 获取所有字段信息
   # Use bitable_v1_appTableField_list to get all field info
   ```

3. **检查必填字段 / Check required fields**
   - 确保所有必填字段都有值 / Ensure all required fields have values
   - 第一个字段（索引字段）必须有值 / First field (index field) must have value

---

### 6. 用户ID获取问题 / User ID Retrieval Issues

#### 问题：无法通过邮箱或手机号获取用户ID
**错误 / Error:** `User not found`

**解决方案 / Solutions:**

1. **检查邮箱格式 / Check email format**
   ```bash
   # 必须使用企业邮箱，不支持个人邮箱
   # Must use corporate email, personal email not supported
   # 正确 / Correct: user@company.com
   # 错误 / Wrong: user@gmail.com
   ```

2. **检查手机号格式 / Check phone format**
   ```bash
   # 国际号码需要加国家代码
   # International numbers need country code
   # 中国 / China: +86-13800138000
   # 美国 / US: +1-5550123
   ```

3. **确认用户在企业内 / Confirm user is in organization**
   - 用户必须是企业成员 / User must be organization member
   - 如果是外部用户，需要先添加为外部联系人 / External users need to be added as external contacts

---

### 7. 性能问题 / Performance Issues

#### 问题：API 调用响应慢
**症状 / Symptoms:** 请求超时或响应时间过长 / Request timeout or slow response

**解决方案 / Solutions:**

1. **使用分页减少数据量 / Use pagination to reduce data**
   ```javascript
   // 不要一次获取所有数据
   // Don't fetch all data at once
   {
     "page_size": 50,  // 推荐值 / Recommended: 20-100
     "page_token": "xxx"
   }
   ```

2. **使用字段过滤 / Use field filtering**
   ```javascript
   // 只获取需要的字段
   // Only fetch required fields
   {
     "field_names": ["字段1", "字段2"]
   }
   ```

3. **避免频繁调用 / Avoid frequent calls**
   - 实现本地缓存 / Implement local caching
   - 批量操作代替单个操作 / Use batch operations instead of individual calls
   - 遵守 API 限流规则 / Follow API rate limits

---

## 调试技巧 / Debugging Tips

### 1. 启用详细日志 / Enable verbose logging

```bash
# 设置环境变量启用调试模式
# Set environment variable to enable debug mode
export DEBUG=lark-mcp:*

# 重新启动 MCP 服务器
# Restart MCP server
claude mcp restart lark-mcp
```

### 2. 查看 MCP 日志 / View MCP logs

```bash
# Claude Code CLI 日志位置
# Claude Code CLI log location
ls -la ~/Library/Caches/claude-cli-nodejs/*/mcp-logs-lark-mcp/

# 查看最新日志
# View latest logs
tail -f ~/Library/Caches/claude-cli-nodejs/*/mcp-logs-lark-mcp/latest.log
```

### 3. 测试 API 调用 / Test API calls

```bash
# 使用 curl 直接测试飞书 API
# Test Lark API directly with curl
curl -X POST 'https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal' \
  -H 'Content-Type: application/json' \
  -d '{
    "app_id": "cli_xxx",
    "app_secret": "xxx"
  }'
```

### 4. 验证凭证 / Verify credentials

```bash
# 检查凭证是否正确
# Check if credentials are correct
npx @larksuiteoapi/lark-mcp mcp -a YOUR_APP_ID -s YOUR_APP_SECRET --test
```

---

## 获取帮助 / Getting Help

### 官方资源 / Official Resources

- 📖 [飞书开放平台文档](https://open.feishu.cn/document)
- 💬 [开发者社区](https://open.feishu.cn/community)
- 🐛 [问题反馈](https://github.com/larksuite/oapi-sdk-nodejs/issues)

### 社区支持 / Community Support

- GitHub Issues: [提交问题](https://github.com/Chranos/lark-mcp-dm/issues)
- 讨论区: [参与讨论](https://github.com/Chranos/lark-mcp-dm/discussions)

---

## 常见错误码速查 / Quick Error Code Reference

| 错误码 / Code | 含义 / Meaning | 解决方案 / Solution |
|--------|------------|----------------|
| 0 | 成功 / Success | - |
| 99991663 | 应用无权限 / App lacks permission | 检查应用权限配置 / Check app permissions |
| 99991668 | 用户无权限 / User unauthorized | 确认用户在可用范围 / Confirm user in scope |
| 230001 | 参数错误 / Invalid parameter | 检查参数格式 / Check parameter format |
| 230002 | 资源不存在 / Resource not found | 验证资源ID / Verify resource ID |
| 230003 | 资源已存在 / Resource exists | 使用更新而非创建 / Use update instead of create |
| 230004 | 请求过于频繁 / Rate limit | 降低请求频率 / Reduce request rate |
| 99991400 | 系统错误 / System error | 稍后重试 / Retry later |
| 99991401 | 参数校验失败 / Validation failed | 检查必填参数 / Check required params |
| 99991402 | 请求体过大 / Request too large | 减少数据量 / Reduce data size |
