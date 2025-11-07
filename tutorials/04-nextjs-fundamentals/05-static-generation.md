# Static Site Generation (SSG) in Next.js

## Introduction

Static Site Generation (SSG) pre-renders pages at build time. This results in:
- **Fast page loads**: Pages are already HTML
- **Better SEO**: Search engines can crawl static HTML
- **CDN friendly**: Can be served from CDN
- **Reduced server load**: No server processing needed

## getStaticProps

Pre-render a page at build time:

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
  const post = await getPostBySlug(params.slug);
  
  return {
    props: {
      post
    }
  };
}
```

## getStaticPaths

For dynamic routes, define which paths to pre-render:

```jsx
// pages/blog/[slug].js
export default function BlogPost({ post }) {
  return <h1>{post.title}</h1>;
}

export async function getStaticPaths() {
  const posts = await getAllPosts();
  
  const paths = posts.map(post => ({
    params: { slug: post.slug }
  }));
  
  return {
    paths,
    fallback: false // or 'blocking' or true
  };
}

export async function getStaticProps({ params }) {
  const post = await getPostBySlug(params.slug);
  
  return {
    props: { post }
  };
}
```

## Fallback Options

### fallback: false

```jsx
export async function getStaticPaths() {
  return {
    paths: [
      { params: { slug: 'post-1' } },
      { params: { slug: 'post-2' } }
    ],
    fallback: false
  };
}
```

- Only pre-rendered paths are available
- 404 for any other path
- Good for: Small number of known paths

### fallback: 'blocking'

```jsx
export async function getStaticPaths() {
  return {
    paths: [
      { params: { slug: 'post-1' } }
    ],
    fallback: 'blocking'
  };
}
```

- Pre-render on-demand if path not found
- User waits for page generation
- Good for: Large number of paths

### fallback: true

```jsx
export default function BlogPost({ post }) {
  const router = useRouter();
  
  if (router.isFallback) {
    return <div>Loading...</div>;
  }
  
  return <h1>{post.title}</h1>;
}

export async function getStaticPaths() {
  return {
    paths: [
      { params: { slug: 'post-1' } }
    ],
    fallback: true
  };
}
```

- Show fallback immediately
- Generate page in background
- Good for: Very large number of paths

## Incremental Static Regeneration (ISR)

Update static pages after build without rebuilding:

```jsx
export async function getStaticProps() {
  const data = await fetchData();
  
  return {
    props: { data },
    revalidate: 60 // Revalidate every 60 seconds
  };
}
```

### How ISR Works

1. Page is generated at build time
2. After `revalidate` seconds, next request triggers regeneration
3. While regenerating, old page is served
4. New page replaces old page

### On-Demand Revalidation

```jsx
// pages/api/revalidate.js
export default async function handler(req, res) {
  // Check secret token
  if (req.query.secret !== process.env.REVALIDATE_SECRET) {
    return res.status(401).json({ message: 'Invalid token' });
  }
  
  try {
    await res.revalidate('/blog/post-1');
    return res.json({ revalidated: true });
  } catch (err) {
    return res.status(500).send('Error revalidating');
  }
}
```

## Static Generation Examples

### Blog Post

```jsx
// pages/blog/[slug].js
export default function BlogPost({ post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.date}</p>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  );
}

export async function getStaticPaths() {
  const posts = await getAllPostSlugs();
  
  return {
    paths: posts.map(slug => ({ params: { slug } })),
    fallback: false
  };
}

export async function getStaticProps({ params }) {
  const post = await getPostBySlug(params.slug);
  
  return {
    props: { post }
  };
}
```

### Product Page

```jsx
// pages/products/[id].js
export default function Product({ product }) {
  return (
    <div>
      <h1>{product.name}</h1>
      <p>${product.price}</p>
      <p>{product.description}</p>
    </div>
  );
}

export async function getStaticPaths() {
  const products = await getAllProducts();
  
  return {
    paths: products.map(product => ({
      params: { id: product.id.toString() }
    })),
    fallback: 'blocking'
  };
}

export async function getStaticProps({ params }) {
  const product = await getProductById(params.id);
  
  if (!product) {
    return {
      notFound: true
    };
  }
  
  return {
    props: { product },
    revalidate: 3600 // Revalidate every hour
  };
}
```

## Error Handling

```jsx
export async function getStaticProps({ params }) {
  try {
    const post = await getPostBySlug(params.slug);
    
    if (!post) {
      return {
        notFound: true
      };
    }
    
    return {
      props: { post }
    };
  } catch (error) {
    return {
      notFound: true
    };
  }
}
```

## Redirects

```jsx
export async function getStaticProps() {
  return {
    redirect: {
      destination: '/new-page',
      permanent: false // 307 redirect, or true for 308
    }
  };
}
```

## When to Use SSG

### ✅ Good For

- Blog posts
- Documentation
- Marketing pages
- Product pages (if updated infrequently)
- Any content that doesn't change often

### ❌ Not Good For

- User-specific content
- Real-time data
- Frequently changing data
- Data that requires authentication

## SSG vs SSR

| SSG | SSR |
|-----|-----|
| Pre-rendered at build time | Rendered on each request |
| Fast page loads | Slower (server processing) |
| No server needed | Requires server |
| Good for static content | Good for dynamic content |
| Better for SEO | Good for SEO |

## Key Points

1. **getStaticProps**: Pre-render page at build time
2. **getStaticPaths**: Define which dynamic paths to pre-render
3. **ISR**: Update pages after build with `revalidate`
4. **Fallback**: Control behavior for non-pre-rendered paths
5. **Performance**: SSG provides best performance for static content

## Next Steps

- Learn about [Middleware](./06-middleware.md)
- Learn about [Deployment](./07-deployment.md)
- Learn about [App Router](./05-nextjs-advanced/01-app-router.md)

