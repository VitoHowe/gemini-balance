# Gemini Balance - 文档中心

欢迎使用 Gemini Balance 文档中心！这里提供了完整的 API 文档和使用指南。

---

## 📚 文档导航

### 🚀 快速开始

| 文档 | 适用人群 | 说明 |
|------|---------|------|
| **[API_QUICK_REFERENCE.md](./API_QUICK_REFERENCE.md)** | 所有开发者 | ⭐ API 快速参考，常用示例和工具函数 |
| **[FRONTEND_INTEGRATION_GUIDE.md](./FRONTEND_INTEGRATION_GUIDE.md)** | 前端开发者 | 前端集成快速入门，包含 React/Vue 示例 |
| **[FILES_API_USAGE_GUIDE.md](./FILES_API_USAGE_GUIDE.md)** | 后端开发者 | 文件上传功能使用指南，Python SDK 示例 |

### 📖 API 规范

| 文档 | 说明 |
|------|------|
| **[OPENAI_COMPATIBLE_API.md](./OPENAI_COMPATIBLE_API.md)** | ⭐ OpenAI 兼容 API 完整文档，支持 OpenAI SDK |
| **[CHAT_API_REFERENCE.md](./CHAT_API_REFERENCE.md)** | Gemini 对话 API 完整规范，详细说明如何使用上传的文件 |
| **[FILES_API_REFERENCE.md](./FILES_API_REFERENCE.md)** | 文件上传 API 完整规范，包含所有接口详情 |

### 🔧 技术文档

| 文档 | 适用人群 | 说明 |
|------|---------|------|
| **[FILES_API_TECHNICAL_DETAILS.md](./FILES_API_TECHNICAL_DETAILS.md)** | 架构师、运维人员 | 技术实现详解，包含架构、数据库、性能优化 |

---

## 🎯 按场景选择文档

### 场景 1: 我是前端开发者，想快速集成

**推荐阅读顺序**:
1. [API_QUICK_REFERENCE.md](./API_QUICK_REFERENCE.md) - ⭐ 快速查找常用 API
2. [OPENAI_COMPATIBLE_API.md](./OPENAI_COMPATIBLE_API.md) - OpenAI 兼容 API（推荐）
3. [FRONTEND_INTEGRATION_GUIDE.md](./FRONTEND_INTEGRATION_GUIDE.md) - 完整集成指南
4. [CHAT_API_REFERENCE.md](./CHAT_API_REFERENCE.md) - Gemini 原生 API

**关键功能**:
- ✅ OpenAI 兼容 API（可直接使用 OpenAI SDK）
- ✅ 文件上传（两步流程）
- ✅ 文本对话
- ✅ 流式对话
- ✅ 多模态对话（文件+文本）
- ✅ 图片生成
- ✅ 文本嵌入
- ✅ 语音合成

### 场景 2: 我是后端开发者，使用 Python SDK

**推荐阅读顺序**:
1. [FILES_API_USAGE_GUIDE.md](./FILES_API_USAGE_GUIDE.md) - Python SDK 使用
2. [CHAT_API_REFERENCE.md](./CHAT_API_REFERENCE.md) - 对话 API 规范
3. [FILES_API_TECHNICAL_DETAILS.md](./FILES_API_TECHNICAL_DETAILS.md) - 技术实现

**关键功能**:
- ✅ 使用 `google.generativeai` SDK
- ✅ 文件上传和管理
- ✅ 多模态对话

### 场景 3: 我需要了解技术实现

**推荐阅读顺序**:
1. [FILES_API_TECHNICAL_DETAILS.md](./FILES_API_TECHNICAL_DETAILS.md) - 技术架构
2. [FILES_API_REFERENCE.md](./FILES_API_REFERENCE.md) - API 规范
3. [CHAT_API_REFERENCE.md](./CHAT_API_REFERENCE.md) - 对话 API

**关键内容**:
- ✅ 上传流程时序图
- ✅ 数据库设计
- ✅ 会话管理机制
- ✅ API Key 负载均衡
- ✅ 性能优化

### 场景 4: 我需要 API 接口规范

**推荐阅读**:
- [FILES_API_REFERENCE.md](./FILES_API_REFERENCE.md) - 文件 API
- [CHAT_API_REFERENCE.md](./CHAT_API_REFERENCE.md) - 对话 API

**包含内容**:
- ✅ 完整的请求/响应格式
- ✅ 参数说明
- ✅ 错误码
- ✅ cURL 示例

---

## 🔑 核心概念

### 文件上传流程

```
步骤 1: 初始化上传
  POST /upload/v1beta/files
  ↓
获得上传 URL
  ↓
步骤 2: 上传文件内容
  POST <upload_url>
  ↓
获得文件 URI
```

**详细说明**: [FILES_API_REFERENCE.md](./FILES_API_REFERENCE.md)

### 使用文件进行对话

```
步骤 1: 上传文件
  ↓
获得 fileUri
  ↓
步骤 2: 在对话中引用
  {
    "fileData": {
      "mimeType": "image/jpeg",
      "fileUri": "https://...files/abc123"
    }
  }
  ↓
发送对话请求
```

