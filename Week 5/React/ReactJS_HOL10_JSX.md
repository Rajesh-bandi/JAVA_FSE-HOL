# ReactJS HOL 10 – JSX in React

## Objective
Understand and use JSX (JavaScript XML) syntax to build a React application that renders dynamic content, uses expressions, applies conditional CSS, and works with lists.

---

## JSX vs HTML – Key Differences

| Aspect | HTML | JSX |
|---|---|---|
| Class attribute | `class="container"` | `className="container"` |
| Event handlers | `onclick="fn()"` | `onClick={fn}` (camelCase) |
| Self-closing tags | `<br>`, `<img>` | `<br />`, `<img />` (required) |
| JavaScript expressions | Not supported inline | `{expression}` inside `{}` |
| Style attribute | `style="color:red"` | `style={{ color: 'red' }}` (object) |
| `for` attribute | `<label for="id">` | `<label htmlFor="id">` |
| Comments | `<!-- comment -->` | `{/* comment */}` |
| Return | N/A | Must return a single root element |

---

## Project Setup

```bash
npx create-react-app officespacerentalapp
cd officespacerentalapp
npm start
```

---

## Project Structure

```
officespacerentalapp/
├── src/
│   ├── App.js
│   └── OfficeList.js
├── public/
│   └── office.jpg        (add any office image here)
└── package.json
```

---

## `App.js`

```jsx
// src/App.js
import React from 'react';
import OfficeList from './OfficeList';

const App = () => {
  return (
    <div style={styles.app}>
      {/* JSX Heading Element for page title */}
      <header style={styles.header}>
        <h1 style={styles.title}>Office Space Rental App</h1>
        <p style={styles.subtitle}>Find your perfect workspace</p>
      </header>

      {/* JSX Image Element with attributes */}
      <div style={styles.imageContainer}>
        <img
          src="https://images.unsplash.com/photo-1497366216548-37526070297c?w=900"
          alt="Office Space"
          style={styles.bannerImage}
        />
        <p style={styles.imageCaption}>Premium Office Spaces Available Across the City</p>
      </div>

      {/* Render OfficeList component */}
      <OfficeList />
    </div>
  );
};

const styles = {
  app:           { fontFamily: 'Arial, sans-serif', minHeight: '100vh', backgroundColor: '#f5f6fa' },
  header:        { backgroundColor: '#2c3e50', color: '#fff', padding: '24px 30px', textAlign: 'center' },
  title:         { margin: 0, fontSize: '32px', letterSpacing: '1px' },
  subtitle:      { margin: '8px 0 0', fontSize: '15px', color: '#bdc3c7' },
  imageContainer:{ textAlign: 'center', margin: '20px 0' },
  bannerImage:   { width: '90%', maxHeight: '300px', objectFit: 'cover', borderRadius: '10px', boxShadow: '0 4px 12px rgba(0,0,0,0.2)' },
  imageCaption:  { color: '#7f8c8d', marginTop: '8px', fontStyle: 'italic' },
};

export default App;
```

---

## `OfficeList.js`

