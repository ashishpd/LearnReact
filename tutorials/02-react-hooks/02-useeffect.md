# useEffect Hook - Complete Guide

## Introduction

`useEffect` lets you perform side effects in functional components. It's the replacement for `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` in class components.

## Basic Syntax

```jsx
useEffect(() => {
  // Side effect code
}, [dependencies]);
```

## Three Ways to Use useEffect

### 1. Run on Every Render

```jsx
function Component() {
  useEffect(() => {
    console.log('Rendered!');
  }); // No dependency array
  
  return <div>Component</div>;
}
```

### 2. Run Once on Mount

```jsx
function Component() {
  useEffect(() => {
    console.log('Mounted!');
  }, []); // Empty dependency array
  
  return <div>Component</div>;
}
```

### 3. Run When Dependencies Change

```jsx
function Component({ userId }) {
  useEffect(() => {
    console.log('UserId changed:', userId);
  }, [userId]); // Run when userId changes
  
  return <div>Component</div>;
}
```

## Common Use Cases

### Fetching Data

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    async function fetchUser() {
      setLoading(true);
      try {
        const response = await fetch(`/api/users/${userId}`);
        const data = await response.json();
        setUser(data);
      } catch (error) {
        console.error('Error:', error);
      } finally {
        setLoading(false);
      }
    }
    
    fetchUser();
  }, [userId]); // Fetch when userId changes
  
  if (loading) return <div>Loading...</div>;
  return <div>{user?.name}</div>;
}
```

### Setting Up Subscriptions

```jsx
function ChatRoom({ roomId }) {
  const [messages, setMessages] = useState([]);
  
  useEffect(() => {
    const subscription = subscribeToRoom(roomId, (message) => {
      setMessages(prev => [...prev, message]);
    });
    
    // Cleanup: unsubscribe on unmount or roomId change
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

### Timers and Intervals

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);
  
  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
    
    // Cleanup: clear interval on unmount
    return () => {
      clearInterval(interval);
    };
  }, []); // Set up once on mount
  
  return <div>Timer: {seconds}s</div>;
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
    
    // Cleanup: remove listener on unmount
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []); // Add listener once on mount
  
  return <div>Window: {size.width} x {size.height}</div>;
}
```

### Updating Document Title

```jsx
function PageTitle({ title }) {
  useEffect(() => {
    document.title = title;
    
    // Cleanup: reset title on unmount
    return () => {
      document.title = 'My App';
    };
  }, [title]); // Update when title changes
  
  return <h1>{title}</h1>;
}
```

## Cleanup Function

The cleanup function runs:
- Before the effect runs again (if dependencies changed)
- When the component unmounts

```jsx
function Component() {
  useEffect(() => {
    // Setup
    const subscription = subscribe();
    
    // Cleanup function
    return () => {
      subscription.unsubscribe();
    };
  }, []);
  
  return <div>Component</div>;
}
```

## Multiple useEffect Hooks

You can use multiple `useEffect` hooks to separate concerns:

```jsx
function UserDashboard({ userId }) {
  const [user, setUser] = useState(null);
  const [posts, setPosts] = useState([]);
  const [notifications, setNotifications] = useState([]);
  
  // Effect 1: Fetch user
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]);
  
  // Effect 2: Fetch posts
  useEffect(() => {
    if (user) {
      fetch(`/api/users/${user.id}/posts`)
        .then(res => res.json())
        .then(data => setPosts(data));
    }
  }, [user]);
  
  // Effect 3: Set up notifications
  useEffect(() => {
    const subscription = subscribeToNotifications(userId, (notification) => {
      setNotifications(prev => [...prev, notification]);
    });
    
    return () => subscription.unsubscribe();
  }, [userId]);
  
  return (
    <div>
      {/* Render user, posts, notifications */}
    </div>
  );
}
```

## Dependency Array Rules

### Include All Dependencies

```jsx
// ❌ BAD: Missing dependency
function BadComponent({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, []); // Missing userId!
  
  return <div>{user?.name}</div>;
}

