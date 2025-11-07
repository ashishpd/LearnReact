# State in React

## What is State?

**State** is data that can change over time in a component. When state changes, React re-renders the component to reflect the new data.

## useState Hook

The `useState` hook is the modern way to add state to functional components:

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

## Understanding useState

```jsx
const [state, setState] = useState(initialValue);
```

- **state**: The current value
- **setState**: Function to update the state
- **initialValue**: The initial value (can be any type)

## Multiple State Variables

You can use multiple `useState` hooks in one component:

```jsx
function UserForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [age, setAge] = useState(0);
  
  return (
    <form>
      <input 
        value={name} 
        onChange={(e) => setName(e.target.value)} 
        placeholder="Name"
      />
      <input 
        value={email} 
        onChange={(e) => setEmail(e.target.value)} 
        placeholder="Email"
      />
      <input 
        type="number"
        value={age} 
        onChange={(e) => setAge(Number(e.target.value))} 
        placeholder="Age"
      />
    </form>
  );
}
```

## State with Objects

You can store objects in state:

```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0
  });
  
  // When updating, spread the previous state
  const updateName = (newName) => {
    setUser({ ...user, name: newName });
  };
  
  const updateEmail = (newEmail) => {
    setUser({ ...user, email: newEmail });
  };
  
  return (
    <div>
      <input 
        value={user.name} 
        onChange={(e) => updateName(e.target.value)} 
      />
      <input 
        value={user.email} 
        onChange={(e) => updateEmail(e.target.value)} 
      />
    </div>
  );
}
```

## State with Arrays

```jsx
function TodoList() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState('');
  
  const addTodo = () => {
    if (input.trim()) {
      setTodos([...todos, input]);
      setInput('');
    }
  };
  
  const removeTodo = (index) => {
    setTodos(todos.filter((_, i) => i !== index));
  };
  
  return (
    <div>
      <input 
        value={input} 
        onChange={(e) => setInput(e.target.value)} 
      />
      <button onClick={addTodo}>Add Todo</button>
      <ul>
        {todos.map((todo, index) => (
          <li key={index}>
            {todo}
            <button onClick={() => removeTodo(index)}>Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## Functional Updates

When the new state depends on the previous state, use a function:

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  // ❌ WRONG: Multiple rapid clicks might not work correctly
  const incrementWrong = () => {
    setCount(count + 1);
    setCount(count + 1); // This won't work as expected
  };
  
  // ✅ CORRECT: Use functional update
  const incrementCorrect = () => {
    setCount(prevCount => prevCount + 1);
    setCount(prevCount => prevCount + 1); // This works!
  };
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={incrementCorrect}>Increment by 2</button>
    </div>
  );
}
```

## State vs Props

| Props | State |
|-------|-------|
| Passed from parent | Managed within component |
| Read-only | Can be updated |
| Cannot be changed | Can be changed with setState |
| Used for configuration | Used for dynamic data |

## Lazy Initial State

If the initial state is expensive to compute, use a function:

```jsx
// ❌ This runs on every render
const [data, setData] = useState(expensiveComputation());

// ✅ This only runs once
const [data, setData] = useState(() => expensiveComputation());
```

## Common Patterns

### Toggle State

```jsx
function Toggle() {
  const [isOn, setIsOn] = useState(false);
  
  const toggle = () => {
    setIsOn(prev => !prev);
  };
  
  return (
    <button onClick={toggle}>
      {isOn ? 'ON' : 'OFF'}
    </button>
  );
}
```

### Form State

```jsx
function Form() {
  const [formData, setFormData] = useState({
    username: '',
    password: ''
  });
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        name="username"
        value={formData.username}
        onChange={handleChange}
      />
      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Key Points

1. **State is local**: Each component has its own state
2. **State updates are asynchronous**: React batches updates
3. **Always use setState**: Never mutate state directly
4. **Use functional updates**: When new state depends on previous state
5. **State triggers re-renders**: Changing state causes component to re-render

## Next Steps

- Learn about [Event Handling](./04-event-handling.md)
- Learn about [Conditional Rendering](./05-conditional-rendering.md)
- Learn about [Lists and Keys](./06-lists-and-keys.md)

