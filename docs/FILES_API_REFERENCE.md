# Gemini Balance - Files API 接口文档

## 文档版本

- **版本**: v1.0
- **更新日期**: 2025-10-18
- **Base URL**: `http://your-domain:8000`

---

## 目录

- [文件上传完整流程](#文件上传完整流程)
- [认证方式](#认证方式)
- [通用响应格式](#通用响应格式)
- [错误码说明](#错误码说明)
- [接口列表](#接口列表)
  - [1. 初始化文件上传](#1-初始化文件上传)
  - [2. 上传文件内容](#2-上传文件内容)
  - [3. 列出文件](#3-列出文件)
  - [4. 获取文件信息](#4-获取文件信息)
  - [5. 删除文件](#5-删除文件)

---

## 文件上传完整流程

文件上传需要**两个步骤**，不是一个接口完成的：

```
┌─────────────────────────────────────────────────────────────────┐
│                     完整上传流程                                  │
└─────────────────────────────────────────────────────────────────┘

步骤 1: 初始化上传
┌──────────────────────────────────────────────────────────────┐
│ POST /upload/v1beta/files?key=sk-123456                     │
│                                                              │
│ Headers:                                                     │
│   X-Goog-Upload-Protocol: resumable                         │
│   X-Goog-Upload-Command: start                              │
│   X-Goog-Upload-Header-Content-Length: 524288               │
│   X-Goog-Upload-Header-Content-Type: image/jpeg             │
│                                                              │
│ Body:                                                        │
│   {"file": {"displayName": "我的图片.jpg"}}                  │
│                                                              │
│ ⬇️ 响应                                                       │
│                                                              │
│ Response Headers:                                            │
│   X-Goog-Upload-URL: http://...?upload_id=abc123...         │
│   X-Goog-Upload-Status: active                              │
└──────────────────────────────────────────────────────────────┘
                            │
                            │ 保存 X-Goog-Upload-URL
                            ▼
步骤 2: 上传文件内容
┌──────────────────────────────────────────────────────────────┐
│ POST <X-Goog-Upload-URL>  👈 使用步骤 1 返回的 URL            │
│                                                              │
│ Headers:                                                     │
│   X-Goog-Upload-Command: upload, finalize                   │
│   X-Goog-Upload-Offset: 0                                   │
│   Content-Length: 524288                                    │
│                                                              │
│ Body:                                                        │
│   <文件的二进制数据>  👈 这里才是真正上传文件内容              │
│                                                              │
│ ⬇️ 响应                                                       │
│                                                              │
│ Response Body:                                               │
│   {                                                          │
│     "file": {                                                │
│       "name": "files/abc123xyz",                            │
│       "uri": "https://...",                                 │
│       "state": "ACTIVE"                                     │
│     }                                                        │
│   }                                                          │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
                      上传完成！✅
```

**关键点**:
- 📌 **步骤 1** 只是告诉服务器"我要上传文件"，获取上传 URL
- 📌 **步骤 2** 才是真正上传文件内容（使用 `--data-binary` 等方式）
- 📌 两个步骤使用**不同的 URL**（步骤 2 的 URL 来自步骤 1 的响应）

---

## 认证方式

所有接口都需要通过查询参数 `key` 提供访问令牌（Token）。

**认证参数**:
```
key=<your_token>
```

**示例**:
```
GET /v1beta/files?key=sk-123456
```

**Token 来源**:
- Token 必须在服务端配置的 `ALLOWED_TOKENS` 列表中
- 联系管理员获取有效的 Token

---

## 通用响应格式

### 成功响应

HTTP 状态码为 `2xx` 时表示请求成功，响应体格式根据具体接口而定。

### 错误响应

HTTP 状态码为 `4xx` 或 `5xx` 时表示请求失败，响应体格式如下：

```json
{
  "error": {
    "message": "错误描述信息",
    "code": "ERROR_CODE",
    "details": {}
  }
}
```

**字段说明**:
- `message`: 人类可读的错误描述
- `code`: 错误代码（可选）
- `details`: 额外的错误详情（可选）

---

## 错误码说明

| HTTP 状态码 | 错误类型 | 说明 |
|------------|---------|------|
| `400` | Bad Request | 请求参数错误或格式不正确 |
| `401` | Unauthorized | 未提供 Token 或 Token 无效 |
| `403` | Forbidden | 无权访问该资源 |
| `404` | Not Found | 资源不存在或已过期 |
| `413` | Payload Too Large | 文件大小超过限制 |
| `500` | Internal Server Error | 服务器内部错误 |
| `503` | Service Unavailable | 服务暂时不可用（如无可用 API Key） |

---

## 接口列表

---

## 1. 初始化文件上传

初始化可恢复上传会话，获取上传 URL。

> **⚠️ 重要说明**: 
> - 此接口**不上传文件内容**，只是创建上传会话
> - 响应会返回一个 `X-Goog-Upload-URL`，用于第 2 步上传文件内容
> - 完整流程：**步骤 1（本接口）→ 步骤 2（接口 2：上传文件内容）**

### 请求信息

**端点**: `POST /upload/v1beta/files`

**别名**: `POST /gemini/upload/v1beta/files`

**Content-Type**: `application/json`

### 请求参数

#### Query Parameters

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `key` | string | 是 | 访问令牌 |

#### Headers

| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| `X-Goog-Upload-Protocol` | string | 是 | 上传协议类型 | `resumable` |
| `X-Goog-Upload-Command` | string | 是 | 上传命令 | `start` |
| `X-Goog-Upload-Header-Content-Length` | string | 是 | 文件总大小（字节） | `524288` |
| `X-Goog-Upload-Header-Content-Type` | string | 是 | 文件 MIME 类型 | `image/jpeg` |
| `Content-Type` | string | 是 | 请求体类型 | `application/json` |

#### Body Parameters

```json
{
  "file": {
    "displayName": "string"  // 可选，文件显示名称，最多 40 个字符
  }
}
```

**字段说明**:
- `file.displayName`: 文件的显示名称，用于在列表中展示

### 请求示例

**步骤 1：初始化上传（本接口）**

```bash
curl -X POST "http://localhost:8000/upload/v1beta/files?key=sk-123456" \
  -H "X-Goog-Upload-Protocol: resumable" \
  -H "X-Goog-Upload-Command: start" \
  -H "X-Goog-Upload-Header-Content-Length: 524288" \
  -H "X-Goog-Upload-Header-Content-Type: image/jpeg" \
  -H "Content-Type: application/json" \
  -d '{
    "file": {
      "displayName": "我的图片.jpg"
    }
  }'
```

> **💡 提示**: 此步骤只是告诉服务器文件信息，不上传文件内容。文件内容在步骤 2 上传。

### 响应信息

#### 成功响应

**HTTP 状态码**: `200 OK`

**Response Headers**:

| 参数名 | 类型 | 说明 | 示例 |
|--------|------|------|------|
| `X-Goog-Upload-URL` | string | 上传 URL，用于后续上传文件内容 | `http://localhost:8000/upload/v1beta/files?key=sk-123456&upload_id=xxx&upload_protocol=resumable` |
| `X-Goog-Upload-Status` | string | 上传状态 | `active` |

**Response Body**:

```json
{}
```

> **📌 关键点**: 
> - 初始化响应的 Body 通常为空对象
> - **重要信息在响应头 `X-Goog-Upload-URL` 中**
> - 需要保存这个 URL，用于步骤 2 上传文件内容
>
> **下一步**: 使用响应头中的 `X-Goog-Upload-URL` 调用"接口 2：上传文件内容"

#### 错误响应示例

**401 Unauthorized**:
```json
{
  "error": {
    "message": "Invalid token"
  }
}
```

**503 Service Unavailable**:
```json
{
  "error": {
    "message": "No available API keys"
  }
}
```

---

## 2. 上传文件内容

使用初始化接口返回的上传 URL 上传文件内容。支持分块上传。

> **⚠️ 重要说明**: 
> - 这是**步骤 2**，在"接口 1：初始化文件上传"之后调用
> - **这个接口才是真正上传文件内容的地方**
> - 使用接口 1 响应头中的 `X-Goog-Upload-URL` 作为本接口的请求 URL
> - 使用 `--data-binary` 或类似方式上传文件的二进制数据

### 请求信息

**端点**: `POST <upload_url>`

> **说明**: `<upload_url>` 是接口 1 响应头 `X-Goog-Upload-URL` 的值

**Content-Type**: `application/octet-stream` 或文件的实际 MIME 类型

### 请求参数

#### Query Parameters

URL 中已包含必要的查询参数（由初始化接口返回）:
- `key`: 访问令牌
- `upload_id`: 上传会话 ID
- `upload_protocol`: 上传协议

#### Headers

| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| `X-Goog-Upload-Command` | string | 是 | 上传命令 | `upload` 或 `upload, finalize` |
| `X-Goog-Upload-Offset` | string | 是 | 已上传的字节数 | `0` |
| `Content-Length` | string | 是 | 本次上传的字节数 | `524288` |

**X-Goog-Upload-Command 说明**:
- `upload`: 上传中间块
- `upload, finalize`: 上传最后一块并完成上传

#### Body

文件的二进制数据。

### 请求示例

**步骤 2：上传文件内容（本接口）**

> **前提**: 已完成步骤 1，并获得了 `X-Goog-Upload-URL`

#### 单块上传（小文件）

```bash
# UPLOAD_URL 是步骤 1 返回的 X-Goog-Upload-URL
UPLOAD_URL="http://localhost:8000/upload/v1beta/files?key=sk-123456&upload_id=abc123&upload_protocol=resumable"

# 上传文件内容（这里才是真正上传文件）
curl -X POST "$UPLOAD_URL" \
  -H "X-Goog-Upload-Command: upload, finalize" \
  -H "X-Goog-Upload-Offset: 0" \
  -H "Content-Length: 524288" \
  --data-binary "@/path/to/image.jpg"  # 👈 上传文件的二进制数据
```

#### 分块上传（大文件）

**第一块**:
```bash
curl -X POST "$UPLOAD_URL" \
  -H "X-Goog-Upload-Command: upload" \
  -H "X-Goog-Upload-Offset: 0" \
  -H "Content-Length: 8388608" \
  --data-binary "@chunk1.bin"
```

**中间块**:
```bash
curl -X POST "$UPLOAD_URL" \
  -H "X-Goog-Upload-Command: upload" \
  -H "X-Goog-Upload-Offset: 8388608" \
  -H "Content-Length: 8388608" \
  --data-binary "@chunk2.bin"
```

**最后一块**:
```bash
curl -X POST "$UPLOAD_URL" \
  -H "X-Goog-Upload-Command: upload, finalize" \
  -H "X-Goog-Upload-Offset: 16777216" \
  -H "Content-Length: 2097152" \
  --data-binary "@chunk3.bin"
```

### 响应信息

#### 继续上传响应

**HTTP 状态码**: `308 Resume Incomplete`

**Response Headers**:

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `X-Goog-Upload-Status` | string | 上传状态，值为 `active` |
| `Range` | string | 已接收的字节范围（可选） |

**Response Body**:
```json
{}
```

#### 上传完成响应

**HTTP 状态码**: `200 OK` 或 `201 Created`

**Response Body**:

```json
{
  "file": {
    "name": "files/abc123xyz",
    "displayName": "我的图片.jpg",
    "mimeType": "image/jpeg",
    "sizeBytes": "524288",
    "createTime": "2025-10-18T10:30:00.123456Z",
    "updateTime": "2025-10-18T10:30:00.123456Z",
    "expirationTime": "2025-10-20T10:30:00.123456Z",
    "sha256Hash": "a1b2c3d4e5f6...",
    "uri": "https://generativelanguage.googleapis.com/v1beta/files/abc123xyz",
    "state": "PROCESSING",
    "videoMetadata": {
      "videoDuration": "10.5s"
    }
  }
}
```

**字段说明**:

| 字段 | 类型 | 说明 |
|------|------|------|
| `name` | string | 文件唯一标识符，格式为 `files/{file_id}` |
| `displayName` | string | 文件显示名称 |
| `mimeType` | string | 文件 MIME 类型 |
| `sizeBytes` | string | 文件大小（字节），以字符串形式表示 |
| `createTime` | string | 创建时间，RFC3339 格式 |
| `updateTime` | string | 更新时间，RFC3339 格式 |
| `expirationTime` | string | 过期时间，RFC3339 格式（通常为上传后 48 小时） |
| `sha256Hash` | string | 文件的 SHA256 哈希值（Base64 编码） |
| `uri` | string | 文件的访问 URI，用于在 API 请求中引用 |
| `state` | string | 文件状态：`PROCESSING`（处理中）、`ACTIVE`（可用）、`FAILED`（失败） |
| `videoMetadata` | object | 视频文件的元数据（仅视频文件） |

#### 错误响应示例

**404 Not Found** (会话不存在或已过期):
```json
{
  "error": {
    "message": "Upload session not found"
  }
}
```

**400 Bad Request** (偏移量错误):
```json
{
  "error": {
    "message": "Invalid upload offset"
  }
}
```

---

## 3. 列出文件

获取当前用户上传的文件列表。

### 请求信息

**端点**: `GET /v1beta/files`

**别名**: `GET /gemini/v1beta/files`

### 请求参数

#### Query Parameters

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `key` | string | 是 | - | 访问令牌 |
| `pageSize` | integer | 否 | `10` | 每页返回的文件数量，范围 1-100 |
| `pageToken` | string | 否 | - | 分页标记，用于获取下一页 |

### 请求示例

```bash
# 获取第一页（默认 10 条）
curl "http://localhost:8000/v1beta/files?key=sk-123456"

# 指定每页大小
curl "http://localhost:8000/v1beta/files?key=sk-123456&pageSize=20"

# 获取下一页
curl "http://localhost:8000/v1beta/files?key=sk-123456&pageSize=20&pageToken=next_page_token"
```

### 响应信息

#### 成功响应

**HTTP 状态码**: `200 OK`

**Response Body**:

```json
{
  "files": [
    {
      "name": "files/abc123xyz",
      "displayName": "我的图片.jpg",
      "mimeType": "image/jpeg",
      "sizeBytes": "524288",
      "createTime": "2025-10-18T10:30:00.123456Z",
      "updateTime": "2025-10-18T10:30:00.123456Z",
      "expirationTime": "2025-10-20T10:30:00.123456Z",
      "sha256Hash": "a1b2c3d4e5f6...",
      "uri": "https://generativelanguage.googleapis.com/v1beta/files/abc123xyz",
      "state": "ACTIVE"
    },
    {
      "name": "files/def456uvw",
      "displayName": "视频文件.mp4",
      "mimeType": "video/mp4",
      "sizeBytes": "10485760",
      "createTime": "2025-10-18T11:00:00.123456Z",
      "updateTime": "2025-10-18T11:00:00.123456Z",
      "expirationTime": "2025-10-20T11:00:00.123456Z",
      "uri": "https://generativelanguage.googleapis.com/v1beta/files/def456uvw",
      "state": "PROCESSING"
    }
  ],
  "nextPageToken": "eyJvZmZzZXQiOjEwfQ=="
}
```

**字段说明**:

| 字段 | 类型 | 说明 |
|------|------|------|
| `files` | array | 文件列表 |
| `nextPageToken` | string | 下一页的分页标记，如果没有更多数据则为 `null` |

**文件对象字段**: 参见"上传文件内容"接口的响应字段说明。

#### 空列表响应

```json
{
  "files": [],
  "nextPageToken": null
}
```

#### 错误响应示例

**401 Unauthorized**:
```json
{
  "error": {
    "message": "Invalid token"
  }
}
```

---

## 4. 获取文件信息

获取指定文件的详细信息。

### 请求信息

**端点**: `GET /v1beta/files/{file_id}`

**别名**: `GET /gemini/v1beta/files/{file_id}`

### 请求参数

#### Path Parameters

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `file_id` | string | 是 | 文件 ID（不包含 `files/` 前缀） |

#### Query Parameters

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `key` | string | 是 | 访问令牌 |

### 请求示例

```bash
curl "http://localhost:8000/v1beta/files/abc123xyz?key=sk-123456"
```

### 响应信息

#### 成功响应

**HTTP 状态码**: `200 OK`

**Response Body**:

```json
{
  "name": "files/abc123xyz",
  "displayName": "我的图片.jpg",
  "mimeType": "image/jpeg",
  "sizeBytes": "524288",
  "createTime": "2025-10-18T10:30:00.123456Z",
  "updateTime": "2025-10-18T10:30:00.123456Z",
  "expirationTime": "2025-10-20T10:30:00.123456Z",
  "sha256Hash": "a1b2c3d4e5f6...",
  "uri": "https://generativelanguage.googleapis.com/v1beta/files/abc123xyz",
  "state": "ACTIVE"
}
```

**字段说明**: 参见"上传文件内容"接口的响应字段说明。

#### 错误响应示例

**404 Not Found** (文件不存在或已过期):
```json
{
  "error": {
    "message": "File not found"
  }
}
```

**404 Not Found** (文件已过期):
```json
{
  "error": {
    "message": "File has expired"
  }
}
```

---

## 5. 删除文件

删除指定的文件。

### 请求信息

**端点**: `DELETE /v1beta/files/{file_id}`

**别名**: `DELETE /gemini/v1beta/files/{file_id}`

### 请求参数

#### Path Parameters

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `file_id` | string | 是 | 文件 ID（不包含 `files/` 前缀） |

#### Query Parameters

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `key` | string | 是 | 访问令牌 |

### 请求示例

```bash
curl -X DELETE "http://localhost:8000/v1beta/files/abc123xyz?key=sk-123456"
```

### 响应信息

#### 成功响应

**HTTP 状态码**: `200 OK`

**Response Body**:

```json
{
  "success": true,
  "message": "File deleted successfully"
}
```

**字段说明**:

| 字段 | 类型 | 说明 |
|------|------|------|
| `success` | boolean | 是否删除成功 |
| `message` | string | 操作结果消息 |

#### 错误响应示例

**404 Not Found**:
```json
{
  "error": {
    "message": "File not found"
  }
}
```

**403 Forbidden** (无权删除该文件):
```json
{
  "error": {
    "message": "Permission denied"
  }
}
```

---

## 附录

### A. 文件状态说明

| 状态 | 说明 |
|------|------|
| `PROCESSING` | 文件正在处理中，尚不能使用。通常在上传完成后需要等待几秒到几分钟 |
| `ACTIVE` | 文件已就绪，可以在 API 请求中使用 |
| `FAILED` | 文件处理失败，无法使用 |

**状态轮询示例**:

```python
import time
import google.generativeai as genai

file = genai.upload_file("video.mp4")

while file.state.name == "PROCESSING":
    print("等待文件处理...")
    time.sleep(5)
    file = genai.get_file(file.name)

if file.state.name == "ACTIVE":
    print("文件已就绪！")
else:
    print(f"文件处理失败: {file.state.name}")
```

### B. 支持的 MIME 类型

#### 图片

- `image/png`
- `image/jpeg`
- `image/webp`
- `image/heic`
- `image/heif`

#### 音频

- `audio/wav`
- `audio/mp3`
- `audio/aiff`
- `audio/aac`
- `audio/ogg`
- `audio/flac`

#### 视频

- `video/mp4`
- `video/mpeg`
- `video/mov`
- `video/avi`
- `video/x-flv`
- `video/mpg`
- `video/webm`
- `video/wmv`
- `video/3gpp`

#### 文档

- `application/pdf`
- `text/plain`
- `text/html`
- `text/css`
- `text/javascript`
- `application/x-javascript`
- `text/x-typescript`
- `application/x-python`
- `text/x-python`
- `application/json`
- `text/xml`
- `application/rtf`
- `text/rtf`

### C. 文件大小限制

| 文件类型 | 最大大小 |
|---------|---------|
| 图片 | 20 MB |
| 音频 | 2 GB |
| 视频 | 2 GB |
| 文档 | 20 MB |

### D. 速率限制

- **上传初始化**: 每分钟最多 60 次
- **文件上传**: 无限制（受网络带宽限制）
- **列表查询**: 每分钟最多 600 次
- **文件查询**: 每分钟最多 600 次
- **文件删除**: 每分钟最多 60 次

> **注意**: 实际速率限制取决于后端 Google API 的配额。

### E. 最佳实践

1. **文件命名**: 使用有意义的 `displayName`，便于管理
2. **状态检查**: 上传视频后务必检查状态，等待 `ACTIVE` 后再使用
3. **错误处理**: 实现重试机制，处理网络波动
4. **分块上传**: 大文件（>10MB）建议使用分块上传，每块 8MB
5. **及时清理**: 不再使用的文件应及时删除，避免占用配额
6. **过期管理**: 文件 48 小时后自动过期，长期使用需重新上传

### F. 在对话中使用文件

上传文件后，可以在 Gemini API 的对话请求中引用：

```python
import google.generativeai as genai

# 配置
genai.configure(
    api_key="sk-123456",
    transport="rest",
    client_options={"api_endpoint": "http://localhost:8000"}
)

# 上传文件
file = genai.upload_file("image.jpg")

# 等待处理完成
while file.state.name == "PROCESSING":
    time.sleep(2)
    file = genai.get_file(file.name)

# 在对话中使用
model = genai.GenerativeModel("gemini-2.0-flash-exp")
response = model.generate_content([
    file,
    "请描述这张图片的内容"
])

print(response.text)
```

**使用 REST API**:

```bash
curl -X POST "http://localhost:8000/v1beta/models/gemini-2.0-flash-exp:generateContent?key=sk-123456" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [
      {
        "parts": [
          {
            "fileData": {
              "mimeType": "image/jpeg",
              "fileUri": "https://generativelanguage.googleapis.com/v1beta/files/abc123xyz"
            }
          },
          {
            "text": "请描述这张图片的内容"
          }
        ]
      }
    ]
  }'
```

---

## 变更日志

### v1.0 (2025-10-18)
- 初始版本发布
- 支持文件上传、列表、查询、删除功能
- 实现可恢复上传协议
- 支持用户文件隔离

---

## 联系方式

- **项目地址**: https://github.com/snailyp/gemini-balance
- **问题反馈**: https://github.com/snailyp/gemini-balance/issues
- **Telegram 群组**: https://t.me/+soaHax5lyI0wZDVl

---

**文档结束**
