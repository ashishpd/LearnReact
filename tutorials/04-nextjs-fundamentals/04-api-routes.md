# API Routes in Next.js

## Introduction

Next.js allows you to create API endpoints as Node.js serverless functions. Files in the `pages/api` directory become API routes.

## Basic API Route

```jsx
// pages/api/hello.js
export default function handler(req, res) {
  res.status(200).json({ message: 'Hello World' });
}
```

## HTTP Methods

```jsx
// pages/api/users.js
export default function handler(req, res) {
  if (req.method === 'GET') {
    // Handle GET request
    res.status(200).json({ users: [] });
  } else if (req.method === 'POST') {
    // Handle POST request
    res.status(201).json({ message: 'User created' });
  } else {
    res.status(405).json({ message: 'Method not allowed' });
  }
}
```

## Request and Response

### Request Object (req)

```jsx
export default function handler(req, res) {
  // req.method - HTTP method
  // req.query - Query string parameters
  // req.body - Request body (for POST, PUT, etc.)
  // req.cookies - Cookies
  // req.headers - HTTP headers
  
  const { method, query, body, cookies, headers } = req;
  
  res.status(200).json({ message: 'OK' });
}
```

### Response Object (res)

```jsx
export default function handler(req, res) {
  // res.status(code) - Set status code
  // res.json(data) - Send JSON response
  // res.send(data) - Send response
  // res.redirect(url) - Redirect
  // res.setHeader(name, value) - Set header
  
  res.status(200).json({ data: 'value' });
}
```

## Dynamic API Routes

```jsx
// pages/api/users/[id].js
export default function handler(req, res) {
  const { id } = req.query;
  
  if (req.method === 'GET') {
    // Fetch user by id
    res.status(200).json({ id, name: 'User Name' });
  } else if (req.method === 'PUT') {
    // Update user
    res.status(200).json({ id, updated: true });
  } else if (req.method === 'DELETE') {
    // Delete user
    res.status(200).json({ id, deleted: true });
  }
}
```

## Handling POST Requests

```jsx
// pages/api/users.js
export default async function handler(req, res) {
  if (req.method === 'POST') {
    const { name, email } = req.body;
    
    // Validate input
    if (!name || !email) {
      return res.status(400).json({ error: 'Missing fields' });
    }
    
    // Create user (save to database, etc.)
    const user = await createUser({ name, email });
    
    res.status(201).json(user);
  } else {
    res.status(405).json({ message: 'Method not allowed' });
  }
}
```

## Error Handling

```jsx
// pages/api/data.js
export default async function handler(req, res) {
  try {
    const data = await fetchData();
    res.status(200).json(data);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
}
```

## Middleware in API Routes

```jsx
// pages/api/protected.js
export default function handler(req, res) {
  // Check authentication
  const token = req.headers.authorization;
  
  if (!token) {
    return res.status(401).json({ error: 'Unauthorized' });
  }
  
  // Verify token and continue
  res.status(200).json({ message: 'Protected data' });
}
```

## CORS

```jsx
// pages/api/cors.js
export default function handler(req, res) {
  // Set CORS headers
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type');
  
  if (req.method === 'OPTIONS') {
    res.status(200).end();
    return;
  }
  
  res.status(200).json({ message: 'CORS enabled' });
}
```

## Reading Request Body

```jsx
// pages/api/users.js
export default async function handler(req, res) {
  if (req.method === 'POST') {
    // For JSON body
    const data = req.body;
    
    // For form data, you might need to parse it
    // or use a library like formidable
    
    res.status(200).json({ received: data });
  }
}
```

## Query Parameters

```jsx
// pages/api/search.js
export default function handler(req, res) {
  const { q, limit = 10 } = req.query;
  
  if (!q) {
    return res.status(400).json({ error: 'Query parameter required' });
  }
  
  // Perform search
  const results = performSearch(q, limit);
  
  res.status(200).json({ results });
}
// Usage: /api/search?q=react&limit=20
```

## Complete CRUD Example

```jsx
// pages/api/posts/[id].js
let posts = []; // In real app, use a database

export default function handler(req, res) {
  const { id } = req.query;
  
  switch (req.method) {
    case 'GET':
      if (id) {
        const post = posts.find(p => p.id === id);
        if (!post) {
          return res.status(404).json({ error: 'Post not found' });
        }
        res.status(200).json(post);
      } else {
        res.status(200).json(posts);
      }
      break;
      
    case 'POST':
      const { title, content } = req.body;
      const newPost = {
        id: Date.now().toString(),
        title,
        content,
        createdAt: new Date()
      };
      posts.push(newPost);
      res.status(201).json(newPost);
      break;
      
    case 'PUT':
      const postIndex = posts.findIndex(p => p.id === id);
      if (postIndex === -1) {
        return res.status(404).json({ error: 'Post not found' });
      }
      posts[postIndex] = { ...posts[postIndex], ...req.body };
      res.status(200).json(posts[postIndex]);
      break;
      
    case 'DELETE':
      const deleteIndex = posts.findIndex(p => p.id === id);
      if (deleteIndex === -1) {
        return res.status(404).json({ error: 'Post not found' });
      }
      posts.splice(deleteIndex, 1);
      res.status(200).json({ message: 'Post deleted' });
      break;
      
    default:
      res.status(405).json({ message: 'Method not allowed' });
  }
}
```

## Using with Database

```jsx
// pages/api/users.js
import { connectDB } from '../../lib/db';

export default async function handler(req, res) {
  const db = await connectDB();
  
  if (req.method === 'GET') {
    const users = await db.collection('users').find().toArray();
    res.status(200).json(users);
  } else if (req.method === 'POST') {
    const user = await db.collection('users').insertOne(req.body);
    res.status(201).json(user);
  }
}
```

## TypeScript API Routes

```typescript
// pages/api/users.ts
import type { NextApiRequest, NextApiResponse } from 'next';

type Data = {
  name: string;
};

export default function handler(
  req: NextApiRequest,
  res: NextApiResponse<Data>
) {
  res.status(200).json({ name: 'John Doe' });
}
```

## Key Points

1. **File-based**: Files in `pages/api` become endpoints
2. **Serverless**: Each route is a serverless function
3. **Request/Response**: Use req and res objects
4. **HTTP Methods**: Handle different methods in same route
5. **Dynamic Routes**: Use `[param]` for dynamic segments

## Best Practices

1. **Validate input**: Always validate request data
2. **Error handling**: Use try-catch and proper status codes
3. **Security**: Validate authentication and authorization
4. **Type safety**: Use TypeScript for better type safety
5. **Database**: Use connection pooling for database connections

## Next Steps

- Learn about [Static Generation](./05-static-generation.md)
- Learn about [Middleware](./06-middleware.md)
- Learn about [Deployment](./07-deployment.md)

