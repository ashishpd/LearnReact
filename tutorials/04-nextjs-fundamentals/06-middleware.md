# Middleware in Next.js

## Introduction

Middleware runs before a request is completed. It can modify the request/response, redirect, rewrite URLs, and more.

## Creating Middleware

```jsx
// middleware.js (in root directory)
import { NextResponse } from 'next/server';

export function middleware(request) {
  return NextResponse.next();
}

// Specify which paths to run middleware on
export const config = {
  matcher: '/about/:path*'
};
```

## Basic Examples

### Redirect

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  if (request.nextUrl.pathname === '/old-page') {
    return NextResponse.redirect(new URL('/new-page', request.url));
  }
}
```

### Rewrite

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  if (request.nextUrl.pathname === '/blog') {
    return NextResponse.rewrite(new URL('/blog-list', request.url));
  }
}
```

### Add Headers

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  const response = NextResponse.next();
  response.headers.set('x-custom-header', 'custom-value');
  return response;
}
```

## Authentication

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  const token = request.cookies.get('token');
  
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: '/dashboard/:path*'
};
```

## A/B Testing

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  const variant = Math.random() > 0.5 ? 'a' : 'b';
  const response = NextResponse.next();
  response.cookies.set('ab-variant', variant);
  return response;
}
```

## Geolocation

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  const country = request.geo?.country || 'US';
  
  if (country === 'GB') {
    return NextResponse.redirect(new URL('/uk', request.url));
  }
  
  return NextResponse.next();
}
```

## Matcher Configuration

### Single Path

```jsx
export const config = {
  matcher: '/about'
};
```

### Multiple Paths

```jsx
export const config = {
  matcher: ['/about', '/dashboard/:path*']
};
```

### Exclude Paths

```jsx
export const config = {
  matcher: [
    '/((?!api|_next/static|_next/image|favicon.ico).*)'
  ]
};
```

## Reading Request

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  // URL
  const url = request.nextUrl;
  
  // Headers
  const userAgent = request.headers.get('user-agent');
  
  // Cookies
  const token = request.cookies.get('token');
  
  // Query parameters
  const search = url.searchParams.get('q');
  
  return NextResponse.next();
}
```

## Setting Response

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  const response = NextResponse.next();
  
  // Set headers
  response.headers.set('x-custom-header', 'value');
  
  // Set cookies
  response.cookies.set('theme', 'dark');
  
  // Delete cookies
  response.cookies.delete('old-cookie');
  
  return response;
}
```

## Complete Example: Protected Routes

```jsx
import { NextResponse } from 'next/server';

export function middleware(request) {
  const token = request.cookies.get('auth-token');
  const isAuthPage = request.nextUrl.pathname.startsWith('/login');
  
  // Redirect to login if not authenticated
  if (!token && !isAuthPage && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  
  // Redirect to dashboard if already authenticated
  if (token && isAuthPage) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/login']
};
```

## Key Points

1. **Runs before request**: Middleware executes before page rendering
2. **Edge runtime**: Runs on Edge runtime for better performance
3. **Matcher**: Configure which paths to run middleware on
4. **Request/Response**: Can read request and modify response
5. **Use cases**: Auth, redirects, A/B testing, geolocation

## Next Steps

- Learn about [Deployment](./07-deployment.md)
- Learn about [App Router](./05-nextjs-advanced/01-app-router.md)
- Learn about [Image Optimization](./05-nextjs-advanced/02-image-optimization.md)

