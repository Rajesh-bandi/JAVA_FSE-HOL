# ReactJS HOL 9 – ES6 Features in React

## Objective
Use modern ES6 features — `map()`, arrow functions, destructuring, and the spread operator — inside a React application.

---

## ES6 Features Quick Reference

| Feature | Syntax | Purpose |
|---|---|---|
| `let` / `const` | `let x = 5;` / `const PI = 3.14;` | Block-scoped variable declarations |
| Arrow Functions | `const fn = (a) => a * 2;` | Concise function syntax, lexical `this` |
| Destructuring | `const [a, b] = arr;` / `const {x} = obj;` | Unpack arrays/objects into variables |
| Spread Operator | `[...arr1, ...arr2]` | Merge/copy arrays or objects |
| `map()` | `arr.map(item => ...)` | Transform every element of an array |
| Template Literals | `` `Hello ${name}!` `` | Embed expressions inside strings |

---

## Project Setup

```bash
npx create-react-app cricketapp
cd cricketapp
npm start
```

---

## Project Structure

```
cricketapp/
├── src/
│   ├── App.js
│   ├── ListofPlayers.js
│   └── IndianPlayers.js
├── public/
└── package.json
```

---

## Component 1 – `ListofPlayers.js`

**Concepts used:** `const` array, `map()`, arrow function filter

```jsx
// src/ListofPlayers.js
import React from 'react';

const ListofPlayers = () => {

  // ES6 const + array of objects
  const players = [
    { id: 1,  name: 'Rohit Sharma',    score: 85 },
    { id: 2,  name: 'Shubman Gill',    score: 62 },
    { id: 3,  name: 'Virat Kohli',     score: 91 },
    { id: 4,  name: 'Shreyas Iyer',    score: 55 },
    { id: 5,  name: 'KL Rahul',        score: 78 },
    { id: 6,  name: 'Hardik Pandya',   score: 43 },
    { id: 7,  name: 'Ravindra Jadeja', score: 67 },
    { id: 8,  name: 'Ravichandran Ashwin', score: 38 },
    { id: 9,  name: 'Mohammed Shami',  score: 22 },
    { id: 10, name: 'Jasprit Bumrah',  score: 15 },
    { id: 11, name: 'Mohammed Siraj',  score: 10 },
  ];

  // Arrow function to filter players with score below 70
  const lowScorers = players.filter(player => player.score < 70);

  return (
    <div style={styles.container}>
      <h2 style={styles.heading}>All Players - Scores</h2>

      {/* map() to render all players */}
      <table style={styles.table}>
        <thead>
          <tr>
            <th style={styles.th}>#</th>
            <th style={styles.th}>Player Name</th>
            <th style={styles.th}>Score</th>
          </tr>
        </thead>
        <tbody>
          {players.map((player) => (
            <tr key={player.id}>
              <td style={styles.td}>{player.id}</td>
              <td style={styles.td}>{`${player.name}`}</td>
              <td style={{ ...styles.td, color: player.score < 70 ? 'red' : 'green' }}>
                {player.score}
              </td>
            </tr>
          ))}
        </tbody>
      </table>

      <h2 style={styles.heading}>Low Scorers (Score below 70)</h2>

      {/* map() to render filtered low scorers */}
      <ul style={styles.list}>
        {lowScorers.map((player) => (
          <li key={player.id} style={styles.listItem}>
            {`${player.name} - Score: ${player.score}`}
          </li>
        ))}
      </ul>
    </div>
  );
};

const styles = {
  container: { padding: '20px', fontFamily: 'Arial, sans-serif' },
  heading:   { color: '#333', borderBottom: '2px solid #007bff', paddingBottom: '6px' },
  table:     { borderCollapse: 'collapse', width: '100%', marginBottom: '20px' },
  th:        { border: '1px solid #ccc', padding: '8px', backgroundColor: '#007bff', color: '#fff' },
  td:        { border: '1px solid #ccc', padding: '8px', textAlign: 'center' },
  list:      { listStyle: 'disc', paddingLeft: '20px' },
  listItem:  { margin: '6px 0', color: '#c0392b', fontWeight: 'bold' },
};

export default ListofPlayers;
```

### Key ES6 Concepts in This File

| Line | ES6 Feature | Explanation |
|---|---|---|
| `const players = [...]` | `const` | Immutable reference to the players array |
| `players.filter(player => ...)` | Arrow function | Short, concise filtering without `function` keyword |
| `players.map((player) => (...))` | `map()` | Transforms each player into a `<tr>` JSX element |
| `` `${player.name}` `` | Template literal | Embeds variable value directly in a string |
| `{ ...styles.td, color: ... }` | Spread operator | Merges base style with conditional color |

