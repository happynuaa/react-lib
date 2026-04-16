// Example: Using the library in a React application

// 1. Install the library
// npm install @your-org/react-components

// 2. Set up .npmrc for GitHub Packages
// @your-org:registry=https://npm.pkg.github.com
// //npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN

// 3. Import and use components
import { Button, useCounter, clamp, formatNumber } from '@your-org/react-components';
import React from 'react';

export function App() {
  const { count, increment, decrement, reset } = useCounter(0);

  return (
    <div style={{ padding: '20px' }}>
      <h1>React Component Library Example</h1>

      {/* Using Button component */}
      <section>
        <h2>Button Component</h2>
        <Button variant="primary" onClick={() => console.log('Primary')}>
          Primary Button
        </Button>
        <Button variant="secondary" onClick={() => console.log('Secondary')}>
          Secondary Button
        </Button>
        <Button variant="danger" onClick={() => console.log('Delete')}>
          Danger Button
        </Button>
      </section>

      {/* Using useCounter hook */}
      <section>
        <h2>useCounter Hook</h2>
        <p>Count: {count}</p>
        <Button onClick={increment} size="sm">
          Increment
        </Button>
        <Button onClick={decrement} size="sm">
          Decrement
        </Button>
        <Button onClick={reset} size="sm">
          Reset
        </Button>
      </section>

      {/* Using utility functions */}
      <section>
        <h2>Utility Functions</h2>
        <p>Clamped value (5, 0-10): {clamp(5, 0, 10)}</p>
        <p>Formatted number (1234567): {formatNumber(1234567)}</p>
      </section>
    </div>
  );
}
