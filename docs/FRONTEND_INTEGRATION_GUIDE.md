# Gemini Balance - 前端集成指南

## 📋 目录

- [概述](#概述)
- [相关文档](#相关文档)
- [认证配置](#认证配置)
- [文件上传功能](#文件上传功能)
  - [JavaScript/TypeScript 实现](#javascripttypescript-实现)
  - [React 示例](#react-示例)
  - [Vue 示例](#vue-示例)
- [对话功能](#对话功能)
  - [文本对话](#文本对话)
  - [流式对话](#流式对话)
  - [多模态对话（文件+文本）](#多模态对话文件文本)
- [完整示例](#完整示例)
- [错误处理](#错误处理)
- [最佳实践](#最佳实践)

---

## 概述

Gemini Balance 提供了完整的 REST API，前端可以通过标准的 HTTP 请求调用所有功能。

**Base URL**: `http://your-domain:8000`

**主要功能**:
- ✅ 文件上传（图片、视频、音频、文档）
- ✅ 文件管理（列表、查询、删除）
- ✅ AI 对话（文本、流式）
- ✅ 多模态对话（文件+文本）

---

## 相关文档

本文档是前端集成的快速入门指南。更详细的 API 规范请参考：

- 📄 **[FILES_API_REFERENCE.md](./FILES_API_REFERENCE.md)** - 文件上传 API 完整规范
- 📄 **[CHAT_API_REFERENCE.md](./CHAT_API_REFERENCE.md)** - 对话 API 完整规范（含文件使用详解）
- 📄 **[FILES_API_USAGE_GUIDE.md](./FILES_API_USAGE_GUIDE.md)** - 文件功能使用指南
- 📄 **[FILES_API_TECHNICAL_DETAILS.md](./FILES_API_TECHNICAL_DETAILS.md)** - 技术实现详解

---

## 认证配置

所有 API 请求都需要在 URL 查询参数中提供 `key`：

```javascript
const API_KEY = 'sk-476939672';  // 您的访问令牌
const BASE_URL = 'http://178.128.190.43:8000';
```

---

## 文件上传功能

### JavaScript/TypeScript 实现

#### 方法 1：使用原生 Fetch API

```javascript
/**
 * 上传文件到 Gemini Balance
 * @param {File} file - 文件对象（从 <input type="file"> 获取）
 * @param {string} apiKey - API 密钥
 * @param {string} baseUrl - 服务器地址
 * @returns {Promise<Object>} 文件信息
 */
async function uploadFile(file, apiKey, baseUrl = 'http://178.128.190.43:8000') {
  // 步骤 1: 初始化上传
  const initResponse = await fetch(`${baseUrl}/upload/v1beta/files?key=${apiKey}`, {
    method: 'POST',
    headers: {
      'X-Goog-Upload-Protocol': 'resumable',
      'X-Goog-Upload-Command': 'start',
      'X-Goog-Upload-Header-Content-Length': file.size.toString(),
      'X-Goog-Upload-Header-Content-Type': file.type,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      file: {
        displayName: file.name
      }
    })
  });

  if (!initResponse.ok) {
    throw new Error(`初始化上传失败: ${initResponse.statusText}`);
  }

  // 获取上传 URL
  const uploadUrl = initResponse.headers.get('X-Goog-Upload-URL');
  if (!uploadUrl) {
    throw new Error('未获取到上传 URL');
  }

  console.log('上传 URL:', uploadUrl);

  // 步骤 2: 上传文件内容
  const uploadResponse = await fetch(uploadUrl, {
    method: 'POST',
    headers: {
      'X-Goog-Upload-Command': 'upload, finalize',
      'X-Goog-Upload-Offset': '0',
      'Content-Length': file.size.toString()
    },
    body: file  // 直接传递 File 对象
  });

  if (!uploadResponse.ok) {
    const error = await uploadResponse.json();
    throw new Error(`上传失败: ${error.error?.message || uploadResponse.statusText}`);
  }

  const result = await uploadResponse.json();
  return result.file;
}
```

#### 方法 2：使用 Axios

```javascript
import axios from 'axios';

/**
 * 使用 Axios 上传文件
 */
async function uploadFileWithAxios(file, apiKey, baseUrl = 'http://178.128.190.43:8000') {
  // 步骤 1: 初始化上传
  const initResponse = await axios.post(
    `${baseUrl}/upload/v1beta/files?key=${apiKey}`,
    {
      file: {
        displayName: file.name
      }
    },
    {
      headers: {
        'X-Goog-Upload-Protocol': 'resumable',
        'X-Goog-Upload-Command': 'start',
        'X-Goog-Upload-Header-Content-Length': file.size.toString(),
        'X-Goog-Upload-Header-Content-Type': file.type,
        'Content-Type': 'application/json'
      }
    }
  );

  const uploadUrl = initResponse.headers['x-goog-upload-url'];

  // 步骤 2: 上传文件内容
  const uploadResponse = await axios.post(uploadUrl, file, {
    headers: {
      'X-Goog-Upload-Command': 'upload, finalize',
      'X-Goog-Upload-Offset': '0',
      'Content-Length': file.size.toString(),
      'Content-Type': file.type
    }
  });

  return uploadResponse.data.file;
}
```

---

### React 示例

```jsx
import React, { useState } from 'react';

function FileUploader() {
  const [file, setFile] = useState(null);
  const [uploading, setUploading] = useState(false);
  const [uploadedFile, setUploadedFile] = useState(null);
  const [error, setError] = useState(null);

  const API_KEY = 'sk-476939672';
  const BASE_URL = 'http://178.128.190.43:8000';

  const handleFileChange = (e) => {
    setFile(e.target.files[0]);
    setError(null);
  };

  const handleUpload = async () => {
    if (!file) {
      setError('请选择文件');
      return;
    }

    setUploading(true);
    setError(null);

    try {
      // 步骤 1: 初始化上传
      const initResponse = await fetch(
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
          body: JSON.stringify({
            file: { displayName: file.name }
          })
        }
      );

      if (!initResponse.ok) {
        throw new Error('初始化上传失败');
      }

      const uploadUrl = initResponse.headers.get('X-Goog-Upload-URL');

      // 步骤 2: 上传文件内容
      const uploadResponse = await fetch(uploadUrl, {
        method: 'POST',
        headers: {
          'X-Goog-Upload-Command': 'upload, finalize',
          'X-Goog-Upload-Offset': '0',
          'Content-Length': file.size.toString()
        },
        body: file
      });

      if (!uploadResponse.ok) {
        throw new Error('上传文件失败');
      }

      const result = await uploadResponse.json();
      setUploadedFile(result.file);
      alert('上传成功！');
    } catch (err) {
      setError(err.message);
    } finally {
      setUploading(false);
    }
  };

  return (
    <div className="file-uploader">
      <h2>文件上传</h2>
      
      <input 
        type="file" 
        onChange={handleFileChange}
        accept="image/*,video/*,audio/*,.pdf,.txt"
      />
      
      <button 
        onClick={handleUpload} 
        disabled={!file || uploading}
      >
        {uploading ? '上传中...' : '上传文件'}
      </button>

      {error && <div className="error">{error}</div>}
      
      {uploadedFile && (
        <div className="success">
          <h3>上传成功！</h3>
          <p>文件名: {uploadedFile.name}</p>
          <p>URI: {uploadedFile.uri}</p>
          <p>状态: {uploadedFile.state}</p>
        </div>
      )}
    </div>
  );
}

export default FileUploader;
```

---

### Vue 示例

```vue
<template>
  <div class="file-uploader">
    <h2>文件上传</h2>
    
    <input 
      type="file" 
      @change="handleFileChange"
      accept="image/*,video/*,audio/*,.pdf,.txt"
    />
    
    <button 
      @click="handleUpload" 
      :disabled="!file || uploading"
    >
      {{ uploading ? '上传中...' : '上传文件' }}
    </button>

    <div v-if="error" class="error">{{ error }}</div>
    
    <div v-if="uploadedFile" class="success">
      <h3>上传成功！</h3>
      <p>文件名: {{ uploadedFile.name }}</p>
      <p>URI: {{ uploadedFile.uri }}</p>
      <p>状态: {{ uploadedFile.state }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FileUploader',
  data() {
    return {
      file: null,
      uploading: false,
      uploadedFile: null,
      error: null,
      API_KEY: 'sk-476939672',
      BASE_URL: 'http://178.128.190.43:8000'
    };
  },
  methods: {
    handleFileChange(event) {
      this.file = event.target.files[0];
      this.error = null;
    },
    
    async handleUpload() {
      if (!this.file) {
        this.error = '请选择文件';
        return;
      }

      this.uploading = true;
      this.error = null;

      try {
        // 步骤 1: 初始化上传
        const initResponse = await fetch(
          `${this.BASE_URL}/upload/v1beta/files?key=${this.API_KEY}`,
          {
            method: 'POST',
            headers: {
              'X-Goog-Upload-Protocol': 'resumable',
              'X-Goog-Upload-Command': 'start',
              'X-Goog-Upload-Header-Content-Length': this.file.size.toString(),
              'X-Goog-Upload-Header-Content-Type': this.file.type,
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({
              file: { displayName: this.file.name }
            })
          }
        );

        if (!initResponse.ok) {
          throw new Error('初始化上传失败');
        }

        const uploadUrl = initResponse.headers.get('X-Goog-Upload-URL');

        // 步骤 2: 上传文件内容
        const uploadResponse = await fetch(uploadUrl, {
          method: 'POST',
          headers: {
            'X-Goog-Upload-Command': 'upload, finalize',
            'X-Goog-Upload-Offset': '0',
            'Content-Length': this.file.size.toString()
          },
          body: this.file
        });

        if (!uploadResponse.ok) {
          throw new Error('上传文件失败');
        }

        const result = await uploadResponse.json();
        this.uploadedFile = result.file;
      } catch (err) {
        this.error = err.message;
      } finally {
        this.uploading = false;
      }
    }
  }
};
</script>

<style scoped>
.error {
  color: red;
  margin-top: 10px;
}

.success {
  color: green;
  margin-top: 10px;
}
</style>
```

---

## 对话功能

### 文本对话

```javascript
/**
 * 发送文本对话请求
 */
async function sendTextMessage(message, apiKey, baseUrl = 'http://178.128.190.43:8000') {
  const response = await fetch(
    `${baseUrl}/v1beta/models/gemini-2.0-flash-exp:generateContent?key=${apiKey}`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        contents: [
          {
            parts: [
              {
                text: message
              }
            ]
          }
        ]
      })
    }
  );

  if (!response.ok) {
    throw new Error('对话请求失败');
  }

  const result = await response.json();
  return result.candidates[0].content.parts[0].text;
}

// 使用示例
const reply = await sendTextMessage('你好，请介绍一下自己', 'sk-476939672');
console.log(reply);
```

---

### 流式对话

```javascript
/**
 * 发送流式对话请求
 */
async function sendStreamMessage(message, apiKey, onChunk, baseUrl = 'http://178.128.190.43:8000') {
  const response = await fetch(
    `${baseUrl}/v1beta/models/gemini-2.0-flash-exp:streamGenerateContent?key=${apiKey}`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        contents: [
          {
            parts: [
              {
                text: message
              }
            ]
          }
        ]
      })
    }
  );

  if (!response.ok) {
    throw new Error('流式对话请求失败');
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    const chunk = decoder.decode(value);
    const lines = chunk.split('\n').filter(line => line.trim());

    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = JSON.parse(line.slice(6));
        const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
        if (text) {
          onChunk(text);  // 回调函数处理每个文本块
        }
      }
    }
  }
}

// 使用示例
await sendStreamMessage(
  '写一首关于春天的诗',
  'sk-476939672',
  (text) => {
    console.log('收到文本块:', text);
    // 在这里更新 UI，例如追加到聊天框
  }
);
```

---

### 多模态对话（文件+文本）

```javascript
/**
 * 发送包含文件的对话请求
 * @param {string} fileUri - 上传文件后返回的 URI
 * @param {string} message - 文本消息
 */
async function sendMultimodalMessage(fileUri, message, apiKey, baseUrl = 'http://178.128.190.43:8000') {
  const response = await fetch(
    `${baseUrl}/v1beta/models/gemini-2.0-flash-exp:generateContent?key=${apiKey}`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        contents: [
          {
            parts: [
              {
                fileData: {
                  mimeType: 'image/jpeg',  // 根据实际文件类型修改
                  fileUri: fileUri  // 使用上传文件返回的 URI
                }
              },
              {
                text: message
              }
            ]
          }
        ]
      })
    }
  );

  if (!response.ok) {
    throw new Error('多模态对话请求失败');
  }

  const result = await response.json();
  return result.candidates[0].content.parts[0].text;
}

// 使用示例
const fileInfo = await uploadFile(imageFile, 'sk-476939672');
const reply = await sendMultimodalMessage(
  fileInfo.uri,
  '请描述这张图片的内容',
  'sk-476939672'
);
console.log(reply);
```

---

## 完整示例

### React 完整聊天应用

```jsx
import React, { useState, useRef, useEffect } from 'react';

function ChatApp() {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState('');
  const [file, setFile] = useState(null);
  const [uploadedFileUri, setUploadedFileUri] = useState(null);
  const [loading, setLoading] = useState(false);
  const messagesEndRef = useRef(null);

  const API_KEY = 'sk-476939672';
  const BASE_URL = 'http://178.128.190.43:8000';

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  // 上传文件
  const handleFileUpload = async (file) => {
    try {
      // 步骤 1: 初始化
      const initResponse = await fetch(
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

      const uploadUrl = initResponse.headers.get('X-Goog-Upload-URL');

      // 步骤 2: 上传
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
      return result.file;
    } catch (error) {
      console.error('文件上传失败:', error);
      throw error;
    }
  };

  // 发送消息
  const handleSend = async () => {
    if (!input.trim() && !file) return;

    setLoading(true);

    try {
      let fileUri = uploadedFileUri;

      // 如果有新文件，先上传
      if (file && !uploadedFileUri) {
        const fileInfo = await handleFileUpload(file);
        fileUri = fileInfo.uri;
        setUploadedFileUri(fileUri);
      }

      // 添加用户消息
      const userMessage = {
        role: 'user',
        content: input,
        file: file ? file.name : null
      };
      setMessages(prev => [...prev, userMessage]);

      // 构建请求
      const parts = [];
      if (fileUri) {
        parts.push({
          fileData: {
            mimeType: file.type,
            fileUri: fileUri
          }
        });
      }
      if (input.trim()) {
        parts.push({ text: input });
      }

      // 发送请求
      const response = await fetch(
        `${BASE_URL}/v1beta/models/gemini-2.0-flash-exp:generateContent?key=${API_KEY}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [{ parts }]
          })
        }
      );

      const result = await response.json();
      const aiReply = result.candidates[0].content.parts[0].text;

      // 添加 AI 回复
      setMessages(prev => [...prev, {
        role: 'assistant',
        content: aiReply
      }]);

      // 清空输入
      setInput('');
      setFile(null);
      setUploadedFileUri(null);
    } catch (error) {
      console.error('发送消息失败:', error);
      alert('发送失败，请重试');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="chat-app">
      <div className="messages">
        {messages.map((msg, index) => (
          <div key={index} className={`message ${msg.role}`}>
            {msg.file && <div className="file-tag">📎 {msg.file}</div>}
            <div className="content">{msg.content}</div>
          </div>
        ))}
        <div ref={messagesEndRef} />
      </div>

      <div className="input-area">
        <input
          type="file"
          onChange={(e) => setFile(e.target.files[0])}
          accept="image/*,video/*,.pdf"
        />
        
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && handleSend()}
          placeholder="输入消息..."
          disabled={loading}
        />
        
        <button onClick={handleSend} disabled={loading}>
          {loading ? '发送中...' : '发送'}
        </button>
      </div>
    </div>
  );
}

export default ChatApp;
```

---

## 错误处理

```javascript
/**
 * 统一错误处理函数
 */
async function handleApiRequest(requestFn) {
  try {
    return await requestFn();
  } catch (error) {
    // 网络错误
    if (error instanceof TypeError) {
      console.error('网络错误:', error);
      throw new Error('网络连接失败，请检查网络设置');
    }

    // HTTP 错误
    if (error.response) {
      const status = error.response.status;
      const data = await error.response.json();

      switch (status) {
        case 401:
          throw new Error('认证失败，请检查 API Key');
        case 404:
          throw new Error('资源不存在');
        case 413:
          throw new Error('文件过大，请上传小于 20MB 的文件');
        case 503:
          throw new Error('服务暂时不可用，请稍后重试');
        default:
          throw new Error(data.error?.message || '请求失败');
      }
    }

    throw error;
  }
}

// 使用示例
try {
  const result = await handleApiRequest(async () => {
    return await uploadFile(file, API_KEY);
  });
  console.log('上传成功:', result);
} catch (error) {
  alert(error.message);
}
```

---

## 最佳实践

### 1. 文件上传优化

```javascript
/**
 * 带进度显示的文件上传
 */
async function uploadFileWithProgress(file, apiKey, onProgress) {
  // 初始化
  const initResponse = await fetch(/*...*/);
  const uploadUrl = initResponse.headers.get('X-Goog-Upload-URL');

  // 使用 XMLHttpRequest 以支持进度事件
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();

    xhr.upload.addEventListener('progress', (e) => {
      if (e.lengthComputable) {
        const percent = (e.loaded / e.total) * 100;
        onProgress(percent);
      }
    });

    xhr.addEventListener('load', () => {
      if (xhr.status === 200 || xhr.status === 201) {
        resolve(JSON.parse(xhr.responseText).file);
      } else {
        reject(new Error('上传失败'));
      }
    });

    xhr.addEventListener('error', () => reject(new Error('网络错误')));

    xhr.open('POST', uploadUrl);
    xhr.setRequestHeader('X-Goog-Upload-Command', 'upload, finalize');
    xhr.setRequestHeader('X-Goog-Upload-Offset', '0');
    xhr.setRequestHeader('Content-Length', file.size.toString());
    xhr.send(file);
  });
}
```

### 2. 文件状态轮询

```javascript
/**
 * 等待文件处理完成（视频文件需要）
 */
async function waitForFileActive(fileName, apiKey, maxWaitTime = 60000) {
  const startTime = Date.now();

  while (Date.now() - startTime < maxWaitTime) {
    const response = await fetch(
      `${BASE_URL}/v1beta/${fileName}?key=${apiKey}`
    );
    const fileInfo = await response.json();

    if (fileInfo.state === 'ACTIVE') {
      return fileInfo;
    }

    if (fileInfo.state === 'FAILED') {
      throw new Error('文件处理失败');
    }

    // 等待 2 秒后重试
    await new Promise(resolve => setTimeout(resolve, 2000));
  }

  throw new Error('文件处理超时');
}
```

### 3. 请求重试机制

```javascript
/**
 * 带重试的请求函数
 */
async function fetchWithRetry(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(url, options);
      if (response.ok) {
        return response;
      }
      
      // 5xx 错误才重试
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

### 4. 环境变量配置

```javascript
// config.js
export const config = {
  apiKey: process.env.REACT_APP_GEMINI_API_KEY || 'sk-476939672',
  baseUrl: process.env.REACT_APP_BASE_URL || 'http://178.128.190.43:8000',
  maxFileSize: 20 * 1024 * 1024, // 20MB
  supportedFileTypes: [
    'image/jpeg',
    'image/png',
    'image/webp',
    'video/mp4',
    'audio/mp3',
    'application/pdf'
  ]
};

// 使用
import { config } from './config';

if (file.size > config.maxFileSize) {
  alert('文件过大');
  return;
}

if (!config.supportedFileTypes.includes(file.type)) {
  alert('不支持的文件类型');
  return;
}
```

---

## 总结

前端集成 Gemini Balance 的关键步骤：

1. **文件上传**: 两步流程（初始化 + 上传内容）
2. **对话请求**: 使用 `generateContent` 或 `streamGenerateContent`
3. **多模态**: 在 `parts` 中同时包含 `fileData` 和 `text`
4. **错误处理**: 统一处理网络错误和 HTTP 错误
5. **用户体验**: 添加进度显示、加载状态、错误提示

**完整流程**:
```
选择文件 → 上传文件 → 获取 URI → 发送对话（URI + 文本） → 显示回复
```

---

**最后更新**: 2025-10-19
