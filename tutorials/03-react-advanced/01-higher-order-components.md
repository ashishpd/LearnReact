# Higher-Order Components (HOCs)

## Introduction

A Higher-Order Component (HOC) is a function that takes a component and returns a new component with additional functionality.

## Basic HOC

```jsx
function withLogging(WrappedComponent) {
  return function LoggedComponent(props) {
    console.log('Rendering:', WrappedComponent.name);
    return <WrappedComponent {...props} />;
  };
}

// Usage
const LoggedButton = withLogging(Button);
```

## Common Use Cases

### Authentication HOC

```jsx
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const [isAuthenticated, setIsAuthenticated] = useState(false);
    const [loading, setLoading] = useState(true);
    
    useEffect(() => {
      checkAuth().then(auth => {
        setIsAuthenticated(auth);
        setLoading(false);
      });
    }, []);
    
    if (loading) return <div>Loading...</div>;
    if (!isAuthenticated) return <div>Please log in</div>;
    
    return <WrappedComponent {...props} />;
  };
}

// Usage
const ProtectedPage = withAuth(MyPage);
```

### Data Fetching HOC

```jsx
function withData(WrappedComponent, fetchData) {
  return function DataComponent(props) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    
    useEffect(() => {
      fetchData(props).then(data => {
        setData(data);
        setLoading(false);
      });
    }, [props]);
    
    if (loading) return <div>Loading...</div>;
    
    return <WrappedComponent {...props} data={data} />;
  };
}

// Usage
const UserList = withData(List, () => fetch('/api/users').then(r => r.json()));
```

## Modern Alternative: Custom Hooks

HOCs are less common now. Custom hooks are preferred:

```jsx
// Instead of HOC, use custom hook
function useAuth() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  // ... auth logic
  return { isAuthenticated };
}

// Usage in component
function MyComponent() {
  const { isAuthenticated } = useAuth();
  if (!isAuthenticated) return <div>Please log in</div>;
  return <div>Content</div>;
}
```

## Key Points

1. **Reuse logic**: Share functionality between components
2. **Composition**: Compose components with additional features
3. **Modern approach**: Prefer custom hooks over HOCs
4. **Props forwarding**: Always forward props to wrapped component

