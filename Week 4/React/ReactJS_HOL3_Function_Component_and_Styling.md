# ReactJS HOL 3 – Function Component and Styling (Score Calculator)

## Objective
Create a React application called `scorecalculatorapp` that uses a **function component** named `CalculateScore`. The component accepts student data (Name, School, Total, Goal) as **props** and computes and displays an average score with custom CSS styling.

---

## Setup

```bash
npx create-react-app scorecalculatorapp
cd scorecalculatorapp
npm start
```

---

## Function Components

A **function component** is a plain JavaScript function that:
- Accepts a single argument called `props` (properties).
- Returns JSX describing the UI.
- Does **not** require `this` – making them simpler to read and write.
- In modern React, function components + Hooks are the **preferred** approach.

```jsx
// Simplest possible function component
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```

---

## Props (Properties)

**Props** are the mechanism for passing data from a **parent** component to a **child** component.

| Characteristic | Detail |
|---------------|--------|
| Direction | Always parent → child (one-way data binding) |
| Mutability | **Read-only** – a component must never modify its own props |
| Type | Any JavaScript value: string, number, array, object, function |
| Access | In function components: `props.propName`; in class: `this.props.propName` |

### Destructuring Props (Best Practice)

Instead of `props.name`, `props.school`, etc., you can destructure at the parameter:

```jsx
function CalculateScore({ Name, School, Total, Goal }) {
  // use Name, School, Total, Goal directly
}
```

---

## CSS Modules vs Inline Styles vs Regular CSS Imports

| Feature | CSS Modules | Inline Styles | Regular CSS Import |
|---------|------------|---------------|-------------------|
| Syntax | `styles.className` | `style={{ color: 'red' }}` | `className="myClass"` |
| Scope | **Locally scoped** per component | Inline – no class needed | **Global** – affects all matching elements |
| File | `Component.module.css` | No separate file | `Component.css` or `App.css` |
| Class conflicts | Impossible (auto-hashed names) | N/A | Possible across files |
| Dynamic styles | Possible with template literals | Easy (JS expressions) | Harder without libraries |
| Best for | Component-level styling isolation | Quick one-off or dynamic styles | Global resets and utilities |

> **This HOL uses a regular CSS import (`mystyle.css`)** and demonstrates inline styles alongside it.

---

## File Structure

```
scorecalculatorapp/
`-- src/
    |-- App.js                <- Root component; passes props to CalculateScore
    |-- CalculateScore.js     <- Function component that computes average
    `-- mystyle.css           <- Custom stylesheet
```

---

## Code

### `src/mystyle.css`

```css
/* mystyle.css – Styles for the Score Calculator App */

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f0f4f8;
  margin: 0;
  padding: 20px;
}

.calculator-container {
  background-color: #ffffff;
  border: 2px solid #3498db;
  border-radius: 10px;
  padding: 25px 30px;
  max-width: 450px;
  margin: 30px auto;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.calculator-container h2 {
  color: #2c3e50;
  text-align: center;
  margin-bottom: 15px;
  font-size: 1.5rem;
  border-bottom: 2px solid #3498db;
  padding-bottom: 10px;
}

.info-row {
  display: flex;
  justify-content: space-between;
  margin: 8px 0;
  font-size: 1rem;
}

.info-row .label {
  font-weight: bold;
  color: #555;
}

.info-row .value {
  color: #2c3e50;
}

.score-section {
  margin-top: 20px;
  padding-top: 15px;
  border-top: 1px dashed #bbb;
  text-align: center;
}

.average-score {
  font-size: 2rem;
  font-weight: bold;
  color: #27ae60;
}

.goal-status {
  font-size: 1rem;
  margin-top: 8px;
  font-weight: 600;
}

.goal-met {
  color: #27ae60;
}

.goal-missed {
  color: #e74c3c;
}
```

**CSS Explanation:**

| Selector | Purpose |
|----------|---------|
| `body` | Global font, background color, and base padding |
| `.calculator-container` | Card-like white box with border, shadow, and rounded corners |
| `.calculator-container h2` | Styled heading with bottom border separator |
| `.info-row` | Flexbox row to align label and value side by side |
| `.average-score` | Large green number for the computed average |
| `.goal-met` / `.goal-missed` | Conditional color – green if goal is achieved, red otherwise |

---

### `src/CalculateScore.js`

