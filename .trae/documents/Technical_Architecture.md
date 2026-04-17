## 1. Architecture Design
```mermaid
flowchart TD
    Frontend[前端: Electron + React + TypeScript] --> Backend[后端: Express.js]
    Backend --> Database[数据库: PostgreSQL]
    Backend --> External[外部服务: 音视频服务]
    Frontend --> Local[本地缓存: IndexedDB]
```

## 2. Technology Description
- 前端：Electron + React@18 + TypeScript + Tailwind CSS + Vite
- 初始化工具：vite-init
- 后端：Express@4 + TypeScript
- 数据库：PostgreSQL
- 本地缓存：IndexedDB
- 音视频服务：WebRTC

## 3. Route Definitions
| Route | Purpose |
|-------|---------|
| / | 消息模块 |
| /contacts | 联系人模块 |
| /workspace | 工作台模块 |
| /meeting | 会议模块 |

## 4. API Definitions
### 4.1 消息相关API
| API路径 | 方法 | 功能 | 请求体 | 响应体 |
|---------|------|------|--------|--------|
| /api/messages | GET | 获取会话列表 | N/A | `{conversations: Conversation[]}` |
| /api/messages/:id | GET | 获取会话消息 | N/A | `{messages: Message[]}` |
| /api/messages | POST | 发送消息 | `{conversationId, content, type}` | `{message: Message}` |
| /api/messages/:id/withdraw | POST | 撤回消息 | N/A | `{success: boolean}` |
| /api/messages/ding | POST | 发送DING消息 | `{recipients, content, time}` | `{success: boolean}` |

### 4.2 联系人相关API
| API路径 | 方法 | 功能 | 请求体 | 响应体 |
|---------|------|------|--------|--------|
| /api/contacts | GET | 获取联系人列表 | N/A | `{contacts: Contact[]}` |
| /api/contacts/organization | GET | 获取组织架构 | N/A | `{organization: Department[]}` |
| /api/contacts/external | GET | 获取外部联系人 | N/A | `{contacts: ExternalContact[]}` |

### 4.3 会议相关API
| API路径 | 方法 | 功能 | 请求体 | 响应体 |
|---------|------|------|--------|--------|
| /api/meetings | GET | 获取会议列表 | N/A | `{meetings: Meeting[]}` |
| /api/meetings | POST | 创建会议 | `{topic, startTime, endTime, participants}` | `{meeting: Meeting}` |
| /api/meetings/:id | GET | 获取会议详情 | N/A | `{meeting: Meeting}` |
| /api/meetings/:id/join | POST | 加入会议 | N/A | `{meetingLink: string}` |

## 5. Server Architecture Diagram
```mermaid
flowchart TD
    Controller[控制器层] --> Service[服务层]
    Service --> Repository[数据访问层]
    Repository --> Database[数据库]
```

## 6. Data Model
### 6.1 Data Model Definition
```mermaid
erDiagram
    USER ||--o{ CONVERSATION : participates
    USER ||--o{ MESSAGE : sends
    USER ||--o{ CONTACT : has
    USER ||--o{ MEETING : attends
    CONVERSATION ||--o{ MESSAGE : contains
    DEPARTMENT ||--o{ USER : has
    MEETING ||--o{ MEETING_PARTICIPANT : has
    USER ||--o{ MEETING_PARTICIPANT : is
```

### 6.2 Data Definition Language
```sql
-- 用户表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    avatar VARCHAR(255),
    status VARCHAR(50) DEFAULT 'offline',
    department_id INTEGER,
    position VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 部门表
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    parent_id INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 会话表
CREATE TABLE conversations (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    type VARCHAR(50) DEFAULT 'private', -- private, group
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 会话参与者表
CREATE TABLE conversation_participants (
    id SERIAL PRIMARY KEY,
    conversation_id INTEGER REFERENCES conversations(id),
    user_id INTEGER REFERENCES users(id),
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 消息表
CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    conversation_id INTEGER REFERENCES conversations(id),
    sender_id INTEGER REFERENCES users(id),
    content TEXT,
    type VARCHAR(50) DEFAULT 'text', -- text, image, file, voice
    status VARCHAR(50) DEFAULT 'sent', -- sent, delivered, read
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP
);

-- 联系人表
CREATE TABLE contacts (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    contact_id INTEGER REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 外部联系人表
CREATE TABLE external_contacts (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    company VARCHAR(255),
    phone VARCHAR(50),
    email VARCHAR(255),
    created_by INTEGER REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 会议表
CREATE TABLE meetings (
    id SERIAL PRIMARY KEY,
    topic VARCHAR(255) NOT NULL,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    organizer_id INTEGER REFERENCES users(id),
    meeting_link VARCHAR(255),
    status VARCHAR(50) DEFAULT 'scheduled', -- scheduled, ongoing, ended
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 会议参与者表
CREATE TABLE meeting_participants (
    id SERIAL PRIMARY KEY,
    meeting_id INTEGER REFERENCES meetings(id),
    user_id INTEGER REFERENCES users(id),
    status VARCHAR(50) DEFAULT 'invited', -- invited, accepted, declined
    joined_at TIMESTAMP
);

-- 工作台应用表
CREATE TABLE workspace_apps (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    icon VARCHAR(255),
    url VARCHAR(255),
    is_default BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 用户应用偏好表
CREATE TABLE user_app_preferences (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    app_id INTEGER REFERENCES workspace_apps(id),
    is_favorite BOOLEAN DEFAULT false,
    order_index INTEGER,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```