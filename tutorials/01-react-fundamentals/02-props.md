# Props in React

## What are Props?

**Props** (short for properties) are a way to pass data from parent components to child components. Props are **read-only** and cannot be modified by the child component.

## Basic Props Usage

```jsx
// Parent Component
function App() {
  return (
    <div>
      <Greeting name="Alice" age={25} />
      <Greeting name="Bob" age={30} />
    </div>
  );
}

// Child Component
function Greeting(props) {
  return (
    <div>
      <h2>Hello, {props.name}!</h2>
      <p>You are {props.age} years old.</p>
    </div>
  );
}
```

## Destructuring Props

You can destructure props for cleaner code:

```jsx
// Method 1: Destructure in function parameters
function Greeting({ name, age }) {
  return (
    <div>
      <h2>Hello, {name}!</h2>
      <p>You are {age} years old.</p>
    </div>
  );
}

// Method 2: Destructure in function body
function Greeting(props) {
  const { name, age } = props;
  return (
    <div>
      <h2>Hello, {name}!</h2>
      <p>You are {age} years old.</p>
    </div>
  );
}
```

## Default Props

You can set default values for props:

```jsx
function Greeting({ name = "Guest", age = 0 }) {
  return (
    <div>
      <h2>Hello, {name}!</h2>
      <p>You are {age} years old.</p>
    </div>
  );
}

// Or using defaultProps (older approach)
Greeting.defaultProps = {
  name: "Guest",
  age: 0
};
```

## Passing Different Data Types

```jsx
function UserProfile({ 
  name,           // String
  age,            // Number
  isActive,       // Boolean
  hobbies,        // Array
  address,        // Object
  onClick         // Function
}) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Status: {isActive ? "Active" : "Inactive"}</p>
      <ul>
        {hobbies.map((hobby, index) => (
          <li key={index}>{hobby}</li>
        ))}
      </ul>
      <p>City: {address.city}</p>
      <button onClick={onClick}>Click Me</button>
    </div>
  );
}

// Usage
function App() {
  const handleClick = () => {
    console.log("Button clicked!");
  };

  return (
    <UserProfile
      name="John Doe"
      age={28}
      isActive={true}
      hobbies={["Reading", "Coding", "Gaming"]}
      address={{ city: "New York", country: "USA" }}
      onClick={handleClick}
    />
  );
}
```

## Children Prop

The `children` prop allows you to pass content between component tags:

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <div className="card-content">
        {children}
      </div>
    </div>
  );
}

// Usage
function App() {
  return (
    <Card title="My Card">
      <p>This is the card content.</p>
      <button>Action</button>
    </Card>
  );
}
```

## Props Validation with PropTypes

For type checking (optional but recommended):

```jsx
import PropTypes from 'prop-types';

function Greeting({ name, age }) {
  return (
    <div>
      <h2>Hello, {name}!</h2>
      <p>You are {age} years old.</p>
    </div>
  );
}

Greeting.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number.isRequired
};
```

## Key Points to Remember

1. **Props are read-only**: Never modify props inside a component
2. **Props flow down**: Data flows from parent to child
3. **Props can be any type**: Strings, numbers, objects, arrays, functions, etc.
4. **Use destructuring**: Makes code cleaner and more readable
5. **Set defaults**: Use default values for optional props

## Common Mistakes

```jsx
// ❌ WRONG: Trying to modify props
function BadComponent({ count }) {
  count = count + 1; // This won't work!
  return <div>{count}</div>;
}

// ✅ CORRECT: Use state if you need to modify values
function GoodComponent({ initialCount }) {
  const [count, setCount] = useState(initialCount);
  return <div>{count}</div>;
}
```

## Next Steps

- Learn about [State](./03-state.md)
- Learn about [Event Handling](./04-event-handling.md)
- Learn about [Conditional Rendering](./05-conditional-rendering.md)

