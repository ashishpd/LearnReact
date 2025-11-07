# Forms in React

## Controlled Components

In React, form elements are typically **controlled components**, meaning React controls their value through state.

## Basic Controlled Input

```jsx
function NameInput() {
  const [name, setName] = useState('');
  
  return (
    <input
      type="text"
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="Enter your name"
    />
  );
}
```

## Text Input

```jsx
function TextInput() {
  const [value, setValue] = useState('');
  
  const handleChange = (e) => {
    setValue(e.target.value);
  };
  
  return (
    <div>
      <input
        type="text"
        value={value}
        onChange={handleChange}
      />
      <p>You typed: {value}</p>
    </div>
  );
}
```

## Textarea

```jsx
function TextareaInput() {
  const [text, setText] = useState('');
  
  return (
    <textarea
      value={text}
      onChange={(e) => setText(e.target.value)}
      rows={4}
      cols={50}
    />
  );
}
```

## Select Dropdown

```jsx
function SelectInput() {
  const [selected, setSelected] = useState('');
  
  return (
    <select value={selected} onChange={(e) => setSelected(e.target.value)}>
      <option value="">Choose an option</option>
      <option value="option1">Option 1</option>
      <option value="option2">Option 2</option>
      <option value="option3">Option 3</option>
    </select>
  );
}
```

## Checkbox

```jsx
function CheckboxInput() {
  const [checked, setChecked] = useState(false);
  
  return (
    <label>
      <input
        type="checkbox"
        checked={checked}
        onChange={(e) => setChecked(e.target.checked)}
      />
      I agree to the terms
    </label>
  );
}
```

## Multiple Checkboxes

```jsx
function MultipleCheckboxes() {
  const [selected, setSelected] = useState([]);
  
  const handleChange = (value) => {
    setSelected(prev => 
      prev.includes(value)
        ? prev.filter(item => item !== value)
        : [...prev, value]
    );
  };
  
  return (
    <div>
      <label>
        <input
          type="checkbox"
          checked={selected.includes('option1')}
          onChange={() => handleChange('option1')}
        />
        Option 1
      </label>
      <label>
        <input
          type="checkbox"
          checked={selected.includes('option2')}
          onChange={() => handleChange('option2')}
        />
        Option 2
      </label>
    </div>
  );
}
```

## Radio Buttons

```jsx
function RadioInput() {
  const [selected, setSelected] = useState('');
  
  return (
    <div>
      <label>
        <input
          type="radio"
          value="option1"
          checked={selected === 'option1'}
          onChange={(e) => setSelected(e.target.value)}
        />
        Option 1
      </label>
      <label>
        <input
          type="radio"
          value="option2"
          checked={selected === 'option2'}
          onChange={(e) => setSelected(e.target.value)}
        />
        Option 2
      </label>
    </div>
  );
}
```

## Complete Form Example

```jsx
function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: '',
    newsletter: false
  });
  
  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Form submitted:', formData);
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="name">Name:</label>
        <input
          id="name"
          name="name"
          type="text"
          value={formData.name}
          onChange={handleChange}
          required
        />
      </div>
      
      <div>
        <label htmlFor="email">Email:</label>
        <input
          id="email"
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
          required
        />
      </div>
      
      <div>
        <label htmlFor="message">Message:</label>
        <textarea
          id="message"
          name="message"
          value={formData.message}
          onChange={handleChange}
          required
        />
      </div>
      
      <div>
        <label>
          <input
            type="checkbox"
            name="newsletter"
            checked={formData.newsletter}
            onChange={handleChange}
          />
          Subscribe to newsletter
        </label>
      </div>
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Form Validation

### Basic Validation

```jsx
function ValidatedForm() {
  const [formData, setFormData] = useState({
    email: '',
    password: ''
  });
  const [errors, setErrors] = useState({});
  
  const validate = () => {
    const newErrors = {};
    
    if (!formData.email) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(formData.email)) {
      newErrors.email = 'Email is invalid';
    }
    
    if (!formData.password) {
      newErrors.password = 'Password is required';
    } else if (formData.password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    if (validate()) {
      console.log('Form is valid:', formData);
    }
  };
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
    // Clear error when user starts typing
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: '' }));
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Email:</label>
        <input
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
        />
        {errors.email && <span className="error">{errors.email}</span>}
      </div>
      
      <div>
        <label>Password:</label>
        <input
          name="password"
          type="password"
          value={formData.password}
          onChange={handleChange}
        />
        {errors.password && <span className="error">{errors.password}</span>}
      </div>
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Uncontrolled Components

Sometimes you might want to use uncontrolled components (using refs):

```jsx
function UncontrolledForm() {
  const nameRef = useRef();
  const emailRef = useRef();
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Name:', nameRef.current.value);
    console.log('Email:', emailRef.current.value);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} type="text" placeholder="Name" />
      <input ref={emailRef} type="email" placeholder="Email" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## File Input

```jsx
function FileInput() {
  const [file, setFile] = useState(null);
  
  const handleFileChange = (e) => {
    const selectedFile = e.target.files[0];
    setFile(selectedFile);
  };
  
  return (
    <div>
      <input
        type="file"
        onChange={handleFileChange}
        accept="image/*"
      />
      {file && <p>Selected: {file.name}</p>}
    </div>
  );
}
```

## Form Reset

```jsx
function ResettableForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: ''
  });
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
    // Reset form
    setFormData({ name: '', email: '' });
  };
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={formData.name}
        onChange={handleChange}
      />
      <input
        name="email"
        value={formData.email}
        onChange={handleChange}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Custom Hooks for Forms

```jsx
function useForm(initialValues) {
  const [values, setValues] = useState(initialValues);
  
  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setValues(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };
  
  const reset = () => {
    setValues(initialValues);
  };
  
  return { values, handleChange, reset };
}

// Usage
function MyForm() {
  const { values, handleChange, reset } = useForm({
    name: '',
    email: ''
  });
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(values);
    reset();
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={values.name}
        onChange={handleChange}
      />
      <input
        name="email"
        value={values.email}
        onChange={handleChange}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Key Points

1. **Controlled components**: React controls the value through state
2. **onChange handler**: Always provide onChange for controlled inputs
3. **value prop**: Always set the value prop for controlled inputs
4. **Form submission**: Use `e.preventDefault()` to handle submission
5. **Validation**: Validate on submit or onChange based on UX needs
6. **Multiple inputs**: Use a single state object for multiple inputs

## Common Mistakes

```jsx
// ❌ WRONG: Missing value prop
<input onChange={(e) => setName(e.target.value)} />

// ✅ CORRECT: Controlled input
<input value={name} onChange={(e) => setName(e.target.value)} />

// ❌ WRONG: Not preventing default
<form onSubmit={handleSubmit}>

// ✅ CORRECT: Prevent default
<form onSubmit={(e) => { e.preventDefault(); handleSubmit(); }}>
```

## Next Steps

- Learn about [Component Lifecycle](./08-component-lifecycle.md)
- Learn about [Hooks](./02-react-hooks/01-introduction-to-hooks.md)
- Learn about [useEffect](./02-react-hooks/02-useeffect.md)

