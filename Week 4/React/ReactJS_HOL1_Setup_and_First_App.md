# ReactJS HOL 1 – Setup and First React App

## Objective
Set up the React development environment using `create-react-app`, run the development server, and display a custom welcome heading inside the browser.

---

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | >= 14.x | JavaScript runtime |
| npm | >= 6.x | Package manager |
| VS Code | Latest | Code editor |

Verify your installation before starting:

```bash
node -v
npm -v
```

---

## What is React?

React is an **open-source JavaScript library** developed by Facebook (Meta) for building fast, interactive **User Interfaces**. It follows a **component-based** architecture where the UI is broken down into small, reusable pieces called **components**.

### Key Concepts

| Concept | Description |
|---------|-------------|
| **SPA (Single Page Application)** | Loads a single HTML page; content is dynamically updated without a full page reload |
| **Virtual DOM** | A lightweight in-memory copy of the real DOM; React compares it with the previous version (diffing) and only re-renders what changed |
| **JSX** | JavaScript XML – a syntax extension allowing you to write HTML-like code inside JavaScript |
| **Component** | A reusable, self-contained UI building block (function or class) |

### Single Page Application (SPA) vs Multi-Page Application (MPA)

| Feature | SPA | MPA |
|---------|-----|-----|
| Page Load | Single HTML file loaded once | New HTML page loaded on every request |
| Navigation | Dynamic updates via JavaScript (no full reload) | Full page reload for every navigation |
| Performance | Faster after initial load | Slower due to repeated full page loads |
| SEO | Harder (requires extra effort) | Easier (each page is separately indexable) |
| Examples | Gmail, Facebook, React apps | Traditional websites, e-commerce sites |
| Server Load | Lower (API-based communication) | Higher (server renders each page) |
| User Experience | Smoother, app-like feel | Can feel slower due to page flickers |

### Virtual DOM – How It Works

```
User Action
    |
    v
React re-renders virtual DOM (in memory)
    |
    v
React diffs new virtual DOM vs old virtual DOM
    |
    v
Only the changed parts are updated in the real DOM
    |
    v
Browser paints only the changed elements  <- Fast!
```

---

## Step 1 – Create the React App

Open your terminal (Command Prompt / PowerShell / VS Code Terminal) and run:

```bash
npx create-react-app myfirstreact
```

> **What this does:**
> `npx` runs the `create-react-app` tool directly without a global install.
> It scaffolds a complete React project with webpack, Babel, ESLint, and a dev server pre-configured.

Expected output:
```
Success! Created myfirstreact at C:\...\myfirstreact
Inside that directory, you can run several commands:

  npm start
    Starts the development server.

  npm run build
    Bundles the app into static files for production.
```

---

## Step 2 – Navigate into the Project

```bash
cd myfirstreact
```

---

## Step 3 – Start the Development Server

```bash
npm start
```

> **What `npm start` does:**
> - Starts a local development server (usually at `http://localhost:3000`)
> - Opens the app automatically in your default browser
> - Enables **Hot Module Replacement (HMR)** – the browser auto-refreshes when you save a file
> - Displays compilation errors directly in the browser overlay

---

## Project Structure Explained

After creation, your project will look like this:

```
myfirstreact/
|-- node_modules/          <- All npm packages (do NOT edit)
|-- public/
|   |-- index.html         <- The single HTML file (root div lives here)
|   `-- favicon.ico
|-- src/
|   |-- App.js             <- Root React component (we edit this)
|   |-- App.css            <- Styles for App component
|   |-- App.test.js        <- Unit tests for App
|   |-- index.js           <- Entry point – mounts App into index.html
|   `-- index.css          <- Global styles
|-- package.json           <- Project metadata and dependencies
|-- package-lock.json      <- Exact dependency versions locked
`-- README.md              <- Project documentation
```

### Key Files

**`public/index.html`** – The only HTML file. React mounts everything into the `<div id="root">` tag:
```html
<div id="root"></div>
```

**`src/index.js`** – The JavaScript entry point. It renders the `<App />` component into the root div:
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

**`src/App.js`** – The root component of your application (where we make our changes).

---

## Step 4 – Edit App.js

Open `src/App.js` and replace its entire content with the following:

### `src/App.js`

```jsx
import React from 'react';

function App() {
  return (
    <div>
      <h1>Welcome to the first session of React</h1>
    </div>
  );
}

export default App;
```

### Code Explanation

| Part | Explanation |
|------|-------------|
| `import React from 'react'` | Imports the React library (required for JSX to work) |
| `function App()` | Defines a **function component** named `App` |
| `return ( ... )` | Returns JSX – the UI structure of this component |
| `<div>` | Root container element (JSX must have a single root element) |
| `<h1>Welcome to the first session of React</h1>` | Renders a level-1 heading in the browser |
| `export default App` | Exports the component so it can be imported in `index.js` |

---

## Expected Output

After saving `App.js`, the browser at `http://localhost:3000` should automatically refresh and display:

```
Welcome to the first session of React
```

(Rendered as a large, bold heading by the browser's default `<h1>` styling.)

---

## Summary

| Step | Command / Action |
|------|-----------------|
| 1 | `npx create-react-app myfirstreact` – Scaffold project |
| 2 | `cd myfirstreact` – Enter project directory |
| 3 | `npm start` – Launch dev server on localhost:3000 |
| 4 | Edit `src/App.js` – Add your welcome heading |
| 5 | Save file – Browser auto-refreshes with updated content |

---

## Key Takeaways

- React apps are **Single Page Applications** – only one HTML file, content is swapped dynamically.
- The **Virtual DOM** makes React fast by minimizing actual DOM operations.
- `create-react-app` gives you a production-ready toolchain with zero configuration.
- **JSX** lets you write HTML-like syntax inside JavaScript functions.
- Every React app has a root `<div id="root">` where the component tree is mounted.
