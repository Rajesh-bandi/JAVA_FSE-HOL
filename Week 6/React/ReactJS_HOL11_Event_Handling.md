# ReactJS HOL 11: Event Handling

## Objective
Handle various React events including button clicks, argument passing, synthetic events, and a currency converter.

---

## Task
Create React app **`eventexamplesapp`** with:
1. **Counter** — Increment / Decrement buttons (Increment also says Hello)
2. **'Say Welcome'** button — passes argument to handler
3. **Synthetic OnPress** button — shows 'I was clicked'
4. **CurrencyConvertor** — converts Indian Rupees to Euro

---

## Setup

```bash
npx create-react-app eventexamplesapp
cd eventexamplesapp
npm start
```

---

## App.js

```jsx
// src/App.js
import React, { Component } from 'react';
import CurrencyConvertor from './CurrencyConvertor';

class App extends Component {

  constructor(props) {
    super(props);
    this.state = {
      counter:  0,
      message:  '',
      clicked:  false,
    };

    // Bind methods to 'this'
    this.increment   = this.increment.bind(this);
    this.decrement   = this.decrement.bind(this);
    this.sayHello    = this.sayHello.bind(this);
    this.sayMessage  = this.sayMessage.bind(this);
    this.handlePress = this.handlePress.bind(this);
  }

  // ── Counter: Increment (also calls sayHello) ─────────────────────────
  increment() {
    this.setState(prevState => ({ counter: prevState.counter + 1 }));
    this.sayHello();
  }

  sayHello() {
    this.setState({ message: 'Hello! Counter increased!' });
  }

  // ── Counter: Decrement ───────────────────────────────────────────────
  decrement() {
    this.setState(prevState => ({
      counter: prevState.counter - 1,
      message: ''
    }));
  }

  // ── Passing Arguments to Event Handler ──────────────────────────────
  sayMessage(msg) {
    this.setState({ message: `${msg} - You clicked the button!` });
  }

  // ── Synthetic Event Example ──────────────────────────────────────────
  handlePress(event) {
    // 'event' is a React SyntheticEvent wrapping the native browser event
    console.log('Event type:', event.type);          // 'click'
    console.log('Event target:', event.target.id);   // 'press-btn'
    this.setState({ clicked: true, message: 'I was clicked' });
  }

  render() {
    const { counter, message, clicked } = this.state;

    return (
      <div style={{ fontFamily: 'Arial', padding: '30px', maxWidth: '600px' }}>
        <h1>React Event Handling Demo</h1>

        {/* ── Counter ────────────────────────────────────────────── */}
        <section style={{ marginBottom: '30px' }}>
          <h2>Counter</h2>
          <p>Count: <strong>{counter}</strong></p>

          {/* Increment: invokes multiple methods */}
          <button
            onClick={this.increment}
            style={{ marginRight: '10px', padding: '8px 16px', cursor: 'pointer' }}
          >
            Increment
          </button>

          <button
            onClick={this.decrement}
            style={{ padding: '8px 16px', cursor: 'pointer' }}
          >
            Decrement
          </button>

          {message && <p style={{ color: 'green' }}>{message}</p>}
        </section>

        {/* ── Passing Argument ───────────────────────────────────── */}
        <section style={{ marginBottom: '30px' }}>
          <h2>Say Welcome (Passing Argument)</h2>
          {/* Arrow function in JSX to pass 'welcome' as argument */}
          <button
            onClick={() => this.sayMessage('Welcome')}
            style={{ padding: '8px 16px', cursor: 'pointer' }}
          >
            Say Welcome
          </button>
        </section>

        {/* ── Synthetic Event ────────────────────────────────────── */}
        <section style={{ marginBottom: '30px' }}>
          <h2>Synthetic Event — OnPress</h2>
          <button
            id="press-btn"
            onClick={this.handlePress}
            style={{ padding: '8px 16px', cursor: 'pointer' }}
          >
            Press Me (OnPress)
          </button>
          {clicked && (
            <p style={{ color: 'blue', fontWeight: 'bold' }}>I was clicked</p>
          )}
        </section>

        {/* ── Currency Convertor ─────────────────────────────────── */}
        <section>
          <h2>Currency Convertor</h2>
          <CurrencyConvertor />
        </section>
      </div>
    );
  }
}

export default App;
```

---

## CurrencyConvertor.js

```jsx
// src/CurrencyConvertor.js
import React, { Component } from 'react';

// 1 EUR = 89 INR (approximate rate)
const EUR_TO_INR = 89;

class CurrencyConvertor extends Component {

  constructor(props) {
    super(props);
    this.state = {
      rupees: '',
      euros:  null,
    };
    this.handleChange  = this.handleChange.bind(this);
    this.handleSubmit  = this.handleSubmit.bind(this);
  }

  // Handle input change (onChange event)
  handleChange(event) {
    this.setState({ rupees: event.target.value, euros: null });
  }

  // Handle Convert button click (onClick event)
  handleSubmit(event) {
    event.preventDefault();  // Prevent page reload if inside a form
    const rupees = parseFloat(this.state.rupees);
    if (isNaN(rupees) || rupees < 0) {
      alert('Please enter a valid positive number');
      return;
    }
    const euros = (rupees / EUR_TO_INR).toFixed(2);
    this.setState({ euros });
  }

  render() {
    const { rupees, euros } = this.state;
    return (
      <div style={{ padding: '16px', border: '1px solid #ccc', borderRadius: '8px' }}>
        <p>Exchange Rate: 1 EUR = ₹{EUR_TO_INR}</p>

        <label htmlFor="rupee-input">Amount in Rupees (₹): </label>
        <input
          id="rupee-input"
          type="number"
          value={rupees}
          onChange={this.handleChange}
          placeholder="Enter amount in ₹"
          style={{ margin: '0 10px', padding: '6px', width: '150px' }}
        />

        <button
          onClick={this.handleSubmit}
          style={{ padding: '6px 14px', cursor: 'pointer' }}
        >
          Convert to Euro
        </button>

        {euros !== null && (
          <p style={{ marginTop: '12px', fontSize: '18px', color: '#333' }}>
            ₹{rupees} = <strong>€{euros}</strong>
          </p>
        )}
      </div>
    );
  }
}

export default CurrencyConvertor;
```

---

## React Event Handling Reference

| React Event | HTML Equivalent | Description |
|---|---|---|
| `onClick` | `onclick` | Mouse click on element |
| `onChange` | `onchange` | Input value changed |
| `onSubmit` | `onsubmit` | Form submitted |
| `onKeyPress` | `onkeypress` | Key pressed (deprecated → use `onKeyDown`) |
| `onKeyDown` | `onkeydown` | Key pressed down |
| `onMouseOver` | `onmouseover` | Mouse enters element |
| `onFocus` | `onfocus` | Element receives focus |
| `onBlur` | `onblur` | Element loses focus |

## Synthetic Events
React wraps native browser events in a **SyntheticEvent** object for cross-browser consistency:
```jsx
handleClick(event) {
  event.preventDefault();    // Prevent default browser action
  event.stopPropagation();   // Stop event bubbling up the DOM
  console.log(event.type);   // 'click'
  console.log(event.target); // The DOM element that was clicked
}
```

## Passing Arguments — Two Ways
```jsx
{/* Method 1: Arrow function (inline) */}
<button onClick={() => this.handleMessage('Hello')}>Say Hello</button>

{/* Method 2: .bind() in constructor */}
// In constructor: this.handleMessage = this.handleMessage.bind(this, 'Hello');
<button onClick={this.handleMessage}>Say Hello</button>
```
