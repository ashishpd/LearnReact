# Introduction to React

## What is React?

React is a JavaScript library for building user interfaces, particularly web applications. It was created by Facebook (now Meta) and is maintained by Meta and the open-source community.

## Key Characteristics

1. **Component-Based**: React applications are built using reusable components
2. **Declarative**: You describe what the UI should look like, and React handles the updates
3. **Virtual DOM**: React uses a virtual representation of the DOM for efficient updates
4. **Unidirectional Data Flow**: Data flows down from parent to child components

## Why React?

- **Reusability**: Components can be reused across your application
- **Performance**: Virtual DOM makes updates efficient
- **Ecosystem**: Large community and extensive library ecosystem
- **Developer Experience**: Great tooling and debugging capabilities

## Basic React Component

```jsx
// Functional Component (Modern React)
function Welcome() {
  return <h1>Hello, World!</h1>;
}

// Or using Arrow Function
const Welcome = () => {
  return <h1>Hello, World!</h1>;
};

// Export for use in other files
export default Welcome;
```

## JSX (JavaScript XML)

JSX is a syntax extension that allows you to write HTML-like code in JavaScript:

```jsx
// JSX
const element = <h1>Hello, {name}!</h1>;

// This gets compiled to:
const element = React.createElement('h1', null, 'Hello, ', name, '!');
```

### JSX Rules:

1. **Return single element**: Wrap multiple elements in a fragment or div
2. **Use className instead of class**: `className="my-class"`
3. **Self-closing tags**: `<img />` not `<img>`
4. **JavaScript expressions**: Use `{}` to embed JavaScript
5. **CamelCase for attributes**: `onClick`, `onChange`, etc.

## Your First React Component

```jsx
function App() {
  const name = "React Learner";
  
  return (
    <div className="app">
      <h1>Welcome to React!</h1>
      <p>Hello, {name}</p>
      <button onClick={() => alert('Clicked!')}>
        Click Me
      </button>
    </div>
  );
}

export default App;
```

## Next Steps

- Learn about [Props](./02-props.md)
- Learn about [State](./03-state.md)
- Learn about [Event Handling](./04-event-handling.md)

