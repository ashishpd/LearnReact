# React & Next.js Interview Questions (150 Questions)

## React Fundamentals (Questions 1-50)

### 1. What is React?
**A)** A database management system  
**B)** A JavaScript library for building user interfaces  
**C)** A CSS framework  
**D)** A backend framework  

**Answer: B**  
**Explanation:** React is a JavaScript library created by Facebook for building user interfaces, particularly web applications. It focuses on the view layer and uses a component-based architecture.

---

### 2. What is JSX?
**A)** A JavaScript extension that allows HTML-like syntax  
**B)** A templating language  
**C)** A CSS preprocessor  
**D)** A database query language  

**Answer: A**  
**Explanation:** JSX (JavaScript XML) is a syntax extension that allows you to write HTML-like code in JavaScript. It gets transpiled to `React.createElement()` calls.

---

### 3. What is the correct way to write a component in React?
**A)** `function Component() { return <div>Hello</div>; }`  
**B)** `component Component() { return <div>Hello</div>; }`  
**C)** `const Component = () => { return <div>Hello</div>; }`  
**D)** Both A and C  

**Answer: D**  
**Explanation:** Both function declarations and arrow functions can be used to create React components. Both are valid and commonly used.

---

### 4. What are props in React?
**A)** Internal state of a component  
**B)** Data passed from parent to child components  
**C)** Methods defined in a component  
**D)** CSS styles  

**Answer: B**  
**Explanation:** Props (properties) are read-only data passed from parent components to child components. They allow components to be reusable and configurable.

---

### 5. Can you modify props inside a component?
**A)** Yes, always  
**B)** No, props are read-only  
**C)** Only in class components  
**D)** Only with special methods  

**Answer: B**  
**Explanation:** Props are immutable and read-only. You should never modify props directly. If you need to change data, use state instead.

---

### 6. What is state in React?
**A)** Props passed to a component  
**B)** Data that can change over time in a component  
**C)** CSS styles  
**D)** External API data  

**Answer: B**  
**Explanation:** State is data that can change over time. When state changes, React re-renders the component to reflect the new data.

---

### 7. Which hook is used to add state to functional components?
**A)** `useEffect`  
**B)** `useState`  
**C)** `useContext`  
**D)** `useRef`  

**Answer: B**  
**Explanation:** `useState` is the hook used to add state to functional components. It returns the current state value and a function to update it.

---

### 8. What is the correct way to update state?
**A)** `state = newValue`  
**B)** `setState(newValue)`  
**C)** `useState(newValue)`  
**D)** `setState` function returned from `useState`  

**Answer: D**  
**Explanation:** When using `useState`, you get a setter function (commonly named `setState`). You call this function to update state: `setState(newValue)`.

---

### 9. What happens when you call `setState` or a state setter function?
**A)** State updates immediately  
**B)** Component re-renders  
**C)** Nothing happens  
**D)** Both A and B  

**Answer: B**  
**Explanation:** When state is updated, React schedules a re-render of the component. State updates are asynchronous and batched for performance.

---

### 10. What is the Virtual DOM?
**A)** A real DOM element  
**B)** A JavaScript representation of the DOM  
**C)** A database  
**D)** A CSS framework  

**Answer: B**  
**Explanation:** The Virtual DOM is a JavaScript representation of the real DOM. React uses it to efficiently update the actual DOM by comparing changes.

---

### 11. What is the purpose of keys in React lists?
**A)** To add styling  
**B)** To help React identify which items have changed  
**C)** To add event handlers  
**D)** To add CSS classes  

**Answer: B**  
**Explanation:** Keys help React identify which items have changed, been added, or removed. They should be unique among siblings.

---

### 12. What should you use as a key in a list?
**A)** Array index (always)  
**B)** A unique, stable identifier  
**C)** Random numbers  
**D)** Component names  

**Answer: B**  
**Explanation:** Keys should be unique and stable identifiers. Using array index is acceptable only if the list is static and never reordered.

---

### 13. What is event handling in React?
**A)** Managing database events  
**B)** Handling user interactions like clicks and input  
**C)** Managing server events  
**D)** Managing file system events  

**Answer: B**  
**Explanation:** Event handling in React allows you to respond to user interactions like clicks, form submissions, and input changes.

---

### 14. How do you handle events in React?
**A)** `onclick="handler()"`  
**B)** `onClick={handler}`  
**C)** `addEventListener`  
**D)** Both B and C  

**Answer: B**  
**Explanation:** React uses camelCase event names (e.g., `onClick`) and passes function references, not strings. You write `onClick={handler}` not `onClick="handler()"`.

---

### 15. What is a controlled component?
**A)** A component with state  
**B)** A form element whose value is controlled by React state  
**C)** A component with props  
**D)** A class component  

**Answer: B**  
**Explanation:** A controlled component is a form element (input, textarea, select) whose value is controlled by React state through the `value` prop.

---

### 16. What is conditional rendering?
**A)** Rendering components based on conditions  
**B)** Rendering all components always  
**C)** Rendering only class components  
**D)** Rendering only functional components  

**Answer: A**  
**Explanation:** Conditional rendering allows you to display different UI based on conditions using if/else, ternary operators, or logical &&.

---

### 17. Which operator is commonly used for conditional rendering?
**A)** `||`  
**B)** `&&`  
**C)** `??`  
**D)** All of the above  

**Answer: D**  
**Explanation:** All these operators can be used for conditional rendering, though `&&` and ternary (`? :`) are most common.

---

### 18. What is the purpose of `useEffect`?
**A)** To manage state  
**B)** To perform side effects  
**C)** To create refs  
**D)** To access context  

**Answer: B**  
**Explanation:** `useEffect` is used to perform side effects like data fetching, subscriptions, or manually changing the DOM.

---