---

## Component 2 – `IndianPlayers.js`

**Concepts used:** Destructuring (array + object), spread operator to merge arrays

```jsx
// src/IndianPlayers.js
import React from 'react';

const IndianPlayers = () => {

  // Full list of 11 players
  const allPlayers = [
    'Rohit Sharma',
    'Shubman Gill',
    'Virat Kohli',
    'Shreyas Iyer',
    'KL Rahul',
    'Hardik Pandya',
    'Ravindra Jadeja',
    'Ravichandran Ashwin',
    'Mohammed Shami',
    'Jasprit Bumrah',
    'Mohammed Siraj',
  ];

  // Array Destructuring - Split players at odd/even indices
  const oddTeam  = allPlayers.filter((_, index) => index % 2 === 0);
  const evenTeam = allPlayers.filter((_, index) => index % 2 !== 0);

  // Destructuring the first player from each team
  const [firstOdd, ...restOdd]   = oddTeam;
  const [firstEven, ...restEven] = evenTeam;

  // T20 and Ranji Trophy Arrays
  const T20players  = ['Rohit Sharma', 'Virat Kohli', 'KL Rahul', 'Hardik Pandya', 'Jasprit Bumrah'];
  const RanjiTrophy = ['Cheteshwar Pujara', 'Mayank Agarwal', 'Hanuma Vihari', 'Abhimanyu Easwaran'];

  // Spread Operator: Merge both arrays into one
  const combinedSquad = [...T20players, ...RanjiTrophy];

  return (
    <div style={styles.container}>

      <h2 style={styles.heading}>Array Destructuring - Odd/Even Teams</h2>

      <div style={styles.row}>
        <div style={styles.card}>
          <h3 style={styles.cardTitle}>Odd-Index Team</h3>
          <p><strong>Captain (1st):</strong> {firstOdd}</p>
          <ul style={styles.list}>
            {restOdd.map((name, idx) => (
              <li key={idx} style={styles.listItem}>{name}</li>
            ))}
          </ul>
        </div>

        <div style={styles.card}>
          <h3 style={styles.cardTitle}>Even-Index Team</h3>
          <p><strong>Captain (1st):</strong> {firstEven}</p>
          <ul style={styles.list}>
            {restEven.map((name, idx) => (
              <li key={idx} style={styles.listItem}>{name}</li>
            ))}
          </ul>
        </div>
      </div>

      <h2 style={styles.heading}>Spread Operator - Combined Squad</h2>

      <div style={styles.row}>
        <div style={styles.card}>
          <h3 style={styles.cardTitle}>T20 Players</h3>
          <ul style={styles.list}>
            {T20players.map((name, idx) => (
              <li key={idx} style={styles.listItem}>{name}</li>
            ))}
          </ul>
        </div>

        <div style={styles.card}>
          <h3 style={styles.cardTitle}>Ranji Trophy Players</h3>
          <ul style={styles.list}>
            {RanjiTrophy.map((name, idx) => (
              <li key={idx} style={styles.listItem}>{name}</li>
            ))}
          </ul>
        </div>
      </div>

      <div style={styles.mergedCard}>
        <h3 style={styles.cardTitle}>Combined Squad (T20 + Ranji)</h3>
        <ul style={styles.list}>
          {combinedSquad.map((name, idx) => (
            <li key={idx} style={styles.listItem}>
              {`${idx + 1}. ${name}`}
            </li>
          ))}
        </ul>
      </div>
    </div>
  );
};

const styles = {
  container:  { padding: '20px', fontFamily: 'Arial, sans-serif' },
  heading:    { color: '#333', borderBottom: '2px solid #28a745', paddingBottom: '6px' },
  row:        { display: 'flex', gap: '20px', marginBottom: '20px' },
  card:       { flex: 1, border: '1px solid #ccc', borderRadius: '8px', padding: '16px', backgroundColor: '#f9f9f9' },
  mergedCard: { border: '2px solid #28a745', borderRadius: '8px', padding: '16px', backgroundColor: '#eaffea' },
  cardTitle:  { margin: '0 0 10px', color: '#007bff' },
  list:       { listStyle: 'decimal', paddingLeft: '20px' },
  listItem:   { margin: '4px 0' },
};

export default IndianPlayers;
```

### Key ES6 Concepts in This File

