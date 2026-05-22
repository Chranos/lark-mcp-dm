# 使用示例 / Usage Examples

## 中文示例

### 1. 群聊管理

#### 创建群聊
```
请帮我创建一个名为"产品需求讨论"的飞书群聊，并邀请以下成员：
- 张三 (zhangsan@company.com)
- 李四 (lisi@company.com)
```

#### 获取群聊列表
```
列出我所在的所有飞书群聊
```

#### 获取群成员
```
查看群聊 [chat_id] 的所有成员
```

### 2. 消息发送

#### 发送文本消息
```
向群聊 oc_xxx 发送消息："今天下午3点开会，请大家准时参加"
```

#### 发送富文本消息
```
向用户 ou_xxx 发送一条富文本消息，包含：
- 标题：项目进度更新
- 内容：本周完成了以下任务...
```

#### 发送卡片消息
```
向群聊发送一个交互式卡片，包含项目状态和操作按钮
```

### 3. 文档操作

#### 搜索文档
```
搜索飞书云文档中包含"2024年度总结"的所有文件
```

#### 获取文档内容
```
读取文档 [doc_id] 的纯文本内容
```

#### 导入文档
```
将以下 Markdown 内容导入为飞书文档：
# 会议纪要
## 时间：2024-03-15
...
```

### 4. 多维表格操作

#### 创建多维表格
```
创建一个新的多维表格，用于管理项目任务，包含以下字段：
- 任务名称（文本）
- 负责人（人员）
- 截止日期（日期）
- 状态（单选：待开始/进行中/已完成）
- 优先级（单选：高/中/低）
```

#### 添加记录
```
在多维表格 [app_token] 的 [table_id] 中添加一条新记录：
- 任务名称：完成API文档
- 负责人：张三
- 截止日期：2024-03-20
- 状态：进行中
- 优先级：高
```

#### 搜索记录
```
在多维表格中搜索所有状态为"进行中"且优先级为"高"的任务
```

#### 更新记录
```
将记录 [record_id] 的状态更新为"已完成"
```

### 5. Wiki 操作

#### 搜索 Wiki
```
在飞书知识库中搜索关于"API接口文档"的内容
```

#### 获取 Wiki 节点信息
```
获取 Wiki 节点 [node_token] 的详细信息
```

### 6. 权限管理

#### 添加文档协作者
```
将用户 zhangsan@company.com 添加为文档 [doc_token] 的编辑者
```

#### 添加群组权限
```
给部门 [department_id] 添加对文档的查看权限
```

### 7. 用户管理

#### 通过邮箱获取用户ID
```
获取以下邮箱对应的飞书用户ID：
- zhangsan@company.com
- lisi@company.com
```

#### 通过手机号获取用户ID
```
获取手机号 +86-13800138000 对应的用户ID
```

---

## English Examples

### 1. Chat Management

#### Create Chat
```
Create a Lark chat named "Product Requirements Discussion" and invite:
- John (john@company.com)
- Jane (jane@company.com)
```

#### List Chats
```
List all my Lark chats
```

#### Get Chat Members
```
Show all members in chat [chat_id]
```
### 2. Messaging

#### Send Text Message
```
Send message to chat oc_xxx: "Meeting at 3 PM today, please be on time"
```

#### Send Rich Text
```
Send a rich text message to user ou_xxx with:
- Title: Project Progress Update
- Content: Completed tasks this week...
```

#### Send Card Message
```
Send an interactive card to the chat with project status and action buttons
```

### 3. Document Operations

#### Search Documents
```
Search Lark documents containing "2024 Annual Summary"
```

#### Get Document Content
```
Read the plain text content of document [doc_id]
```

#### Import Document
```
Import the following Markdown as a Lark document:
# Meeting Minutes
## Date: 2024-03-15
...
```

### 4. Bitable Operations

#### Create Bitable
```
Create a new bitable for project task management with fields:
- Task Name (Text)
- Owner (Person)
- Due Date (Date)
- Status (Single Select: To Do/In Progress/Done)
- Priority (Single Select: High/Medium/Low)
```

#### Add Record
```
Add a new record to bitable [app_token] table [table_id]:
- Task Name: Complete API Documentation
- Owner: John
- Due Date: 2024-03-20
- Status: In Progress
- Priority: High
```

#### Search Records
```
Search for all tasks with status "In Progress" and priority "High"
```

#### Update Record
```
Update record [record_id] status to "Done"
```

### 5. Wiki Operations

#### Search Wiki
```
Search Lark wiki for "API Documentation"
```

#### Get Wiki Node Info
```
Get detailed information for wiki node [node_token]
```

### 6. Permission Management

#### Add Document Collaborator
```
Add user john@company.com as editor to document [doc_token]
```

#### Add Group Permission
```
Grant view permission to department [department_id] for the document
```

### 7. User Management

#### Get User ID by Email
```
Get Lark user IDs for emails:
- john@company.com
- jane@company.com
```

#### Get User ID by Phone
```
Get user ID for phone number +1-555-0123
```

---

## 高级用例 / Advanced Use Cases

### 自动化工作流

## 每日站会提醒
```
每天早上9点向"开发团队"群聊发送站会提醒，包含：
1. 今日议程
2. 昨日完成事项（从多维表格读取）
3. 今日计划（从多维表格读取）
```

#### 任务状态同步
```
当多维表格中的任务状态变更为"已完成"时，自动向相关人员发送通知消息
```

#### 文档审批流程
```
1. 创建审批文档
2. 添加审批人为协作者
3. 发送审批通知消息
4. 记录审批状态到多维表格
```

### 数据分析

#### 统计群聊活跃度
```
分析过去7天内各个群聊的消息数量和活跃用户
```

#### 任务完成率报告
```
从多维表格中统计本周任务完成情况，生成报告并发送到管理群
```

### 集成场景

#### 与 CI/CD 集成
```
当代码部署完成后，自动向技术群发送部署通知，包含：
- 部署版本
- 变更内容
- 部署状态
```

#### 与监控系统集成
```
当系统告警触发时，自动创建飞书群聊，拉入相关人员，并发送告警详情
```
