# Gemini Balance - 文件上传功能使用指南

## 📋 目录

- [概述](#概述)
- [功能特性](#功能特性)
- [配置说明](#配置说明)
- [API 端点](#api-端点)
- [快速开始](#快速开始)
- [详细使用示例](#详细使用示例)
- [技术实现原理](#技术实现原理)
- [常见问题](#常见问题)

---

## 概述

Gemini Balance 实现了完整的 Google Gemini Files API 代理功能，支持文件上传、管理和使用。通过本服务，您可以：

- 上传文件到 Gemini API（图片、音频、视频、文档等）
- 在对话中引用已上传的文件
- 管理文件生命周期（列表、查询、删除）
- 实现多用户文件隔离
- 自动清理过期文件

**支持的文件类型**：
- 图片：PNG, JPEG, WEBP, HEIC, HEIF
- 音频：WAV, MP3, AIFF, AAC, OGG, FLAC
- 视频：MP4, MPEG, MOV, AVI, FLV, MPG, WEBM, WMM, 3GPP
- 文档：PDF, TXT, HTML, CSS, JavaScript, Python 等

---

## 功能特性

### ✨ 核心功能

1. **可恢复上传协议**
   - 支持 Google 的 Resumable Upload Protocol
   - 大文件分块上传，支持断点续传
   - 自动处理上传会话管理

2. **多 API Key 负载均衡**
   - 自动从 Key 池中选择可用的 API Key
   - 透明代理，用户无需管理多个 Key
   - 上传会话与 API Key 自动绑定

3. **用户文件隔离**
   - 支持多用户环境
   - 每个用户只能访问自己上传的文件
   - 基于 Token 的权限控制

4. **文件生命周期管理**
   - 自动记录文件元数据到数据库
   - 支持文件状态跟踪（PROCESSING, ACTIVE, FAILED）
   - 定时清理过期文件（默认 48 小时后过期）

5. **完整的 API 兼容**
   - 完全兼容 Gemini Files API 规范
   - 支持带 `/gemini` 前缀和不带前缀的路由
   - 透明代理，客户端无需修改代码

---

## 配置说明

### 环境变量配置

在 `.env` 文件中配置以下参数：

```bash
# Files API 相关配置
FILES_CLEANUP_ENABLED=true                    # 是否启用文件过期自动清理
FILES_CLEANUP_INTERVAL_HOURS=1                # 文件过期清理间隔（小时）
FILES_USER_ISOLATION_ENABLED=true             # 是否启用用户文件隔离

# API Keys 配置
API_KEYS=["AIzaSy....", "AIzaSy...."]        # Gemini API Keys 列表
ALLOWED_TOKENS=["sk-123456", "sk-789012"]    # 允许访问的 Token 列表

# 数据库配置（用于存储文件元数据）
DATABASE_TYPE=mysql                           # 数据库类型: mysql 或 sqlite
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=gemini
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=gemini_balance
```

### 配置项说明

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `FILES_CLEANUP_ENABLED` | Boolean | `true` | 是否启用自动清理过期文件 |
| `FILES_CLEANUP_INTERVAL_HOURS` | Integer | `1` | 清理任务执行间隔（小时） |
| `FILES_USER_ISOLATION_ENABLED` | Boolean | `true` | 是否启用用户隔离（推荐开启） |
| `API_KEYS` | Array | `[]` | Gemini API Keys 列表，用于负载均衡 |
| `ALLOWED_TOKENS` | Array | `[]` | 允许访问服务的 Token 列表 |

---

## API 端点

### 基础路由

服务支持两种路由前缀：

1. **标准路由**：`http://your-domain:8000/`
2. **Gemini 前缀路由**：`http://your-domain:8000/gemini/`

两种路由功能完全相同，可根据需要选择使用。

### 端点列表

#### 1. 初始化文件上传

**端点**：`POST /upload/v1beta/files` 或 `POST /gemini/upload/v1beta/files`

**说明**：初始化可恢复上传会话，获取上传 URL。

**请求头**：
```
X-Goog-Upload-Protocol: resumable
X-Goog-Upload-Command: start
X-Goog-Upload-Header-Content-Length: <文件大小>
X-Goog-Upload-Header-Content-Type: <MIME类型>
Content-Type: application/json
```

**请求体**：
```json
{
  "file": {
    "displayName": "我的图片.jpg"
  }
}
```

**查询参数**：
- `key`: 您的访问 Token（来自 `ALLOWED_TOKENS`）

**响应头**：
```
X-Goog-Upload-URL: <上传URL>
X-Goog-Upload-Status: active
```

---

#### 2. 上传文件内容

**端点**：`POST /upload/v1beta/files?upload_id=<upload_id>&key=<token>`

**说明**：上传文件内容（可分块上传）。

**请求头**：
```
X-Goog-Upload-Command: upload, finalize
X-Goog-Upload-Offset: <已上传字节数>
Content-Length: <本次上传字节数>
```

**请求体**：文件二进制数据

**响应**（最后一块）：
```json
{
  "file": {
    "name": "files/abc123xyz",
    "displayName": "我的图片.jpg",
    "mimeType": "image/jpeg",
    "sizeBytes": "524288",
    "createTime": "2025-10-18T10:30:00.000000Z",
    "updateTime": "2025-10-18T10:30:00.000000Z",
    "expirationTime": "2025-10-20T10:30:00.000000Z",
    "sha256Hash": "abc123...",
    "uri": "https://generativelanguage.googleapis.com/v1beta/files/abc123xyz",
    "state": "ACTIVE"
  }
}
```

---

#### 3. 列出文件

**端点**：`GET /v1beta/files` 或 `GET /gemini/v1beta/files`

**查询参数**：
- `key`: 您的访问 Token
- `pageSize`: 每页大小（1-100，默认 10）
- `pageToken`: 分页标记（可选）

**响应**：
```json
{
  "files": [
    {
      "name": "files/abc123xyz",
      "displayName": "我的图片.jpg",
      "mimeType": "image/jpeg",
      "sizeBytes": "524288",
      "createTime": "2025-10-18T10:30:00.000000Z",
      "updateTime": "2025-10-18T10:30:00.000000Z",
      "expirationTime": "2025-10-20T10:30:00.000000Z",
      "uri": "https://generativelanguage.googleapis.com/v1beta/files/abc123xyz",
      "state": "ACTIVE"
    }
  ],
  "nextPageToken": "next_page_token_here"
}
```

---

#### 4. 获取文件信息

**端点**：`GET /v1beta/files/{file_id}` 或 `GET /gemini/v1beta/files/{file_id}`

**查询参数**：
- `key`: 您的访问 Token

**响应**：单个文件的元数据（格式同上）

---

#### 5. 删除文件

**端点**：`DELETE /v1beta/files/{file_id}` 或 `DELETE /gemini/v1beta/files/{file_id}`

**查询参数**：
- `key`: 您的访问 Token

**响应**：
```json
{
  "success": true,
  "message": "File deleted successfully"
}
```

---

## 快速开始

### 方式一：使用 Python SDK

```python
import google.generativeai as genai

# 配置 API
genai.configure(
    api_key="sk-123456",  # 您的 Token
    transport="rest",
    client_options={
        "api_endpoint": "http://localhost:8000"
    }
)

# 上传文件
sample_file = genai.upload_file(
    path="path/to/your/image.jpg",
    display_name="我的图片"
)

print(f"上传成功！文件 URI: {sample_file.uri}")

# 在对话中使用文件
model = genai.GenerativeModel("gemini-2.0-flash-exp")
response = model.generate_content([
    sample_file,
    "请描述这张图片的内容"
])

print(response.text)

# 列出所有文件
for file in genai.list_files():
    print(f"{file.display_name}, URI: {file.uri}")

# 删除文件
genai.delete_file(sample_file.name)
```

### 方式二：使用 cURL

#### 1. 初始化上传

```bash
curl -X POST "http://localhost:8000/upload/v1beta/files?key=sk-123456" \
  -H "X-Goog-Upload-Protocol: resumable" \
  -H "X-Goog-Upload-Command: start" \
  -H "X-Goog-Upload-Header-Content-Length: 524288" \
  -H "X-Goog-Upload-Header-Content-Type: image/jpeg" \
  -H "Content-Type: application/json" \
  -d '{"file":{"displayName":"我的图片.jpg"}}'
```

**响应头示例**：
```
X-Goog-Upload-URL: http://localhost:8000/upload/v1beta/files?key=sk-123456&upload_id=xxx&upload_protocol=resumable
X-Goog-Upload-Status: active
```

#### 2. 上传文件内容

```bash
UPLOAD_URL="<从上一步获取的 URL>"

curl -X POST "$UPLOAD_URL" \
  -H "X-Goog-Upload-Command: upload, finalize" \
  -H "X-Goog-Upload-Offset: 0" \
  -H "Content-Length: 524288" \
  --data-binary "@/path/to/your/image.jpg"
```

#### 3. 列出文件

```bash
curl "http://localhost:8000/v1beta/files?key=sk-123456&pageSize=10"
```

#### 4. 获取文件信息

```bash
curl "http://localhost:8000/v1beta/files/abc123xyz?key=sk-123456"
```

#### 5. 删除文件

```bash
curl -X DELETE "http://localhost:8000/v1beta/files/abc123xyz?key=sk-123456"
```

---

## 详细使用示例

### Python 完整示例

```python
import google.generativeai as genai
import time

# 配置
genai.configure(
    api_key="sk-123456",
    transport="rest",
    client_options={"api_endpoint": "http://localhost:8000"}
)

def upload_and_use_file():
    """上传文件并在对话中使用"""
    
    # 1. 上传文件
    print("正在上传文件...")
    uploaded_file = genai.upload_file(
        path="example.jpg",
        display_name="示例图片"
    )
    print(f"✓ 上传成功: {uploaded_file.name}")
    print(f"  显示名称: {uploaded_file.display_name}")
    print(f"  MIME类型: {uploaded_file.mime_type}")
    print(f"  大小: {uploaded_file.size_bytes} 字节")
    print(f"  状态: {uploaded_file.state.name}")
    
    # 2. 等待文件处理完成（如果需要）
    while uploaded_file.state.name == "PROCESSING":
        print("  文件处理中...")
        time.sleep(2)
        uploaded_file = genai.get_file(uploaded_file.name)
    
    if uploaded_file.state.name == "FAILED":
        raise ValueError("文件处理失败")
    
    print(f"✓ 文件已就绪: {uploaded_file.state.name}")
    
    # 3. 在对话中使用文件
    print("\n正在生成内容...")
    model = genai.GenerativeModel("gemini-2.0-flash-exp")
    response = model.generate_content([
        uploaded_file,
        "请详细描述这张图片"
    ])
    print(f"✓ AI 响应:\n{response.text}")
    
    # 4. 列出所有文件
    print("\n当前所有文件:")
    for file in genai.list_files():
        print(f"  - {file.display_name} ({file.name})")
    
    # 5. 删除文件
    print(f"\n正在删除文件: {uploaded_file.name}")
    genai.delete_file(uploaded_file.name)
    print("✓ 文件已删除")

if __name__ == "__main__":
    upload_and_use_file()
```

---

## 技术实现原理

### 架构概览

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────────┐
│   客户端     │ ──────> │ Gemini Balance   │ ──────> │  Gemini API     │
│  (SDK/cURL) │ <────── │   (代理服务)      │ <────── │  (Google)       │
└─────────────┘         └──────────────────┘         └─────────────────┘
                              │
                              ▼
                        ┌──────────────┐
                        │   数据库      │
                        │ (文件元数据)  │
                        └──────────────┘
```

### 关键组件

1. **FilesService** (`app/service/files/files_service.py`)
   - 初始化上传会话
   - 管理 API Key 选择和会话存储
   - 文件 CRUD 操作
   - 自动清理过期文件

2. **FileUploadHandler** (`app/service/files/file_upload_handler.py`)
   - 处理分块上传
   - 转发上传请求到 Google API
   - 上传完成后保存文件元数据

3. **FilesRouter** (`app/router/files_routes.py`)
   - 定义 API 端点
   - 权限验证
   - 请求路由和响应处理

---

## 常见问题

### Q1: 上传文件后显示 "PROCESSING" 状态，如何知道何时可用？

**A**: 文件上传后需要 Google 处理（特别是视频文件）。您可以轮询检查状态：

```python
import time
import google.generativeai as genai

file = genai.upload_file("video.mp4")

while file.state.name == "PROCESSING":
    print("等待处理...")
    time.sleep(5)
    file = genai.get_file(file.name)

if file.state.name == "ACTIVE":
    print("文件已就绪！")
```

### Q2: 支持的最大文件大小是多少？

**A**: 取决于 Gemini API 的限制：
- 图片：最大 20MB
- 音频：最大 2GB
- 视频：最大 2GB
- 文档：最大 20MB

### Q3: 文件会保存多久？

**A**: 文件默认在上传后 48 小时过期。服务会自动清理过期文件。

### Q4: 如何在对话中使用已上传的文件？

**A**: 使用文件的 URI 或文件对象：

```python
# 方法 1：使用文件对象
model = genai.GenerativeModel("gemini-2.0-flash-exp")
response = model.generate_content([file_object, "描述这个文件"])

# 方法 2：使用文件 URI
response = model.generate_content([
    {"file_data": {"mime_type": "image/jpeg", "file_uri": file.uri}},
    {"text": "描述这张图片"}
])
```

### Q5: 多个用户会看到彼此的文件吗？

**A**: 如果启用了 `FILES_USER_ISOLATION_ENABLED=true`（默认启用），每个用户只能看到自己上传的文件。

### Q6: 如何分块上传大文件？

**A**: 参考"详细使用示例"中的分块上传示例。关键点：
- 初始化时指定总文件大小
- 每次上传一块（建议 8MB）
- 使用 `X-Goog-Upload-Offset` 指定偏移量
- 最后一块使用 `upload, finalize` 命令

### Q7: 上传失败如何调试？

**A**: 检查以下几点：
1. Token 是否在 `ALLOWED_TOKENS` 中
2. API Keys 是否有效且有配额
3. 文件大小是否超限
4. 查看服务日志：`docker logs gemini-balance`

---

## 更多资源

- [Gemini Files API 官方文档](https://ai.google.dev/gemini-api/docs/vision)
- [项目 GitHub](https://github.com/snailyp/gemini-balance)
- [问题反馈](https://github.com/snailyp/gemini-balance/issues)

---

**最后更新**: 2025-10-18
