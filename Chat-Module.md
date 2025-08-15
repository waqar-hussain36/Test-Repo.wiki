# Chat Module Documentation

## Overview

The Chat Module is a real-time messaging system built with NestJS and Socket.IO that enables communication between users and taskers. It supports text messages, media files (images, videos, audio), typing indicators, online status, and message status tracking.

## Table of Contents

1. [Architecture](#architecture)
2. [WebSocket Connection](#websocket-connection)
3. [Authentication](#authentication)
4. [Socket Events](#socket-events)
5. [Data Models](#data-models)
6. [API Reference](#api-reference)
7. [Error Handling](#error-handling)
8. [Media Handling](#media-handling)
9. [Implementation Examples](#implementation-examples)

## Architecture

### Components
- **ChatGateway**: WebSocket gateway handling real-time communication
- **ChatService**: Business logic for chat operations
- **Conversation Entity**: Manages conversation metadata
- **Message Entity**: Stores individual messages
- **DTOs**: Data transfer objects for validation

### Dependencies
- `@nestjs/websockets`: WebSocket functionality
- `socket.io`: Real-time communication
- `typeorm`: Database operations
- `class-validator`: Input validation
- `@nestjs/jwt`: JWT authentication

## WebSocket Connection

### Connection URL
```
ws://your-domain/asaan_dealing
```

### Connection Headers
```javascript
const socket = io('ws://your-domain/asaan_dealing', {
  auth: {
    Authorization: 'YOUR_JWT_TOKEN'
  }
});
```

### Connection Events

#### Automatic Events
- **Connection**: Automatically joins user to conversation pool
- **Disconnection**: Removes user from active users map
- **Error**: Emitted on authentication/validation failures

## Authentication

### JWT Token Requirements
- Must be valid and not expired
- Must contain `login` field
- User must be verified and not blocked
- Token format: `YOUR_JWT_TOKEN`

### Authentication Flow
1. Client connects with JWT token in auth header
2. Server verifies token and user status
3. User joins active users pool
4. Unread conversations count is sent to client

## Socket Events

### Client to Server Events

#### 1. start-conversation
**Purpose**: Initialize a new conversation between user and tasker

**Payload**:
```typescript
{
  taskerServiceId?: number;  // Required if taskPostId not provided
  taskPostId?: number;       // Required if taskerServiceId not provided
}
```

**Validation Rules**:
- Exactly one of `taskerServiceId` or `taskPostId` must be provided
- Both must be positive integers
- Only taskers can start conversations for task posts

**Server Response**: `start_conversation`
```typescript
{
  status: 200;
  message: "Conversation started successfully";
  data: {
    id: number;
    conversationType: "tasker_service" | "task_post";
    createdAt: string;
    updateddAt: string;
    taskerId: Tasker;
    userId: User;
    taskerServiceId?: TaskerServiceEntity;
    taskPostId?: CustomTaskPost;
  }
}
```

#### 2. send-message
**Purpose**: Send a message in a conversation

**Payload**:
```typescript
{
  conversationId: number;    // Required: Conversation ID
  content?: string;          // Optional: Text content (max 1000 chars)
  media?: {                  // Optional: Media files
    images?: MediaFileDTO[];
    videos?: MediaFileDTO[];
    audio?: MediaFileDTO;
  }
}
```

**MediaFileDTO Structure**:
```typescript
{
  base64: string;    // Base64 encoded file
  filename: string;  // File name (1-200 chars)
  mimetype: string;  // MIME type (1-20 chars)
}
```

**Validation Rules**:
- `conversationId` must be positive integer
- Either `content` or `media` must be provided
- Media files must be valid base64
- Content limited to 1000 characters

**Server Responses**:
- **To sender**: `send_message`
- **To recipient**: `receive_message` (if online)

```typescript
{
  status: 200;
  message: "Success";
  data: {
    id: number;
    conversationId: number;
    userId: number;
    content: string;
    media?: ChatMediaType;
    mediaExpiredAt?: number;
    status: "Sent" | "Received" | "Read";
    createdAt: string;
    updatedAt: string;
  }
}
```

#### 3. get-conversations
**Purpose**: Retrieve user's conversation list

**Payload**:
```typescript
{
  conversationType?: "tasker_service" | "task_post";
  taskerServiceId?: number;
  taskPostId?: number;
  search?: string;           // Search by user | tasker names
}
```

**Server Response**: `get_conversations`
```typescript
{
  status: 200;
  message: "Success";
  data: Array<{
    id: number;
    conversationType: string;
    createdAt: string;
    updateddAt: string;
    opponentUserId: {
      id: number;
      name: string;
    };
    userId: number;
    taskPostId?: {
      id: number;
      title: string;
      description: string;
      serviceId: {
        id: number;
        name: string;
      };
      userId: {
        id: number;
        expertise: string;
      };
    };
    taskerServiceId?: {
      id: number;
      description: string;
      serviceId: {
        id: number;
        name: string;
      };
      taskerId: {
        id: number;
        expertise: string;
      };
    };
    lastMessage?: {
      id: number;
      content: string;
      media?: ChatMediaType;
      createdAt: string;
      userId: number;
      status: string;
    };
    unreadMessagesCount: number;
  }>
}
```

#### 4. get-conversation-messages
**Purpose**: Retrieve messages from a specific conversation

**Payload**:
```typescript
{
  conversationId: number;    // Required
  pageNumber?: number;       // Pagination (default: 0)
  pageSize?: number;         // Pagination (default: 10)
}
```

**Server Response**: `get_conversation_messages`
```typescript
{
  status: 200;
  message: "Success";
  data: Array<{
    conversationId: number;
    status: string;
    id: number;
    content: string;
    media?: ChatMediaType;
    createdAt: string;
    updatedAt: string;
    userId: number;
  }>
}
```

#### 5. update-messages-status
**Purpose**: Update message status (mark as read)

**Payload**:
```typescript
{
  conversationId: number;    // Required
  messagesIds?: number[];    // Optional: Specific message IDs
  status: "Read";            // Required: Only "Read" is allowed
}
```

**Server Response**: `update_messages_status`
```typescript
{
  status: 200;
  message: "Success";
  data: null;
}
```

#### 6. user-typing-status
**Purpose**: Send typing indicator to opponent

**Payload**:
```typescript
{
  conversationId: number;    // Required
  isUserTyping: boolean;     // Required
}
```

**Server Response**: `user_typing_status` (sent to opponent)
```typescript
{
  status: 200;
  message: "Success";
  data: {
    conversationId: number;
    isUserTyping: boolean;
  }
}
```

#### 7. opponent-user-active-status
**Purpose**: Check if opponent user is online

**Payload**:
```typescript
{
  conversationId: number;    // Required
}
```

**Server Response**: `opponent_user_active_status`
```typescript
{
  status: 200;
  message: "Success";
  data: {
    opponentUserId: number;
    conversationId: number;
    isOpponentUserActive: boolean;
  }
}
```

### Server to Client Events

#### Automatic Events
- **get_unread_conversations_count**: Sent on connection
- **error**: Sent on validation/authentication errors

## Data Models

### Conversation Entity
```typescript
{
  id: number;
  conversationType: "tasker_service" | "task_post";
  createdAt: Date;
  updateddAt: Date;
  taskerId: Tasker;
  userId: User;
  taskerServiceId?: TaskerServiceEntity;
  taskPostId?: CustomTaskPost;
}
```

### Message Entity
```typescript
{
  id: number;
  content: string;
  status: "Sent" | "Received" | "Read";
  media?: ChatMediaType;
  mediaExpiredAt?: number;
  createdAt: Date;
  updateddAt: Date;
  userId: number;
  conversationId: number;
}
```

### ChatMediaType
```typescript
{
  images?: ObjectType;    // S3 URLs for images
  videos?: ObjectType;    // S3 URLs for videos
  voice?: ObjectType;     // S3 URLs for audio
}
```

## Message Status Flow

1. **Sent**: Message is created and stored
2. **Received**: Message is delivered to recipient (if online)
3. **Read**: Recipient has viewed the message

## Media Handling

### Supported Media Types
- **Images**: JPEG, PNG, GIF, etc.
- **Videos**: MP4, AVI, MOV, etc.
- **Audio**: MP3, WAV, M4A, etc.

### Media Processing
1. Base64 files are converted to buffers
2. Files are uploaded to S3 bucket
3. S3 URLs are stored in message media field
4. Media expires after 6 days

### Media File Structure
```typescript
{
  base64: string;    // Base64 encoded file data
  filename: string;  // Original filename
  mimetype: string;  // MIME type
}
```

## Error Handling

### Common Error Responses
```typescript
{
  status: 400 | 401 | 403 | 404 | 406;
  message: string;
  response?: any;
}
```

### Error Types
- **400**: Bad Request (validation errors)
- **401**: Unauthorized (invalid JWT)
- **403**: Forbidden (user blocked/unverified)
- **404**: Not Found (conversation not found)
- **406**: Not Acceptable (business logic errors)

### Validation Errors
```typescript
{
  property: string;
  constraints: Record<string, string>;
  children?: ValidationError[];
}
```

## Implementation Examples

### Frontend Connection Example (JavaScript)
```javascript
import { io } from 'socket.io-client';

class ChatService {
  constructor() {
    this.socket = io('ws://your-domain/asaan_dealing', {
      auth: {
        Authorization: `${localStorage.getItem('token')}`
      }
    });
    
    this.setupEventListeners();
  }

  setupEventListeners() {
    // Connection events
    this.socket.on('connect', () => {
      console.log('Connected to chat server');
    });

    this.socket.on('disconnect', () => {
      console.log('Disconnected from chat server');
    });

    // Chat events
    this.socket.on('start_conversation', (response) => {
      console.log('Conversation started:', response);
    });

    this.socket.on('send_message', (response) => {
      console.log('Message sent:', response);
    });

    this.socket.on('receive_message', (response) => {
      console.log('Message received:', response);
    });

    this.socket.on('get_conversations', (response) => {
      console.log('Conversations:', response);
    });

    this.socket.on('get_conversation_messages', (response) => {
      console.log('Messages:', response);
    });

    this.socket.on('user_typing_status', (response) => {
      console.log('User typing:', response);
    });

    this.socket.on('opponent_user_active_status', (response) => {
      console.log('Opponent status:', response);
    });

    this.socket.on('error', (error) => {
      console.error('Chat error:', error);
    });
  }

  // Start conversation
  startConversation(taskerServiceId, taskPostId) {
    this.socket.emit('start-conversation', {
      taskerServiceId,
      taskPostId
    });
  }

  // Send message
  sendMessage(conversationId, content, media = null) {
    this.socket.emit('send-message', {
      conversationId,
      content,
      media
    });
  }

  // Get conversations
  getConversations(filters = {}) {
    this.socket.emit('get-conversations', filters);
  }

  // Get messages
  getConversationMessages(conversationId, pageNumber = 0, pageSize = 10) {
    this.socket.emit('get-conversation-messages', {
      conversationId,
      pageNumber,
      pageSize
    });
  }

  // Update message status
  updateMessageStatus(conversationId, messagesIds = null) {
    this.socket.emit('update-messages-status', {
      conversationId,
      messagesIds,
      status: 'Read'
    });
  }

  // Send typing status
  sendTypingStatus(conversationId, isTyping) {
    this.socket.emit('user-typing-status', {
      conversationId,
      isUserTyping: isTyping
    });
  }

  // Check opponent status
  checkOpponentStatus(conversationId) {
    this.socket.emit('opponent-user-active-status', {
      conversationId
    });
  }
}

// Usage
const chatService = new ChatService();
```

### React Hook Example
```javascript
import { useEffect, useState } from 'react';
import { io } from 'socket.io-client';

export const useChat = (token) => {
  const [socket, setSocket] = useState(null);
  const [conversations, setConversations] = useState([]);
  const [messages, setMessages] = useState([]);
  const [isTyping, setIsTyping] = useState(false);
  const [opponentOnline, setOpponentOnline] = useState(false);

  useEffect(() => {
    if (!token) return;

    const newSocket = io('ws://your-domain/asaan_dealing', {
      auth: { Authorization: `${token}` }
    });

    newSocket.on('get_conversations', (response) => {
      if (response.status === 200) {
        setConversations(response.data);
      }
    });

    newSocket.on('get_conversation_messages', (response) => {
      if (response.status === 200) {
        setMessages(response.data);
      }
    });

    newSocket.on('receive_message', (response) => {
      if (response.status === 200) {
        setMessages(prev => [...prev, response.data]);
      }
    });

    newSocket.on('user_typing_status', (response) => {
      if (response.status === 200) {
        setIsTyping(response.data.isUserTyping);
      }
    });

    newSocket.on('opponent_user_active_status', (response) => {
      if (response.status === 200) {
        setOpponentOnline(response.data.isOpponentUserActive);
      }
    });

    setSocket(newSocket);

    return () => newSocket.close();
  }, [token]);

  const sendMessage = (conversationId, content, media = null) => {
    socket?.emit('send-message', { conversationId, content, media });
  };

  const getConversations = (filters = {}) => {
    socket?.emit('get-conversations', filters);
  };

  const getMessages = (conversationId, pageNumber = 0, pageSize = 10) => {
    socket?.emit('get-conversation-messages', { conversationId, pageNumber, pageSize });
  };

  const sendTypingStatus = (conversationId, isTyping) => {
    socket?.emit('user-typing-status', { conversationId, isUserTyping: isTyping });
  };

  return {
    socket,
    conversations,
    messages,
    isTyping,
    opponentOnline,
    sendMessage,
    getConversations,
    getMessages,
    sendTypingStatus
  };
};
```

## Best Practices

### Frontend Implementation
1. **Reconnection**: Implement automatic reconnection on disconnect
2. **Error Handling**: Always handle error events
3. **Loading States**: Show loading indicators during operations
4. **Message Queue**: Queue messages when offline
5. **Media Optimization**: Compress images before sending
6. **Typing Debounce**: Debounce typing status updates

### Security Considerations
1. **JWT Validation**: Always validate JWT tokens
2. **Input Sanitization**: Sanitize all user inputs
3. **File Validation**: Validate file types and sizes
4. **Rate Limiting**: Implement rate limiting for message sending

### Performance Optimization
1. **Pagination**: Use pagination for large message lists
2. **Lazy Loading**: Load conversations on demand
3. **Message Caching**: Cache recent messages locally
4. **Media Compression**: Compress media files before upload

## Troubleshooting

### Common Issues
1. **Connection Failed**: Check JWT token validity
2. **Messages Not Sending**: Verify conversation ID and user permissions
3. **Media Upload Failed**: Check file size and format
4. **Typing Indicator Not Working**: Ensure opponent is online

