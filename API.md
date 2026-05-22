# API 参考文档 / API Reference

## 工具分类 / Tool Categories

### 📱 通讯相关 / Communication

#### im_v1_chat_create
创建群聊 / Create a chat

**参数 / Parameters:**
- `name` (string): 群聊名称 / Chat name
- `description` (string, optional): 群聊描述 / Chat description
- `user_id_list` (array, optional): 邀请的用户ID列表 / User IDs to invite
- `bot_id_list` (array, optional): 邀请的机器人ID列表 / Bot IDs to invite
- `chat_type` (string): 群聊类型 `private`/`public` / Chat type
- `owner_id` (string, optional): 群主ID / Owner ID

**返回 / Returns:**
- `chat_id`: 群聊ID / Chat ID
- `name`: 群聊名称 / Chat name

---

#### im_v1_chat_list
获取群聊列表 / List chats

**参数 / Parameters:**
- `page_size` (number, optional): 分页大小 / Page size
- `page_token` (string, optional): 分页标记 / Page token
- `sort_type` (string, optional): 排序方式 / Sort type

**返回 / Returns:**
- `items`: 群聊列表 / Chat list
- `page_token`: 下一页标记 / Next page token
---

#### im_v1_chatMembers_get
获取群成员列表 / Get chat members

**参数 / Parameters:**
- `chat_id` (string, required): 群聊ID / Chat ID
- `page_size` (number, optional): 分页大小 / Page size
- `page_token` (string, optional): 分页标记 / Page token

**返回 / Returns:**
- `items`: 成员列表 / Member list
- `page_token`: 下一页标记 / Next page token

---

#### im_v1_message_create
发送消息 / Send message

**参数 / Parameters:**
- `receive_id` (string, required): 接收者ID / Receiver ID
- `receive_id_type` (string, required): ID类型 `open_id`/`user_id`/`chat_id` / ID type
- `msg_type` (string, required): 消息类型 / Message type
  - `text`: 文本 / Text
  - `post`: 富文本 / Rich text
  - `image`: 图片 / Image
  - `file`: 文件 / File
  - `interactive`: 卡片 / Card
- `content` (string, required): 消息内容（JSON字符串）/ Message content (JSON string)

**返回 / Returns:**
- `message_id`: 消息ID / Message ID

**示例 / Example:**
```json
{
  "receive_id": "oc_xxx",
  "receive_id_type": "chat_id",
  "msg_type": "text",
  "content": "{\"text\":\"Hello World\"}"
}
```

---

#### im_v1_message_list
获取消息历史 / Get message history

**参数 / Parameters:**
- `container_id` (string, required): 容器ID（群聊ID或用户ID）/ Container ID
- `container_id_type` (string, required): 容器类型 `chat`/`thread` / Container type
- `start_time` (string, optional): 开始时间（秒级时间戳）/ Start time
- `end_time` (string, optional): 结束时间（秒级时间戳）/ End time
- `page_size` (number, optional): 分页大小 / Page size
- `page_token` (string, optional): 分页标记 / Page token

**返回 / Returns:**
- `items`: 消息列表 / Message list
- `page_token`: 下一页标记 / Next page token

---

### 📄 文档相关 / Documents

#### docx_builtin_search
搜索文档 / Search documents

**参数 / Parameters:**
- `search_key` (string, required): 搜索关键词 / Search keyword
- `count` (number, optional): 返回数量（0-50）/ Result count (0-50)
- `offset` (number, optional): 偏移量 / Offset
- `owner_ids` (array, optional): 文档所有者ID列表 / Owner IDs
- `chat_ids` (array, optional): 群聊ID列表 / Chat IDs
- `docs_types` (array, optional): 文档类型 / Document types
  - `doc`: 旧版文档 / Legacy doc
  - `docx`: 新版文档 / New doc
  - `sheet`: 电子表格 / Spreadsheet
  - `bitable`: 多维表格 / Bitable
  - `mindnote`: 思维笔记 / Mind note
  - `file`: 文件 / File

**返回 / Returns:**
- `docs_entities`: 文档列表 / Document list

---

#### docx_builtin_import
导入文档 / Import document

**参数 / Parameters:**
- `file_name` (string, required): 文件名（最大27字符）/ File name (max 27 chars)
- `markdown` (string, required): Markdown内容 / Markdown content

**返回 / Returns:**
- `doc_token`: 文档token / Document token
- `url`: 文档URL / Document URL

---

#### docx_v1_document_rawContent
获取文档内容 / Get document content

**参数 / Parameters:**
- `document_id` (string, required): 文档ID / Document ID
- `lang` (number, optional): 语言 `0`(中文)/`1`(英文) / Language