```jsx
// src/OfficeList.js
import React from 'react';

const OfficeList = () => {

  // JSX Object: single office object with Name, Rent, Address
  const featuredOffice = {
    Name:    'Prestige Tech Tower',
    Rent:    75000,
    Address: '14, Outer Ring Road, Bangalore - 560103',
  };

  // JSX Expression: array of office objects rendered with map()
  const offices = [
    { id: 1, Name: 'Regus Brigade Gateway',    Rent: 45000,  Address: 'Malleswaram, Bangalore'      },
    { id: 2, Name: 'WeWork Galaxy',             Rent: 68000,  Address: 'Residency Road, Bangalore'   },
    { id: 3, Name: 'Prestige Tech Tower',       Rent: 75000,  Address: 'Outer Ring Road, Bangalore'  },
    { id: 4, Name: 'IndiQube Sigma',            Rent: 52000,  Address: 'Electronic City, Bangalore'  },
    { id: 5, Name: 'Bhive Workspace',           Rent: 38000,  Address: 'HSR Layout, Bangalore'       },
    { id: 6, Name: 'GoWork Central Square',     Rent: 60000,  Address: 'MG Road, Bangalore'          },
    { id: 7, Name: 'Awfis Koramangala',         Rent: 42000,  Address: 'Koramangala, Bangalore'      },
    { id: 8, Name: 'Smartworks Eco Space',      Rent: 80000,  Address: 'Bellandur, Bangalore'        },
  ];

  return (
    <div style={styles.container}>

      {/* ── Section 1: Featured Office (Single Object) ── */}
      <section style={styles.section}>
        <h2 style={styles.sectionTitle}>Featured Office Space</h2>
        <div style={styles.featuredCard}>
          {/* JSX expressions using {} to embed object properties */}
          <h3 style={styles.officeName}>{featuredOffice.Name}</h3>
          <p style={styles.officeDetail}>
            <strong>Monthly Rent:</strong>{' '}
            <span style={{ color: featuredOffice.Rent < 60000 ? 'red' : 'green', fontWeight: 'bold' }}>
              Rs. {featuredOffice.Rent.toLocaleString('en-IN')}
            </span>
          </p>
          <p style={styles.officeDetail}>
            <strong>Address:</strong> {featuredOffice.Address}
          </p>
        </div>
      </section>

      {/* ── Section 2: All Offices List with conditional CSS ── */}
      <section style={styles.section}>
        <h2 style={styles.sectionTitle}>All Available Offices</h2>
        <p style={styles.legend}>
          <span style={{ color: 'red', fontWeight: 'bold' }}>Red</span> = Rent below Rs. 60,000 &nbsp;|&nbsp;
          <span style={{ color: 'green', fontWeight: 'bold' }}>Green</span> = Rent Rs. 60,000 and above
        </p>

        {/* map() renders each office as a card */}
        <div style={styles.grid}>
          {offices.map((office) => {

            // Conditional CSS: rent < 60000 => red border, else green border
            const isAffordable = office.Rent < 60000;
            const cardStyle = {
              ...styles.card,
              borderLeft: isAffordable ? '5px solid red' : '5px solid green',
            };
            const rentStyle = {
              fontWeight: 'bold',
              color: isAffordable ? 'red' : 'green',
            };

            return (
              // key prop required on root element inside map()
              <div key={office.id} style={cardStyle}>
                {/* JSX Expression: embed JS variable in markup */}
                <h3 style={styles.officeName}>{office.Name}</h3>
                <p style={styles.officeDetail}>
                  <strong>Rent:</strong>{' '}
                  {/* Conditional inline style based on rent value */}
                  <span style={rentStyle}>
                    Rs. {office.Rent.toLocaleString('en-IN')} / month
                  </span>
                </p>
                <p style={styles.officeDetail}>
                  <strong>Address:</strong> {office.Address}
                </p>
                <button style={isAffordable ? styles.btnAffordable : styles.btnPremium}>
                  {/* Ternary inside JSX {} expression */}
                  {isAffordable ? 'Book Now (Budget)' : 'Enquire (Premium)'}
                </button>
              </div>
            );
          })}
        </div>
      </section>

      {/* ── Section 3: Summary Stats ── */}
      <section style={styles.section}>
        <h2 style={styles.sectionTitle}>Summary</h2>
        <div style={styles.statsRow}>
          <div style={styles.statCard}>
            <h3>Total Listings</h3>
            {/* JSX Expression: JS value in curly braces */}
            <p style={styles.statValue}>{offices.length}</p>
          </div>
          <div style={styles.statCard}>
            <h3>Budget Offices</h3>
            <p style={{ ...styles.statValue, color: 'red' }}>
              {offices.filter(o => o.Rent < 60000).length}
            </p>
          </div>
          <div style={styles.statCard}>
            <h3>Premium Offices</h3>
            <p style={{ ...styles.statValue, color: 'green' }}>
              {offices.filter(o => o.Rent >= 60000).length}
            </p>
          </div>
          <div style={styles.statCard}>
            <h3>Avg. Rent</h3>
            <p style={styles.statValue}>
              Rs. {Math.round(offices.reduce((sum, o) => sum + o.Rent, 0) / offices.length).toLocaleString('en-IN')}
            </p>
          </div>
        </div>
      </section>
    </div>
  );
};

const styles = {
  container:      { padding: '20px 30px' },
  section:        { marginBottom: '30px' },
  sectionTitle:   { color: '#2c3e50', borderBottom: '2px solid #3498db', paddingBottom: '6px' },
  legend:         { marginBottom: '14px', fontSize: '14px' },
  grid:           { display: 'grid', gridTemplateColumns: 'repeat(auto-fill, minmax(280px, 1fr))', gap: '16px' },
  card:           { backgroundColor: '#fff', borderRadius: '8px', padding: '16px', boxShadow: '0 2px 8px rgba(0,0,0,0.1)' },
  featuredCard:   { backgroundColor: '#fff', borderRadius: '8px', padding: '20px', boxShadow: '0 4px 16px rgba(0,0,0,0.15)', borderLeft: '5px solid #3498db', maxWidth: '500px' },
  officeName:     { margin: '0 0 10px', color: '#2c3e50' },
  officeDetail:   { margin: '6px 0', color: '#555', fontSize: '14px' },
  btnAffordable:  { marginTop: '10px', padding: '8px 16px', backgroundColor: '#e74c3c', color: '#fff', border: 'none', borderRadius: '4px', cursor: 'pointer' },
  btnPremium:     { marginTop: '10px', padding: '8px 16px', backgroundColor: '#27ae60', color: '#fff', border: 'none', borderRadius: '4px', cursor: 'pointer' },
  statsRow:       { display: 'flex', gap: '16px', flexWrap: 'wrap' },
  statCard:       { flex: 1, minWidth: '120px', backgroundColor: '#fff', borderRadius: '8px', padding: '16px', textAlign: 'center', boxShadow: '0 2px 8px rgba(0,0,0,0.1)' },
  statValue:      { fontSize: '24px', fontWeight: 'bold', color: '#2c3e50', margin: 0 },
};

export default OfficeList;
```

