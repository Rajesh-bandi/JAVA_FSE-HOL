# ReactJS HOL 4: Component Lifecycle Methods

## Objective
Implement React lifecycle hooks `componentDidMount()` and `componentDidCatch()` to fetch data from an API and handle errors.

---

## Task
Create a React app named **`blogapp`** with a `Posts` component that:
- Fetches blog posts from `https://jsonplaceholder.typicode.com/posts` using `componentDidMount()`
- Displays each post's title and body
- Catches rendering errors using `componentDidCatch()`

---

## React Component Lifecycle

```
MOUNTING          UPDATING           UNMOUNTING
    │                 │                  │
constructor()    getDerivedState...  componentWillUnmount()
    │                 │
render()          render()
    │                 │
componentDidMount() componentDidUpdate()
```

| Phase | Method | When It Runs |
|---|---|---|
| Mounting | `constructor()` | Before component mounts |
| Mounting | `render()` | Produces JSX output |
| Mounting | `componentDidMount()` | After component is added to DOM — **use for API calls** |
| Updating | `componentDidUpdate()` | After re-render from state/prop change |
| Unmounting | `componentWillUnmount()` | Before component is removed — cleanup |
| Error | `componentDidCatch()` | When a child component throws an error |

---

## Setup

```bash
npx create-react-app blogapp
cd blogapp
npm start
```

---

## Post.js (Data Model)

```jsx
// src/Post.js
class Post {
  constructor(id, title, body) {
    this.id    = id;
    this.title = title;
    this.body  = body;
  }
}

export default Post;
```

---

## Posts.js (Class Component with Lifecycle Hooks)

```jsx
// src/Posts.js
import React, { Component } from 'react';
import Post from './Post';

class Posts extends Component {

  // Initialize state with empty posts array
  constructor(props) {
    super(props);
    this.state = {
      posts:    [],
      loading:  true,
      error:    null,
      hasError: false,
    };
  }

  // ── componentDidMount ────────────────────────────────────────────────────
  // Runs ONCE after the component mounts to the DOM
  // Best place for API calls, subscriptions, timers
  componentDidMount() {
    console.log('componentDidMount: Fetching posts...');
    this.loadPosts();
  }

  // Fetch posts from API using Fetch API
  loadPosts() {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        return response.json();
      })
      .then(data => {
        // Map API data to Post objects (take first 10 posts)
        const posts = data.slice(0, 10).map(
          item => new Post(item.id, item.title, item.body)
        );
        this.setState({ posts, loading: false });
        console.log('Posts loaded:', posts.length);
      })
      .catch(error => {
        this.setState({ error: error.message, loading: false });
        console.error('Error fetching posts:', error);
      });
  }

  // ── componentDidCatch ────────────────────────────────────────────────────
  // Runs when an ERROR is thrown by any child component
  // Used as an Error Boundary
  componentDidCatch(error, errorInfo) {
    console.error('componentDidCatch caught an error:', error);
    alert(`Error in component: ${error.message}`);
    this.setState({ hasError: true });
  }

  // ── render ───────────────────────────────────────────────────────────────
  render() {
    const { posts, loading, error, hasError } = this.state;

    // Error boundary fallback UI
    if (hasError) {
      return <h2 style={{ color: 'red' }}>Something went wrong. Please refresh.</h2>;
    }

    // Loading state
    if (loading) {
      return <p>Loading posts...</p>;
    }

    // API error state
    if (error) {
      return <p style={{ color: 'red' }}>Error: {error}</p>;
    }

    // Render list of posts
    return (
      <div style={{ maxWidth: '800px', margin: '20px auto', fontFamily: 'Arial' }}>
        <h1>Blog Posts</h1>
        {posts.map(post => (
          <div key={post.id} style={{
            border: '1px solid #ddd',
            borderRadius: '8px',
            padding: '16px',
            marginBottom: '12px',
            backgroundColor: '#f9f9f9'
          }}>
            <h3 style={{ color: '#333', textTransform: 'capitalize' }}>
              {post.id}. {post.title}
            </h3>
            <p style={{ color: '#666', lineHeight: '1.6' }}>{post.body}</p>
          </div>
        ))}
      </div>
    );
  }
}

export default Posts;
```

---

## App.js

```jsx
// src/App.js
import React from 'react';
import Posts from './Posts';

function App() {
  return (
    <div>
      <Posts />
    </div>
  );
}

export default App;
```

---

## Expected Output

When you open `http://localhost:3000`:

1. **"Loading posts..."** appears briefly
2. Posts are fetched from the API
3. 10 blog posts render with title and body

**Console output:**
```
componentDidMount: Fetching posts...
Posts loaded: 10
```

---

## Key Concepts

| Concept | Description |
|---|---|
| `componentDidMount()` | Called after first render — ideal for API calls |
| `componentDidCatch()` | Catches errors in child components — makes this an **Error Boundary** |
| `this.setState()` | Updates state and triggers re-render |
| `fetch()` | Browser API for making HTTP requests, returns a Promise |
| `.then().catch()` | Promise chaining for async handling |
| Error Boundary | A class component that uses `componentDidCatch` to catch child errors |

> **Note:** Only **class components** can be Error Boundaries. Function components use `react-error-boundary` library for this.