### 19. When does `useEffect` run?
**A)** Only on mount  
**B)** On every render  
**C)** Depends on the dependency array  
**D)** Never  

**Answer: C**  
**Explanation:** `useEffect` runs based on its dependency array: no array = every render, empty array = once on mount, with dependencies = when dependencies change.

---

### 20. What is the cleanup function in `useEffect`?
**A)** A function that runs before the effect  
**B)** A function returned from the effect for cleanup  
**C)** A function that prevents the effect  
**D)** A function that optimizes the effect  

**Answer: B**  
**Explanation:** The cleanup function is returned from `useEffect` and runs before the effect runs again or when the component unmounts. It's used to clean up subscriptions, timers, etc.

---

### 21. What is `useContext` used for?
**A)** Managing state  
**B)** Accessing React Context values  
**C)** Creating refs  
**D)** Performing side effects  

**Answer: B**  
**Explanation:** `useContext` is used to access values from React Context, allowing you to share data across the component tree without prop drilling.

---

### 22. What is `useRef` used for?
**A)** Managing state  
**B)** Accessing DOM elements or storing mutable values  
**C)** Performing side effects  
**D)** Accessing context  

**Answer: B**  
**Explanation:** `useRef` is primarily used to access DOM elements directly or to store mutable values that don't trigger re-renders.

---

### 23. What is the difference between `useState` and `useRef`?
**A)** No difference  
**B)** `useState` triggers re-renders, `useRef` doesn't  
**C)** `useRef` triggers re-renders, `useState` doesn't  
**D)** They're the same  

**Answer: B**  
**Explanation:** `useState` triggers re-renders when updated, while `useRef` stores mutable values that persist across renders without causing re-renders.

---

### 24. What are the rules of hooks?
**A)** Only call hooks at the top level  
**B)** Only call hooks from React functions  
**C)** Both A and B  
**D)** No rules  

**Answer: C**  
**Explanation:** Hooks must be called at the top level (not in loops, conditions, or nested functions) and only from React functional components or custom hooks.

---

### 25. Can you call hooks conditionally?
**A)** Yes, always  
**B)** No, never  
**C)** Only in class components  
**D)** Only with special syntax  

**Answer: B**  
**Explanation:** Hooks must always be called in the same order on every render. Calling them conditionally violates the rules of hooks and can cause bugs.

---

### 26. What is a custom hook?
**A)** A built-in React hook  
**B)** A JavaScript function that starts with "use" and can call other hooks  
**C)** A class component method  
**D)** A prop  

**Answer: B**  
**Explanation:** A custom hook is a JavaScript function that starts with "use" and can call other hooks. It allows you to extract and reuse stateful logic.

---

### 27. What is `useMemo` used for?
**A)** Memoizing functions  
**B)** Memoizing expensive calculations  
**C)** Memoizing components  
**D)** All of the above  

**Answer: B**  
**Explanation:** `useMemo` is used to memoize the result of expensive calculations, only recalculating when dependencies change.

---

### 28. What is `useCallback` used for?
**A)** Memoizing values  
**B)** Memoizing functions  
**C)** Memoizing components  
**D)** Memoizing state  

**Answer: B**  
**Explanation:** `useCallback` is used to memoize functions, returning the same function reference unless dependencies change.

---

### 29. When should you use `useMemo`?
**A)** Always  
**B)** For expensive calculations  
**C)** For simple calculations  
**D)** Never  

**Answer: B**  
**Explanation:** `useMemo` should be used for expensive calculations or when you need stable references for dependencies. Don't overuse it for simple calculations.

---

### 30. What is prop drilling?
**A)** Passing props through multiple component levels  
**B)** Drilling into component internals  
**C)** A performance optimization  
**D)** A bug  

**Answer: A**  
**Explanation:** Prop drilling is passing props through multiple component levels to reach a deeply nested component. Context can help avoid this.

---

### 31. What is the purpose of React Context?
**A)** To manage state locally  
**B)** To share data across the component tree without prop drilling  
**C)** To optimize performance  
**D)** To handle events  

**Answer: B**  
**Explanation:** React Context provides a way to share data across the component tree without having to pass props down manually at every level.

---

### 32. What is the difference between props and state?
**A)** No difference  
**B)** Props are passed from parent, state is managed internally  
**C)** State is passed from parent, props are managed internally  
**D)** They're the same thing  

**Answer: B**  
**Explanation:** Props are passed from parent components and are read-only. State is managed internally by the component and can be updated.

---

### 33. What is the component lifecycle?
**A)** The stages a component goes through  
**B)** Mounting, updating, and unmounting  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** The component lifecycle refers to the stages a component goes through: mounting (creation), updating (re-rendering), and unmounting (removal).

---

### 34. What happens during component mounting?
**A)** Component is created and inserted into DOM  
**B)** Component is removed  
**C)** Component state changes  
**D)** Component props change  

**Answer: A**  
**Explanation:** Mounting is when a component is created and inserted into the DOM for the first time.

---

### 35. What happens during component unmounting?
**A)** Component is created  
**B)** Component is removed from DOM  
**C)** Component state changes  
**D)** Component props change  

**Answer: B**  
**Explanation:** Unmounting is when a component is removed from the DOM. This is when cleanup should happen (clearing timers, canceling requests, etc.).

---

### 36. What is a fragment in React?
**A)** A DOM element  
**B)** A way to group elements without adding extra DOM nodes  
**C)** A component  
**D)** A hook  

**Answer: B**  
**Explanation:** Fragments allow you to group multiple elements without adding an extra DOM node. You can use `<React.Fragment>` or `<>...</>`.

---

### 37. What is the purpose of `React.memo`?
**A)** To memoize state  
**B)** To memoize a component and prevent unnecessary re-renders  
**C)** To memoize props  
**D)** To memoize functions  

