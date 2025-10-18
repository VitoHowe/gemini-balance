# Gemini Balance - 文件上传功能技术详解

## 目录

- [上传流程详解](#上传流程详解)
- [数据库设计](#数据库设计)
- [会话管理机制](#会话管理机制)
- [API Key 负载均衡](#api-key-负载均衡)
- [安全机制](#安全机制)
- [性能优化](#性能优化)
- [故障处理](#故障处理)

---

## 上传流程详解

### 完整时序图

```
客户端                    Gemini Balance                Google API              数据库
  │                            │                            │                      │
  │ 1. 初始化上传               │                            │                      │
  ├───────────────────────────>│                            │                      │
  │ POST /upload/v1beta/files  │                            │                      │
  │ Headers:                   │                            │                      │
  │  - X-Goog-Upload-Protocol  │ 2. 选择 API Key            │                      │
  │  - X-Goog-Upload-Command   │    (负载均衡)              │                      │
  │  - Content-Length          │                            │                      │
  │  - Content-Type            │ 3. 转发初始化请求          │                      │
  │ Body: {displayName}        ├───────────────────────────>│                      │
  │                            │                            │                      │
  │                            │ 4. 返回上传 URL            │                      │
  │                            │<───────────────────────────┤                      │
  │                            │                            │                      │
  │                            │ 5. 提取 upload_id          │                      │
  │                            │    存储会话信息            │                      │
  │                            │    (内存缓存)              │                      │
  │                            │                            │                      │
  │                            │ 6. 替换 URL 中的 Key       │                      │
  │                            │    为用户 Token            │                      │
  │                            │                            │                      │
  │ 7. 返回代理 URL            │                            │                      │
  │<───────────────────────────┤                            │                      │
  │ Headers:                   │                            │                      │
  │  - X-Goog-Upload-URL       │                            │                      │
  │  - X-Goog-Upload-Status    │                            │                      │
  │                            │                            │                      │
  │ 8. 上传文件内容（分块）     │                            │                      │
  ├───────────────────────────>│                            │                      │
  │ POST <upload_url>          │                            │                      │
  │ ?upload_id=xxx&key=token   │ 9. 从会话获取真实 API Key  │                      │
  │ Headers:                   │                            │                      │
  │  - X-Goog-Upload-Command   │ 10. 转发上传请求           │                      │
  │  - X-Goog-Upload-Offset    ├───────────────────────────>│                      │
  │ Body: <binary data>        │ (使用真实 API Key)         │                      │
  │                            │                            │                      │
  │                            │ 11. 返回状态               │                      │
  │                            │<───────────────────────────┤                      │
  │                            │ (308: 继续, 200: 完成)     │                      │
  │                            │                            │                      │
  │ 12. 返回状态               │                            │                      │
  │<───────────────────────────┤                            │                      │
  │                            │                            │                      │
  │ ... (重复 8-12 直到完成)   │                            │                      │
  │                            │                            │                      │
  │ 13. 最后一块 (finalize)    │                            │                      │
  ├───────────────────────────>│                            │                      │
  │ X-Goog-Upload-Command:     │                            │                      │
  │   upload, finalize         │ 14. 转发最终请求           │                      │
  │                            ├───────────────────────────>│                      │
  │                            │                            │                      │
  │                            │ 15. 返回文件信息           │                      │
  │                            │<───────────────────────────┤                      │
  │                            │ {file: {...}}              │                      │
  │                            │                            │                      │
  │                            │ 16. 解析文件元数据         │                      │
  │                            │     创建数据库记录         │                      │
  │                            ├────────────────────────────────────────────────>│
  │                            │ INSERT file_record         │                      │
  │                            │ (name, api_key, user_token,│                      │
  │                            │  expiration, state, etc)   │                      │
  │                            │                            │                      │
  │ 17. 返回文件信息           │                            │                      │
  │<───────────────────────────┤                            │                      │
  │ {file: {...}}              │                            │                      │
```

### 关键步骤说明

#### 步骤 1-7: 初始化阶段

**目的**: 创建上传会话并获取上传 URL

**关键代码** (`files_service.py:initialize_upload`):
```python
async def initialize_upload(self, headers, body, user_token, request_host):
    # 1. 选择可用的 API Key
    api_key = await key_manager.get_next_key()
    
    # 2. 转发到 Google API
    response = await client.post(
        "https://generativelanguage.googleapis.com/upload/v1beta/files",
        headers=forward_headers,
        content=body,
        params={"key": api_key}
    )
    
    # 3. 获取上传 URL
    upload_url = response.headers.get("x-goog-upload-url")
    
    # 4. 提取 upload_id
    upload_id = parse_upload_id(upload_url)
    
    # 5. 存储会话信息（内存）
    _upload_sessions[upload_id] = {
        "api_key": api_key,
        "user_token": user_token,
        "display_name": display_name,
        "mime_type": mime_type,
        "size_bytes": size_bytes,
        "created_at": datetime.now(timezone.utc),
        "upload_url": upload_url
    }
    
    # 6. 替换 URL 中的 Key
    proxy_upload_url = replace_key_in_url(upload_url, user_token)
    
    return response_data, {"X-Goog-Upload-URL": proxy_upload_url}
```

**会话信息结构**:
```python
{
    "upload_id_xxx": {
        "api_key": "AIzaSy...",           # 真实的 Google API Key
        "user_token": "sk-123456",        # 用户的访问 Token
        "display_name": "我的图片.jpg",   # 文件显示名称
        "mime_type": "image/jpeg",        # MIME 类型
        "size_bytes": 524288,             # 文件大小
        "created_at": "2025-10-18...",    # 创建时间
        "upload_url": "https://..."       # 原始上传 URL
    }
}
```

#### 步骤 8-12: 上传阶段

**目的**: 分块上传文件内容

**关键代码** (`file_upload_handler.py:handle_upload_chunk`):
```python
async def handle_upload_chunk(self, upload_url, request, files_service):
    # 1. 获取上传命令
    upload_command = request.headers.get("x-goog-upload-command")
    is_final = "finalize" in upload_command
    
    # 2. 读取请求体（文件数据）
    body = await request.body()
    
    # 3. 转发到真实的上传 URL
    response = await client.post(
        upload_url,
        headers=headers,
        content=body,
        timeout=300.0
    )
    
    # 4. 如果是最后一块，保存文件元数据
    if is_final and response.status_code in [200, 201]:
        await save_file_metadata(response, files_service, upload_url)
    
    return response
```

**HTTP 状态码说明**:
- `308 Resume Incomplete`: 继续上传下一块
- `200 OK`: 上传完成（单块上传）
- `201 Created`: 上传完成（多块上传）

#### 步骤 13-17: 完成阶段

**目的**: 保存文件元数据到数据库

**关键代码** (`file_upload_handler.py:handle_upload_chunk`):
```python
if is_final and response.status_code in [200, 201]:
    # 1. 解析响应
    response_data = response.json()
    file_data = response_data.get("file", {})
    
    # 2. 获取会话信息
    session_info = await files_service.get_upload_session(upload_url)
    
    # 3. 创建数据库记录
    await db_services.create_file_record(
        name=file_data["name"],
        mime_type=file_data["mimeType"],
        size_bytes=int(file_data["sizeBytes"]),
        api_key=session_info["api_key"],
        uri=file_data["uri"],
        create_time=now,
        update_time=now,
        expiration_time=parse_expiration_time(file_data["expirationTime"]),
        state=FileState.PROCESSING,  # 或 ACTIVE
        display_name=file_data.get("displayName"),
        sha256_hash=file_data.get("sha256Hash"),
        user_token=session_info["user_token"]
    )
```

---

## 数据库设计

### 文件记录表 (file_records)

```sql
CREATE TABLE file_records (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,           -- 文件名称 (files/xxx)
    display_name VARCHAR(255),                   -- 显示名称
    mime_type VARCHAR(100) NOT NULL,             -- MIME 类型
    size_bytes BIGINT NOT NULL,                  -- 文件大小
    api_key VARCHAR(255) NOT NULL,               -- 使用的 API Key
    user_token VARCHAR(255) NOT NULL,            -- 用户 Token
    uri TEXT NOT NULL,                           -- 文件 URI
    create_time DATETIME NOT NULL,               -- 创建时间
    update_time DATETIME NOT NULL,               -- 更新时间
    expiration_time DATETIME NOT NULL,           -- 过期时间
    state VARCHAR(20) NOT NULL,                  -- 状态 (PROCESSING/ACTIVE/FAILED)
    sha256_hash VARCHAR(64),                     -- SHA256 哈希值
    
    INDEX idx_user_token (user_token),           -- 用户查询索引
    INDEX idx_expiration_time (expiration_time), -- 过期清理索引
    INDEX idx_state (state),                     -- 状态查询索引
    INDEX idx_create_time (create_time)          -- 时间排序索引
);
```

### 查询示例

**1. 列出用户的文件（带分页）**:
```python
async def list_file_records(user_token, page_size, page_token):
    query = """
        SELECT * FROM file_records
        WHERE user_token = %s
        AND expiration_time > NOW()
        ORDER BY create_time DESC
        LIMIT %s OFFSET %s
    """
    # 执行查询...
```

**2. 获取过期文件**:
```python
async def get_expired_files():
    query = """
        SELECT * FROM file_records
        WHERE expiration_time <= NOW()
    """
    # 执行查询...
```

**3. 更新文件状态**:
```python
async def update_file_state(file_name, state):
    query = """
        UPDATE file_records
        SET state = %s, update_time = NOW()
        WHERE name = %s
    """
    # 执行更新...
```

---

## 会话管理机制

### 内存会话存储

**数据结构**:
```python
# 全局会话存储
_upload_sessions: Dict[str, Dict[str, Any]] = {}
_upload_sessions_lock = asyncio.Lock()
```

**会话生命周期**:
1. **创建**: 初始化上传时创建
2. **使用**: 上传文件内容时查询
3. **清理**: 1 小时后自动清理

**清理机制** (`files_service.py:_cleanup_expired_sessions`):
```python
async def _cleanup_expired_sessions(self):
    async with _upload_sessions_lock:
        now = datetime.now(timezone.utc)
        expired_keys = []
        
        for key, session in _upload_sessions.items():
            if now - session["created_at"] > timedelta(hours=1):
                expired_keys.append(key)
        
        for key in expired_keys:
            del _upload_sessions[key]
        
        logger.info(f"Cleaned up {len(expired_keys)} expired sessions")
```

**并发安全**:
- 使用 `asyncio.Lock` 保护会话字典
- 所有读写操作都在锁内进行

---

## API Key 负载均衡

### Key 选择策略

**实现** (`key_manager.py`):
```python
class KeyManager:
    async def get_next_key(self):
        """轮询选择下一个可用的 Key"""
        async with self.lock:
            # 1. 过滤禁用的 Key
            available_keys = [k for k in self.keys if k.enabled]
            
            if not available_keys:
                return None
            
            # 2. 轮询选择
            key = available_keys[self.current_index % len(available_keys)]
            self.current_index += 1
            
            return key.api_key
```

### Key 状态管理

**Key 状态**:
- `enabled`: 可用
- `disabled`: 已禁用（失败次数过多）

**自动禁用机制**:
```python
async def handle_key_failure(api_key):
    """处理 Key 失败"""
    key_info = self.keys[api_key]
    key_info.failure_count += 1
    
    if key_info.failure_count >= MAX_FAILURES:
        key_info.enabled = False
        logger.warning(f"Key {api_key} disabled due to too many failures")
```

**自动恢复机制**:
```python
async def check_and_recover_keys():
    """定期检查并恢复禁用的 Key"""
    for key_info in self.keys.values():
        if not key_info.enabled:
            # 测试 Key 是否恢复
            if await test_key(key_info.api_key):
                key_info.enabled = True
                key_info.failure_count = 0
                logger.info(f"Key {key_info.api_key} recovered")
```

---

## 安全机制

### 1. Token 验证

**实现** (`security.py:verify_key_or_goog_api_key`):
```python
async def verify_key_or_goog_api_key(self, key: str):
    """验证用户 Token"""
    if key not in settings.ALLOWED_TOKENS:
        raise HTTPException(status_code=401, detail="Invalid token")
    return key
```

### 2. 用户隔离

**列出文件时的隔离**:
```python
async def list_files(page_size, page_token, user_token):
    # 如果启用用户隔离，只返回该用户的文件
    if settings.FILES_USER_ISOLATION_ENABLED:
        files = await db_services.list_file_records(
            user_token=user_token,  # 过滤条件
            page_size=page_size,
            page_token=page_token
        )
    else:
        # 返回所有文件
        files = await db_services.list_file_records(
            user_token=None,
            page_size=page_size,
            page_token=page_token
        )
```

### 3. API Key 隐藏

**日志脱敏**:
```python
def redact_key_for_logging(key: str) -> str:
    """隐藏 Key 的敏感部分"""
    if len(key) <= 8:
        return "***"
    return f"{key[:4]}...{key[-4:]}"
```

**URL 替换**:
- 客户端使用用户 Token
- 服务端内部使用真实 API Key
- 客户端永远看不到真实 API Key

---

## 性能优化

### 1. 异步处理

所有 I/O 操作都使用异步:
```python
async with AsyncClient() as client:
    response = await client.post(...)
```

### 2. 连接池

使用 `httpx.AsyncClient` 的连接池:
- 复用 TCP 连接
- 减少握手开销

### 3. 数据库索引

关键字段都建立了索引:
- `user_token`: 用户查询
- `expiration_time`: 过期清理
- `create_time`: 时间排序

### 4. 内存缓存

上传会话存储在内存中:
- 避免数据库查询
- 快速访问

---

## 故障处理

### 1. 上传失败重试

**客户端重试**:
```python
import time

def upload_with_retry(file_path, max_retries=3):
    for attempt in range(max_retries):
        try:
            return genai.upload_file(file_path)
        except Exception as e:
            if attempt < max_retries - 1:
                time.sleep(2 ** attempt)  # 指数退避
                continue
            raise
```

### 2. 会话丢失处理

如果会话丢失（服务重启等）:
- 客户端会收到 404 错误
- 需要重新初始化上传

### 3. 数据库连接失败

使用连接池和自动重连:
```python
engine = create_async_engine(
    database_url,
    pool_pre_ping=True,  # 连接前测试
    pool_recycle=3600,   # 1小时回收连接
)
```

### 4. API Key 耗尽

当所有 Key 都不可用时:
```python
if not api_key:
    raise HTTPException(
        status_code=503,
        detail="No available API keys"
    )
```

---

## 监控和日志

### 日志级别

- `DEBUG`: 详细的调试信息
- `INFO`: 正常操作信息
- `WARNING`: 警告信息（Key 禁用等）
- `ERROR`: 错误信息（上传失败等）

### 关键日志点

1. **上传初始化**:
```python
logger.info(f"Upload initialized with API key: {redact_key_for_logging(api_key)}")
```

2. **会话存储**:
```python
logger.info(f"Stored upload session for upload_id={upload_id}")
```

3. **文件创建**:
```python
logger.info(f"Created file record: name={file_name}")
```

4. **清理操作**:
```python
logger.info(f"Cleaned up {count} expired files")
```

---

**最后更新**: 2025-10-18
