# Component Lifecycle in React

## Introduction

In React, components go through a lifecycle of mounting, updating, and unmounting. Understanding this lifecycle helps you know when to perform certain operations.

## Lifecycle Phases

### 1. Mounting
Component is being created and inserted into the DOM.

### 2. Updating
Component is being re-rendered due to changes in props or state.

### 3. Unmounting
Component is being removed from the DOM.

## Functional Components with Hooks

Modern React uses hooks to handle lifecycle events. The main hook for lifecycle is `useEffect`.

### useEffect Hook

```jsx
import { useEffect, useState } from 'react';

function MyComponent() {
  const [count, setCount] = useState(0);
  
  // Runs after every render
  useEffect(() => {
    console.log('Component rendered');
  });
  
  // Runs only on mount
  useEffect(() => {
    console.log('Component mounted');
  }, []); // Empty dependency array
  
  // Runs when count changes
  useEffect(() => {
    console.log('Count changed:', count);
  }, [count]); // Dependency array with count
  
  return <div>Count: {count}</div>;
}
```

## Common Lifecycle Patterns

### Component Did Mount (on mount)

```jsx
function DataFetcher() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    // This runs once when component mounts
    fetch('/api/data')
      .then(res => res.json())
      .then(data => setData(data));
  }, []); // Empty array = run once on mount
  
  return <div>{data ? data.name : 'Loading...'}</div>;
}
```

### Component Did Update (on update)

```jsx
function Counter({ initialCount }) {
  const [count, setCount] = useState(initialCount);
  
  useEffect(() => {
    // This runs whenever count changes
    console.log('Count updated to:', count);
    document.title = `Count: ${count}`;
  }, [count]); // Run when count changes
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### Component Will Unmount (cleanup)

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);
  
  useEffect(() => {
    // Set up interval
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
    
    // Cleanup function runs on unmount
    return () => {
      clearInterval(interval);
    };
  }, []); // Empty array = set up once, clean up on unmount
  
  return <div>Timer: {seconds}s</div>;
}
```

### Multiple Effects

```jsx
function ComplexComponent({ userId }) {
  const [user, setUser] = useState(null);
  const [posts, setPosts] = useState([]);
  
  // Effect 1: Fetch user on mount or when userId changes
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]);
  
  // Effect 2: Fetch posts when user is loaded
  useEffect(() => {
    if (user) {
      fetch(`/api/users/${user.id}/posts`)
        .then(res => res.json())
        .then(data => setPosts(data));
    }
  }, [user]);
  
  // Effect 3: Update document title
  useEffect(() => {
    if (user) {
      document.title = `Profile: ${user.name}`;
    }
    return () => {
      document.title = 'My App'; // Cleanup
    };
  }, [user]);
  
  return (
    <div>
      {user && <h1>{user.name}</h1>}
      <ul>
        {posts.map(post => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

## Cleanup in useEffect

Cleanup functions are important for:
- Cancelling API requests
- Clearing timers/intervals
- Removing event listeners
- Cleaning up subscriptions

```jsx
function ChatRoom({ roomId }) {
  const [messages, setMessages] = useState([]);
  
  useEffect(() => {
    // Set up subscription
    const subscription = subscribeToRoom(roomId, (message) => {
      setMessages(prev => [...prev, message]);
    });
    
    // Cleanup: unsubscribe when component unmounts or roomId changes
    return () => {
      subscription.unsubscribe();
    };
  }, [roomId]);
  
  return (
    <div>
      {messages.map(msg => <div key={msg.id}>{msg.text}</div>)}
    </div>
  );
}
```

## Conditional Effects

```jsx
function ConditionalEffect({ shouldFetch }) {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    // Only fetch if shouldFetch is true
    if (shouldFetch) {
      fetch('/api/data')
        .then(res => res.json())
        .then(data => setData(data));
    }
  }, [shouldFetch]);
  
  return <div>{data ? data.name : 'No data'}</div>;
}
```

## Effect Dependencies

### Missing Dependencies

```jsx
// ❌ BAD: Missing dependency
function BadExample({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, []); // Missing userId in dependencies!
  
  return <div>{user?.name}</div>;
}

// ✅ GOOD: Include all dependencies
function GoodExample({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]); // userId included
  
  return <div>{user?.name}</div>;
}
```

### Unnecessary Re-renders

```jsx
// ❌ BAD: Effect runs on every render
function BadExample() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  useEffect(() => {
    console.log('Count:', count);
  }); // No dependency array = runs every render
  
  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
    </div>
  );
}

// ✅ GOOD: Effect only runs when count changes
function GoodExample() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  useEffect(() => {
    console.log('Count:', count);
  }, [count]); // Only runs when count changes
  
  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
    </div>
  );
}
```

## useLayoutEffect

For effects that need to run synchronously before browser paint:

```jsx
import { useLayoutEffect, useState } from 'react';

function MeasureComponent() {
  const [width, setWidth] = useState(0);
  const divRef = useRef();
  
  useLayoutEffect(() => {
    // Runs synchronously before browser paints
    setWidth(divRef.current.offsetWidth);
  });
  
  return <div ref={divRef}>Width: {width}px</div>;
}
```

## Lifecycle Summary

| Lifecycle Event | Hook Equivalent |
|----------------|----------------|
| componentDidMount | `useEffect(() => {}, [])` |
| componentDidUpdate | `useEffect(() => {}, [deps])` |
| componentWillUnmount | `useEffect(() => { return () => {} }, [])` |
| componentDidMount + componentDidUpdate | `useEffect(() => {})` |

## Key Points

1. **useEffect for side effects**: Use for API calls, subscriptions, timers, etc.
2. **Dependency array**: Controls when effect runs
3. **Cleanup functions**: Return cleanup function from useEffect
4. **Empty array**: Effect runs once on mount
5. **No array**: Effect runs on every render (usually not what you want)
6. **Include dependencies**: Include all values from component scope used in effect

## Common Patterns

### Fetching Data

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    setLoading(true);
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err);
        setLoading(false);
      });
  }, [userId]);
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  return <div>{user?.name}</div>;
}
```

### Event Listeners

```jsx
function WindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });
  
  useEffect(() => {
    const handleResize = () => {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight
      });
    };
    
    window.addEventListener('resize', handleResize);
    
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []); // Empty array = add listener once, remove on unmount
  
  return <div>Window: {size.width} x {size.height}</div>;
}
```

## Next Steps

- Learn about [Hooks](./02-react-hooks/01-introduction-to-hooks.md)
- Learn about [useEffect in Detail](./02-react-hooks/02-useeffect.md)
- Learn about [Custom Hooks](./02-react-hooks/05-custom-hooks.md)

