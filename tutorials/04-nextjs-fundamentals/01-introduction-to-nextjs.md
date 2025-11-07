# Introduction to Next.js

## What is Next.js?

Next.js is a React framework that provides:
- **Server-side rendering (SSR)**
- **Static site generation (SSG)**
- **API routes**
- **File-based routing**
- **Built-in optimizations** (images, fonts, etc.)
- **Zero configuration** (but configurable)

## Why Next.js?

### Benefits

1. **Performance**: Automatic code splitting, image optimization
2. **SEO**: Server-side rendering improves search engine visibility
3. **Developer Experience**: Great tooling and conventions
4. **Production Ready**: Built-in optimizations for production
5. **Full-Stack**: Can build API routes alongside frontend

## Creating a Next.js App

```bash
# Using create-next-app
npx create-next-app@latest my-app

# Or with TypeScript
npx create-next-app@latest my-app --typescript
```

## Project Structure

```
my-app/
├── pages/          # File-based routing (Pages Router)
│   ├── index.js    # Home page (/)
│   ├── about.js    # About page (/about)
│   └── api/        # API routes
├── public/         # Static files
├── styles/         # CSS files
└── package.json
```

## Pages Router vs App Router

### Pages Router (Traditional)

- Uses `pages/` directory
- File-based routing
- `getServerSideProps`, `getStaticProps`

### App Router (Next.js 13+)

- Uses `app/` directory
- React Server Components
- Better data fetching patterns

We'll cover both, starting with Pages Router.

## Your First Next.js Page

```jsx
// pages/index.js
export default function Home() {
  return (
    <div>
      <h1>Welcome to Next.js!</h1>
      <p>This is the home page.</p>
    </div>
  );
}
```

## File-Based Routing

Next.js automatically creates routes based on files in the `pages` directory:

```
pages/
├── index.js          → /
├── about.js          → /about
├── blog/
│   ├── index.js      → /blog
│   └── [slug].js      → /blog/:slug
└── contact.js         → /contact
```

## Navigation with Link

```jsx
import Link from 'next/link';

export default function Navigation() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/blog">Blog</Link>
    </nav>
  );
}
```

## Image Optimization

```jsx
import Image from 'next/image';

export default function MyComponent() {
  return (
    <Image
      src="/images/photo.jpg"
      alt="Description"
      width={500}
      height={300}
    />
  );
}
```

## Head Component

```jsx
import Head from 'next/head';

export default function MyPage() {
  return (
    <>
      <Head>
        <title>My Page Title</title>
        <meta name="description" content="Page description" />
      </Head>
      <h1>My Page</h1>
    </>
  );
}
```

## Key Features

### 1. Server-Side Rendering (SSR)
Pages are rendered on the server for each request.

### 2. Static Site Generation (SSG)
Pages are pre-rendered at build time.

### 3. Incremental Static Regeneration (ISR)
Update static pages after build without rebuilding.

### 4. API Routes
Build API endpoints alongside your frontend.

### 5. Automatic Code Splitting
Each page only loads what it needs.

## Next Steps

- Learn about [Pages and Routing](./02-pages-and-routing.md)
- Learn about [Data Fetching](./03-data-fetching.md)
- Learn about [API Routes](./04-api-routes.md)