**Answer: B**  
**Explanation:** `React.memo` is a higher-order component that memoizes a component, preventing re-renders if props haven't changed.

---

### 38. What is a Higher-Order Component (HOC)?
**A)** A component  
**B)** A function that takes a component and returns a new component  
**C)** A hook  
**D)** A prop  

**Answer: B**  
**Explanation:** A Higher-Order Component is a function that takes a component and returns a new component with additional functionality.

---

### 39. What is an error boundary?
**A)** A component that catches JavaScript errors  
**B)** A try-catch block  
**C)** A hook  
**D)** A prop  

**Answer: A**  
**Explanation:** Error boundaries are React components that catch JavaScript errors anywhere in the child component tree and display a fallback UI.

---

### 40. Can functional components be error boundaries?
**A)** Yes  
**B)** No, only class components  
**C)** Only with special syntax  
**D)** Sometimes  

**Answer: B**  
**Explanation:** Currently, error boundaries must be class components. Functional components cannot be error boundaries, though you can use a class component wrapper.

---

### 41. What does `dangerouslySetInnerHTML` do?
**A)** Sets inner HTML safely  
**B)** Sets inner HTML (use with caution)  
**C)** Prevents XSS attacks  
**D)** Validates HTML  

**Answer: B**  
**Explanation:** `dangerouslySetInnerHTML` allows you to set HTML directly. It's named "dangerously" because it can expose you to XSS attacks if not used carefully.

---

### 42. What is the purpose of `key` prop?
**A)** To add styling  
**B)** To help React identify elements in lists  
**C)** To add event handlers  
**D)** To add CSS classes  

**Answer: B**  
**Explanation:** The `key` prop helps React identify which items have changed, been added, or removed in lists, improving performance and correctness.

---

### 43. What happens if you don't provide a `key` in a list?
**A)** Nothing  
**B)** React shows a warning  
**C)** The app crashes  
**D)** Performance improves  

**Answer: B**  
**Explanation:** React will show a warning in the console if you don't provide keys in lists. The app will still work but may have bugs with list updates.

---

### 44. What is the difference between `useState` and `useReducer`?
**A)** No difference  
**B)** `useState` is for simple state, `useReducer` is for complex state logic  
**C)** `useReducer` is for simple state, `useState` is for complex state  
**D)** They're the same  

**Answer: B**  
**Explanation:** `useState` is simpler and good for basic state. `useReducer` is better for complex state logic with multiple sub-values or when the next state depends on the previous one.

---

### 45. What is server-side rendering (SSR)?
**A)** Rendering on the client  
**B)** Rendering on the server  
**C)** Rendering in the browser  
**D)** Not rendering at all  

**Answer: B**  
**Explanation:** Server-side rendering means rendering React components on the server and sending HTML to the client, improving initial load time and SEO.

---

### 46. What is the purpose of `forwardRef`?
**A)** To create refs  
**B)** To pass refs to child components  
**C)** To access refs  
**D)** To delete refs  

**Answer: B**  
**Explanation:** `forwardRef` allows a component to receive a ref and pass it to a child component, which is useful for accessing DOM elements.

---

### 47. What is `useImperativeHandle`?
**A)** A hook to create refs  
**B)** A hook to customize the ref value exposed to parent components  
**C)** A hook to access refs  
**D)** A hook to delete refs  

**Answer: B**  
**Explanation:** `useImperativeHandle` is used with `forwardRef` to customize what value is exposed to parent components when they use a ref.

---

### 48. What is code splitting?
**A)** Splitting code into multiple files  
**B)** Loading code only when needed  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** Code splitting is splitting your code into smaller chunks and loading them only when needed, improving initial load time.

---

### 49. How do you implement code splitting in React?
**A)** `React.lazy()` and `Suspense`  
**B)** `import()`  
**C)** Both A and B  
**D)** Manual splitting  

**Answer: C**  
**Explanation:** You can use `React.lazy()` with `Suspense` or dynamic `import()` statements to implement code splitting in React.

---

### 50. What is `Suspense` used for?
**A)** To handle loading states  
**B)** To handle errors  
**C)** To handle both loading and errors  
**D)** To handle state  

**Answer: A**  
**Explanation:** `Suspense` is used to handle loading states when using `React.lazy()` for code splitting or when fetching data.

---

## React Hooks & Advanced (Questions 51-100)

### 51. What is the order of execution when multiple `useEffect` hooks are present?
**A)** Random order  
**B)** Reverse order  
**C)** The order they're defined  
**D)** Alphabetical order  

**Answer: C**  
**Explanation:** `useEffect` hooks run in the order they're defined in the component, both for the effect and cleanup functions.

---

### 52. Can you use hooks in class components?
**A)** Yes, always  
**B)** No, never  
**C)** Only with special syntax  
**D)** Only some hooks  

**Answer: B**  
**Explanation:** Hooks can only be used in functional components or custom hooks. They cannot be used in class components.

---

### 53. What is the purpose of the dependency array in `useEffect`?
**A)** To specify when the effect should run  
**B)** To optimize performance  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** The dependency array controls when the effect runs (only when dependencies change) and helps optimize performance by preventing unnecessary effect runs.

---

### 54. What happens if you omit the dependency array in `useEffect`?
**A)** Effect runs once  
**B)** Effect never runs  
**C)** Effect runs on every render  
**D)** Error occurs  

**Answer: C**  
**Explanation:** If you omit the dependency array, the effect runs after every render, which can cause performance issues.

---

### 55. What is the difference between `useEffect` and `useLayoutEffect`?
**A)** No difference  
**B)** `useLayoutEffect` runs synchronously before browser paint  
**C)** `useEffect` runs synchronously  
**D)** They're the same  

**Answer: B**  
**Explanation:** `useLayoutEffect` runs synchronously after all DOM mutations but before the browser paints, while `useEffect` runs asynchronously after paint.

