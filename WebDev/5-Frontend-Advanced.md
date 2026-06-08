# Recoil: Advanced State Management

## Introduction
Recoil is a state management library for React that provides atomic state management with fine-grained reactivity.

## Key Components
- **Atoms**: Smallest units of state that components can subscribe to
- **Selectors**: Derived state computed from atoms

## Recoil vs Context API

### Context API Issues
- All components re-render whenever context value changes (inefficient)

### Recoil Advantages
- Provides **atomic control** - only components subscribed to specific atoms re-render
- More granular reactivity than Context API

## Getting Started

### Installation
```bash
npx create-react-app my-app
npm install recoil
```

### Setup Steps
1. Wrap your app with `RecoilRoot`
   ```jsx
   import { RecoilRoot } from 'recoil';
   
   function App() {
     return (
       <RecoilRoot>
         {/* Your app */}
       </RecoilRoot>
     );
   }
   ```

2. Create atoms in `src/store/atoms.js`
3. Use `useRecoilValue()` hook to access atom values

### Key Behavior
- Only components that subscribe to changed atoms will re-render
- Components that don't use an atom won't be affected by its state changes

## Comparison: Memo vs Recoil

### Memo
- Prevents unnecessary re-renders when props haven't changed
- In React, if a parent re-renders, all children re-render by default
- `React.memo()` prevents child re-render only if props are unchanged

### Recoil
- More powerful than memo because it prevents re-renders at the state level
- Directly controls which components subscribe to state changes

## Selectors

Selectors are derived state - they compute new values based on atoms.

### How Selectors Work
- Created from atom values
- Only trigger re-renders in subscribed components when the selector's derived value changes
- Useful for filtering, transforming, or combining atom data
- When global state changes, only components subscribed to affected selectors re-render
