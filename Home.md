# 1. Chat
## POST /chat
### Description: Receives an incoming chat message and processes it (agentic response, conversation update, etc.).

Request Body:
```json
{
  "message": "User message text"
}
```

Response:
```json
{
  "response": "Agent response",
  "timestamp": "2025-02-22T10:00:00Z"
}
```

Notes: This endpoint typically updates the conversation in the database.

# 2. Chat History
## GET /chat-history

### Description: Retrieves historical chat messages (paginated or all).
Response:
```json
[
  {
    "message": "some message",
    "timestamp": "2025-02-22T10:00:00Z",
    "sender": "user or agent"
  },
  ...
]
```

# DELETE /chat-history
## Description: Deletes all chat messages.
Response:
```json
{
  "deletedCount": 10
}
```

# 3. Document Management (Vector Store)
## POST /documents
### Description: Uploads PDF or Word documents to be ingested into the RAG (Retrieval-Augmented Generation) vector store.
Request Body: Typically multipart/form-data for files.
```json
{
  "filename": "example.pdf",
  "fileContentBase64": "base64 encoded content"
}
```

Response:
```json
{
  "documentId": "12345",
  "status": "uploaded"
}
```

## DELETE /documents

### Description: Removes a document from the vector store.
Request Body:
```json
{
  "documentId": "12345"
}
```

Response:
```json
{
  "documentId": "12345",
  "status": "deleted"
}
```

## GET /documents
### Description: Retrieves metadata for all stored documents.

Response:
```json
[
  {
    "documentId": "12345",
    "fileName": "example.pdf",
    "uploadedAt": "2025-02-22T10:00:00Z",
    "metadata": { ... }
  },
  ...
]
```
# 4. API Key Management
## POST /api-keys
### Description: Adds a new api key to database.

Request Body:
```json
{
  "apiKey": "generatedApiKeyString"
}
```

Response:
```json
{
  "status": "created | exists | error"
}
```

## GET /api-keys

### Description: Retrieves a list of all existing API keys and related metadata.
Response:
```json
[
  {
    "apiKey": "someApiKeyValue",
    "createdAt": "2025-02-22T10:00:00Z",
    ...
  },
  ...
]
```

## DELETE /api-keys

### Description: Removes an existing API key.

Request Body:
```json
{
  "apiKey": "someApiKeyValue"
}

```

Response:
```json
{
  "apiKeyId": "someApiKeyValue",
  "status": "deleted | error"
}
```
