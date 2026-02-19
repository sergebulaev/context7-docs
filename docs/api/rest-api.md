# Context7 REST API

Programmatic access to Context7's documentation search and retrieval.

**Base URL:** `https://context7.com/api`

## Authentication

Include your API key in requests:

```bash
# Bearer token (recommended)
Authorization: Bearer ctx7sk_your_key_here

# Or custom header
CONTEXT7_API_KEY: ctx7sk_your_key_here
X-Context7-API-Key: ctx7sk_your_key_here
```

Get your free API key at [context7.com/dashboard](https://context7.com/dashboard).

---

## Endpoints

### Search Libraries

Find libraries by name and get their Context7 IDs.

```
GET /api/v2/libs/search
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | User's question (for relevance ranking) |
| `libraryName` | string | Yes | Library name to search |

**Example:**

```bash
curl "https://context7.com/api/v2/libs/search?query=how+to+use+hooks&libraryName=react" \
  -H "Authorization: Bearer ctx7sk_your_key"
```

**Response:**

```json
{
  "results": [
    {
      "id": "/facebook/react",
      "title": "React",
      "description": "A JavaScript library for building user interfaces",
      "branch": "main",
      "lastUpdateDate": "2025-01-15T10:30:00Z",
      "state": "finalized",
      "totalTokens": 500000,
      "totalSnippets": 2500,
      "stars": 220000,
      "trustScore": 10,
      "benchmarkScore": 95.5,
      "versions": ["v19.0.0", "v18.2.0", "v17.0.2"]
    }
  ]
}
```

---

### Get Documentation

Fetch documentation and code examples for a specific library.

```
GET /api/v2/context
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Question or topic to search |
| `libraryId` | string | Yes | Context7 library ID from search |
| `type` | string | No | Response format: `json` (default) or `txt` |

**Example:**

```bash
curl "https://context7.com/api/v2/context?query=useEffect+cleanup&libraryId=/facebook/react" \
  -H "Authorization: Bearer ctx7sk_your_key"
```

**Response (JSON):**

```json
{
  "codeSnippets": [
    {
      "codeTitle": "Effect Cleanup Function",
      "codeDescription": "Return a cleanup function from useEffect to run on unmount",
      "codeLanguage": "javascript",
      "codeList": [
        {
          "language": "js",
          "code": "useEffect(() => {\n  const subscription = subscribe();\n  return () => subscription.unsubscribe();\n}, []);"
        }
      ],
      "codeId": "snippet-123",
      "codeTokens": 150
    }
  ],
  "infoSnippets": [
    {
      "content": "The cleanup function runs before the component unmounts and before every re-run of the effect...",
      "breadcrumb": "API Reference > Hooks > useEffect",
      "pageId": "page-456",
      "contentTokens": 200
    }
  ]
}
```

---

## Response Fields

### Library Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Context7 library ID (e.g., `/facebook/react`) |
| `title` | string | Display name |
| `description` | string | Short description |
| `totalSnippets` | number | Number of indexed code snippets |
| `trustScore` | number | Source reputation (0-10) |
| `benchmarkScore` | number | Documentation quality (0-100) |
| `versions` | string[] | Available version tags |
| `state` | string | `initial`, `finalized`, `error`, or `delete` |

### Code Snippet Object

| Field | Type | Description |
|-------|------|-------------|
| `codeTitle` | string | Snippet title |
| `codeDescription` | string | What the code does |
| `codeLanguage` | string | Primary language |
| `codeList` | array | Code blocks with language and content |
| `codeTokens` | number | Token count |

### Info Snippet Object

| Field | Type | Description |
|-------|------|-------------|
| `content` | string | Documentation text |
| `breadcrumb` | string | Navigation path |
| `contentTokens` | number | Token count |

---

## Rate Limits

| Tier | Requests/minute |
|------|-----------------|
| Anonymous | 10 |
| Free API Key | 60 |
| Pro | 300 |

---

## Error Responses

```json
{
  "error": "Library not found",
  "code": "NOT_FOUND"
}
```

| Code | Description |
|------|-------------|
| `NOT_FOUND` | Library or resource not found |
| `RATE_LIMITED` | Too many requests |
| `UNAUTHORIZED` | Invalid or missing API key |
| `BAD_REQUEST` | Invalid parameters |

---

## Code Examples

### JavaScript

```javascript
const API_KEY = 'ctx7sk_your_key';
const BASE_URL = 'https://context7.com/api';

// Search for a library
async function searchLibrary(name, query) {
  const params = new URLSearchParams({ libraryName: name, query });
  const res = await fetch(`${BASE_URL}/v2/libs/search?${params}`, {
    headers: { Authorization: `Bearer ${API_KEY}` }
  });
  return res.json();
}

// Get documentation
async function getDocs(libraryId, query) {
  const params = new URLSearchParams({ libraryId, query });
  const res = await fetch(`${BASE_URL}/v2/context?${params}`, {
    headers: { Authorization: `Bearer ${API_KEY}` }
  });
  return res.json();
}

// Example usage
const libs = await searchLibrary('next.js', 'server components');
const docs = await getDocs('/vercel/next.js', 'how to use server components');
```

### Python

```python
import requests

API_KEY = 'ctx7sk_your_key'
BASE_URL = 'https://context7.com/api'
headers = {'Authorization': f'Bearer {API_KEY}'}

# Search for a library
def search_library(name, query):
    params = {'libraryName': name, 'query': query}
    res = requests.get(f'{BASE_URL}/v2/libs/search', headers=headers, params=params)
    return res.json()

# Get documentation
def get_docs(library_id, query):
    params = {'libraryId': library_id, 'query': query}
    res = requests.get(f'{BASE_URL}/v2/context', headers=headers, params=params)
    return res.json()

# Example usage
libs = search_library('react', 'hooks tutorial')
docs = get_docs('/facebook/react', 'useEffect examples')
```

### cURL

```bash
# Search libraries
curl "https://context7.com/api/v2/libs/search?libraryName=vue&query=composition+api" \
  -H "Authorization: Bearer ctx7sk_your_key"

# Get docs
curl "https://context7.com/api/v2/context?libraryId=/vuejs/core&query=reactive+refs" \
  -H "Authorization: Bearer ctx7sk_your_key"
```
