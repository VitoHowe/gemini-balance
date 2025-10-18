# Gemini Balance - 对话 API 接口文档

## 📋 目录

- [概述](#概述)
- [基础信息](#基础信息)
- [接口列表](#接口列表)
  - [1. 非流式对话](#1-非流式对话)
  - [2. 流式对话](#2-流式对话)
- [请求参数详解](#请求参数详解)
- [使用上传文件的对话](#使用上传文件的对话)
- [完整示例](#完整示例)

---

## 概述

Gemini Balance 提供完整的对话 API，支持：
- ✅ 文本对话
- ✅ 流式响应
- ✅ 多模态对话（文件+文本）
- ✅ 函数调用
- ✅ 结构化输出

---

## 基础信息

**Base URL**: `http://your-domain:8000`

**认证方式**: URL 查询参数 `key`

**支持的模型**:
- `gemini-2.0-flash-exp` - 最新实验模型
- `gemini-1.5-pro` - Pro 模型
- `gemini-1.5-flash` - Flash 模型
- 更多模型请调用 `/v1beta/models` 查询

---

## 接口列表

### 1. 非流式对话

一次性返回完整响应。

#### 请求信息

**端点**: `POST /v1beta/models/{model_name}:generateContent`

**别名**: `POST /gemini/v1beta/models/{model_name}:generateContent`

#### 请求参数

##### Path Parameters

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `model_name` | string | 是 | 模型名称，如 `gemini-2.0-flash-exp` |

##### Query Parameters

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `key` | string | 是 | 访问令牌 |

##### Body Parameters

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [
        {
          "text": "你好"
        }
      ]
    }
  ],
  "generationConfig": {
    "temperature": 0.7,
    "topP": 0.95,
    "topK": 40,
    "maxOutputTokens": 8192
  }
}
```

**字段说明**:

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `contents` | array | 是 | 对话内容数组 |
| `contents[].role` | string | 否 | 角色：`user`（用户）或 `model`（AI） |
| `contents[].parts` | array | 是 | 消息部分数组 |
| `contents[].parts[].text` | string | 否 | 文本内容 |
| `contents[].parts[].fileData` | object | 否 | 文件数据（见下文详解） |
| `generationConfig` | object | 否 | 生成配置 |
| `generationConfig.temperature` | float | 否 | 温度参数（0-2），默认 1.0 |
| `generationConfig.topP` | float | 否 | Top-P 采样（0-1），默认 0.95 |
| `generationConfig.topK` | integer | 否 | Top-K 采样，默认 40 |
| `generationConfig.maxOutputTokens` | integer | 否 | 最大输出 token 数 |
| `systemInstruction` | object | 否 | 系统指令 |
| `tools` | array | 否 | 工具列表（函数调用） |
| `safetySettings` | array | 否 | 安全设置 |

#### 响应信息

**成功响应** (200 OK):

```json
{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "你好！我是 Gemini，很高兴为你服务。"
          }
        ],
        "role": "model"
      },
      "finishReason": "STOP",
      "index": 0,
      "safetyRatings": [...]
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 5,
    "candidatesTokenCount": 20,
    "totalTokenCount": 25
  }
}
```

---

### 2. 流式对话

实时返回响应，适合长文本生成。

#### 请求信息

**端点**: `POST /v1beta/models/{model_name}:streamGenerateContent`

**别名**: `POST /gemini/v1beta/models/{model_name}:streamGenerateContent`

#### 请求参数

与非流式接口相同。

#### 响应信息

**响应格式**: Server-Sent Events (SSE)

```
data: {"candidates":[{"content":{"parts":[{"text":"你"}],"role":"model"}}]}

data: {"candidates":[{"content":{"parts":[{"text":"好"}],"role":"model"}}]}

data: {"candidates":[{"content":{"parts":[{"text":"！"}],"role":"model"}],"finishReason":"STOP"}]}
```

---

## 请求参数详解

### contents 数组结构

```typescript
interface Content {
  role?: "user" | "model";  // 角色
  parts: Part[];             // 消息部分
}

interface Part {
  text?: string;             // 文本内容
  fileData?: FileData;       // 文件数据
  inlineData?: InlineData;   // 内联数据（Base64）
  functionCall?: object;     // 函数调用
  functionResponse?: object; // 函数响应
}
```

### fileData 对象结构（重要！）

**用于引用已上传的文件**:

```json
{
  "fileData": {
    "mimeType": "image/jpeg",
    "fileUri": "https://generativelanguage.googleapis.com/v1beta/files/abc123xyz"
  }
}
```

**字段说明**:

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `mimeType` | string | 是 | 文件 MIME 类型 |
| `fileUri` | string | 是 | 文件 URI（上传文件后返回的 `uri` 字段） |

**支持的 MIME 类型**:
- 图片：`image/jpeg`, `image/png`, `image/webp`, `image/heic`, `image/heif`
- 视频：`video/mp4`, `video/mpeg`, `video/mov`, `video/avi`, `video/webm`
- 音频：`audio/wav`, `audio/mp3`, `audio/aiff`, `audio/aac`, `audio/ogg`, `audio/flac`
- 文档：`application/pdf`, `text/plain`, `text/html`, `text/css`, `text/javascript`

### generationConfig 配置

```json
{
  "generationConfig": {
    "temperature": 0.7,           // 创造性（0-2）
    "topP": 0.95,                 // 核采样
    "topK": 40,                   // Top-K 采样
    "maxOutputTokens": 8192,      // 最大输出长度
    "stopSequences": ["END"],     // 停止序列
    "responseMimeType": "application/json",  // 结构化输出
    "responseSchema": {...}       // JSON Schema
  }
}
```

### systemInstruction 系统指令

```json
{
  "systemInstruction": {
    "role": "system",
    "parts": [
      {
        "text": "你是一个专业的编程助手，擅长 Python 和 JavaScript。"
      }
    ]
  }
}
```

---

## 使用上传文件的对话

### 流程说明

```
步骤 1: 上传文件
  ↓
