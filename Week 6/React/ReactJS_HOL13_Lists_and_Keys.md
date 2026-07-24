# ReactJS HOL 13: Lists and Keys — Blogger App

## Objective
Render multiple lists with unique `key` props and implement all four ways of conditional rendering.

---

## Task
Create **`bloggerapp`** with 3 components:
- **BookDetails** — list of books
- **BlogDetails** — list of blog posts
- **CourseDetails** — list of courses

Switch between them using conditional rendering.

---

## Setup

```bash
npx create-react-app bloggerapp
cd bloggerapp
npm start
```

---

## BookDetails.js

```jsx
// src/BookDetails.js
import React from 'react';

const books = [
  { id: 1, title: 'Clean Code',           author: 'Robert C. Martin', price: 499 },
  { id: 2, title: 'The Pragmatic Programmer', author: 'Andrew Hunt', price: 599 },
  { id: 3, title: 'Design Patterns',      author: 'Gang of Four',     price: 799 },
  { id: 4, title: 'Head First Java',      author: 'Kathy Sierra',     price: 399 },
];

function BookDetails() {
  return (
    <div>
      <h2>📚 Books</h2>
      <ul style={{ listStyle: 'none', padding: 0 }}>
        {books.map(book => (
          // key must be unique among siblings — use stable IDs, not array index
          <li key={book.id} style={cardStyle}>
            <strong>{book.title}</strong>
            <p style={{ margin: '4px 0', color: '#555' }}>Author: {book.author}</p>
            <p style={{ margin: 0, color: '#1a73e8' }}>₹{book.price}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}

const cardStyle = {
  border: '1px solid #ddd',
  borderRadius: '8px',
  padding: '12px 16px',
  marginBottom: '10px',
  backgroundColor: '#fff'
};

export default BookDetails;
```

---

## BlogDetails.js

```jsx
// src/BlogDetails.js
import React from 'react';

const blogs = [
  { id: 101, title: 'Getting Started with Spring Boot',  category: 'Java',     date: '2026-06-10' },
  { id: 102, title: 'React Hooks Explained',            category: 'React',    date: '2026-06-18' },
  { id: 103, title: 'Microservices Architecture Guide', category: 'Architecture', date: '2026-07-01' },
  { id: 104, title: 'Git Branching Strategies',         category: 'DevOps',   date: '2026-07-10' },
];

const categoryColors = {
  Java:         '#f0ad4e',
  React:        '#61dafb',
  Architecture: '#5cb85c',
  DevOps:       '#d9534f',
};

function BlogDetails() {
  return (
    <div>
      <h2>📝 Blog Posts</h2>
      <ul style={{ listStyle: 'none', padding: 0 }}>
        {blogs.map(blog => (
          <li key={blog.id} style={cardStyle}>
            <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
              <strong>{blog.title}</strong>
              <span style={{
                backgroundColor: categoryColors[blog.category] || '#ccc',
                padding: '2px 10px',
                borderRadius: '12px',
                fontSize: '12px'
              }}>
                {blog.category}
              </span>
            </div>
            <p style={{ margin: '4px 0 0', color: '#888', fontSize: '13px' }}>
              Published: {blog.date}
            </p>
          </li>
        ))}
      </ul>
    </div>
  );
}

const cardStyle = {
  border: '1px solid #ddd',
  borderRadius: '8px',
  padding: '12px 16px',
  marginBottom: '10px',
  backgroundColor: '#fff'
};

export default BlogDetails;
```

---

## CourseDetails.js

```jsx
// src/CourseDetails.js
import React from 'react';

const courses = [
  { id: 'C01', name: 'Java Full Stack',      duration: '6 months', level: 'Intermediate' },
  { id: 'C02', name: 'React Development',    duration: '3 months', level: 'Beginner'     },
  { id: 'C03', name: 'Spring Boot & Microservices', duration: '4 months', level: 'Advanced' },
  { id: 'C04', name: 'Angular Deep Dive',    duration: '2 months', level: 'Intermediate' },
];

const levelBadge = {
  Beginner:     { background: '#d4edda', color: '#155724' },
  Intermediate: { background: '#fff3cd', color: '#856404' },
  Advanced:     { background: '#f8d7da', color: '#721c24' },
};

function CourseDetails() {
  return (
    <div>
      <h2>🎓 Courses</h2>
      <ul style={{ listStyle: 'none', padding: 0 }}>
        {courses.map(course => (
          <li key={course.id} style={cardStyle}>
            <strong>{course.name}</strong>
            <div style={{ marginTop: '6px', display: 'flex', gap: '12px' }}>
              <span>⏱ {course.duration}</span>
              <span style={{
                ...levelBadge[course.level],
                padding: '2px 10px',
                borderRadius: '12px',
                fontSize: '12px'
              }}>
                {course.level}
              </span>
            </div>
          </li>
        ))}
      </ul>
    </div>
  );
}

const cardStyle = {
  border: '1px solid #ddd',
  borderRadius: '8px',
  padding: '12px 16px',
  marginBottom: '10px',
  backgroundColor: '#fff'
};

export default CourseDetails;
```

