# useRef Hook

## Introduction

`useRef` returns a mutable ref object that persists for the full lifetime of the component. It has two main uses:
1. Accessing DOM elements
2. Storing mutable values that don't cause re-renders

## Basic Syntax

```jsx
const ref = useRef(initialValue);
// ref.current is the current value
```

## Accessing DOM Elements

The most common use case is to access DOM elements:

```jsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef(null);
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```

## Storing Mutable Values

Refs can store values that persist across renders but don't trigger re-renders:

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);
  const intervalRef = useRef(null);
  
  const startTimer = () => {
    intervalRef.current = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
  };
  
  const stopTimer = () => {
    clearInterval(intervalRef.current);
  };
  
  return (
    <div>
      <p>Seconds: {seconds}</p>
      <button onClick={startTimer}>Start</button>
      <button onClick={stopTimer}>Stop</button>
    </div>
  );
}
```

## Refs vs State

| useRef | useState |
|--------|----------|
| Doesn't trigger re-render | Triggers re-render |
| Mutable (.current) | Immutable (use setter) |
| Persists across renders | Persists across renders |
| Use for DOM access, timers, etc. | Use for UI state |

## Common Use Cases

### Focus Management

```jsx
function LoginForm() {
  const emailRef = useRef(null);
  const passwordRef = useRef(null);
  
  const handleEmailEnter = (e) => {
    if (e.key === 'Enter') {
      passwordRef.current.focus();
    }
  };
  
  return (
    <form>
      <input
        ref={emailRef}
        type="email"
        onKeyDown={handleEmailEnter}
        placeholder="Email"
      />
      <input
        ref={passwordRef}
        type="password"
        placeholder="Password"
      />
    </form>
  );
}
```

### Previous Value

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const prevCountRef = useRef();
  
  useEffect(() => {
    prevCountRef.current = count;
  });
  
  const prevCount = prevCountRef.current;
  
  return (
    <div>
      <p>Current: {count}</p>
      <p>Previous: {prevCount}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### Measuring Element Size

```jsx
function MeasuredComponent() {
  const divRef = useRef(null);
  const [width, setWidth] = useState(0);
  
  useEffect(() => {
    if (divRef.current) {
      setWidth(divRef.current.offsetWidth);
    }
  }, []);
  
  return (
    <div ref={divRef}>
      Width: {width}px
    </div>
  );
}
```

### Scroll to Element

```jsx
function ScrollableList() {
  const itemsRef = useRef([]);
  
  const scrollToItem = (index) => {
    itemsRef.current[index]?.scrollIntoView({ behavior: 'smooth' });
  };
  
  return (
    <div>
      <button onClick={() => scrollToItem(0)}>Scroll to Top</button>
      <ul>
        {items.map((item, index) => (
          <li
            key={item.id}
            ref={(el) => (itemsRef.current[index] = el)}
          >
            {item.name}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Storing Previous Props/State

```jsx
function usePrevious(value) {
  const ref = useRef();
  
  useEffect(() => {
    ref.current = value;
  });
  
  return ref.current;
}

// Usage
function Component({ count }) {
  const prevCount = usePrevious(count);
  
  useEffect(() => {
    if (prevCount !== undefined && prevCount !== count) {
      console.log(`Count changed from ${prevCount} to ${count}`);
    }
  }, [count, prevCount]);
  
  return <div>Count: {count}</div>;
}
```

### Avoiding Re-renders

```jsx
function ExpensiveComponent() {
  const renderCountRef = useRef(0);
  renderCountRef.current += 1; // Doesn't cause re-render
  
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Rendered {renderCountRef.current} times</p>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

## Callback Refs

You can also use callback refs:

```jsx
function Component() {
  const [height, setHeight] = useState(0);
  
  const measuredRef = useCallback((node) => {
    if (node !== null) {
      setHeight(node.getBoundingClientRect().height);
    }
  }, []);
  
  return <div ref={measuredRef}>Height: {height}px</div>;
}
```

## Forwarding Refs

Use `forwardRef` to pass refs to child components:

```jsx
const Input = forwardRef((props, ref) => {
  return <input ref={ref} {...props} />;
});

// Usage
function Form() {
  const inputRef = useRef(null);
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  return (
    <div>
      <Input ref={inputRef} />
      <button onClick={focusInput}>Focus</button>
    </div>
  );
}
```

## Multiple Refs

```jsx
function Form() {
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  const messageRef = useRef(null);
  
  const focusNext = (currentRef, nextRef) => {
    if (currentRef.current.value && nextRef) {
      nextRef.current.focus();
    }
  };
  
  return (
    <form>
      <input
        ref={nameRef}
        onKeyDown={(e) => {
          if (e.key === 'Enter') focusNext(nameRef, emailRef);
        }}
      />
      <input
        ref={emailRef}
        onKeyDown={(e) => {
          if (e.key === 'Enter') focusNext(emailRef, messageRef);
        }}
      />
      <textarea ref={messageRef} />
    </form>
  );
}
```

## Refs in Lists

```jsx
function TodoList({ todos }) {
  const itemRefs = useRef({});
  
  const scrollToTodo = (id) => {
    itemRefs.current[id]?.scrollIntoView();
  };
  
  return (
    <ul>
      {todos.map(todo => (
        <li
          key={todo.id}
          ref={(el) => (itemRefs.current[todo.id] = el)}
        >
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
```

## Important Notes

1. **ref.current is mutable**: You can read and write to it
2. **Changes don't trigger re-renders**: Updating ref.current won't cause component to re-render
3. **Initial value**: useRef(initialValue) sets ref.current to initialValue
4. **Persists across renders**: Ref object persists for component lifetime
5. **Don't read during render**: Don't read ref.current during render (except initialization)

## Common Mistakes

```jsx
// ❌ BAD: Reading ref during render
function Component() {
  const countRef = useRef(0);
  countRef.current += 1; // This works but is not recommended
  
  return <div>Count: {countRef.current}</div>;
}

// ✅ GOOD: Use state if you need to display value
function Component() {
  const [count, setCount] = useState(0);
  return <div>Count: {count}</div>;
}

// ❌ BAD: Creating ref in render
function Component() {
  const ref = useRef(null); // This is fine, but...
  ref.current = someValue; // Don't do this during render
  
  return <div ref={ref}>Content</div>;
}
```

## Key Points

1. **DOM access**: Primary use case for refs
2. **Mutable values**: Store values that don't need to trigger re-renders
3. **Persists**: Ref object persists across renders
4. **No re-renders**: Changes to ref.current don't cause re-renders
5. **Initial value**: Set initial value in useRef()

## Next Steps

- Learn about [useMemo and useCallback](./06-performance-hooks.md)
- Learn about [Custom Hooks](./05-custom-hooks.md)
- Learn about [Advanced React Patterns](./03-react-advanced/01-higher-order-components.md)

