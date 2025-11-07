# Lists and Keys in React

## Rendering Lists

In React, you can render lists of elements using JavaScript's `map()` function:

```jsx
function NumberList({ numbers }) {
  return (
    <ul>
      {numbers.map(number => (
        <li key={number}>{number}</li>
      ))}
    </ul>
  );
}

// Usage
<NumberList numbers={[1, 2, 3, 4, 5]} />
```

## Why Keys are Important

Keys help React identify which items have changed, been added, or removed. They should be unique among siblings.

```jsx
// ❌ WRONG: No key
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li>{todo.text}</li>
      ))}
    </ul>
  );
}

// ✅ CORRECT: With key
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

## Choosing Keys

### Best: Unique IDs

```jsx
const todos = [
  { id: 1, text: 'Learn React' },
  { id: 2, text: 'Build App' },
  { id: 3, text: 'Deploy' }
];

function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

### Acceptable: Index (Only if list is static)

```jsx
// Only use index if:
// 1. List items don't have unique IDs
// 2. List is never reordered
// 3. Items are never added/removed from middle
function StaticList({ items }) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item}</li>
      ))}
    </ul>
  );
}
```

### Avoid: Index for Dynamic Lists

```jsx
// ❌ BAD: Using index for dynamic list
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>
          {todo.text}
          <button onClick={() => removeTodo(index)}>Remove</button>
        </li>
      ))}
    </ul>
  );
}
// Problem: If you remove the first item, all keys shift!
```

## Rendering Complex Lists

```jsx
function ProductList({ products }) {
  return (
    <div className="product-list">
      {products.map(product => (
        <div key={product.id} className="product-card">
          <h3>{product.name}</h3>
          <p>${product.price}</p>
          <p>{product.description}</p>
          <button>Add to Cart</button>
        </div>
      ))}
    </div>
  );
}
```

## Filtering Lists

```jsx
function TodoList({ todos, filter }) {
  const filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true; // 'all'
  });
  
  return (
    <ul>
      {filteredTodos.map(todo => (
        <li key={todo.id}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
```

## Sorting Lists

```jsx
function SortedList({ items }) {
  const sortedItems = [...items].sort((a, b) => 
    a.name.localeCompare(b.name)
  );
  
  return (
    <ul>
      {sortedItems.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

## Conditional Rendering in Lists

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          <h3>{user.name}</h3>
          {user.isAdmin && <span className="badge">Admin</span>}
          {user.email && <p>{user.email}</p>}
        </li>
      ))}
    </ul>
  );
}
```

## Nested Lists

```jsx
function CategoryList({ categories }) {
  return (
    <div>
      {categories.map(category => (
        <div key={category.id}>
          <h2>{category.name}</h2>
          <ul>
            {category.items.map(item => (
              <li key={item.id}>{item.name}</li>
            ))}
          </ul>
        </div>
      ))}
    </div>
  );
}
```

## Keys Must Be Unique Among Siblings

```jsx
// ❌ WRONG: Duplicate keys
function BadList({ items }) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.category}>{item.name}</li>
        // If multiple items have same category, keys duplicate!
      ))}
    </ul>
  );
}

// ✅ CORRECT: Unique keys
function GoodList({ items }) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

## Keys Don't Need to Be Globally Unique

Keys only need to be unique among siblings:

```jsx
function App() {
  const posts = [
    { id: 1, title: 'Post 1' },
    { id: 2, title: 'Post 2' }
  ];
  
  const comments = [
    { id: 1, text: 'Comment 1' },
    { id: 2, text: 'Comment 2' }
  ];
  
  return (
    <div>
      <ul>
        {posts.map(post => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
      <ul>
        {comments.map(comment => (
          <li key={comment.id}>{comment.text}</li>
        ))}
      </ul>
    </div>
  );
}
// Both lists can use id: 1, 2 because they're in different parent elements
```

## Extracting List Items into Components

```jsx
// List Item Component
function TodoItem({ todo, onToggle, onDelete }) {
  return (
    <li className={todo.completed ? 'completed' : ''}>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
      />
      <span>{todo.text}</span>
      <button onClick={() => onDelete(todo.id)}>Delete</button>
    </li>
  );
}

// List Component
function TodoList({ todos, onToggle, onDelete }) {
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={onToggle}
          onDelete={onDelete}
        />
      ))}
    </ul>
  );
}
```

## Empty Lists

```jsx
function TodoList({ todos }) {
  if (todos.length === 0) {
    return <p>No todos yet. Add one!</p>;
  }
  
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

## Performance: React.memo for List Items

For large lists, memoize list items:

```jsx
const TodoItem = React.memo(({ todo, onToggle }) => {
  return (
    <li onClick={() => onToggle(todo.id)}>
      {todo.text}
    </li>
  );
});

function TodoList({ todos, onToggle }) {
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem key={todo.id} todo={todo} onToggle={onToggle} />
      ))}
    </ul>
  );
}
```

## Common Mistakes

### 1. Using Array Index as Key for Dynamic Lists

```jsx
// ❌ BAD
{todos.map((todo, index) => (
  <TodoItem key={index} todo={todo} />
))}

// ✅ GOOD
{todos.map(todo => (
  <TodoItem key={todo.id} todo={todo} />
))}
```

### 2. Missing Keys

```jsx
// ❌ BAD
{items.map(item => <div>{item.name}</div>)}

// ✅ GOOD
{items.map(item => <div key={item.id}>{item.name}</div>)}
```

### 3. Keys in Wrong Place

```jsx
// ❌ BAD: Key on wrong element
function List({ items }) {
  return (
    <div>
      {items.map(item => (
        <div>
          <span key={item.id}>{item.name}</span>
        </div>
      ))}
    </div>
  );
}

// ✅ GOOD: Key on outermost element
function List({ items }) {
  return (
    <div>
      {items.map(item => (
        <div key={item.id}>
          <span>{item.name}</span>
        </div>
      ))}
    </div>
  );
}
```

## Key Points

1. **Always use keys**: For elements in lists
2. **Unique keys**: Keys must be unique among siblings
3. **Stable keys**: Don't change keys unnecessarily
4. **Avoid index**: Don't use index as key for dynamic lists
5. **Keys on outermost element**: Place key on the outermost element returned from map

## Next Steps

- Learn about [Forms](./07-forms.md)
- Learn about [Component Lifecycle](./08-component-lifecycle.md)
- Learn about [Hooks](./02-react-hooks/01-introduction-to-hooks.md)

