# Data Fetching in Next.js

## Introduction

Next.js provides several methods for fetching data:
- **getServerSideProps**: Server-side rendering (SSR)
- **getStaticProps**: Static site generation (SSG)
- **getStaticPaths**: Dynamic static paths
- **Client-side fetching**: Using useEffect or SWR

## getServerSideProps (SSR)

Runs on every request. Good for:
- Data that changes frequently
- User-specific data
- Data that requires authentication

```jsx
// pages/user/[id].js
export default function User({ user }) {
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}

export async function getServerSideProps(context) {
  const { id } = context.params;
  const res = await fetch(`https://api.example.com/users/${id}`);
  const user = await res.json();
  
  return {
    props: {
      user
    }
  };
}
```

### Context Object

```jsx
export async function getServerSideProps(context) {
  // context.params - dynamic route parameters
  // context.query - query string
  // context.req - HTTP request object
  // context.res - HTTP response object
  // context.preview - preview mode
  // context.previewData - preview data
  
  const { params, query, req, res } = context;
  
  return { props: {} };
}
```

### Error Handling

```jsx
export async function getServerSideProps(context) {
  try {
    const res = await fetch('https://api.example.com/data');
    const data = await res.json();
    
    return {
      props: { data }
    };
  } catch (error) {
    return {
      notFound: true // Shows 404 page
      // OR
      // redirect: {
      //   destination: '/error',
      //   permanent: false
      // }
    };
  }
}
```

## getStaticProps (SSG)

Runs at build time. Good for:
- Blog posts
- Documentation
- Marketing pages
- Any data that doesn't change frequently

```jsx
// pages/blog/[slug].js
export default function BlogPost({ post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>
    </article>
  );
}

export async function getStaticProps({ params }) {
  const res = await fetch(`https://api.example.com/posts/${params.slug}`);
  const post = await res.json();
  
  return {
    props: {
      post
    },
    revalidate: 60 // Revalidate every 60 seconds (ISR)
  };
}
```

### Incremental Static Regeneration (ISR)

```jsx
export async function getStaticProps() {
  const data = await fetchData();
  
  return {
    props: { data },
    revalidate: 3600 // Revalidate every hour
  };
}
```

## getStaticPaths

Used with `getStaticProps` for dynamic routes. Defines which paths to pre-render.

```jsx
// pages/blog/[slug].js
export default function BlogPost({ post }) {
  return <h1>{post.title}</h1>;
}

export async function getStaticPaths() {
  const res = await fetch('https://api.example.com/posts');
  const posts = await res.json();
  
  const paths = posts.map(post => ({
    params: { slug: post.slug }
  }));
  
  return {
    paths,
    fallback: false // or 'blocking' or true
  };
}

export async function getStaticProps({ params }) {
  const res = await fetch(`https://api.example.com/posts/${params.slug}`);
  const post = await res.json();
  
  return {
    props: { post }
  };
}
```

### Fallback Options

```jsx
// fallback: false
// - Only paths returned from getStaticPaths are pre-rendered
// - 404 for any other path

// fallback: 'blocking'
// - Pre-render on-demand if path not found
// - User waits for page to be generated

// fallback: true
// - Show fallback version immediately
// - Generate page in background
export default function BlogPost({ post }) {
  const router = useRouter();
  
  if (router.isFallback) {
    return <div>Loading...</div>;
  }
  
  return <h1>{post.title}</h1>;
}
```

## Client-Side Fetching

For data that changes frequently or user-specific data:

```jsx
import { useState, useEffect } from 'react';

export default function ClientSideData() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    async function fetchData() {
      const res = await fetch('/api/data');
      const data = await res.json();
      setData(data);
      setLoading(false);
    }
    
    fetchData();
  }, []);
  
  if (loading) return <div>Loading...</div>;
  return <div>{data.name}</div>;
}
```

## Using SWR (Recommended)

SWR is a data fetching library that provides caching, revalidation, and more:

```jsx
import useSWR from 'swr';

const fetcher = (url) => fetch(url).then(res => res.json());

export default function Profile() {
  const { data, error } = useSWR('/api/user', fetcher);
  
  if (error) return <div>Failed to load</div>;
  if (!data) return <div>Loading...</div>;
  
  return <div>Hello {data.name}!</div>;
}
```

## Combining Methods

You can combine server-side and client-side fetching:

```jsx
// pages/posts.js
export default function Posts({ initialPosts }) {
  const { data: posts } = useSWR('/api/posts', fetcher, {
    initialData: initialPosts
  });
  
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}

export async function getStaticProps() {
  const posts = await fetchPosts();
  
  return {
    props: {
      initialPosts: posts
    }
  };
}
```

## Fetching in API Routes

```jsx
// pages/api/users.js
export default async function handler(req, res) {
  if (req.method === 'GET') {
    const users = await fetchUsers();
    res.status(200).json(users);
  } else {
    res.status(405).json({ message: 'Method not allowed' });
  }
}

// pages/users.js
export default function Users({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export async function getServerSideProps() {
  const res = await fetch('http://localhost:3000/api/users');
  const users = await res.json();
  
  return {
    props: { users }
  };
}
```

## Key Points

1. **getServerSideProps**: For data that changes on every request
2. **getStaticProps**: For data that can be pre-rendered
3. **getStaticPaths**: Define which dynamic paths to pre-render
4. **Client-side**: Use for user-specific or frequently changing data
5. **ISR**: Use `revalidate` for incremental static regeneration

## When to Use What

| Method | When to Use |
|--------|-------------|
| getServerSideProps | User-specific data, frequently changing data |
| getStaticProps | Blog posts, documentation, marketing pages |
| Client-side (useEffect) | User interactions, real-time data |
| SWR | Client-side with caching and revalidation |

## Next Steps

- Learn about [API Routes](./04-api-routes.md)
- Learn about [Static Generation](./05-static-generation.md)
- Learn about [Middleware](./06-middleware.md)