---

### 56. When should you use `useLayoutEffect`?
**A)** Always  
**B)** When you need to read layout and synchronously re-render  
**C)** Never  
**D)** For API calls  

**Answer: B**  
**Explanation:** Use `useLayoutEffect` when you need to read layout from the DOM and synchronously re-render to avoid visual flicker.

---

### 57. What is the purpose of `useId`?
**A)** To generate unique IDs for components  
**B)** To generate unique IDs for accessibility attributes  
**C)** To generate random numbers  
**D)** To generate keys  

**Answer: B**  
**Explanation:** `useId` generates unique IDs that are stable across server and client renders, useful for accessibility attributes like `id` and `htmlFor`.

---

### 58. What is `useTransition` used for?
**A)** To mark state updates as transitions  
**B)** To handle animations  
**C)** To handle routing  
**D)** To handle forms  

**Answer: A**  
**Explanation:** `useTransition` allows you to mark state updates as transitions, keeping the UI responsive during non-urgent updates.

---

### 59. What is `useDeferredValue` used for?
**A)** To defer state updates  
**B)** To defer a value update  
**C)** To optimize rendering  
**D)** All of the above  

**Answer: B  
**Explanation:** `useDeferredValue` defers updating a value, allowing urgent updates to interrupt the deferred update, useful for keeping the UI responsive.

---

### 60. Can you use multiple state variables in one component?
**A)** No, only one  
**B)** Yes, multiple `useState` calls  
**C)** Only in class components  
**D)** Only with `useReducer`  

**Answer: B**  
**Explanation:** You can use multiple `useState` calls in one component to manage different pieces of state independently.

---

### 61. What is the purpose of functional updates in `useState`?
**A)** To update state  
**B)** To update state based on previous state  
**C)** To optimize performance  
**D)** To prevent re-renders  

**Answer: B**  
**Explanation:** Functional updates (e.g., `setCount(prev => prev + 1)`) allow you to update state based on the previous state value, which is important when state updates depend on the previous value.

---

### 62. When should you use functional updates?
**A)** Always  
**B)** When the new state depends on the previous state  
**C)** Never  
**D)** Only for objects  

**Answer: B**  
**Explanation:** Use functional updates when the new state value depends on the previous state value, especially in closures or when updates might be batched.

---

### 63. What is the purpose of `useMemo` dependency array?
**A)** To specify when to recalculate  
**B)** To optimize performance  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** The dependency array in `useMemo` specifies when the memoized value should be recalculated, helping optimize performance.

---

### 64. What happens if you don't provide a dependency array to `useMemo`?
**A)** Value is memoized forever  
**B)** Value is recalculated on every render  
**C)** Error occurs  
**D)** Value is never calculated  

**Answer: B**  
**Explanation:** Without a dependency array, `useMemo` recalculates the value on every render, defeating its purpose.

---

### 65. What is the difference between `useMemo` and `useCallback`?
**A)** No difference  
**B)** `useMemo` memoizes values, `useCallback` memoizes functions  
**C)** `useCallback` memoizes values, `useMemo` memoizes functions  
**D)** They're the same  

**Answer: B**  
**Explanation:** `useMemo` memoizes the result of a computation (a value), while `useCallback` memoizes a function itself.

---

### 66. When should you use `useCallback`?
**A)** Always  
**B)** When passing functions to memoized child components  
**C)** Never  
**D)** Only for expensive functions  

**Answer: B**  
**Explanation:** Use `useCallback` when you need stable function references, particularly when passing functions to memoized child components.

---

### 67. What is the purpose of custom hooks?
**A)** To create new built-in hooks  
**B)** To extract and reuse stateful logic  
**C)** To replace components  
**D)** To optimize performance  

**Answer: B**  
**Explanation:** Custom hooks allow you to extract component logic into reusable functions, making it easy to share stateful logic between components.

---

### 68. What naming convention should custom hooks follow?
**A)** Start with "hook"  
**B)** Start with "use"  
**C)** Start with "custom"  
**D)** No convention  

**Answer: B**  
**Explanation:** Custom hooks must start with "use" (e.g., `useCounter`, `useFetch`) so React can identify them as hooks and apply the rules of hooks.

---

### 69. Can custom hooks call other hooks?
**A)** No, never  
**B)** Yes, that's the point  
**C)** Only built-in hooks  
**D)** Only other custom hooks  

**Answer: B**  
**Explanation:** Custom hooks can and should call other hooks. This is one of their main purposes - to compose hooks together.

---

### 70. What is the purpose of `useRef` for storing values?
**A)** To trigger re-renders  
**B)** To store mutable values that don't trigger re-renders  
**C)** To store state  
**D)** To store props  

**Answer: B**  
**Explanation:** `useRef` can store mutable values that persist across renders without causing re-renders when updated, useful for timers, previous values, etc.

---

### 71. What is the difference between `useRef` and `useState`?
**A)** No difference  
**B)** `useRef` doesn't trigger re-renders, `useState` does  
**C)** `useState` doesn't trigger re-renders, `useRef` does  
**D)** They're the same  

**Answer: B**  
**Explanation:** The main difference is that updating `useRef.current` doesn't trigger a re-render, while updating state with `useState` does.

---

### 72. Can you read `ref.current` during render?
**A)** Yes, always  
**B)** No, never  
**C)** Only in `useEffect`  
**D)** Only for initialization  

**Answer: D**  
**Explanation:** You can read `ref.current` during render only for initialization. Reading it during render for other purposes is not recommended as it can cause inconsistencies.

---

### 73. What is the purpose of `useContext`?
**A)** To create context  
**B)** To provide context  
**C)** To consume context values  
**D)** To delete context  

**Answer: C**  
**Explanation:** `useContext` is used to consume (read) values from a React Context that was created with `createContext` and provided with a `Provider`.

