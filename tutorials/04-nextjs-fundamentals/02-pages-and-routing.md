# Pages and Routing in Next.js

## File-Based Routing

Next.js uses the file system as the router. Files in the `pages` directory automatically become routes.

## Basic Routing

### Index Route

```jsx
// pages/index.js
export default function Home() {
  return <h1>Home Page</h1>;
}
// This creates the route: /
```

### Named Routes

```jsx
// pages/about.js
export default function About() {
  return <h1>About Page</h1>;
}
// This creates the route: /about
```

### Nested Routes

```jsx
// pages/blog/index.js
export default function Blog() {
  return <h1>Blog Page</h1>;
}
// This creates the route: /blog

// pages/blog/first-post.js
export default function FirstPost() {
  return <h1>First Post</h1>;
}
// This creates the route: /blog/first-post
```

## Dynamic Routes

### Single Dynamic Segment

```jsx
// pages/blog/[slug].js
import { useRouter } from 'next/router';

export default function BlogPost() {
  const router = useRouter();
  const { slug } = router.query;
  
  return <h1>Post: {slug}</h1>;
}
// Matches: /blog/hello-world, /blog/my-post, etc.
```

### Multiple Dynamic Segments

```jsx
// pages/shop/[...params].js
import { useRouter } from 'next/router';

export default function Shop() {
  const router = useRouter();
  const { params } = router.query;
  
  return <h1>Shop: {params?.join('/')}</h1>;
}
// Matches: /shop/a, /shop/a/b, /shop/a/b/c, etc.
```

### Catch-All Routes

```jsx
// pages/docs/[...slug].js
import { useRouter } from 'next/router';

export default function Docs() {
  const router = useRouter();
  const { slug } = router.query;
  
  return <h1>Docs: {slug?.join('/')}</h1>;
}
// Matches: /docs, /docs/getting-started, /docs/getting-started/installation, etc.
```

### Optional Catch-All Routes

```jsx
// pages/blog/[[...slug]].js
import { useRouter } from 'next/router';

export default function Blog() {
  const router = useRouter();
  const { slug } = router.query;
  
  if (!slug) {
    return <h1>Blog Home</h1>;
  }
  
  return <h1>Blog: {slug.join('/')}</h1>;
}
// Matches: /blog, /blog/post-1, /blog/category/post-1, etc.
```

## Navigation

### Link Component

```jsx
import Link from 'next/link';

export default function Navigation() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/blog/hello-world">Blog Post</Link>
    </nav>
  );
}
```

### Programmatic Navigation

```jsx
import { useRouter } from 'next/router';

export default function MyComponent() {
  const router = useRouter();
  
  const handleClick = () => {
    router.push('/about');
  };
  
  return <button onClick={handleClick}>Go to About</button>;
}
```

### Router Methods

```jsx
import { useRouter } from 'next/router';

function MyComponent() {
  const router = useRouter();
  
  // Navigate to a route
  router.push('/about');
  
  // Navigate and replace history
  router.replace('/about');
  
  // Navigate back
  router.back();
  
  // Reload current page
  router.reload();
  
  // Prefetch a route
  router.prefetch('/about');
  
  return <div>...</div>;
}
```

## Shallow Routing

Update URL without running data fetching methods:

```jsx
import { useRouter } from 'next/router';

function MyComponent() {
  const router = useRouter();
  
  const updateQuery = () => {
    router.push('/about?counter=10', undefined, { shallow: true });
  };
  
  return <button onClick={updateQuery}>Update</button>;
}
```

## Custom 404 Page

```jsx
// pages/404.js
export default function Custom404() {
  return <h1>404 - Page Not Found</h1>;
}
```

## Custom Error Page

```jsx
// pages/_error.js
function Error({ statusCode }) {
  return (
    <p>
      {statusCode
        ? `An error ${statusCode} occurred on server`
        : 'An error occurred on client'}
    </p>
  );
}

Error.getInitialProps = ({ res, err }) => {
  const statusCode = res ? res.statusCode : err ? err.statusCode : 404;
  return { statusCode };
};

export default Error;
```

## Layouts

### Using a Layout Component

```jsx
// components/Layout.js
import Link from 'next/link';

export default function Layout({ children }) {
  return (
    <div>
      <nav>
        <Link href="/">Home</Link>
        <Link href="/about">About</Link>
      </nav>
      <main>{children}</main>
      <footer>Footer</footer>
    </div>
  );
}

// pages/index.js
import Layout from '../components/Layout';

export default function Home() {
  return (
    <Layout>
      <h1>Home Page</h1>
    </Layout>
  );
}
```

### Using _app.js for Global Layout

```jsx
// pages/_app.js
import Layout from '../components/Layout';

export default function MyApp({ Component, pageProps }) {
  return (
    <Layout>
      <Component {...pageProps} />
    </Layout>
  );
}
```

## Query Parameters

```jsx
import { useRouter } from 'next/router';

export default function Search() {
  const router = useRouter();
  const { query, sort } = router.query;
  
  return (
    <div>
      <p>Search: {query}</p>
      <p>Sort: {sort}</p>
    </div>
  );
}
// URL: /search?query=react&sort=date
```

## Key Points

1. **File-based routing**: Files in `pages/` become routes
2. **Dynamic routes**: Use `[param]` for dynamic segments
3. **Link component**: Use for client-side navigation
4. **useRouter**: Access router information and methods
5. **Layouts**: Use components or `_app.js` for shared layouts

## Next Steps

- Learn about [Data Fetching](./03-data-fetching.md)
- Learn about [API Routes](./04-api-routes.md)
- Learn about [Static Generation](./05-static-generation.md)