获得文件 URI
  ↓
步骤 2: 在对话中引用文件 URI
  ↓
获得 AI 响应
```

### 完整示例

#### 步骤 1: 上传文件

```javascript
// 上传图片
const file = document.getElementById('fileInput').files[0];

// 初始化上传
const initResponse = await fetch(
  'http://178.128.190.43:8000/upload/v1beta/files?key=sk-476939672',
  {
    method: 'POST',
    headers: {
      'X-Goog-Upload-Protocol': 'resumable',
      'X-Goog-Upload-Command': 'start',
      'X-Goog-Upload-Header-Content-Length': file.size.toString(),
      'X-Goog-Upload-Header-Content-Type': file.type,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      file: { displayName: file.name }
    })
  }
);

const uploadUrl = initResponse.headers.get('X-Goog-Upload-URL');

// 上传文件内容
const uploadResponse = await fetch(uploadUrl, {
  method: 'POST',
  headers: {
    'X-Goog-Upload-Command': 'upload, finalize',
    'X-Goog-Upload-Offset': '0',
    'Content-Length': file.size.toString()
  },
  body: file
});

const result = await uploadResponse.json();
const fileUri = result.file.uri;  // 保存这个 URI
const mimeType = result.file.mimeType;

console.log('文件 URI:', fileUri);
// 输出: https://generativelanguage.googleapis.com/v1beta/files/abc123xyz
```

#### 步骤 2: 使用文件 URI 进行对话

**示例 1: 图片 + 文本**

```javascript
const response = await fetch(
  'http://178.128.190.43:8000/v1beta/models/gemini-2.0-flash-exp:generateContent?key=sk-476939672',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      contents: [
        {
          role: 'user',
          parts: [
            {
              fileData: {
                mimeType: mimeType,      // 使用上传时的 MIME 类型
                fileUri: fileUri         // 使用上传后返回的 URI
              }
            },
            {
              text: '请详细描述这张图片的内容'
            }
          ]
        }
      ]
    })
  }
);

const data = await response.json();
const aiReply = data.candidates[0].content.parts[0].text;
console.log('AI 回复:', aiReply);
```

**示例 2: 视频分析**

```javascript
// 假设已上传视频文件，获得 videoUri
const response = await fetch(
  'http://178.128.190.43:8000/v1beta/models/gemini-2.0-flash-exp:generateContent?key=sk-476939672',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      contents: [
        {
          role: 'user',
          parts: [
            {
              fileData: {
                mimeType: 'video/mp4',
                fileUri: videoUri
              }
            },
            {
              text: '请总结这个视频的主要内容，并列出关键时间点'
            }
          ]
        }
      ]
    })
  }
);
```

**示例 3: PDF 文档问答**

```javascript
// 假设已上传 PDF 文件，获得 pdfUri
const response = await fetch(
  'http://178.128.190.43:8000/v1beta/models/gemini-2.0-flash-exp:generateContent?key=sk-476939672',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      contents: [
        {
          role: 'user',
          parts: [
            {
              fileData: {
                mimeType: 'application/pdf',
                fileUri: pdfUri
              }
            },
            {
              text: '请总结这份文档的主要观点'
            }
          ]
        }
      ]
    })
  }
);
```

**示例 4: 多轮对话（带文件上下文）**

```javascript
const response = await fetch(
  'http://178.128.190.43:8000/v1beta/models/gemini-2.0-flash-exp:generateContent?key=sk-476939672',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      contents: [
        // 第一轮：用户上传图片并提问
        {
          role: 'user',
          parts: [
            {
              fileData: {
                mimeType: 'image/jpeg',
                fileUri: imageUri
              }
            },
            {
              text: '这张图片里有什么？'
            }
          ]
        },
        // 第一轮：AI 回复
        {
          role: 'model',
          parts: [
            {
              text: '这是一只可爱的猫咪，坐在沙发上。'
            }
          ]
        },
        // 第二轮：用户继续提问
        {
          role: 'user',
          parts: [
            {
              text: '猫咪是什么颜色的？'
            }
          ]
        }
      ]
    })
  }
);
```

---

## 完整示例

### React 组件：图片分析

```jsx
import React, { useState } from 'react';