**返回 / Returns:**
- `content`: 文档纯文本内容 / Plain text content

---

### 📊 多维表格 / Bitable

## bitable_v1_app_create
创建多维表格应用 / Create bitable app

**参数 / Parameters:**
- `name` (string, required): 应用名称 / App name
- `folder_token` (string, optional): 文件夹token / Folder token
- `time_zone` (string, optional): 时区 / Time zone

**返回 / Returns:**
- `app_token`: 应用token / App token
- `name`: 应用名称 / App name
- `url`: 应用URL / App URL

---

#### bitable_v1_appTable_create
创建数据表 / Create table

**参数 / Parameters:**
- `app_token` (string, required): 应用token / App token
- `table.name` (string, required): 表名 / Table name
- `table.default_view_name` (string, optional): 默认视图名 / Default view name
- `table.fields` (array, optional): 字段列表 / Field list

**字段类型 / Field Types:**
- `1`: 多行文本 / Multi-line text
- `2`: 数字 / Number
- `3`: 单选 / Single select
- `4`: 多选 / Multi select
- `5`: 日期 / Date
- `7`: 复选框 / Checkbox
- `11`: 人员 / Person
- `13`: 电话 / Phone
- `15`: 超链接 / URL
- `17`: 附件 / Attachment
- `18`: 单向关联 / Single link
- `20`: 公式 / Formula
- `21`: 双向关联 / Duplex link
- `22`: 地理位置 / Location

**返回 / Returns:**
- `table_id`: 表ID / Table ID
- `name`: 表名 / Table name

---

#### bitable_v1_appTable_list
列出所有表 / List tables

**参数 / Parameters:**
- `app_token` (string, required): 应用token / App token
- `page_size` (number, optional): 分页大小 / Page size
- `page_token` (string, optional): 分页标记 / Page token

**返回 / Returns:**
- `items`: 表列表 / Table list
- `page_token`: 下一页标记 / Next page token

---

#### bitable_v1_appTableField_list
列出字段 / List fields

**参数 / Parameters:**
- `app_token` (string, required): 应用token / App token
- `table_id` (string, required): 表ID / Table ID
- `view_id` (string, optional): 视图ID / View ID
- `page_size` (number, optional): 分页大小 / Page size
- `page_token` (string, optional): 分页标记 / Page token

**返回 / Returns:**
- `items`: 字段列表 / Field list

---

#### bitable_v1_appTableRecord_create
创建记录 / Create record

**参数 / Parameters:**
- `app_token` (string, required): 应用token / App token
- `table_id` (string, required): 表ID / Table ID
- `fields` (object, required): 字段值 / Field values

**返回 / Returns:**
- `record_id`: 记录ID / Record ID
- `fields`: 字段值 / Field values

---

#### bitable_v1_appTableRecord_search
搜索记录 / Search records

**参数 / Parameters:**
- `app_token` (string, required): 应用token / App token
- `table_id` (string, required): 表ID / Table ID
- `view_id` (string, optional): 视图ID / View ID
- `field_names` (array, optional): 字段名列表 / Field names
- `filter` (object, optional): 过滤条件 / Filter conditions
  - `conjunction`: 连接符 `and`/`or` / Conjunction
  - `conditions`: 条件列表 / Conditions
    - `field_name`: 字段名 / Field name
    - `operator`: 操作符 / Operator
      - `is`: 等于 / Equals
      - `isNot`: 不等于 / Not equals
      - `contains`: 包含 / Contains
      - `doesNotContain`: 不包含 / Does not contain
      - `isEmpty`: 为空 / Is empty
      - `isNotEmpty`: 不为空 / Is not empty
      - `isGreater`: 大于 / Greater than
      - `isLess`: 小于 / Less than
    - `value`: 值列表 / Values
- `sort` (array, optional): 排序规则 / Sort rules
- `page_size` (number, optional): 分页大小（最大500）/ Page size (max 500)
- `page_token` (string, optional): 分页标记 / Page token

**返回 / Returns:**
- `items`: 记录列表 / Record list
- `page_token`: 下一页标记 / Next page token

**示例 / Example:**
```json
{
  "filter": {
    "conjunction": "and",
    "conditions": [
      {
        "field_name": "状态",
        "operator": "is",
        "value": ["进行中"]
      },
      {
        "field_name": "优先级",
        "operator": "is",
        "value": ["高"]
      }
    ]
  },
  "sort": [
    {
      "field_name": "创建时间",
      "desc": true
    }
  ]
}
```

---

#### bitable_v1_appTableRecord_update
更新记录 / Update record

**参数 / Parameters:**
- `app_token` (string, required): 应用token / App token
- `table_id` (string, required): 表ID / Table ID
- `record_id` (string, required): 记录ID / Record ID
- `fields` (object, required): 字段值 / Field values