---

### 74. What happens if you use `useContext` outside a Provider?
**A)** Error occurs  
**B)** Returns `undefined`  
**C)** Returns the default value  
**D)** Returns `null`  

**Answer: C**  
**Explanation:** If `useContext` is used outside a Provider, it returns the default value that was passed to `createContext`.

---

### 75. How do you prevent unnecessary re-renders with Context?
**A)** Split contexts  
**B)** Memoize context values  
**C)** Both A and B  
**D)** Use props instead  

**Answer: C**  
**Explanation:** To prevent unnecessary re-renders, you can split contexts (separate contexts for different values) and memoize context values using `useMemo`.

---

### 76. What is the purpose of `React.memo`?
**A)** To memoize state  
**B)** To memoize a component  
**C)** To memoize props  
**D)** To memoize functions  

**Answer: B**  
**Explanation:** `React.memo` is a higher-order component that memoizes a component, preventing re-renders if props haven't changed (shallow comparison).

---

### 77. How does `React.memo` work?
**A)** Deep comparison of props  
**B)** Shallow comparison of props  
**C)** No comparison  
**D)** Compares state  

**Answer: B**  
**Explanation:** `React.memo` does a shallow comparison of props. If props haven't changed, it skips re-rendering the component.

---

### 78. What is a render prop?
**A)** A prop that is a function returning JSX  
**B)** A prop that is a component  
**C)** A prop that is a string  
**D)** A prop that is a number  

**Answer: A**  
**Explanation:** A render prop is a pattern where a component receives a function as a prop that returns JSX, allowing for flexible component composition.

---

### 79. What is the children prop?
**A)** A special prop for child components  
**B)** Content passed between component tags  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** `children` is a special prop that contains content passed between component tags, allowing for component composition.

---

### 80. What is the purpose of `React.cloneElement`?
**A)** To clone a component  
**B)** To clone an element and add/modify props  
**C)** To delete an element  
**D)** To move an element  

**Answer: B**  
**Explanation:** `React.cloneElement` clones a React element and allows you to add or modify its props, useful for adding props to children.

---

### 81. What is the purpose of `React.createElement`?
**A)** To create DOM elements  
**B)** To create React elements  
**C)** To create components  
**D)** To create hooks  

**Answer: B**  
**Explanation:** `React.createElement` creates React elements. JSX is syntactic sugar that compiles to `React.createElement` calls.

---

### 82. What is the purpose of portals?
**A)** To render components in a different DOM node  
**B)** To optimize performance  
**C)** To handle routing  
**D)** To handle state  

**Answer: A**  
**Explanation:** Portals allow you to render children into a DOM node that exists outside the parent component's DOM hierarchy, useful for modals, tooltips, etc.

---

### 83. How do you create a portal?
**A)** `React.createPortal()`  
**B)** `React.portal()`  
**C)** `createPortal()`  
**D)** `portal()`  

**Answer: A**  
**Explanation:** You use `React.createPortal(children, domNode)` to create a portal that renders children into a different DOM node.

---

### 84. What is the purpose of `React.StrictMode`?
**A)** To enable strict mode  
**B)** To identify potential problems  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** `React.StrictMode` is a tool for highlighting potential problems in an application. It doesn't render any visible UI but activates checks and warnings.

---

### 85. What does `React.StrictMode` help identify?
**A)** Unsafe lifecycles  
**B)** Legacy APIs  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** `React.StrictMode` helps identify unsafe lifecycles, legacy APIs, and other potential problems by running components twice in development.

---

### 86. What is the purpose of `React.lazy`?
**A)** To lazy load components  
**B)** To optimize performance  
**C)** Both A and B  
**D)** None of the above  

**Answer: C**  
**Explanation:** `React.lazy` allows you to lazy load components, loading them only when needed, which helps with code splitting and performance.

---

### 87. How do you use `React.lazy`?
**A)** `React.lazy(() => import('./Component'))`  
**B)** `lazy(() => import('./Component'))`  
**C)** `React.lazy(import('./Component'))`  
**D)** `lazy(import('./Component'))`  

**Answer: A  
**Explanation:** You use `React.lazy` with a function that returns a dynamic import: `React.lazy(() => import('./Component'))`.

---

### 88. What is the purpose of `Suspense`?
**A)** To handle loading states  
**B)** To handle errors  
**C)** To handle both  
**D)** To handle state  

**Answer: A  
**Explanation:** `Suspense` is used to handle loading states, showing a fallback UI while components are being loaded (with `React.lazy`) or data is being fetched.

---

### 89. Can you use multiple `Suspense` boundaries?
**A)** No, only one  
**B)** Yes, multiple  
**C)** Only in class components  
**D)** Only with hooks  

**Answer: B  
**Explanation:** You can use multiple `Suspense` boundaries at different levels of your component tree to handle loading states at different granularities.

---

### 90. What is the purpose of error boundaries?
**A)** To catch errors in event handlers  
**B)** To catch errors in render methods and lifecycle methods  
**C)** To catch all errors  
**D)** To prevent errors  

**Answer: B  
**Explanation:** Error boundaries catch JavaScript errors in render methods, lifecycle methods, and constructors of the whole tree below them, but not in event handlers.

---

### 91. Can error boundaries catch errors in event handlers?
**A)** Yes  
**B)** No  
**C)** Sometimes  
**D)** Only with special syntax  

**Answer: B  
**Explanation:** Error boundaries do not catch errors in event handlers. You need to use try-catch for event handler errors.

---

### 92. What is the purpose of `componentDidCatch`?
**A)** To catch errors  
**B)** To log errors  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** `componentDidCatch` is a lifecycle method in error boundaries that catches errors and allows you to log error information.

---

### 93. What is `getDerivedStateFromError`?
**A)** A hook  
**B)** A static method in error boundaries  
**C)** A prop  
**D)** A component  

