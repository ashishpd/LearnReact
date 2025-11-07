# Conditional Rendering in React

## Introduction

Conditional rendering allows you to display different UI based on conditions. React supports several ways to conditionally render elements.

## Method 1: if/else Statement

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  } else {
    return <h1>Please log in.</h1>;
  }
}
```

## Method 2: Ternary Operator

The ternary operator is great for inline conditional rendering:

```jsx
function Greeting({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? (
        <h1>Welcome back!</h1>
      ) : (
        <h1>Please log in.</h1>
      )}
    </div>
  );
}
```

## Method 3: Logical AND (&&)

Use `&&` when you want to render something or nothing:

```jsx
function Notification({ message }) {
  return (
    <div>
      {message && <div className="notification">{message}</div>}
    </div>
  );
}

// Usage
<Notification message="New message!" />  // Shows notification
<Notification message="" />              // Shows nothing
```

## Method 4: Early Return

Return early to avoid nested conditions:

```jsx
function UserProfile({ user }) {
  if (!user) {
    return <div>Loading...</div>;
  }
  
  if (user.error) {
    return <div>Error: {user.error}</div>;
  }
  
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

## Multiple Conditions

### Nested Ternary (Use with Caution)

```jsx
function Status({ status }) {
  return (
    <div>
      {status === 'loading' ? (
        <div>Loading...</div>
      ) : status === 'error' ? (
        <div>Error occurred</div>
      ) : (
        <div>Success!</div>
      )}
    </div>
  );
}
```

### Switch Statement

```jsx
function Status({ status }) {
  const renderStatus = () => {
    switch (status) {
      case 'loading':
        return <div>Loading...</div>;
      case 'error':
        return <div>Error occurred</div>;
      case 'success':
        return <div>Success!</div>;
      default:
        return <div>Unknown status</div>;
    }
  };
  
  return <div>{renderStatus()}</div>;
}
```

### Object Mapping

```jsx
function Status({ status }) {
  const statusComponents = {
    loading: <div>Loading...</div>,
    error: <div>Error occurred</div>,
    success: <div>Success!</div>
  };
  
  return <div>{statusComponents[status] || <div>Unknown</div>}</div>;
}
```

## Conditional Rendering with State

```jsx
function Toggle() {
  const [isVisible, setIsVisible] = useState(true);
  
  return (
    <div>
      <button onClick={() => setIsVisible(!isVisible)}>
        Toggle
      </button>
      {isVisible && <p>This text can be toggled!</p>}
    </div>
  );
}
```

## Conditional Classes

```jsx
function Button({ isActive }) {
  return (
    <button className={isActive ? 'active' : 'inactive'}>
      Click Me
    </button>
  );
}

// With multiple classes
function Button({ isActive, isDisabled }) {
  const classes = [
    'btn',
    isActive && 'active',
    isDisabled && 'disabled'
  ].filter(Boolean).join(' ');
  
  return <button className={classes}>Click Me</button>;
}

// Using a library like clsx
import clsx from 'clsx';

function Button({ isActive, isDisabled }) {
  return (
    <button className={clsx('btn', {
      active: isActive,
      disabled: isDisabled
    })}>
      Click Me
    </button>
  );
}
```

## Conditional Rendering in Lists

```jsx
function TodoList({ todos }) {
  return (
    <div>
      {todos.length === 0 ? (
        <p>No todos yet. Add one!</p>
      ) : (
        <ul>
          {todos.map(todo => (
            <li key={todo.id}>{todo.text}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

## Preventing Rendering

Return `null` to prevent rendering:

```jsx
function Warning({ show, message }) {
  if (!show) {
    return null; // Don't render anything
  }
  
  return <div className="warning">{message}</div>;
}
```

## Complex Conditional Logic

```jsx
function UserDashboard({ user, isLoading, error }) {
  // Early returns for edge cases
  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!user) return <div>Please log in</div>;
  
  // Main content
  return (
    <div>
      <h1>Welcome, {user.name}!</h1>
      {user.isAdmin && <AdminPanel />}
      {user.hasNotifications && <Notifications />}
      {user.todos.length > 0 ? (
        <TodoList todos={user.todos} />
      ) : (
        <EmptyState />
      )}
    </div>
  );
}
```

## Performance Considerations

### Avoid Unnecessary Re-renders

```jsx
// ❌ BAD: Creates new function on every render
function Component({ items }) {
  return (
    <div>
      {items.length > 0 && items.map(item => (
        <Item key={item.id} onClick={() => handleClick(item.id)} />
      ))}
    </div>
  );
}

// ✅ GOOD: Memoize callbacks
function Component({ items }) {
  const handleItemClick = useCallback((id) => {
    // handle click
  }, []);
  
  return (
    <div>
      {items.length > 0 && items.map(item => (
        <Item key={item.id} onClick={() => handleItemClick(item.id)} />
      ))}
    </div>
  );
}
```

## Common Patterns

### Loading States

```jsx
function DataDisplay({ data, isLoading }) {
  if (isLoading) {
    return <Spinner />;
  }
  
  return <div>{data}</div>;
}
```

### Error States

```jsx
function DataDisplay({ data, error }) {
  if (error) {
    return <ErrorMessage error={error} />;
  }
  
  return <div>{data}</div>;
}
```

### Empty States

```jsx
function List({ items }) {
  if (items.length === 0) {
    return <EmptyState message="No items found" />;
  }
  
  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
}
```

## Key Points

1. **Choose the right method**: Use `if/else` for complex logic, ternary for simple cases, `&&` for optional rendering
2. **Early returns**: Use early returns to reduce nesting
3. **Null rendering**: Return `null` to prevent rendering
4. **Performance**: Be mindful of creating new functions/objects in render
5. **Readability**: Prefer clear, readable code over clever tricks

## Next Steps

- Learn about [Lists and Keys](./06-lists-and-keys.md)
- Learn about [Forms](./07-forms.md)
- Learn about [Component Lifecycle](./08-component-lifecycle.md)

