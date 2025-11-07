# Todo App Project

## Project Overview

Build a complete Todo application to practice React fundamentals.

## Features to Implement

1. Add new todos
2. Mark todos as complete
3. Delete todos
4. Filter todos (all, active, completed)
5. Clear completed todos
6. Persist todos in localStorage

## Step-by-Step Implementation

### Step 1: Setup

```jsx
// App.js
import { useState } from 'react';

function App() {
  return (
    <div className="app">
      <h1>Todo App</h1>
    </div>
  );
}

export default App;
```

### Step 2: Add State

```jsx
function App() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState('');
  
  return (
    <div className="app">
      <h1>Todo App</h1>
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="Add a todo..."
      />
    </div>
  );
}
```

### Step 3: Add Todo Functionality

```jsx
function App() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState('');
  
  const addTodo = () => {
    if (input.trim()) {
      setTodos([...todos, {
        id: Date.now(),
        text: input,
        completed: false
      }]);
      setInput('');
    }
  };
  
  return (
    <div className="app">
      <h1>Todo App</h1>
      <div>
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addTodo()}
          placeholder="Add a todo..."
        />
        <button onClick={addTodo}>Add</button>
      </div>
    </div>
  );
}
```

### Step 4: Display Todos

```jsx
function App() {
  // ... previous code
  
  return (
    <div className="app">
      <h1>Todo App</h1>
      <div>
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addTodo()}
          placeholder="Add a todo..."
        />
        <button onClick={addTodo}>Add</button>
      </div>
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Step 5: Toggle Complete

```jsx
const toggleTodo = (id) => {
  setTodos(todos.map(todo =>
    todo.id === id ? { ...todo, completed: !todo.completed } : todo
  ));
};

// In JSX
<li
  key={todo.id}
  onClick={() => toggleTodo(todo.id)}
  style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}
>
  {todo.text}
</li>
```

### Step 6: Delete Todo

```jsx
const deleteTodo = (id) => {
  setTodos(todos.filter(todo => todo.id !== id));
};

// In JSX
<li key={todo.id}>
  <span>{todo.text}</span>
  <button onClick={() => deleteTodo(todo.id)}>Delete</button>
</li>
```

### Step 7: Filter Todos

```jsx
const [filter, setFilter] = useState('all');

const filteredTodos = todos.filter(todo => {
  if (filter === 'active') return !todo.completed;
  if (filter === 'completed') return todo.completed;
  return true;
});

// Filter buttons
<div>
  <button onClick={() => setFilter('all')}>All</button>
  <button onClick={() => setFilter('active')}>Active</button>
  <button onClick={() => setFilter('completed')}>Completed</button>
</div>
```

### Step 8: localStorage Persistence

```jsx
useEffect(() => {
  const stored = localStorage.getItem('todos');
  if (stored) {
    setTodos(JSON.parse(stored));
  }
}, []);

useEffect(() => {
  localStorage.setItem('todos', JSON.stringify(todos));
}, [todos]);
```

## Complete Code

```jsx
import { useState, useEffect } from 'react';

function App() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState('');
  const [filter, setFilter] = useState('all');
  
  useEffect(() => {
    const stored = localStorage.getItem('todos');
    if (stored) {
      setTodos(JSON.parse(stored));
    }
  }, []);
  
  useEffect(() => {
    localStorage.setItem('todos', JSON.stringify(todos));
  }, [todos]);
  
  const addTodo = () => {
    if (input.trim()) {
      setTodos([...todos, {
        id: Date.now(),
        text: input,
        completed: false
      }]);
      setInput('');
    }
  };
  
  const toggleTodo = (id) => {
    setTodos(todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ));
  };
  
  const deleteTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id));
  };
  
  const clearCompleted = () => {
    setTodos(todos.filter(todo => !todo.completed));
  };
  
  const filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true;
  });
  
  return (
    <div className="app">
      <h1>Todo App</h1>
      <div>
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addTodo()}
          placeholder="Add a todo..."
        />
        <button onClick={addTodo}>Add</button>
      </div>
      <div>
        <button onClick={() => setFilter('all')}>All</button>
        <button onClick={() => setFilter('active')}>Active</button>
        <button onClick={() => setFilter('completed')}>Completed</button>
      </div>
      <ul>
        {filteredTodos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span
              style={{
                textDecoration: todo.completed ? 'line-through' : 'none'
              }}
            >
              {todo.text}
            </span>
            <button onClick={() => deleteTodo(todo.id)}>Delete</button>
          </li>
        ))}
      </ul>
      <button onClick={clearCompleted}>Clear Completed</button>
    </div>
  );
}

export default App;
```

## Next Steps

- Add editing functionality
- Add due dates
- Add categories/tags
- Improve styling
- Add animations