function ImageAnalyzer() {
  const [file, setFile] = useState(null);
  const [fileUri, setFileUri] = useState(null);
  const [mimeType, setMimeType] = useState(null);
  const [question, setQuestion] = useState('');
  const [answer, setAnswer] = useState('');
  const [loading, setLoading] = useState(false);

  const API_KEY = 'sk-476939672';
  const BASE_URL = 'http://178.128.190.43:8000';

  // 上传文件
  const handleUpload = async () => {
    if (!file) return;

    setLoading(true);
    try {
      // 步骤 1: 初始化
      const initRes = await fetch(
        `${BASE_URL}/upload/v1beta/files?key=${API_KEY}`,
        {
          method: 'POST',
          headers: {
            'X-Goog-Upload-Protocol': 'resumable',
            'X-Goog-Upload-Command': 'start',
            'X-Goog-Upload-Header-Content-Length': file.size.toString(),
            'X-Goog-Upload-Header-Content-Type': file.type,
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({ file: { displayName: file.name } })
        }
      );

      const uploadUrl = initRes.headers.get('X-Goog-Upload-URL');

      // 步骤 2: 上传
      const uploadRes = await fetch(uploadUrl, {
        method: 'POST',
        headers: {
          'X-Goog-Upload-Command': 'upload, finalize',
          'X-Goog-Upload-Offset': '0',
          'Content-Length': file.size.toString()
        },
        body: file
      });

      const result = await uploadRes.json();
      setFileUri(result.file.uri);
      setMimeType(result.file.mimeType);
      alert('上传成功！');
    } catch (error) {
      alert('上传失败: ' + error.message);
    } finally {
      setLoading(false);
    }
  };

  // 发送问题
  const handleAsk = async () => {
    if (!fileUri || !question) return;

    setLoading(true);
    try {
      const response = await fetch(
        `${BASE_URL}/v1beta/models/gemini-2.0-flash-exp:generateContent?key=${API_KEY}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [
              {
                role: 'user',
                parts: [
                  {
                    fileData: {
                      mimeType: mimeType,
                      fileUri: fileUri
                    }
                  },
                  {
                    text: question
                  }
                ]
              }
            ]
          })
        }
      );

      const data = await response.json();
      setAnswer(data.candidates[0].content.parts[0].text);
    } catch (error) {
      alert('请求失败: ' + error.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <h2>图片分析</h2>
      
      {/* 文件上传 */}
      <div>
        <input 
          type="file" 
          accept="image/*"
          onChange={(e) => setFile(e.target.files[0])}
        />
        <button onClick={handleUpload} disabled={!file || loading}>
          上传图片
        </button>
      </div>

      {/* 提问 */}
      {fileUri && (
        <div>
          <input
            type="text"
            value={question}
            onChange={(e) => setQuestion(e.target.value)}
            placeholder="问一个关于图片的问题..."
          />
          <button onClick={handleAsk} disabled={!question || loading}>
            提问
          </button>
        </div>
      )}

      {/* 显示回答 */}
      {answer && (
        <div>
          <h3>AI 回答：</h3>
          <p>{answer}</p>
        </div>
      )}
    </div>
  );
}

export default ImageAnalyzer;
```

### cURL 示例

```bash
# 1. 上传图片（参考 FILES_API_REFERENCE.md）
# 获得 fileUri: https://generativelanguage.googleapis.com/v1beta/files/abc123

# 2. 使用图片进行对话
curl -X POST "http://178.128.190.43:8000/v1beta/models/gemini-2.0-flash-exp:generateContent?key=sk-476939672" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [
      {
        "role": "user",
        "parts": [
          {
            "fileData": {
              "mimeType": "image/jpeg",
              "fileUri": "https://generativelanguage.googleapis.com/v1beta/files/abc123"
            }
          },
          {
            "text": "请描述这张图片"
          }
        ]
      }
    ]
  }'
```

---

## 关键要点总结

### ✅ 使用上传文件的步骤

1. **上传文件**（参考 `FILES_API_REFERENCE.md`）
   - 初始化上传
   - 上传文件内容
   - 获得 `fileUri` 和 `mimeType`

2. **在对话中引用文件**
   ```json
   {
     "fileData": {
       "mimeType": "image/jpeg",
       "fileUri": "https://generativelanguage.googleapis.com/v1beta/files/abc123"
     }
   }
   ```

3. **发送对话请求**
   - 将 `fileData` 和 `text` 放在同一个 `parts` 数组中
   - 文件在前，文本在后

### ⚠️ 注意事项

1. **fileUri 必须完整**
   - ✅ 正确：`https://generativelanguage.googleapis.com/v1beta/files/abc123`
   - ❌ 错误：`files/abc123`

2. **mimeType 必须正确**
   - 使用上传文件时返回的 `mimeType`
   - 不要随意修改

3. **文件状态检查**
   - 视频文件上传后需要等待处理（state: PROCESSING → ACTIVE）
   - 图片文件通常立即可用

4. **文件过期时间**
   - 文件默认 48 小时后过期
   - 过期后 `fileUri` 将失效

---

**最后更新**: 2025-10-19