**Answer: B  
**Explanation:** `getDerivedStateFromError` is a static method in error boundaries that updates state to render a fallback UI when an error occurs.

---

### 94. What is the purpose of `useReducer`?
**A)** To manage complex state logic  
**B)** To replace `useState`  
**C)** To optimize performance  
**D)** To handle events  

**Answer: A  
**Explanation:** `useReducer` is useful for managing complex state logic with multiple sub-values or when the next state depends on the previous one.

---

### 95. When should you use `useReducer` over `useState`?
**A)** Always  
**B)** When state logic is complex  
**C)** Never  
**D)** Only for arrays  

**Answer: B  
**Explanation:** Use `useReducer` when you have complex state logic with multiple sub-values or when the next state depends on the previous one.

---

### 96. What is the signature of `useReducer`?
**A)** `useReducer(reducer, initialState)`  
**B)** `useReducer(reducer, initialState, init)`  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** `useReducer` can take two or three arguments: `useReducer(reducer, initialState)` or `useReducer(reducer, initialState, init)`.

---

### 97. What is the purpose of the reducer function?
**A)** To reduce state  
**B)** To specify how state updates  
**C)** To optimize performance  
**D)** To handle events  

**Answer: B  
**Explanation:** The reducer function specifies how the state updates based on actions. It takes the current state and an action, and returns the new state.

---

### 98. What is the purpose of `useImperativeHandle`?
**A)** To create refs  
**B)** To customize ref value exposed to parent  
**C)** To access refs  
**D)** To delete refs  

**Answer: B  
**Explanation:** `useImperativeHandle` is used with `forwardRef` to customize what value is exposed to parent components when they use a ref.

---

### 99. What is the purpose of `useDebugValue`?
**A)** To debug values  
**B)** To display custom labels in React DevTools  
**C)** To log values  
**D)** To optimize values  

**Answer: B  
**Explanation:** `useDebugValue` is used to display custom labels for custom hooks in React DevTools, making debugging easier.

---

### 100. When should you use `useDebugValue`?
**A)** Always  
**B)** In custom hooks for DevTools  
**C)** Never  
**D)** Only in production  

**Answer: B  
**Explanation:** `useDebugValue` should be used in custom hooks to provide custom labels in React DevTools, making it easier to debug custom hooks.

---

## Next.js Fundamentals (Questions 101-150)

### 101. What is Next.js?
**A)** A React framework  
**B)** A database  
**C)** A CSS framework  
**D)** A backend language  

**Answer: A  
**Explanation:** Next.js is a React framework that provides server-side rendering, static site generation, and other features for building production-ready React applications.

---

### 102. What is the main advantage of Next.js?
**A)** Better performance  
**B)** Server-side rendering  
**C)** Built-in optimizations  
**D)** All of the above  

**Answer: D  
**Explanation:** Next.js provides better performance through server-side rendering, static site generation, automatic code splitting, image optimization, and many other built-in optimizations.

---

### 103. How does Next.js handle routing?
**A)** Manual configuration  
**B)** File-based routing  
**C)** Component-based routing  
**D)** URL-based routing  

**Answer: B  
**Explanation:** Next.js uses file-based routing, where files in the `pages` directory automatically become routes.

---

### 104. What file creates the home route (`/`) in Next.js?
**A)** `pages/home.js`  
**B)** `pages/index.js`  
**C)** `pages/root.js`  
**D)** `pages/app.js`  

**Answer: B  
**Explanation:** The `pages/index.js` file creates the home route (`/`) in Next.js.

---

### 105. How do you create a dynamic route in Next.js?
**A)** `pages/[id].js`  
**B)** `pages/{id}.js`  
**C)** `pages/:id.js`  
**D)** `pages/(id).js`  

**Answer: A  
**Explanation:** Dynamic routes in Next.js use square brackets: `pages/[id].js` creates a route like `/123` where `123` is the dynamic segment.

---

### 106. What is `getServerSideProps` used for?
**A)** Static generation  
**B)** Server-side rendering  
**C)** Client-side rendering  
**D)** API routes  

**Answer: B  
**Explanation:** `getServerSideProps` is used for server-side rendering, where the page is rendered on the server for each request.

---

### 107. What is `getStaticProps` used for?
**A)** Server-side rendering  
**B)** Static site generation  
**C)** Client-side rendering  
**D)** API routes  

**Answer: B  
**Explanation:** `getStaticProps` is used for static site generation, where pages are pre-rendered at build time.

---

### 108. What is `getStaticPaths` used for?
**A)** Static generation of dynamic routes  
**B)** Server-side rendering  
**C)** API routes  
**D)** Client-side rendering  

**Answer: A  
**Explanation:** `getStaticPaths` is used with `getStaticProps` to specify which dynamic paths should be pre-rendered at build time.

---

### 109. What is ISR (Incremental Static Regeneration)?
**A)** Updating static pages after build  
**B)** Server-side rendering  
**C)** Client-side rendering  
**D)** API routes  

**Answer: A  
**Explanation:** ISR allows you to update static pages after build without rebuilding the entire site, using the `revalidate` option in `getStaticProps`.

---

### 110. How do you navigate between pages in Next.js?
**A)** `<a>` tags  
**B)** `Link` component  
**C)** Both A and B  
**D)** `router.push()`  

**Answer: C  
**Explanation:** You can use the `Link` component for client-side navigation (recommended) or regular `<a>` tags, or programmatically with `router.push()`.

---

### 111. What is the purpose of the `Link` component?
**A)** To style links  
**B)** To enable client-side navigation  
**C)** To create external links  
**D)** To create buttons  

**Answer: B  
**Explanation:** The `Link` component enables client-side navigation between pages, providing faster navigation without full page reloads.

---

