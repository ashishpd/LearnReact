# Event Handling in React

## Introduction

Event handling in React is similar to handling events in HTML, but with some important differences. React uses **SyntheticEvents**, which are wrappers around native browser events.

## Basic Event Handling

```jsx
function Button() {
  const handleClick = () => {
    alert('Button clicked!');
  };
  
  return <button onClick={handleClick}>Click Me</button>;
}
```

## Inline Event Handlers

You can define handlers inline, but it's generally better to extract them:

```jsx
// Inline (works but not recommended for complex logic)
function Button() {
  return (
    <button onClick={() => alert('Clicked!')}>
      Click Me
    </button>
  );
}

// Extracted (recommended)
function Button() {
  const handleClick = () => {
    alert('Clicked!');
  };
  
  return <button onClick={handleClick}>Click Me</button>;
}
```

## Event Object

React passes a SyntheticEvent object to your handler:

```jsx
function Input() {
  const handleChange = (event) => {
    console.log('Value:', event.target.value);
    console.log('Event type:', event.type);
  };
  
  return <input onChange={handleChange} />;
}
```

## Common Events

### onClick

```jsx
function ClickExample() {
  const handleClick = (e) => {
    e.preventDefault(); // Prevent default behavior
    console.log('Clicked!');
  };
  
  return <button onClick={handleClick}>Click</button>;
}
```

### onChange

```jsx
function InputExample() {
  const [value, setValue] = useState('');
  
  const handleChange = (e) => {
    setValue(e.target.value);
  };
  
  return (
    <input 
      value={value} 
      onChange={handleChange} 
      placeholder="Type something..."
    />
  );
}
```

### onSubmit

```jsx
function FormExample() {
  const [email, setEmail] = useState('');
  
  const handleSubmit = (e) => {
    e.preventDefault(); // Prevent form submission
    console.log('Submitted:', email);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### onFocus and onBlur

```jsx
function FocusExample() {
  const handleFocus = () => {
    console.log('Input focused');
  };
  
  const handleBlur = () => {
    console.log('Input lost focus');
  };
  
  return (
    <input
      onFocus={handleFocus}
      onBlur={handleBlur}
      placeholder="Click me"
    />
  );
}
```

## Passing Arguments to Event Handlers

### Method 1: Arrow Function

```jsx
function TodoList() {
  const todos = ['Learn React', 'Build App', 'Deploy'];
  
  const handleClick = (index) => {
    console.log('Clicked todo:', index);
  };
  
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>
          {todo}
          <button onClick={() => handleClick(index)}>
            Remove
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### Method 2: bind()

```jsx
function TodoList() {
  const todos = ['Learn React', 'Build App', 'Deploy'];
  
  const handleClick = function(index) {
    console.log('Clicked todo:', index);
  };
  
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>
          {todo}
          <button onClick={handleClick.bind(null, index)}>
            Remove
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### Method 3: Data Attributes

```jsx
function TodoList() {
  const todos = ['Learn React', 'Build App', 'Deploy'];
  
  const handleClick = (e) => {
    const index = parseInt(e.target.dataset.index);
    console.log('Clicked todo:', index);
  };
  
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>
          {todo}
          <button data-index={index} onClick={handleClick}>
            Remove
          </button>
        </li>
      ))}
    </ul>
  );
}
```

## Event Handler Naming Conventions

Common naming patterns:

```jsx
// handle + EventName
const handleClick = () => {};
const handleChange = () => {};
const handleSubmit = () => {};

// on + EventName (when passing as prop)
<Button onClick={handleClick} />
<Input onChange={handleChange} />
<Form onSubmit={handleSubmit} />
```

## Preventing Default Behavior

```jsx
function LinkExample() {
  const handleClick = (e) => {
    e.preventDefault();
    console.log('Link clicked, but navigation prevented');
  };
  
  return (
    <a href="/page" onClick={handleClick}>
      Click me
    </a>
  );
}
```

## Stopping Event Propagation

```jsx
function Parent() {
  const handleParentClick = () => {
    console.log('Parent clicked');
  };
  
  return (
    <div onClick={handleParentClick}>
      <Child />
    </div>
  );
}

function Child() {
  const handleChildClick = (e) => {
    e.stopPropagation(); // Prevents parent from receiving event
    console.log('Child clicked');
  };
  
  return (
    <button onClick={handleChildClick}>
      Click Me
    </button>
  );
}
```

## Conditional Event Handlers

```jsx
function Button() {
  const [disabled, setDisabled] = useState(false);
  
  const handleClick = () => {
    if (!disabled) {
      console.log('Button clicked');
    }
  };
  
  return (
    <button 
      onClick={handleClick}
      disabled={disabled}
    >
      Click Me
    </button>
  );
}
```

## Custom Events

You can create custom event handlers:

```jsx
function CustomButton({ onCustomAction }) {
  const handleClick = () => {
    if (onCustomAction) {
      onCustomAction('Custom action triggered!');
    }
  };
  
  return <button onClick={handleClick}>Trigger Action</button>;
}

// Usage
function App() {
  const handleCustomAction = (message) => {
    console.log(message);
  };
  
  return <CustomButton onCustomAction={handleCustomAction} />;
}
```

## Key Points

1. **Use camelCase**: `onClick` not `onclick`
2. **Pass functions**: `onClick={handleClick}` not `onClick={handleClick()}`
3. **SyntheticEvents**: React wraps native events for consistency
4. **Event pooling**: In older React, events were pooled (not in React 17+)
5. **Prevent default**: Use `e.preventDefault()` to stop default behavior
6. **Stop propagation**: Use `e.stopPropagation()` to stop event bubbling

## Common Mistakes

```jsx
// ❌ WRONG: Calling function immediately
<button onClick={handleClick()}>Click</button>

// ✅ CORRECT: Pass function reference
<button onClick={handleClick}>Click</button>

// ❌ WRONG: Using string
<button onclick="handleClick()">Click</button>

// ✅ CORRECT: Using camelCase
<button onClick={handleClick}>Click</button>
```

## Next Steps

- Learn about [Conditional Rendering](./05-conditional-rendering.md)
- Learn about [Lists and Keys](./06-lists-and-keys.md)
- Learn about [Forms](./07-forms.md)

