# Performance Hooks: useMemo and useCallback

## Introduction

React provides `useMemo` and `useCallback` to optimize performance by memoizing values and functions.

## useMemo

`useMemo` memoizes the result of a computation and only recalculates when dependencies change.

### Basic Syntax

```jsx
const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```

### Example: Expensive Calculation

```jsx
function ExpensiveComponent({ items }) {
  // ❌ BAD: Recalculates on every render
  const expensiveValue = items.reduce((sum, item) => {
    // Expensive computation
    return sum + complexCalculation(item);
  }, 0);
  
  return <div>Value: {expensiveValue}</div>;
}

// ✅ GOOD: Memoize the calculation
function ExpensiveComponent({ items }) {
  const expensiveValue = useMemo(() => {
    return items.reduce((sum, item) => {
      return sum + complexCalculation(item);
    }, 0);
  }, [items]); // Only recalculate when items change
  
  return <div>Value: {expensiveValue}</div>;
}
```

### Example: Filtered List

```jsx
function TodoList({ todos, filter }) {
  const filteredTodos = useMemo(() => {
    return todos.filter(todo => {
      if (filter === 'active') return !todo.completed;
      if (filter === 'completed') return todo.completed;
      return true;
    });
  }, [todos, filter]);
  
  return (
    <ul>
      {filteredTodos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

### Example: Sorted List

```jsx
function SortedList({ items, sortBy }) {
  const sortedItems = useMemo(() => {
    return [...items].sort((a, b) => {
      if (sortBy === 'name') {
        return a.name.localeCompare(b.name);
      }
      return a.value - b.value;
    });
  }, [items, sortBy]);
  
  return (
    <ul>
      {sortedItems.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

## useCallback

`useCallback` memoizes a function and only recreates it when dependencies change.

### Basic Syntax

```jsx
const memoizedCallback = useCallback(() => {
  doSomething(a, b);
}, [a, b]);
```

### Example: Preventing Child Re-renders

```jsx
// ❌ BAD: New function on every render
function Parent({ items }) {
  const handleClick = (id) => {
    console.log('Clicked:', id);
  };
  
  return (
    <div>
      {items.map(item => (
        <Child key={item.id} item={item} onClick={handleClick} />
      ))}
    </div>
  );
}

// ✅ GOOD: Memoized function
function Parent({ items }) {
  const handleClick = useCallback((id) => {
    console.log('Clicked:', id);
  }, []); // Function never changes
  
  return (
    <div>
      {items.map(item => (
        <Child key={item.id} item={item} onClick={handleClick} />
      ))}
    </div>
  );
}

// Child component with React.memo
const Child = React.memo(({ item, onClick }) => {
  return (
    <div onClick={() => onClick(item.id)}>
      {item.name}
    </div>
  );
});
```

### Example: With Dependencies

```jsx
function SearchResults({ query, filters }) {
  const [results, setResults] = useState([]);
  
  const search = useCallback(async () => {
    const data = await fetchResults(query, filters);
    setResults(data);
  }, [query, filters]); // Recreate when query or filters change
  
  useEffect(() => {
    search();
  }, [search]);
  
  return (
    <div>
      {results.map(result => (
        <div key={result.id}>{result.title}</div>
      ))}
    </div>
  );
}
```

## When to Use

### useMemo: Use When

- Computing expensive values
- Creating objects/arrays that are dependencies of other hooks
- Preventing unnecessary recalculations

### useCallback: Use When

- Passing functions to memoized child components
- Functions are dependencies of other hooks
- Creating stable function references

## When NOT to Use

### Don't Overuse

```jsx
// ❌ BAD: Memoizing simple calculations
function Component({ a, b }) {
  const sum = useMemo(() => a + b, [a, b]); // Unnecessary!
  return <div>{sum}</div>;
}

// ✅ GOOD: Simple calculations don't need memoization
function Component({ a, b }) {
  return <div>{a + b}</div>;
}
```

### Don't Memoize Everything

Memoization has its own cost. Only use it when:
- The computation is expensive
- You're passing values to memoized components
- You need stable references for dependencies

## Combining with React.memo

```jsx
// Memoized component
const ExpensiveChild = React.memo(({ data, onUpdate }) => {
  return (
    <div>
      {data.map(item => (
        <div key={item.id}>{item.name}</div>
      ))}
      <button onClick={onUpdate}>Update</button>
    </div>
  );
});

// Parent with memoized callback
function Parent() {
  const [count, setCount] = useState(0);
  const [data, setData] = useState([]);
  
  // Memoize callback so Child doesn't re-render unnecessarily
  const handleUpdate = useCallback(() => {
    setData(prev => [...prev, newItem]);
  }, []);
  
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <ExpensiveChild data={data} onUpdate={handleUpdate} />
    </div>
  );
}
```

## Common Patterns

### Memoizing Object/Array Props

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  
  // ❌ BAD: New object on every render
  const config = { theme: 'dark', size: 'large' };
  
  // ✅ GOOD: Memoize object
  const config = useMemo(() => ({
    theme: 'dark',
    size: 'large'
  }), []);
  
  return <Child config={config} />;
}
```

### Memoizing Callbacks with Parameters

```jsx
function TodoList({ todos }) {
  // ❌ BAD: New function for each todo
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onDelete={(id) => deleteTodo(id)} // New function each time
        />
      ))}
    </ul>
  );
}