---

## JSX Concepts Explained

### 1. JSX Elements

JSX looks like HTML but it is JavaScript. Every JSX element is compiled to a `React.createElement()` call.

```jsx
// JSX
const element = <h1 className="title">Hello World</h1>;

// Compiled JavaScript (what Babel produces)
const element = React.createElement('h1', { className: 'title' }, 'Hello World');
```

### 2. JSX Expressions – `{}`

Curly braces embed any valid JavaScript expression:

```jsx
const name = "Bangalore";
const rent = 60000;

// String variable
<p>{name}</p>

// Arithmetic
<p>{rent * 12} per year</p>

// Ternary operator
<span style={{ color: rent < 60000 ? 'red' : 'green' }}>{rent}</span>

// Function call
<p>{new Date().getFullYear()}</p>

// Array method
<p>{offices.length} offices found</p>
```

### 3. JSX Attributes

```jsx
// className instead of class
<div className="container">

// htmlFor instead of for
<label htmlFor="email">Email</label>

// camelCase event handlers
<button onClick={handleClick}>Click</button>
<input onChange={handleChange} />

// Self-closing tags MUST have />
<img src="logo.png" alt="Logo" />
<br />
<input type="text" />
```

### 4. Inline Styles in JSX

Styles are passed as a **JavaScript object** (not a string):

```jsx
// HTML way (NOT valid in JSX)
<div style="color: red; font-size: 16px">

// JSX way - double curly braces: outer {} for expression, inner {} for object
<div style={{ color: 'red', fontSize: '16px' }}>

// Conditional style
<span style={{ color: rent < 60000 ? 'red' : 'green' }}>
  Rs. {rent}
</span>
```

### 5. Rendering Lists with `map()`

```jsx
const offices = [
  { id: 1, Name: 'Regus', Rent: 45000 },
  { id: 2, Name: 'WeWork', Rent: 68000 },
];

// map() + key prop (key must be unique and stable)
<ul>
  {offices.map((office) => (
    <li key={office.id}>{office.Name} - Rs. {office.Rent}</li>
  ))}
</ul>
```

### 6. JSX Comments

```jsx
return (
  <div>
    {/* This is a JSX comment */}
    <p>Content here</p>
  </div>
);
```

---

## Conditional CSS Logic

```jsx
// Rule: Rent < 60000 => red   |   Rent >= 60000 => green
const rentStyle = {
  color: office.Rent < 60000 ? 'red' : 'green',
  fontWeight: 'bold',
};

// Applied inline
<span style={rentStyle}>Rs. {office.Rent}</span>
```

---

## Expected Output

| Section | Content |
|---|---|
| Header | Page title: "Office Space Rental App" |
| Banner Image | Full-width office photo with caption |
| Featured Office | Single card showing name, rent (green), address |
| Office Grid | Cards for all 8 offices; budget offices have red border/text, premium have green |
| Summary Stats | Total, Budget count, Premium count, Average rent |

---

## Quick JSX Cheat Sheet

```jsx
// 1. Must return a single root element (wrap in <div> or <>...</>)
return (
  <>
    <h1>Title</h1>
    <p>Content</p>
  </>
);

// 2. className (not class)
<div className="myClass">

// 3. Expressions in {}
<p>{2 + 2}</p>          // renders 4
<p>{user.name}</p>      // renders variable

// 4. Self-closing tags
<img src="x.jpg" alt="x" />
<input type="text" />

// 5. Inline style = JS object
<p style={{ color: 'blue', fontSize: 16 }}>

// 6. Event handlers = camelCase function reference
<button onClick={myFunction}>Click</button>
```