**返回 / Returns:**
- `record_id`: 记录ID / Record ID
- `fields`: 更新后的字段值 / Updated field values

---

### 📚 Wiki

#### wiki_v1_node_search
搜索Wiki / Search wiki

**参数 / Parameters:**
- `query` (string, required): 搜索关键词 / Search keyword
- `space_id` (string, optional): 空间ID / Space ID
- `node_id` (string, optional): 节点ID / Node ID
- `page_size` (number, optional): 分页大小 / Page size
- `page_token` (string, optional): 分页标记 / Page token

**返回 / Returns:**
- `items`: Wiki节点列表 / Wiki node list
- `page_token`: 下一页标记 / Next page token

---

#### wiki_v2_space_getNode
获取Wiki节点信息 / Get wiki node info

**参数 / Parameters:**
- `token` (string, required): 节点token / Node token
- `obj_type` (string, optional): 对象类型 / Object type
  - `doc`: 文档 / Document
  - `docx`: 新版文档 / New document
  - `sheet`: 电子表格 / Spreadsheet
  - `mindnote`: 思维笔记 / Mind note
  - `bitable`: 多维表格 / Bitable
  - `wiki`: Wiki / Wiki

**返回 / Returns:**
- `node`: Wiki节点信息 / Wiki node info

---

### 🔐 权限管理 / Permissions

#### drive_v1_permissionMember_create
添加协作者 / Add collaborator
**参数 / Parameters:**
- `token` (string, required): 文档token / Document token
- `type` (string, required): 文档类型 / Document type
  - `doc`: 文档 / Document
  - `docx`: 新版文档 / New document
  - `sheet`: 电子表格 / Spreadsheet
  - `bitable`: 多维表格 / Bitable
  - `wiki`: Wiki / Wiki
  - `folder`: 文件夹 / Folder
- `member_type` (string, required): 成员类型 / Member type
  - `email`: 邮箱 / Email
  - `openid`: Open ID
  - `userid`: User ID
  - `openchat`: 群聊 / Chat
  - `opendepartmentid`: 部门 / Department
- `member_id` (string, required): 成员ID / Member ID
- `perm` (string, required): 权限角色 / Permission role
  - `view`: 可阅读 / View
  - `edit`: 可编辑 / Edit
  - `full_access`: 可管理 / Full access

**返回 / Returns:**
- `member`: 成员信息 / Member info

---

### 👤 用户管理 / User Management

#### contact_v3_user_batchGetId
批量获取用户ID / Batch get user IDs

**参数 / Parameters:**
- `emails` (array, optional): 邮箱列表（最多50个）/ Email list (max 50)
- `mobiles` (array, optional): 手机号列表（最多50个）/ Mobile list (max 50)
- `include_resigned` (boolean, optional): 是否包含离职员工 / Include resigned users

**返回 / Returns:**
- `user_list`: 用户列表 / User list
  - `user_id`: 用户ID / User ID
  - `open_id`: Open ID
  - `union_id`: Union ID

---

## 错误码 / Error Codes

| 错误码 / Code | 说明 / Description |
|------------|----------------|
| 0 | 成功 / Success |
| 99991663 | 应用未获得权限 / App lacks permission |
| 99991668 | 用户或应用无权限 / User/app unauthorized |
| 230001 | 参数错误 / Invalid parameter |
| 230002 | 资源不存在 / Resource not found |
| 230003 | 资源已存在 / Resource already exists |
| 230004 | 操作频繁 / Rate limit exceeded |

---

## 最佳实践 / Best Practices

### 1. 分页处理 / Pagination
```javascript
let page_token = null;
do {
  const result = await listRecords({ page_token });
  // 处理结果 / Process results
  page_token = result.page_token;
} while (page_token);
```

### 2. 错误处理 / Error Handling
```javascript
try {
  await sendMessage({ ... });
} catch (error) {
  if (error.code === 99991663) {
    // 权限不足 / Permission denied
  }
}
```

### 3. 批量操作 / Batch Operations
```javascript
// 批量获取用户ID / Batch get user IDs
const emails = ['user1@company.com', 'user2@company.com'];
const users = await batchGetUserId({ emails });
```

### 4. 过滤与排序 / Filter & Sort
```javascript
// 复杂查询 / Complex query
const records = await searchRecords({
  filter: {
    conjunction: 'and',
    conditions: [
      { field_name: '状态', operator: 'is', value: ['进行中'] },
      { field_name: '优先级', operator: 'is', value: ['高'] }
    ]
  },
  sort: [
    { field_name: '创建时间', desc: true }
  ]
});
```
