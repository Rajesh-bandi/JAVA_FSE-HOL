# ReactJS HOL 2 – Class Components (Student Management Portal)

## Objective
Create a React application called `StudentApp` that demonstrates **class-based components** by building a simple Student Management Portal with three separate components: `Home`, `About`, and `Contact`.

---

## Prerequisites

```bash
npx create-react-app StudentApp
cd StudentApp
npm start
```

---

## Class Components vs Function Components

React supports two ways to define components. This HOL focuses on **Class Components**.

| Feature | Class Component | Function Component |
|---------|----------------|--------------------|
| Syntax | ES6 class extending `React.Component` | Plain JavaScript function |
| State | `this.state` and `this.setState()` | `useState()` Hook |
| Lifecycle Methods | Yes (`componentDidMount`, etc.) | `useEffect()` Hook |
| `this` keyword | Required to access props/state | Not needed |
| Verbosity | More boilerplate | Concise and minimal |
| Modern Usage | Legacy / still valid | Preferred in modern React |
| `render()` method | **Required** – must return JSX | No render method; just return JSX |

> **Note:** Class components are still fully supported in React. Understanding them is essential for maintaining legacy codebases.

---

## The `render()` Method

Every class component **must** implement the `render()` method. It:
- Is called automatically whenever the component's state or props change.
- Must return **JSX** (or `null` if nothing should be rendered).
- Must be a **pure function** – no side effects inside `render()`.

```jsx
class MyComponent extends React.Component {
  render() {
    return <h1>Hello from MyComponent</h1>;
  }
}
```

---

## Component Composition

**Component Composition** is the practice of building complex UIs by combining smaller, simpler components. In this HOL, the `App` component **composes** `Home`, `About`, and `Contact` by importing and rendering all three inside it.

```
App
 |-- Home      (displays home welcome message)
 |-- About     (displays about welcome message)
 `-- Contact   (displays contact welcome message)
```

---

## File Structure

```
StudentApp/
`-- src/
    |-- App.js          <- Root component (composes Home, About, Contact)
    |-- Home.js         <- Home class component
    |-- About.js        <- About class component
    `-- Contact.js      <- Contact class component
```

---

## Code

### `src/Home.js`

```jsx
import React, { Component } from 'react';

class Home extends Component {
  render() {
    return (
      <div>
        <h2>Welcome to the Home Page</h2>
        <p>
          This is the Home section of the Student Management Portal.
          Here you can view your dashboard and recent activity.
        </p>
      </div>
    );
  }
}

export default Home;
```

**Explanation:**
- `import React, { Component } from 'react'` – Imports both React and the `Component` base class using destructuring.
- `class Home extends Component` – Declares a class component that inherits React's component behavior.
- `render()` – Required method; returns the JSX to display.
- `export default Home` – Makes this component available for import in other files.

---

### `src/About.js`

```jsx
import React, { Component } from 'react';

class About extends Component {
  render() {
    return (
      <div>
        <h2>Welcome to the About Page</h2>
        <p>
          This is the About section of the Student Management Portal.
          Learn more about our institution, mission, and the team behind
          this platform.
        </p>
      </div>
    );
  }
}

export default About;
```

**Explanation:**
- Follows the same structure as `Home.js`.
- The `render()` method returns different JSX – a heading and paragraph specific to the About page.
- Each component is **self-contained** – it manages its own view.

---

### `src/Contact.js`

```jsx
import React, { Component } from 'react';

class Contact extends Component {
  render() {
    return (
      <div>
        <h2>Welcome to the Contact Page</h2>
        <p>
          This is the Contact section of the Student Management Portal.
          Reach out to us via email at support@studentportal.edu or
          call us at +1-800-STUDENT.
        </p>
      </div>
    );
  }
}

export default Contact;
```

**Explanation:**
- Same pattern as `Home` and `About`.
- Demonstrates that multiple class components can coexist in the same application with isolated responsibilities.

---

### `src/App.js`

```jsx
import React, { Component } from 'react';
import Home from './Home';
import About from './About';
import Contact from './Contact';

class App extends Component {
  render() {
    return (
      <div>
        <h1>Student Management Portal</h1>
        <hr />
        <Home />
        <hr />
        <About />
        <hr />
        <Contact />
      </div>
    );
  }
}

export default App;
```

**Explanation:**

| Line | Explanation |
|------|-------------|
| `import Home from './Home'` | Imports the Home component from `Home.js` |
| `import About from './About'` | Imports the About component |
| `import Contact from './Contact'` | Imports the Contact component |
| `<Home />` | Renders the Home component (self-closing JSX tag) |
| `<About />` | Renders the About component inline |
| `<Contact />` | Renders the Contact component inline |
| `<hr />` | HTML horizontal rule to visually separate sections |

> `App` itself is also a **class component** – it extends `Component` and uses `render()`.  
> This demonstrates that `App` is the **parent** composing three **child** components.

---

## Expected Output

When you run `npm start`, the browser displays:

```
Student Management Portal
─────────────────────────────
Welcome to the Home Page
This is the Home section of the Student Management Portal...
─────────────────────────────
Welcome to the About Page
This is the About section of the Student Management Portal...
─────────────────────────────
Welcome to the Contact Page
This is the Contact section of the Student Management Portal...
```

---

## How Data Flows (Props Overview)

In this HOL the components do not receive props – they render static content. In the next HOL, **props** will be used to pass data from parent to child. The data flow direction is always:

```
Parent (App)
    |
    | props (data flows DOWN only)
    v
Child (Home / About / Contact)
```

---

## Summary

| Concept | Demonstrated In |
|---------|----------------|
| Class component declaration | `Home.js`, `About.js`, `Contact.js` |
| `render()` method | All three child components and `App.js` |
| Component import | `App.js` imports all three |
| Component composition | `App.js` renders `<Home />`, `<About />`, `<Contact />` |
| Default export/import pattern | All files use `export default` |

---

## Key Takeaways

- Class components **must extend `React.Component`** and **must implement `render()`**.
- **Component composition** allows building complex UIs from small, focused components.
- Each component lives in its **own file** for maintainability and reusability.
- The `App` component acts as the **root** that assembles all child components.
- Import paths use `./` to indicate files in the same directory.