---

## App.js — Conditional Rendering with Switch

```jsx
// src/App.js
import React, { Component } from 'react';
import BookDetails   from './BookDetails';
import BlogDetails   from './BlogDetails';
import CourseDetails from './CourseDetails';

class App extends Component {

  constructor(props) {
    super(props);
    this.state = { activeTab: 'books' };
    this.switchTab = this.switchTab.bind(this);
  }

  switchTab(tab) { this.setState({ activeTab: tab }); }

  // ── METHOD: switch statement for conditional rendering ───────────────
  renderContent() {
    switch (this.state.activeTab) {
      case 'books':   return <BookDetails />;
      case 'blogs':   return <BlogDetails />;
      case 'courses': return <CourseDetails />;
      default:        return <p>Select a tab above.</p>;
    }
  }

  render() {
    const { activeTab } = this.state;
    const tabs = ['books', 'blogs', 'courses'];

    return (
      <div style={{ fontFamily: 'Arial', maxWidth: '700px', margin: '0 auto', padding: '20px' }}>
        <h1>📖 Blogger App</h1>

        {/* Tab Navigation */}
        <div style={{ display: 'flex', gap: '10px', marginBottom: '20px' }}>
          {tabs.map(tab => (
            <button
              key={tab}
              onClick={() => this.switchTab(tab)}
              style={{
                padding: '8px 20px',
                cursor: 'pointer',
                border: 'none',
                borderRadius: '6px',
                background: activeTab === tab ? '#1a73e8' : '#e0e0e0',
                color:      activeTab === tab ? 'white'   : '#333',
                fontWeight: activeTab === tab ? 'bold'    : 'normal',
              }}
            >
              {tab.charAt(0).toUpperCase() + tab.slice(1)}
            </button>
          ))}
        </div>

        {/* ── METHOD 1: if/else (element variable) ───────────────────── */}
        {/* Already handled in renderContent() via switch above */}

        {/* ── METHOD 2: Ternary — Show count hint ────────────────────── */}
        {activeTab === 'books'
          ? <p style={{ color: '#888' }}>Showing 4 recommended books</p>
          : null
        }

        {/* ── METHOD 3: && — Show 'New!' badge for courses ───────────── */}
        {activeTab === 'courses' && (
          <span style={{ background: '#34a853', color: 'white', padding: '2px 10px', borderRadius: '12px', fontSize: '12px' }}>
            🆕 New courses added!
          </span>
        )}

        {/* Render active content */}
        <div style={{ marginTop: '10px' }}>
          {this.renderContent()}
        </div>
      </div>
    );
  }
}

export default App;
```

---

## Why Keys Are Required in Lists

```jsx
// ❌ BAD — no key (React warning: "Each child in a list should have a unique key prop")
{items.map(item => <li>{item.name}</li>)}

// ❌ BAD — using array index as key (causes bugs on reorder/delete)
{items.map((item, index) => <li key={index}>{item.name}</li>)}

// ✅ GOOD — use stable, unique ID from data
{items.map(item => <li key={item.id}>{item.name}</li>)}
```

| Scenario | What Happens Without Keys |
|---|---|
| **List reorder** | React re-renders ALL items instead of just moving them |
| **Item deletion** | Wrong items may be removed from DOM |
| **Input in list** | Text typed in an input can jump to the wrong list item |
| **Performance** | All items re-render even if only one changed |

**Rule:** Keys must be:
1. **Unique** among siblings (not globally)
2. **Stable** — don't change between renders (avoid array index for dynamic lists)

---

## Key Takeaways
- Use `.map()` to render arrays of data as lists of JSX elements
- Always provide a `key` prop — use data IDs, not array indices
- Combine `switch` statements with `renderContent()` methods for multi-tab UIs
- All 4 conditional rendering methods (if/else, ternary, &&, switch) can coexist in one component