// ✅ GOOD: Memoized callback
function TodoList({ todos }) {
  const handleDelete = useCallback((id) => {
    deleteTodo(id);
  }, []);
  
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onDelete={handleDelete}
        />
      ))}
    </ul>
  );
}

// OR: Use data attributes
function TodoList({ todos }) {
  const handleDelete = useCallback((e) => {
    const id = e.target.dataset.id;
    deleteTodo(id);
  }, []);
  
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          dataId={todo.id}
          onDelete={handleDelete}
        />
      ))}
    </ul>
  );
}
```

## Performance Considerations

### Dependency Arrays

Always include all dependencies:

```jsx
// ❌ BAD: Missing dependency
function Component({ userId }) {
  const fetchUser = useCallback(() => {
    fetch(`/api/users/${userId}`);
  }, []); // Missing userId!
  
  return <button onClick={fetchUser}>Fetch</button>;
}

// ✅ GOOD: Include all dependencies
function Component({ userId }) {
  const fetchUser = useCallback(() => {
    fetch(`/api/users/${userId}`);
  }, [userId]);
  
  return <button onClick={fetchUser}>Fetch</button>;
}
```

### Measuring Performance

```jsx
function Component() {
  const startTime = performance.now();
  
  const expensiveValue = useMemo(() => {
    // Expensive calculation
    return computeExpensiveValue();
  }, []);
  
  const endTime = performance.now();
  console.log(`Calculation took ${endTime - startTime} milliseconds`);
  
  return <div>{expensiveValue}</div>;
}
```

## Key Points

1. **useMemo**: Memoize expensive calculations
2. **useCallback**: Memoize functions passed to children
3. **Dependencies**: Always include all dependencies
4. **Don't overuse**: Only memoize when necessary
5. **Combine with React.memo**: Use together for best results

## Common Mistakes

```jsx
// ❌ Memoizing without dependencies
const value = useMemo(() => compute(), []); // Missing deps

// ❌ Memoizing simple values
const sum = useMemo(() => a + b, [a, b]); // Unnecessary

// ❌ Creating new objects in dependency array
useMemo(() => compute(), [{ a, b }]); // Object changes every render

// ✅ Correct usage
const value = useMemo(() => compute(a, b), [a, b]);
const callback = useCallback(() => doSomething(a), [a]);
```

## Next Steps

- Learn about [Advanced React Patterns](./03-react-advanced/01-higher-order-components.md)
- Learn about [Error Boundaries](./03-react-advanced/02-error-boundaries.md)
- Practice with [Projects](./06-practice-projects/01-todo-app.md)