```jsx
import React from 'react';
import './mystyle.css';

// Destructure props directly in the parameter list
function CalculateScore({ Name, School, Total, Goal }) {

  // Calculate average: Total marks divided by number of subjects (5)
  const numberOfSubjects = 5;
  const average = (Total / numberOfSubjects).toFixed(2);

  // Determine if the student met their goal
  const goalMet = parseFloat(average) >= Goal;

  return (
    <div className="calculator-container">
      <h2>Score Calculator</h2>

      {/* Student Info Rows */}
      <div className="info-row">
        <span className="label">Student Name:</span>
        <span className="value">{Name}</span>
      </div>

      <div className="info-row">
        <span className="label">School:</span>
        <span className="value">{School}</span>
      </div>

      <div className="info-row">
        <span className="label">Total Marks:</span>
        <span className="value">{Total}</span>
      </div>

      <div className="info-row">
        <span className="label">Goal (Average):</span>
        <span className="value">{Goal}</span>
      </div>

      {/* Score Section */}
      <div className="score-section">
        <p style={{ margin: '0 0 5px 0', color: '#555' }}>Average Score</p>
        <div className="average-score">{average}</div>

        <p className={`goal-status ${goalMet ? 'goal-met' : 'goal-missed'}`}>
          {goalMet
            ? `Goal Achieved! Average (${average}) >= Goal (${Goal})`
            : `Goal Missed. Average (${average}) < Goal (${Goal})`}
        </p>
      </div>
    </div>
  );
}

export default CalculateScore;
```

**Code Explanation:**

| Part | Explanation |
|------|-------------|
| `{ Name, School, Total, Goal }` | Destructured props – received from the parent `App` component |
| `const average = (Total / numberOfSubjects).toFixed(2)` | Computes the average; `toFixed(2)` rounds to 2 decimal places |
| `const goalMet = parseFloat(average) >= Goal` | Boolean: `true` if average meets or exceeds the goal |
| `className="calculator-container"` | Applies the CSS class from `mystyle.css` |
| `style={{ margin: '0 0 5px 0', color: '#555' }}` | **Inline style** – double curly braces: outer `{}` for JSX expression, inner `{}` for the JS object |
| `className={goalMet ? 'goal-met' : 'goal-missed'}` | **Dynamic className** – uses a ternary to apply different class based on condition |
| `{/* Comment */}` | JSX comment syntax |

---

### `src/App.js`

```jsx
import React from 'react';
import CalculateScore from './CalculateScore';

function App() {
  return (
    <div>
      <h1 style={{ textAlign: 'center', color: '#2c3e50' }}>
        Student Score Calculator
      </h1>

      {/* Passing data as props to the CalculateScore component */}
      <CalculateScore
        Name="Alice Johnson"
        School="Greenwood High School"
        Total={425}
        Goal={80}
      />

      <CalculateScore
        Name="Bob Smith"
        School="Riverside Academy"
        Total={310}
        Goal={70}
      />
    </div>
  );
}

export default App;
```

**Explanation:**

| Prop | Value Passed | Type |
|------|-------------|------|
| `Name` | `"Alice Johnson"` | String – no curly braces needed |
| `School` | `"Greenwood High School"` | String |
| `Total` | `{425}` | Number – curly braces required for non-string values |
| `Goal` | `{80}` | Number |

> Notice that `App` renders `<CalculateScore />` **twice** with different props.  
> This demonstrates **component reusability** – the same component displays different data each time.

---

## Data Flow Diagram

```
App (parent)
  |
  |-- props: { Name, School, Total, Goal }
  |
  v
CalculateScore (child)
  |
  |-- Computes average = Total / 5
  |-- Computes goalMet = average >= Goal
  |
  v
Renders styled card with results
```

---

## Expected Output

```
        Student Score Calculator

  +----------------------------------+
  |       Score Calculator           |
  | Student Name:   Alice Johnson    |
  | School:  Greenwood High School   |
  | Total Marks:    425              |
  | Goal (Average): 80               |
  | -------------------------------- |
  |         Average Score            |
  |              85.00               |
  |  Goal Achieved! Average >= Goal  |
  +----------------------------------+

  +----------------------------------+
  |       Score Calculator           |
  | Student Name:   Bob Smith        |
  | School:  Riverside Academy       |
  | Total Marks:    310              |
  | Goal (Average): 70               |
  | -------------------------------- |
  |         Average Score            |
  |              62.00               |
  |  Goal Missed. Average < Goal     |
  +----------------------------------+
```

---

## Summary

| Concept | Where Used |
|---------|-----------|
| Function component | `CalculateScore.js` |
| Props (destructured) | `{ Name, School, Total, Goal }` |
| Regular CSS import | `import './mystyle.css'` |
| Inline style | `style={{ ... }}` on `<p>` and `<h1>` |
| Dynamic className | `goal-met` / `goal-missed` via ternary |
| Component reuse | `<CalculateScore />` used twice in `App.js` |

---

## Key Takeaways

- **Function components** are simpler than class components – they are just functions returning JSX.
- **Props** flow one-way (parent to child) and are **read-only** inside the child.
- Destructuring props (`{ Name, School }`) improves readability.
- **Inline styles** in JSX use camelCase property names (e.g., `backgroundColor` not `background-color`).
- **Regular CSS imports** apply globally; for local scoping, use **CSS Modules**.
- The same component can be rendered multiple times with different props – this is the power of **reusability**.