// ✅ GOOD: Include all dependencies
function GoodComponent({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]); // userId included
  
  return <div>{user?.name}</div>;
}
```

### Functions in Dependencies

```jsx
// ❌ BAD: Function recreated on every render
function BadComponent({ userId }) {
  const fetchUser = () => {
    // fetch logic
  };
  
  useEffect(() => {
    fetchUser();
  }, []); // Missing fetchUser, but it changes every render!
  
  return <div>...</div>;
}

// ✅ GOOD: Use useCallback or move function inside effect
function GoodComponent({ userId }) {
  useEffect(() => {
    const fetchUser = async () => {
      // fetch logic
    };
    fetchUser();
  }, [userId]); // Function is inside effect
  
  return <div>...</div>;
}

// OR use useCallback
function GoodComponent2({ userId }) {
  const fetchUser = useCallback(async () => {
    // fetch logic
  }, [userId]);
  
  useEffect(() => {
    fetchUser();
  }, [fetchUser]);
  
  return <div>...</div>;
}
```

## Conditional Effects

```jsx
function ConditionalEffect({ shouldFetch, userId }) {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    if (shouldFetch && userId) {
      fetch(`/api/users/${userId}`)
        .then(res => res.json())
        .then(data => setData(data));
    }
  }, [shouldFetch, userId]);
  
  return <div>{data?.name}</div>;
}
```

## Async Functions in useEffect

```jsx
// ❌ BAD: Can't make useEffect callback async directly
useEffect(async () => {
  const data = await fetch('/api/data');
}, []);

// ✅ GOOD: Define async function inside
useEffect(() => {
  async function fetchData() {
    const response = await fetch('/api/data');
    const data = await response.json();
    setData(data);
  }
  
  fetchData();
}, []);

// ✅ ALSO GOOD: IIFE (Immediately Invoked Function Expression)
useEffect(() => {
  (async () => {
    const response = await fetch('/api/data');
    const data = await response.json();
    setData(data);
  })();
}, []);
```

## Performance Optimization

### Skip Effect on Initial Render

```jsx
function Component({ value }) {
  const isFirstRender = useRef(true);
  
  useEffect(() => {
    if (isFirstRender.current) {
      isFirstRender.current = false;
      return; // Skip on first render
    }
    
    // Effect logic for subsequent renders
    console.log('Value changed:', value);
  }, [value]);
  
  return <div>{value}</div>;
}
```

### Debouncing

```jsx
function SearchInput() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  
  useEffect(() => {
    const timer = setTimeout(() => {
      if (query) {
        search(query).then(setResults);
      }
    }, 500); // Wait 500ms after user stops typing
    
    return () => clearTimeout(timer);
  }, [query]);
  
  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>
        {results.map(result => <li key={result.id}>{result.name}</li>)}
      </ul>
    </div>
  );
}
```

## Key Points

1. **Dependency array controls when effect runs**
2. **Empty array = run once on mount**
3. **No array = run on every render**
4. **Include all dependencies** used in effect
5. **Return cleanup function** for subscriptions, timers, etc.
6. **Don't make useEffect callback async** - define async function inside

## Common Mistakes

```jsx
// ❌ Missing dependencies
useEffect(() => {
  fetchData(userId);
}, []); // Missing userId

// ❌ Infinite loop
useEffect(() => {
  setCount(count + 1);
}, [count]); // count changes, effect runs, count changes again...

// ❌ Async callback
useEffect(async () => {
  await fetchData();
}, []);

// ✅ Correct patterns
useEffect(() => {
  fetchData(userId);
}, [userId]);

useEffect(() => {
  setCount(prev => prev + 1);
}, []); // Use functional update

useEffect(() => {
  async function fetchData() {
    await fetchData();
  }
  fetchData();
}, []);
```

## Next Steps

- Learn about [useState](./02-usestate.md)
- Learn about [useContext](./03-usecontext.md)
- Learn about [useRef](./04-useref.md)
- Learn about [Custom Hooks](./05-custom-hooks.md)

