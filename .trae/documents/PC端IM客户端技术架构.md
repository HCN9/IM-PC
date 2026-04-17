## 1. Architecture Design
```mermaid
graph TD
  A[Frontend - Electron + Vue3/React + TypeScript] --> B[WuKongIM SDK]
  B --> C[WuKongIM Server]
  A --> D[Local Storage]
  A --> E[System Notifications]
```

## 2. Technology Description
- Frontend: Electron + Vue3 + TypeScript + Tailwind CSS
- Initialization Tool: vite-init
- Backend: None (使用WuKongIM SDK作为消息服务)
- Database: Local Storage (缓存) + WuKongIM Server (消息存储)

## 3. Route Definitions
| Route | Purpose |
|-------|---------|
| /messages | 消息模块，显示会话列表和聊天窗口 |
| /contacts | 联系人模块，显示组织架构和联系人详情 |
| /workspace | 工作台模块，显示应用中心和待办事项 |
| /meetings | 会议模块，显示会议列表和会议操作 |

## 4. API Definitions
### 4.1 WuKongIM SDK API
| Method | Description | Parameters | Return Value |
|--------|-------------|------------|-------------|
| connect | 连接到WuKongIM服务器 | userId, token | Promise<boolean> |
| sendMessage | 发送消息 | conversationId, content, type | Promise<Message> |
| getConversations | 获取会话列表 | - | Promise<Conversation[]> |
| getMessages | 获取会话消息 | conversationId, limit, offset | Promise<Message[]> |
| markAsRead | 标记消息已读 | conversationId, messageId | Promise<boolean> |
| recallMessage | 撤回消息 | messageId | Promise<boolean> |

## 5. Server Architecture Diagram
无后端服务器，使用WuKongIM SDK直接与WuKongIM Server通信

## 6. Data Model
### 6.1 Data Model Definition
```mermaid
erDiagram
  USER ||--o{ CONVERSATION : has
  CONVERSATION ||--o{ MESSAGE : contains
  USER ||--o{ CONTACT : has
  DEPARTMENT ||--o{ USER : belongs_to
  MEETING ||--o{ USER : participates
```

### 6.2 Data Definition Language
#### 本地存储数据结构
1. **用户信息**
```typescript
interface User {
  id: string;
  name: string;
  avatar: string;
  status: 'online' | 'busy' | 'offline';
  department: string;
  position: string;
  phone: string;
  email: string;
}
```

2. **会话信息**
```typescript
interface Conversation {
  id: string;
  name: string;
  avatar: string;
  lastMessage: string;
  lastMessageTime: number;
  unreadCount: number;
  isPinned: boolean;
  type: 'single' | 'group';
}
```

3. **消息信息**
```typescript
interface Message {
  id: string;
  conversationId: string;
  senderId: string;
  senderName: string;
  senderAvatar: string;
  content: string;
  type: 'text' | 'image' | 'file' | 'voice';
  timestamp: number;
  status: 'sending' | 'sent' | 'failed';
  isRead: boolean;
  isRecalled: boolean;
  isEdited: boolean;
}
```

4. **联系人信息**
```typescript
interface Contact {
  id: string;
  name: string;
  avatar: string;
  department: string;
  position: string;
  phone: string;
  email: string;
  status: 'online' | 'busy' | 'offline';
  isFriend: boolean;
}
```

5. **部门信息**
```typescript
interface Department {
  id: string;
  name: string;
  parentId: string;
  memberCount: number;
  children: Department[];
}
```

6. **会议信息**
```typescript
interface Meeting {
  id: string;
  title: string;
  startTime: number;
  endTime: number;
  participants: string[];
  status: 'upcoming' | 'ongoing' | 'ended';
  meetingLink: string;
  qrCode: string;
}
```

7. **应用信息**
```typescript
interface App {
  id: string;
  name: string;
  icon: string;
  url: string;
  isFrequent: boolean;
  category: string;
}
```