| Feature | Code | Explanation |
|---|---|---|
| Array Destructuring | `const [firstOdd, ...restOdd] = oddTeam` | Extracts first element; rest goes into `restOdd` |
| Rest Parameter | `...restOdd` | Collects remaining array elements |
| Spread - Merge | `[...T20players, ...RanjiTrophy]` | Creates a new array containing both arrays |
| Arrow in filter | `(_, index) => index % 2 === 0` | `_` ignores the value; only index is used |

---

## `App.js` – Toggle Between Components

**Concept used:** Flag variable with `if/else` conditional rendering

```jsx
// src/App.js
import React, { useState } from 'react';
import ListofPlayers from './ListofPlayers';
import IndianPlayers from './IndianPlayers';

const App = () => {

  // flag: 'list' | 'indian'
  const [flag, setFlag] = useState('list');

  // Decide which component to render using if/else
  let componentToRender;
  if (flag === 'list') {
    componentToRender = <ListofPlayers />;
  } else {
    componentToRender = <IndianPlayers />;
  }

  return (
    <div style={styles.app}>

      {/* App Header */}
      <header style={styles.header}>
        <h1 style={styles.title}>Cricket App - ES6 Features Demo</h1>
        <p style={styles.subtitle}>
          Demonstrating: map(), arrow functions, destructuring, spread operator
        </p>
      </header>

      {/* Navigation Buttons */}
      <nav style={styles.nav}>
        <button
          style={flag === 'list' ? styles.activeBtn : styles.btn}
          onClick={() => setFlag('list')}
        >
          List of Players
        </button>
        <button
          style={flag === 'indian' ? styles.activeBtn : styles.btn}
          onClick={() => setFlag('indian')}
        >
          Indian Players
        </button>
      </nav>

      {/* Conditional Render via flag variable */}
      <main style={styles.main}>
        {componentToRender}
      </main>
    </div>
  );
};

const styles = {
  app:      { fontFamily: 'Arial, sans-serif', minHeight: '100vh', backgroundColor: '#f0f4f8' },
  header:   { backgroundColor: '#007bff', color: '#fff', padding: '20px 30px', textAlign: 'center' },
  title:    { margin: 0, fontSize: '28px' },
  subtitle: { margin: '8px 0 0', fontSize: '14px', opacity: 0.9 },
  nav:      { display: 'flex', gap: '12px', padding: '16px 30px', backgroundColor: '#e8eef7' },
  btn:      {
    padding: '10px 24px', fontSize: '15px', border: '2px solid #007bff',
    borderRadius: '6px', cursor: 'pointer', backgroundColor: '#fff', color: '#007bff'
  },
  activeBtn: {
    padding: '10px 24px', fontSize: '15px', border: '2px solid #007bff',
    borderRadius: '6px', cursor: 'pointer', backgroundColor: '#007bff', color: '#fff',
    fontWeight: 'bold'
  },
  main: { padding: '20px 30px' },
};

export default App;
```

---

## How the Flag Variable Works

```
flag = 'list'   -->  <ListofPlayers /> is rendered
flag = 'indian' -->  <IndianPlayers /> is rendered
```

```jsx
// if/else assigns JSX to a variable
let componentToRender;
if (flag === 'list') {
  componentToRender = <ListofPlayers />;
} else {
  componentToRender = <IndianPlayers />;
}

// Then render the variable inside JSX
return <div>{componentToRender}</div>;
```

---

## Expected Output

### List of Players View
- Table with all 11 players; scores >= 70 shown in **green**, < 70 in **red**
- Below the table: filtered list of players scoring below 70

### Indian Players View
- **Odd-Index Team** card and **Even-Index Team** card side-by-side (destructuring)
- **T20 Players** card and **Ranji Trophy Players** card
- **Combined Squad** card merging both arrays with spread operator

---

## ES6 Features Summary

| Feature | Where Used | File |
|---|---|---|
| `const` | Player arrays, style objects | Both components |
| Arrow function | `filter()`, `map()` callbacks | `ListofPlayers.js`, `IndianPlayers.js` |
| `map()` | Render all lists and tables | All files |
| `filter()` | Get low scorers, split teams | `ListofPlayers.js`, `IndianPlayers.js` |
| Array Destructuring | `[firstOdd, ...restOdd]` | `IndianPlayers.js` |
| Spread Operator | `[...T20players, ...RanjiTrophy]` | `IndianPlayers.js` |
| Template Literals | `` `${player.name}` `` | Both components |
| `useState` Hook | Toggle flag state | `App.js` |
