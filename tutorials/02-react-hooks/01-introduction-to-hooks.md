# Introduction to React Hooks

## What are Hooks?

Hooks are functions that let you "hook into" React features from functional components. They were introduced in React 16.8 to allow functional components to use state and other React features.

## Why Hooks?

Before hooks, you needed class components for:
- State management
- Lifecycle methods
- Context
- Refs

Hooks allow functional components to do all of this!

## Rules of Hooks

1. **Only call hooks at the top level**
   - Don't call hooks inside loops, conditions, or nested functions
   
2. **Only call hooks from React functions**
   - Call hooks from React functional components
   - Call hooks from custom hooks

## Built-in Hooks

### State Hooks
- `useState` - Manage component state
- `useReducer` - Manage complex state with reducers

### Effect Hooks
- `useEffect` - Handle side effects
- `useLayoutEffect` - Synchronous version of useEffect

### Context Hooks
- `useContext` - Access React context

### Ref Hooks
- `useRef` - Access DOM elements or store mutable values
- `useImperativeHandle` - Customize ref value exposed to parent

### Performance Hooks
- `useMemo` - Memoize expensive calculations
- `useCallback` - Memoize functions

### Other Hooks
- `useId` - Generate unique IDs
- `useTransition` - Mark state updates as transitions
- `useDeferredValue` - Defer updating a value

## useState Hook

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

## useEffect Hook

```jsx
import { useEffect, useState } from 'react';

function DataFetcher() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(data => setData(data));
  }, []); // Empty array = run once on mount
  
  return <div>{data ? data.name : 'Loading...'}</div>;
}
```

## useContext Hook

```jsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

function ThemedButton() {
  const theme = useContext(ThemeContext);
  
  return <button className={theme}>Themed Button</button>;
}
```

## useRef Hook

```jsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef();
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  return (
    <div>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```

## Custom Hooks

You can create your own hooks to reuse stateful logic:

```jsx
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  
  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);
  const reset = () => setCount(initialValue);
  
  return { count, increment, decrement, reset };
}

// Usage
function Counter() {
  const { count, increment, decrement, reset } = useCounter(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

## Benefits of Hooks

1. **Reusability**: Share stateful logic between components
2. **Simpler code**: No need for class components
3. **Better organization**: Related logic can be grouped together
4. **Easier testing**: Functional components are easier to test
5. **Performance**: Hooks can be optimized better

## Migration from Classes

### Before (Class Component)

```jsx
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }
  
  componentDidMount() {
    document.title = `Count: ${this.state.count}`;
  }
  
  componentDidUpdate() {
    document.title = `Count: ${this.state.count}`;
  }
  
  render() {
    return (
      <div>
        <p>Count: {this.state.count}</p>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Increment
        </button>
      </div>
    );
  }
}
```

### After (Functional Component with Hooks)

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

## Common Mistakes

### ❌ Calling Hooks Conditionally

```jsx
function BadComponent({ condition }) {
  if (condition) {
    const [state, setState] = useState(0); // ❌ WRONG!
  }
  return <div>...</div>;
}
```

### ✅ Always Call Hooks at Top Level

```jsx
function GoodComponent({ condition }) {
  const [state, setState] = useState(0); // ✅ CORRECT
  if (condition) {
    // Use state here
  }
  return <div>...</div>;
}
```

## Next Steps

- Learn about [useState in Detail](./02-usestate.md)
- Learn about [useEffect in Detail](./02-useeffect.md)
- Learn about [useContext](./03-usecontext.md)
- Learn about [useRef](./04-useref.md)
- Learn about [Custom Hooks](./05-custom-hooks.md)

