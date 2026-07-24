# ReactJS HOL 12: Conditional Rendering

## Objective
Implement conditional rendering in a ticket booking app where guest and logged-in users see different pages.

---

## Task
Create **`ticketbookingapp`** where:
- **Guest users** see flight details but cannot book
- **Logged-in users** can book tickets
- Login/Logout buttons toggle between the two views

---

## Setup

```bash
npx create-react-app ticketbookingapp
cd ticketbookingapp
npm start
```

---

## App.js — All 4 Ways of Conditional Rendering

```jsx
// src/App.js
import React, { Component } from 'react';
import GuestPage from './GuestPage';
import UserPage from './UserPage';

class App extends Component {

  constructor(props) {
    super(props);
    this.state = {
      isLoggedIn: false,
    };
    this.handleLogin  = this.handleLogin.bind(this);
    this.handleLogout = this.handleLogout.bind(this);
  }

  handleLogin()  { this.setState({ isLoggedIn: true });  }
  handleLogout() { this.setState({ isLoggedIn: false }); }

  render() {
    const { isLoggedIn } = this.state;

    // ── METHOD 1: if/else statement (outside JSX) ────────────────────
    let pageContent;
    if (isLoggedIn) {
      pageContent = <UserPage onLogout={this.handleLogout} />;
    } else {
      pageContent = <GuestPage onLogin={this.handleLogin} />;
    }

    return (
      <div style={{ fontFamily: 'Arial', maxWidth: '700px', margin: '0 auto', padding: '20px' }}>
        <h1>✈ Sky Wings Airlines</h1>

        {/* Status indicator */}
        <p>Status: <strong>{isLoggedIn ? '🟢 Logged In' : '🔴 Guest'}</strong></p>

        {/* ── METHOD 2: Ternary Operator (inline in JSX) ─────────────── */}
        <div style={{ marginBottom: '20px', padding: '10px', background: '#f0f0f0', borderRadius: '6px' }}>
          <strong>Ternary:</strong>{' '}
          {isLoggedIn
            ? <span style={{ color: 'green' }}>Welcome back, Traveller!</span>
            : <span style={{ color: 'gray' }}>Please log in to book tickets.</span>
          }
        </div>

        {/* ── METHOD 3: Logical && Operator ──────────────────────────── */}
        {isLoggedIn && (
          <div style={{ marginBottom: '20px', padding: '10px', background: '#e8f5e9', borderRadius: '6px' }}>
            <strong>&amp;&amp; Operator:</strong> 🎫 Your loyalty points: <strong>1,250</strong>
          </div>
        )}

        {/* ── METHOD 4: Element Variable (pageContent defined above) ─── */}
        {pageContent}
      </div>
    );
  }
}

export default App;
```

---

## GuestPage.js

```jsx
// src/GuestPage.js
import React from 'react';

const flights = [
  { id: 'AI101', from: 'Mumbai',  to: 'Delhi',    time: '06:00', price: '₹4,500' },
  { id: 'SG202', from: 'Chennai', to: 'Bangalore', time: '09:30', price: '₹2,200' },
  { id: 'IN303', from: 'Kolkata', to: 'Hyderabad', time: '14:00', price: '₹3,800' },
];

function GuestPage({ onLogin }) {
  return (
    <div>
      <h2>Available Flights</h2>
      <p style={{ color: '#888' }}>
        Browse flights below. <strong>Log in to book tickets.</strong>
      </p>

      <table style={{ width: '100%', borderCollapse: 'collapse' }}>
        <thead>
          <tr style={{ backgroundColor: '#1a73e8', color: 'white' }}>
            <th style={th}>Flight</th>
            <th style={th}>From</th>
            <th style={th}>To</th>
            <th style={th}>Time</th>
            <th style={th}>Price</th>
            <th style={th}>Action</th>
          </tr>
        </thead>
        <tbody>
          {flights.map(flight => (
            <tr key={flight.id} style={{ borderBottom: '1px solid #ddd' }}>
              <td style={td}>{flight.id}</td>
              <td style={td}>{flight.from}</td>
              <td style={td}>{flight.to}</td>
              <td style={td}>{flight.time}</td>
              <td style={td}>{flight.price}</td>
              <td style={td}>
                <button
                  onClick={onLogin}
                  style={{ padding: '4px 12px', cursor: 'pointer', background: '#1a73e8', color: 'white', border: 'none', borderRadius: '4px' }}
                >
                  Login to Book
                </button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>

      <button
        onClick={onLogin}
        style={{ marginTop: '20px', padding: '10px 24px', background: '#34a853', color: 'white', border: 'none', borderRadius: '6px', cursor: 'pointer', fontSize: '16px' }}
      >
        🔐 Login
      </button>
    </div>
  );
}

const th = { padding: '10px', textAlign: 'left' };
const td = { padding: '10px' };

export default GuestPage;
```

