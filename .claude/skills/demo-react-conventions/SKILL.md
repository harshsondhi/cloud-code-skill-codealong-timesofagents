---
name: demo-react-conventions
description: Enforces side-effect-free, modern React and TypeScript architecture rules. Auto-loads for all component files.
paths: ["**/*.tsx", "**/*.jsx", "src/**/*.tsx", "src/**/*.jsx"]
---

# React & TypeScript Component Conventions

## 🛠️ Architecture & Type Safety
* **Functional Only**: Use functional components with hooks. Ban class components entirely.
* **Strict TypeScript**: Write all new files in `.tsx`. Explicitly type all parameters. Never use `any`.
* **Isolated Logic**: Extract shared state or complex conditions into custom hooks under `src/hooks/`.

## 📦 File & Export Structure
* **Atomic Files**: Exactly one component per file. Name files in PascalCase matching the component (e.g., `UserCard.tsx`).
* **Squeaky-Clean Exports**: Default export the component. Use named exports for types and constants.
* **Predictable Props**: Name prop interfaces `<Component>Props`. Export them right alongside the component.

## 🛡️ Anti-Side Effect Protocols (Zero-Bug Policy)
* **No Synced State**: Never copy props into state via `useEffect`. Calculate derived data on the fly during render.
* **Event-Driven Mutations**: Trigger API requests or state modifications inside event handlers, never in the render path.
* **Strict Effect Cleanups**: Every `useEffect` tracking timers, intervals, or event listeners must return a cleanup function.
* **Memoization Barriers**: Wrap expensive array filtrations or heavy computations in `useMemo` to protect performance.

## 📐 Reference Skeleton

```tsx
import { useState, useMemo, useEffect } from 'react';

export interface DataViewerProps {
  dataSourceUrl: string;
  rawItems: string[];
}

export default function DataViewer({ dataSourceUrl, rawItems }: DataViewerProps) {
  const [filterText, setFilterText] = useState('');

  // ✅ SAFE: Derived state calculated during render. No useEffect needed.
  const processedItems = useMemo(() => {
    return rawItems.filter(item => item.toLowerCase().includes(filterText.toLowerCase()));
  }, [rawItems, filterText]);

  // ✅ SAFE: Cleanup function clears the side effect immediately on unmount.
  useEffect(() => {
    const handleResize = () => console.log('Window resized');
    window.addEventListener('resize', handleResize);
    
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return (
    <div className="container">
      <input 
        type="text" 
        value={filterText} 
        onChange={(e) => setFilterText(e.target.value)} 
        placeholder="Filter..." 
      />
      <ul>
        {processedItems.map(item => <li key={item}>{item}</li>)}
      </ul>
    </div>
  );
}
```