**详细说明**: [CHAT_API_REFERENCE.md](./CHAT_API_REFERENCE.md)

---

## 📋 API 端点总览

### 文件管理 API

| 端点 | 方法 | 说明 |
|------|------|------|
| `/upload/v1beta/files` | POST | 初始化文件上传 |
| `<upload_url>` | POST | 上传文件内容 |
| `/v1beta/files` | GET | 列出文件 |
| `/v1beta/files/{file_id}` | GET | 获取文件信息 |
| `/v1beta/files/{file_id}` | DELETE | 删除文件 |

### 对话 API

| 端点 | 方法 | 说明 |
|------|------|------|
| `/v1beta/models/{model}:generateContent` | POST | 非流式对话 |
| `/v1beta/models/{model}:streamGenerateContent` | POST | 流式对话 |
| `/v1beta/models` | GET | 列出可用模型 |

---

## 💡 常见问题

### Q1: 如何上传文件？

文件上传需要**两个步骤**：
1. 初始化上传（获取上传 URL）
2. 上传文件内容（使用上传 URL）

详见：[FILES_API_REFERENCE.md - 文件上传完整流程](./FILES_API_REFERENCE.md#文件上传完整流程)

### Q2: 如何在对话中使用上传的文件？

在 `contents[].parts[]` 中添加 `fileData` 对象：

```json
{
  "fileData": {
    "mimeType": "image/jpeg",
    "fileUri": "https://generativelanguage.googleapis.com/v1beta/files/abc123"
  }
}
```

详见：[CHAT_API_REFERENCE.md - 使用上传文件的对话](./CHAT_API_REFERENCE.md#使用上传文件的对话)

### Q3: 上传文件时出现 "Upload initialization failed" 错误？

常见原因：
1. 缺少必需的请求头（特别是 `X-Goog-Upload-Offset`）
2. 文件大小不匹配
3. API Key 无效

详见：[FILES_API_REFERENCE.md - 错误码说明](./FILES_API_REFERENCE.md#错误码说明)

### Q4: 视频文件上传后无法立即使用？

视频文件上传后需要处理时间，状态为 `PROCESSING`。需要轮询检查状态，等待变为 `ACTIVE` 后才能使用。

详见：[CHAT_API_REFERENCE.md - 文件状态检查](./CHAT_API_REFERENCE.md#关键要点总结)

### Q5: 文件会永久保存吗？

不会。文件默认 **48 小时**后自动过期。过期后 `fileUri` 将失效。

详见：[FILES_API_USAGE_GUIDE.md - 常见问题](./FILES_API_USAGE_GUIDE.md#常见问题)

---

## 🛠️ 代码示例

### JavaScript/TypeScript

```javascript
// 上传文件
const file = document.getElementById('fileInput').files[0];
const fileInfo = await uploadFile(file, 'sk-476939672');

// 使用文件进行对话
const response = await fetch(
  'http://localhost:8000/v1beta/models/gemini-2.0-flash-exp:generateContent?key=sk-476939672',
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      contents: [{
        role: 'user',
        parts: [
          { fileData: { mimeType: fileInfo.mimeType, fileUri: fileInfo.uri } },
          { text: '请描述这个文件' }
        ]
      }]
    })
  }
);
```

完整示例：[FRONTEND_INTEGRATION_GUIDE.md](./FRONTEND_INTEGRATION_GUIDE.md)

### Python

```python
import google.generativeai as genai

# 配置
genai.configure(
    api_key="sk-476939672",
    transport="rest",
    client_options={"api_endpoint": "http://localhost:8000"}
)

# 上传文件
file = genai.upload_file("image.jpg")

# 使用文件进行对话
model = genai.GenerativeModel("gemini-2.0-flash-exp")
response = model.generate_content([file, "请描述这张图片"])
print(response.text)
```

完整示例：[FILES_API_USAGE_GUIDE.md](./FILES_API_USAGE_GUIDE.md)

---

## 📞 支持与反馈

- **项目地址**: https://github.com/snailyp/gemini-balance
- **问题反馈**: https://github.com/snailyp/gemini-balance/issues
- **Telegram 群组**: https://t.me/+soaHax5lyI0wZDVl

---

## 📝 文档更新日志

### 2025-10-19
- ✅ 新增 `API_QUICK_REFERENCE.md` - API 快速参考（含工具函数）
- ✅ 新增 `OPENAI_COMPATIBLE_API.md` - OpenAI 兼容 API 完整文档
- ✅ 新增 `CHAT_API_REFERENCE.md` - Gemini 对话 API 完整规范
- ✅ 新增 `FILES_API_REFERENCE.md` - 文件 API 完整规范
- ✅ 新增 `FILES_API_TECHNICAL_DETAILS.md` - 技术实现详解
- ✅ 新增 `FILES_API_USAGE_GUIDE.md` - 文件功能使用指南
- ✅ 新增 `FRONTEND_INTEGRATION_GUIDE.md` - 前端集成指南
- ✅ 新增 `README.md` - 文档中心导航

---

**最后更新**: 2025-10-19