### 112. How do you access route parameters in Next.js?
**A)** `useParams()`  
**B)** `useRouter()`  
**C)** `router.query`  
**D)** Both B and C  

**Answer: D  
**Explanation:** You can access route parameters using `useRouter()` hook and then accessing `router.query` to get the dynamic route parameters.

---

### 113. Where do you create API routes in Next.js?
**A)** `api/` directory  
**B)** `pages/api/` directory  
**C)** `routes/` directory  
**D)** `server/` directory  

**Answer: B  
**Explanation:** API routes are created in the `pages/api/` directory, and files there automatically become API endpoints.

---

### 114. What is the signature of an API route handler?
**A)** `export default function handler(req, res)`  
**B)** `export function handler(req, res)`  
**C)** `function handler(req, res)`  
**D)** `handler(req, res)`  

**Answer: A  
**Explanation:** API route handlers are default exports with the signature `export default function handler(req, res)`.

---

### 115. How do you handle different HTTP methods in API routes?
**A)** Check `req.method`  
**B)** Use different files  
**C)** Use middleware  
**D)** All of the above  

**Answer: A  
**Explanation:** You check `req.method` to handle different HTTP methods (GET, POST, PUT, DELETE, etc.) in the same API route file.

---

### 116. What is the purpose of `next/image`?
**A)** To display images  
**B)** To optimize images automatically  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** The `next/image` component automatically optimizes images (lazy loading, responsive images, WebP conversion) while displaying them.

---

### 117. What is the purpose of `next/head`?
**A)** To add HTML head elements  
**B)** To style components  
**C)** To handle routing  
**D)** To handle state  

**Answer: A  
**Explanation:** The `Head` component from `next/head` allows you to add elements to the HTML `<head>` section, useful for SEO, meta tags, etc.

---

### 118. What is middleware in Next.js?
**A)** A component  
**B)** Code that runs before a request is completed  
**C)** A hook  
**D)** A prop  

**Answer: B  
**Explanation:** Middleware in Next.js runs before a request is completed and can modify the request/response, redirect, rewrite URLs, etc.

---

### 119. Where do you create middleware in Next.js?
**A)** `middleware.js` in root  
**B)** `pages/middleware.js`  
**C)** `api/middleware.js`  
**D)** `config/middleware.js`  

**Answer: A  
**Explanation:** Middleware is created in a `middleware.js` file in the root directory of your Next.js project.

---

### 120. What is the App Router in Next.js?
**A)** A new routing system in Next.js 13+  
**B)** The old routing system  
**C)** A component  
**D)** A hook  

**Answer: A  
**Explanation:** The App Router is a new routing system introduced in Next.js 13 that uses the `app` directory and React Server Components.

---

### 121. What is the difference between Pages Router and App Router?
**A)** No difference  
**B)** Pages Router uses `pages/`, App Router uses `app/`  
**C)** App Router uses `pages/`, Pages Router uses `app/`  
**D)** They're the same  

**Answer: B  
**Explanation:** Pages Router uses the `pages/` directory, while App Router (Next.js 13+) uses the `app/` directory with different conventions.

---

### 122. What are React Server Components?
**A)** Components that run on the server  
**B)** Components that run on the client  
**C)** Components that run on both  
**D)** A new component type  

**Answer: A  
**Explanation:** React Server Components are components that render on the server, reducing the JavaScript bundle sent to the client.

---

### 123. What is the purpose of `next.config.js`?
**A)** To configure Next.js  
**B)** To configure React  
**C)** To configure the build  
**D)** All of the above  

**Answer: D  
**Explanation:** `next.config.js` is used to configure Next.js settings, including build configuration, environment variables, redirects, rewrites, etc.

---

### 124. How do you add environment variables in Next.js?
**A)** `.env` file  
**B)** `.env.local` file  
**C)** Both A and B  
**D)** `config.js`  

**Answer: C  
**Explanation:** You can add environment variables in `.env` or `.env.local` files. Variables prefixed with `NEXT_PUBLIC_` are exposed to the browser.

---

### 125. What is the purpose of `NEXT_PUBLIC_` prefix?
**A)** To make variables public  
**B)** To expose variables to the browser  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** The `NEXT_PUBLIC_` prefix exposes environment variables to the browser, making them accessible in client-side code.

---

### 126. How do you deploy a Next.js app?
**A)** Vercel (recommended)  
**B)** Any Node.js hosting  
**C)** Both A and B  
**D)** Only Vercel  

**Answer: C  
**Explanation:** While Vercel (creators of Next.js) is recommended and easiest, you can deploy Next.js apps to any Node.js hosting platform.

---

### 127. What is the purpose of `next build`?
**A)** To start development server  
**B)** To create production build  
**C)** To run tests  
**D)** To lint code  

**Answer: B  
**Explanation:** `next build` creates an optimized production build of your Next.js application.

---

### 128. What is the purpose of `next start`?
**A)** To start development server  
**B)** To start production server  
**C)** To build the app  
**D)** To run tests  

**Answer: B  
**Explanation:** `next start` starts the production server after running `next build`.

---

### 129. What is the purpose of `next dev`?
**A)** To start development server  
**B)** To start production server  
**C)** To build the app  
**D)** To run tests  

**Answer: A  
**Explanation:** `next dev` starts the Next.js development server with hot reloading and other development features.

---

### 130. What is the purpose of `_app.js`?
**A)** To create the app  
**B)** To customize the App component  
**C)** To handle routing  
**D)** To handle state  

**Answer: B  
**Explanation:** `_app.js` allows you to customize the App component, useful for adding global styles, layouts, or providers.

---

### 131. What is the purpose of `_document.js`?
**A)** To customize the Document  
**B)** To customize HTML structure  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** `_document.js` allows you to customize the HTML document structure, useful for adding custom `<html>` or `<body>` tags.

---