---

## UserPage.js

```jsx
// src/UserPage.js
import React, { useState } from 'react';

const flights = [
  { id: 'AI101', from: 'Mumbai',  to: 'Delhi',    time: '06:00', price: '₹4,500' },
  { id: 'SG202', from: 'Chennai', to: 'Bangalore', time: '09:30', price: '₹2,200' },
  { id: 'IN303', from: 'Kolkata', to: 'Hyderabad', time: '14:00', price: '₹3,800' },
];

function UserPage({ onLogout }) {
  const [booked, setBooked] = useState(null);

  const bookFlight = (flight) => {
    setBooked(flight);
  };

  return (
    <div>
      <h2>Book Your Flight</h2>

      {/* Show booking confirmation when a flight is booked */}
      {booked ? (
        <div style={{ padding: '16px', background: '#e8f5e9', borderRadius: '8px', marginBottom: '20px' }}>
          <h3>✅ Booking Confirmed!</h3>
          <p>Flight <strong>{booked.id}</strong> — {booked.from} → {booked.to}</p>
          <p>Departure: <strong>{booked.time}</strong> | Price: <strong>{booked.price}</strong></p>
          <button onClick={() => setBooked(null)} style={btnStyle}>Book Another</button>
        </div>
      ) : (
        <table style={{ width: '100%', borderCollapse: 'collapse' }}>
          <thead>
            <tr style={{ backgroundColor: '#34a853', color: 'white' }}>
              <th style={th}>Flight</th>
              <th style={th}>From</th>
              <th style={th}>To</th>
              <th style={th}>Time</th>
              <th style={th}>Price</th>
              <th style={th}>Action</th>
            </tr>
          </thead>
          <tbody>
            {flights.map(flight => (
              <tr key={flight.id} style={{ borderBottom: '1px solid #ddd' }}>
                <td style={td}>{flight.id}</td>
                <td style={td}>{flight.from}</td>
                <td style={td}>{flight.to}</td>
                <td style={td}>{flight.time}</td>
                <td style={td}>{flight.price}</td>
                <td style={td}>
                  <button
                    onClick={() => bookFlight(flight)}
                    style={{ ...btnStyle, background: '#1a73e8' }}
                  >
                    Book Now
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      )}

      <button
        onClick={onLogout}
        style={{ marginTop: '20px', padding: '10px 24px', background: '#ea4335', color: 'white', border: 'none', borderRadius: '6px', cursor: 'pointer' }}
      >
        🚪 Logout
      </button>
    </div>
  );
}

const th      = { padding: '10px', textAlign: 'left' };
const td      = { padding: '10px' };
const btnStyle = { padding: '6px 14px', color: 'white', border: 'none', borderRadius: '4px', cursor: 'pointer' };

export default UserPage;
```

---

## 4 Ways of Conditional Rendering — Summary

| Method | Syntax | Best Used For |
|---|---|---|
| **if/else** | `if (condition) { ... } else { ... }` | Complex conditions, multiple branches |
| **Ternary** | `condition ? <A /> : <B />` | Simple two-option inline render |
| **Logical &&** | `condition && <Component />` | Show/hide a single element |
| **Element Variable** | `let el = null; if (x) el = <A />;` | Preparing complex JSX before returning |

---

## Key Takeaways
- React doesn't have a special conditional directive — use standard JavaScript logic
- `null`, `undefined`, `false` render nothing in JSX — safely usable as "no output"
- Keep conditional logic **outside** the `return()` when it's complex (use element variables)
- Ternary is the most common pattern for simple Login/Logout toggle scenarios
