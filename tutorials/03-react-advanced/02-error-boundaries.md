# Error Boundaries

## Introduction

Error boundaries catch JavaScript errors anywhere in the child component tree and display a fallback UI.

## Creating an Error Boundary

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
    // Log to error reporting service
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>Something went wrong.</h2>
          <p>{this.state.error?.message}</p>
        </div>
      );
    }
    
    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <ErrorBoundary>
      <MyComponent />
    </ErrorBoundary>
  );
}
```

## Functional Component Error Boundary (React 18+)

```jsx
import { Component } from 'react';

function ErrorBoundary({ children, fallback }) {
  return (
    <ErrorBoundaryClass fallback={fallback}>
      {children}
    </ErrorBoundaryClass>
  );
}

class ErrorBoundaryClass extends Component {
  state = { hasError: false, error: null };
  
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error(error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return this.props.fallback || <div>Error occurred</div>;
    }
    return this.props.children;
  }
}
```

## What Error Boundaries Catch

✅ **Do catch:**
- Errors in render methods
- Errors in lifecycle methods
- Errors in constructors

❌ **Don't catch:**
- Errors in event handlers
- Errors in async code
- Errors in server-side rendering
- Errors in the error boundary itself

## Key Points

1. **Class components only**: Error boundaries must be class components
2. **Catch errors**: Display fallback UI when errors occur
3. **Log errors**: Use componentDidCatch to log errors
4. **Placement**: Wrap components that might error

