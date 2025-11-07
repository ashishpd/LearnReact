# useContext Hook

## Introduction

`useContext` allows you to access React Context values in functional components. It's used to share data across the component tree without prop drilling.

## What is Context?

Context provides a way to pass data through the component tree without having to pass props down manually at every level.

## Creating Context

```jsx
import { createContext } from 'react';

const ThemeContext = createContext('light'); // Default value
```

## Providing Context

```jsx
function App() {
  const theme = 'dark';
  
  return (
    <ThemeContext.Provider value={theme}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}
```

## Consuming Context with useContext

```jsx
import { useContext } from 'react';

function ThemedButton() {
  const theme = useContext(ThemeContext);
  
  return (
    <button className={theme}>
      Current theme: {theme}
    </button>
  );
}
```

## Complete Example

```jsx
import { createContext, useContext, useState } from 'react';

// Create context
const ThemeContext = createContext();

// Provider component
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };
  
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Consumer component
function ThemedButton() {
  const { theme, toggleTheme } = useContext(ThemeContext);
  
  return (
    <button onClick={toggleTheme} className={theme}>
      Current theme: {theme}
    </button>
  );
}

// App
function App() {
  return (
    <ThemeProvider>
      <ThemedButton />
    </ThemeProvider>
  );
}
```

## Multiple Contexts

```jsx
const ThemeContext = createContext();
const UserContext = createContext();

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <UserContext.Provider value={{ name: 'John' }}>
        <Component />
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}

function Component() {
  const theme = useContext(ThemeContext);
  const user = useContext(UserContext);
  
  return (
    <div className={theme}>
      <p>Hello, {user.name}!</p>
    </div>
  );
}
```

## Custom Hook for Context

```jsx
const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };
  
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Custom hook
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

// Usage
function ThemedButton() {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <button onClick={toggleTheme} className={theme}>
      Toggle Theme
    </button>
  );
}
```

## Context with Default Value

```jsx
const ThemeContext = createContext('light');

function Component() {
  const theme = useContext(ThemeContext);
  // theme will be 'light' if no Provider above
  return <div className={theme}>Content</div>;
}
```

## Updating Context Value

```jsx
const CountContext = createContext();

function CountProvider({ children }) {
  const [count, setCount] = useState(0);
  
  const increment = () => setCount(prev => prev + 1);
  const decrement = () => setCount(prev => prev - 1);
  
  return (
    <CountContext.Provider value={{ count, increment, decrement }}>
      {children}
    </CountContext.Provider>
  );
}

function Counter() {
  const { count, increment, decrement } = useContext(CountContext);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  );
}
```

## Performance Considerations

### Separate Contexts for Different Values

```jsx
// ❌ BAD: One context with all values
const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [language, setLanguage] = useState('en');
  
  return (
    <AppContext.Provider value={{ user, theme, language }}>
      {children}
    </AppContext.Provider>
  );
}
// Problem: Any change to user, theme, or language causes all consumers to re-render

// ✅ GOOD: Separate contexts
const UserContext = createContext();
const ThemeContext = createContext();
const LanguageContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [language, setLanguage] = useState('en');
  
  return (
    <UserContext.Provider value={user}>
      <ThemeContext.Provider value={theme}>
        <LanguageContext.Provider value={language}>
          {children}
        </LanguageContext.Provider>
      </ThemeContext.Provider>
    </UserContext.Provider>
  );
}
// Now only components using specific context re-render when that context changes
```

### Memoizing Context Value

```jsx
const CountContext = createContext();

function CountProvider({ children }) {
  const [count, setCount] = useState(0);
  
  // ❌ BAD: New object on every render
  const value = { count, setCount };
  
  // ✅ GOOD: Memoize the value object
  const value = useMemo(() => ({ count, setCount }), [count]);
  
  return (
    <CountContext.Provider value={value}>
      {children}
    </CountContext.Provider>
  );
}
```

## When to Use Context

### ✅ Good Use Cases

- Theme (light/dark mode)
- User authentication
- Language/localization
- Global state that many components need

### ❌ Avoid Context For

- State that's only used in a few components (use props)
- Frequently changing values (causes many re-renders)
- Component-specific state (use useState)

## Context vs Props

| Context | Props |
|---------|-------|
| Share data across many levels | Pass data to direct children |
| Avoid prop drilling | Explicit data flow |
| Can cause performance issues | Better performance |
| Use for global/shared data | Use for component-specific data |

## Common Patterns

### Authentication Context

```jsx
const AuthContext = createContext();

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Check authentication
    checkAuth().then(user => {
      setUser(user);
      setLoading(false);
    });
  }, []);
  
  const login = async (credentials) => {
    const user = await authenticate(credentials);
    setUser(user);
  };
  
  const logout = () => {
    setUser(null);
  };
  
  return (
    <AuthContext.Provider value={{ user, loading, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}

// Usage
function LoginButton() {
  const { user, login, logout } = useAuth();
  
  if (user) {
    return <button onClick={logout}>Logout</button>;
  }
  
  return <button onClick={() => login(credentials)}>Login</button>;
}
```

## Key Points

1. **Context solves prop drilling**: Share data without passing through every level
2. **Provider wraps consumers**: Components using context must be inside Provider
3. **useContext for consumption**: Use hook to access context value
4. **Custom hooks**: Create custom hooks for better API
5. **Performance**: Split contexts and memoize values to avoid unnecessary re-renders
6. **Default values**: Context can have default values

## Common Mistakes

```jsx
// ❌ Using context outside Provider without default
const ThemeContext = createContext(); // No default value

function Component() {
  const theme = useContext(ThemeContext); // undefined!
  return <div className={theme}>...</div>;
}

// ✅ Provide default or check for Provider
const ThemeContext = createContext('light'); // Default value

// OR
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}
```

## Next Steps

- Learn about [useRef](./04-useref.md)
- Learn about [useMemo and useCallback](./06-performance-hooks.md)
- Learn about [Custom Hooks](./05-custom-hooks.md)

