# Gemini Balance - OpenAI 兼容 API 文档

## 📋 目录

- [概述](#概述)
- [认证方式](#认证方式)
- [模型列表](#模型列表)
- [对话补全](#对话补全)
- [图片生成](#图片生成)
- [文本嵌入](#文本嵌入)
- [语音合成 (TTS)](#语音合成-tts)
- [完整示例](#完整示例)

---

## 概述

Gemini Balance 提供完整的 OpenAI 兼容 API，可以无缝替换 OpenAI API。

**Base URL**: `http://your-domain:8000`

**兼容性**:
- ✅ 完全兼容 OpenAI SDK
- ✅ 支持流式响应
- ✅ 支持函数调用
- ✅ 支持多模态（图片+文本）

---

## 认证方式

使用 `Authorization` 请求头：

```
Authorization: Bearer sk-your-token
```

或在 OpenAI SDK 中配置：

```python
import openai

openai.api_key = "sk-your-token"
openai.api_base = "http://your-domain:8000/v1"
```

---

## 模型列表

### 获取可用模型

**端点**: `GET /v1/models`

**请求示例**:

```javascript
const response = await fetch('http://localhost:8000/v1/models', {
  headers: {
    'Authorization': 'Bearer sk-476939672'
  }
});

const models = await response.json();
console.log(models);
```

**响应示例**:

```json
{
  "object": "list",
  "data": [
    {
      "id": "gemini-2.0-flash-exp",
      "object": "model",
      "created": 1234567890,
      "owned_by": "google"
    },
    {
      "id": "gemini-1.5-pro",
      "object": "model",
      "created": 1234567890,
      "owned_by": "google"
    }
  ]
}
```

---

## 对话补全

### 非流式对话

**端点**: `POST /v1/chat/completions`

**请求参数**:

```typescript
interface ChatCompletionRequest {
  model: string;                    // 模型名称
  messages: Message[];              // 消息数组
  temperature?: number;             // 温度 (0-2)
  top_p?: number;                   // Top-P 采样
  max_tokens?: number;              // 最大输出 tokens
  stream?: boolean;                 // 是否流式输出
  functions?: Function[];           // 函数定义
  function_call?: string | object;  // 函数调用控制
}

interface Message {
  role: "system" | "user" | "assistant";
  content: string | ContentPart[];
}

interface ContentPart {
  type: "text" | "image_url";
  text?: string;
  image_url?: {
    url: string;  // 图片 URL 或 Base64
  };
}
```

**请求示例**:

```javascript
const response = await fetch('http://localhost:8000/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer sk-476939672',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'gemini-2.0-flash-exp',
    messages: [
      {
        role: 'user',
        content: '你好，请介绍一下自己'
      }
    ],
    temperature: 0.7,
    max_tokens: 1000
  })
});

const data = await response.json();
console.log(data.choices[0].message.content);
```

**响应示例**:

```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gemini-2.0-flash-exp",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "你好！我是 Gemini，一个由 Google 开发的大型语言模型..."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 50,
    "total_tokens": 60
  }
}
```

### 流式对话

**请求示例**:

```javascript
const response = await fetch('http://localhost:8000/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer sk-476939672',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'gemini-2.0-flash-exp',
    messages: [
      { role: 'user', content: '写一首关于春天的诗' }
    ],
    stream: true
  })
});

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;

  const chunk = decoder.decode(value);
  const lines = chunk.split('\n').filter(line => line.trim());

  for (const line of lines) {
    if (line.startsWith('data: ')) {
      const data = line.slice(6);
      if (data === '[DONE]') continue;
      
      const json = JSON.parse(data);
      const content = json.choices[0].delta.content;
      if (content) {
        console.log(content);  // 实时输出
      }
    }
  }
}
```

### 多模态对话（图片+文本）

**请求示例**:

```javascript
const response = await fetch('http://localhost:8000/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer sk-476939672',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'gemini-2.0-flash-exp',
    messages: [
      {
        role: 'user',
        content: [
          {
            type: 'image_url',
            image_url: {
              url: 'https://example.com/image.jpg'
              // 或使用 Base64: 'data:image/jpeg;base64,/9j/4AAQ...'
            }
          },
          {
            type: 'text',
            text: '请描述这张图片'
          }
        ]
      }
    ]
  })
});
```

### 使用 OpenAI SDK

```python
import openai

# 配置
openai.api_key = "sk-476939672"
openai.api_base = "http://localhost:8000/v1"

# 对话
response = openai.ChatCompletion.create(
    model="gemini-2.0-flash-exp",
    messages=[
        {"role": "user", "content": "你好"}
    ]
)

print(response.choices[0].message.content)
```

---

## 图片生成

**端点**: `POST /v1/images/generations`

**请求参数**:

```typescript
interface ImageGenerationRequest {
  prompt: string;           // 图片描述
  model?: string;           // 模型名称（可选）
  n?: number;               // 生成数量 (1-10)
  size?: string;            // 图片尺寸
  response_format?: string; // 响应格式 (url/b64_json)
}
```

**请求示例**:

```javascript
const response = await fetch('http://localhost:8000/v1/images/generations', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer sk-476939672',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    prompt: '一只可爱的猫咪坐在沙发上',
    n: 1,
    size: '1024x1024',
    response_format: 'url'
  })
});

const data = await response.json();
console.log(data.data[0].url);
```

**响应示例**:

```json
{
  "created": 1677652288,
  "data": [
    {
      "url": "https://example.com/generated-image.jpg"
    }
  ]
}
```

---

## 文本嵌入

**端点**: `POST /v1/embeddings`

**请求参数**:

```typescript
interface EmbeddingRequest {
  model: string;                    // 模型名称
  input: string | string[];         // 输入文本
  encoding_format?: string;         // 编码格式
}
```

**请求示例**:

```javascript
const response = await fetch('http://localhost:8000/v1/embeddings', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer sk-476939672',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'text-embedding-004',
    input: '这是一段需要嵌入的文本'
  })
});

const data = await response.json();
console.log(data.data[0].embedding);  // 向量数组
```

**响应示例**:

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "embedding": [0.0023, -0.0042, 0.0156, ...],
      "index": 0
    }
  ],
  "model": "text-embedding-004",
  "usage": {
    "prompt_tokens": 8,
    "total_tokens": 8
  }
}
```

---

## 语音合成 (TTS)

**端点**: `POST /v1/audio/speech`

**请求参数**:

```typescript
interface TTSRequest {
  model: string;              // 模型名称
  input: string;              // 要转换的文本
  voice: string;              // 语音类型
  response_format?: string;   // 音频格式
  speed?: number;             // 语速 (0.25-4.0)
}
```

**请求示例**:

```javascript
const response = await fetch('http://localhost:8000/v1/audio/speech', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer sk-476939672',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'tts-1',
    input: '你好，这是一段测试语音',
    voice: 'alloy',
    speed: 1.0
  })
});

const audioBlob = await response.blob();
const audioUrl = URL.createObjectURL(audioBlob);

// 播放音频
const audio = new Audio(audioUrl);
audio.play();
```

**支持的语音类型**:
- `alloy`
- `echo`
- `fable`
- `onyx`
- `nova`
- `shimmer`

---

## 完整示例

### React 聊天应用

```jsx
import React, { useState } from 'react';

function ChatApp() {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState('');
  const [loading, setLoading] = useState(false);

  const API_KEY = 'sk-476939672';
  const BASE_URL = 'http://localhost:8000';

  const sendMessage = async () => {
    if (!input.trim()) return;

    const userMessage = { role: 'user', content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput('');
    setLoading(true);

    try {
      const response = await fetch(`${BASE_URL}/v1/chat/completions`, {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${API_KEY}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          model: 'gemini-2.0-flash-exp',
          messages: [...messages, userMessage]
        })
      });

      const data = await response.json();
      const aiMessage = {
        role: 'assistant',
        content: data.choices[0].message.content
      };
      
      setMessages(prev => [...prev, aiMessage]);
    } catch (error) {
      console.error('Error:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="chat-app">
      <div className="messages">
        {messages.map((msg, index) => (
          <div key={index} className={`message ${msg.role}`}>
            {msg.content}
          </div>
        ))}
      </div>

      <div className="input-area">
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
          placeholder="输入消息..."
          disabled={loading}
        />
        <button onClick={sendMessage} disabled={loading}>
          {loading ? '发送中...' : '发送'}
        </button>
      </div>
    </div>
  );
}

export default ChatApp;
```

### Python SDK 示例

```python
import openai

# 配置
openai.api_key = "sk-476939672"
openai.api_base = "http://localhost:8000/v1"

# 1. 对话
response = openai.ChatCompletion.create(
    model="gemini-2.0-flash-exp",
    messages=[
        {"role": "system", "content": "你是一个有帮助的助手"},
        {"role": "user", "content": "什么是人工智能？"}
    ],
    temperature=0.7,
    max_tokens=1000
)
print(response.choices[0].message.content)

# 2. 流式对话
stream = openai.ChatCompletion.create(
    model="gemini-2.0-flash-exp",
    messages=[{"role": "user", "content": "写一首诗"}],
    stream=True
)

for chunk in stream:
    if chunk.choices[0].delta.get("content"):
        print(chunk.choices[0].delta.content, end="")

# 3. 嵌入
embedding = openai.Embedding.create(
    model="text-embedding-004",
    input="这是一段文本"
)
print(embedding.data[0].embedding)

# 4. 图片生成
image = openai.Image.create(
    prompt="一只可爱的猫咪",
    n=1,
    size="1024x1024"
)
print(image.data[0].url)
```

### Node.js 示例

```javascript
const OpenAI = require('openai');

const openai = new OpenAI({
  apiKey: 'sk-476939672',
  baseURL: 'http://localhost:8000/v1'
});

async function main() {
  // 1. 对话
  const completion = await openai.chat.completions.create({
    model: 'gemini-2.0-flash-exp',
    messages: [
      { role: 'user', content: '你好' }
    ]
  });
  console.log(completion.choices[0].message.content);

  // 2. 流式对话
  const stream = await openai.chat.completions.create({
    model: 'gemini-2.0-flash-exp',
    messages: [{ role: 'user', content: '写一首诗' }],
    stream: true
  });

  for await (const chunk of stream) {
    process.stdout.write(chunk.choices[0]?.delta?.content || '');
  }

  // 3. 嵌入
  const embedding = await openai.embeddings.create({
    model: 'text-embedding-004',
    input: '这是一段文本'
  });
  console.log(embedding.data[0].embedding);

  // 4. 图片生成
  const image = await openai.images.generate({
    prompt: '一只可爱的猫咪',
    n: 1,
    size: '1024x1024'
  });
  console.log(image.data[0].url);
}

main();
```

---

## 错误处理

**错误响应格式**:

```json
{
  "error": {
    "message": "错误描述",
    "type": "invalid_request_error",
    "code": "invalid_api_key"
  }
}
```

**常见错误码**:

| HTTP 状态码 | 错误类型 | 说明 |
|------------|---------|------|
| 401 | Unauthorized | API Key 无效 |
| 400 | Bad Request | 请求参数错误 |
| 429 | Too Many Requests | 请求过于频繁 |
| 500 | Internal Server Error | 服务器内部错误 |
| 503 | Service Unavailable | 服务暂时不可用 |

---

## 最佳实践

### 1. 错误重试

```javascript
async function fetchWithRetry(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(url, options);
      if (response.ok) return response;
      
      if (response.status >= 500 && i < maxRetries - 1) {
        await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
        continue;
      }
      
      throw new Error(`HTTP ${response.status}`);
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
    }
  }
}
```

### 2. 流式响应处理

```javascript
async function handleStreamResponse(response) {
  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    buffer += decoder.decode(value, { stream: true });
    const lines = buffer.split('\n');
    buffer = lines.pop(); // 保留不完整的行

    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = line.slice(6);
        if (data === '[DONE]') return;
        
        try {
          const json = JSON.parse(data);
          // 处理数据
          yield json;
        } catch (e) {
          console.error('Parse error:', e);
        }
      }
    }
  }
}
```

### 3. 环境变量配置

```javascript
// config.js
export const config = {
  apiKey: process.env.REACT_APP_API_KEY || 'sk-476939672',
  baseUrl: process.env.REACT_APP_BASE_URL || 'http://localhost:8000',
  defaultModel: 'gemini-2.0-flash-exp',
  maxTokens: 2000,
  temperature: 0.7
};
```

---

**最后更新**: 2025-10-19