### 132. What is the purpose of `404.js`?
**A)** To create a 404 page  
**B)** To handle errors  
**C)** Both A and B  
**D)** None of the above  

**Answer: A  
**Explanation:** `404.js` creates a custom 404 (Not Found) page that is displayed when a route doesn't exist.

---

### 133. What is the purpose of `_error.js`?
**A)** To create a 404 page  
**B)** To handle errors  
**C)** Both A and B  
**D)** None of the above  

**Answer: B  
**Explanation:** `_error.js` creates a custom error page that is displayed when an error occurs during rendering.

---

### 134. What is the difference between SSG and SSR?
**A)** No difference  
**B)** SSG pre-renders at build time, SSR renders on each request  
**C)** SSR pre-renders at build time, SSG renders on each request  
**D)** They're the same  

**Answer: B  
**Explanation:** SSG (Static Site Generation) pre-renders pages at build time, while SSR (Server-Side Rendering) renders pages on each request.

---

### 135. When should you use SSG?
**A)** For user-specific content  
**B)** For static content that doesn't change often  
**C)** For real-time data  
**D)** For authenticated pages  

**Answer: B  
**Explanation:** SSG is best for static content like blog posts, documentation, or marketing pages that don't change frequently.

---

### 136. When should you use SSR?
**A)** For static content  
**B)** For user-specific or frequently changing content  
**C)** For client-only content  
**D)** Never  

**Answer: B  
**Explanation:** SSR is best for user-specific content, frequently changing data, or content that requires authentication.

---

### 137. What is the purpose of `fallback` in `getStaticPaths`?
**A)** To specify fallback behavior  
**B)** To handle non-pre-rendered paths  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** The `fallback` option in `getStaticPaths` specifies how to handle paths that weren't pre-rendered: `false`, `'blocking'`, or `true`.

---

### 138. What does `fallback: false` mean?
**A)** Show 404 for non-pre-rendered paths  
**B)** Pre-render on-demand  
**C)** Show loading state  
**D)** Show error  

**Answer: A  
**Explanation:** `fallback: false` means that only pre-rendered paths are available, and any other path will show a 404 page.

---

### 139. What does `fallback: 'blocking'` mean?
**A)** Show 404 for non-pre-rendered paths  
**B)** Pre-render on-demand, user waits  
**C)** Show loading state  
**D)** Show error  

**Answer: B  
**Explanation:** `fallback: 'blocking'` means that non-pre-rendered paths will be generated on-demand, and the user waits for the page to be generated.

---

### 140. What does `fallback: true` mean?
**A)** Show 404 for non-pre-rendered paths  
**B)** Pre-render on-demand, user waits  
**C)** Show loading state, generate in background  
**D)** Show error  

**Answer: C  
**Explanation:** `fallback: true` means that a fallback version is shown immediately, and the page is generated in the background.

---

### 141. What is the purpose of `revalidate` in `getStaticProps`?
**A)** To enable ISR  
**B)** To specify revalidation time  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** The `revalidate` option in `getStaticProps` enables ISR and specifies how often (in seconds) the page should be regenerated.

---

### 142. How do you handle redirects in Next.js?
**A)** `next.config.js`  
**B)** `getStaticProps` or `getServerSideProps`  
**C)** Both A and B  
**D)** `middleware.js`  

**Answer: C  
**Explanation:** You can handle redirects in `next.config.js` for static redirects, or in `getStaticProps`/`getServerSideProps` for dynamic redirects, or in middleware.

---

### 143. How do you handle rewrites in Next.js?
**A)** `next.config.js`  
**B)** `middleware.js`  
**C)** Both A and B  
**D)** `getStaticProps`  

**Answer: C  
**Explanation:** You can handle rewrites in `next.config.js` for static rewrites or in `middleware.js` for dynamic rewrites.

---

### 144. What is the purpose of `next/link` prefetching?
**A)** To preload pages  
**B)** To optimize navigation  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** The `Link` component automatically prefetches linked pages in the background, making navigation faster.

---

### 145. How do you disable prefetching for a link?
**A)** `prefetch={false}`  
**B)** `noPrefetch`  
**C)** `disablePrefetch`  
**D)** Can't disable  

**Answer: A  
**Explanation:** You can disable prefetching by setting `prefetch={false}` on the `Link` component.

---

### 146. What is the purpose of `next/script`?
**A)** To add scripts  
**B)** To optimize script loading  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** The `Script` component from `next/script` allows you to add scripts with optimization strategies like lazy loading.

---

### 147. What is the purpose of `next/font`?
**A)** To add fonts  
**B)** To optimize font loading  
**C)** Both A and B  
**D)** None of the above  

**Answer: C  
**Explanation:** The `next/font` module allows you to add fonts with automatic optimization, including self-hosting and zero layout shift.

---

### 148. What is the purpose of API route middleware?
**A)** To handle authentication  
**B)** To handle CORS  
**C)** To handle logging  
**D)** All of the above  

**Answer: D  
**Explanation:** API route middleware can be used for authentication, CORS, logging, rate limiting, and other cross-cutting concerns.

---

### 149. How do you access query parameters in API routes?
**A)** `req.query`  
**B)** `req.params`  
**C)** `req.body`  
**D)** `req.headers`  

**Answer: A  
**Explanation:** Query parameters in API routes are accessed via `req.query`, while dynamic route parameters are in `req.query` as well (from the file name).

---

### 150. What is the purpose of `res.status()` in API routes?
**A)** To set HTTP status code  
**B)** To get status code  
**C)** To check status  
**D)** To delete status  

**Answer: A  
**Explanation:** `res.status(code)` sets the HTTP status code for the response in API routes.

---

## Conclusion

These 150 questions cover fundamental and advanced concepts in React and Next.js. Review the explanations to understand not just the correct answers, but the reasoning behind them. Good luck with your interviews!

