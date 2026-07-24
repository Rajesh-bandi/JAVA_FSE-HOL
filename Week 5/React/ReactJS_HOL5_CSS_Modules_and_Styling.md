# ReactJS HOL 5: CSS Modules and Styling

## Objective
Style React components using CSS Modules, inline styles, and conditional styling.

---

## Task
Style a `CohortDetails` component with the following requirements:
- **`.box` class**: `width: 300px`, `display: inline-block`, `10px margin`, `10px top/bottom padding`, `20px left/right padding`, `1px black border`, `10px border-radius`
- **`<dt>` elements**: `font-weight: 500`
- **`<h3>` color**: `green` when status is `'ongoing'`, `blue` otherwise

---

## Setup

```bash
npx create-react-app cohortapp
cd cohortapp
npm start
```

---

## CSS Module: CohortDetails.module.css

```css
/* src/CohortDetails.module.css */

/* Box class - applied to each cohort card container */
.box {
  width: 300px;
  display: inline-block;
  margin: 10px;
  padding: 10px 20px;
  border: 1px solid black;
  border-radius: 10px;
  vertical-align: top;
}

/* Tag selector - styles all <dt> elements within the module */
dt {
  font-weight: 500;
}
```

---

## CohortDetails.js

```jsx
// src/CohortDetails.js
import React from 'react';
import styles from './CohortDetails.module.css';  // Import CSS Module

function CohortDetails({ cohort }) {

  // Conditional color: green for 'ongoing', blue for others
  const titleColor = cohort.status === 'ongoing' ? 'green' : 'blue';

  return (
    <div className={styles.box}>
      {/* Conditional inline style on h3 */}
      <h3 style={{ color: titleColor }}>{cohort.name}</h3>
      <dl>
        <dt>Status</dt>
        <dd>{cohort.status}</dd>

        <dt>Duration</dt>
        <dd>{cohort.duration}</dd>

        <dt>Participants</dt>
        <dd>{cohort.participants}</dd>

        <dt>Technology</dt>
        <dd>{cohort.technology}</dd>
      </dl>
    </div>
  );
}

export default CohortDetails;
```

---

## App.js

```jsx
// src/App.js
import React from 'react';
import CohortDetails from './CohortDetails';

const cohorts = [
  {
    id: 1,
    name: 'Java FSE Batch A',
    status: 'ongoing',
    duration: '6 months',
    participants: 45,
    technology: 'Java, Spring Boot, Angular'
  },
  {
    id: 2,
    name: '.NET FSE Batch B',
    status: 'completed',
    duration: '6 months',
    participants: 38,
    technology: '.NET, Angular, SQL'
  },
  {
    id: 3,
    name: 'Python FSE Batch C',
    status: 'ongoing',
    duration: '4 months',
    participants: 52,
    technology: 'Python, Django, React'
  },
  {
    id: 4,
    name: 'Data Science Batch D',
    status: 'completed',
    duration: '3 months',
    participants: 30,
    technology: 'Python, ML, Pandas'
  },
];

function App() {
  return (
    <div style={{ padding: '20px', fontFamily: 'Arial, sans-serif' }}>
      <h1>My Academy — Cohort Dashboard</h1>
      <p>Overview of ongoing and completed cohorts:</p>
      <div>
        {cohorts.map(cohort => (
          <CohortDetails key={cohort.id} cohort={cohort} />
        ))}
      </div>
    </div>
  );
}

export default App;
```

---

## Expected Output

| Cohort | Status | Title Color |
|---|---|---|
| Java FSE Batch A | ongoing | 🟢 Green |
| .NET FSE Batch B | completed | 🔵 Blue |
| Python FSE Batch C | ongoing | 🟢 Green |
| Data Science Batch D | completed | 🔵 Blue |

Each cohort card appears as a box with `300px` width, black border, rounded corners, and the title colored based on status.

---

## Styling Approaches in React

| Approach | How | Scope | Dynamic? |
|---|---|---|---|
| **CSS Modules** | `import styles from './X.module.css'` then `className={styles.myClass}` | **Locally scoped** to the component | Via conditional class names |
| **Inline Styles** | `style={{ color: 'red', fontSize: '16px' }}` | **Element level** | ✅ Yes — use JS expressions |
| **Global CSS** | `import './App.css'` then `className="myClass"` | **Global** — affects all components | Via class toggling |
| **CSS-in-JS** | Libraries like `styled-components` | Locally scoped | ✅ Yes |

### CSS Modules Key Points
- File must be named `*.module.css`
- Class names are **auto-renamed** (e.g., `.box` → `_box_abc123`) to avoid collisions
- Access them as properties: `styles.box`, `styles.header`
- **Tag selectors** (`dt`, `p`, `h3`) still apply globally within the rendered HTML

---

## Key Takeaways
- Use **CSS Modules** to prevent style conflicts across components
- Use **inline styles** for truly dynamic styling based on props or state
- `className` (not `class`) is used in JSX for applying CSS classes
- The `styles` object maps your class names to their scoped versions automatically
