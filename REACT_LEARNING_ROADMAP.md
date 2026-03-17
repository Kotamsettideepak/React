# React Learning Roadmap for Docyt-Web

This document outlines all React topics and technologies used in the Docyt-Web codebase, organized in a recommended learning order. Master these topics to effectively work on this project.

## 📚 Documentation Structure

This roadmap is split into multiple files for detailed learning:

1. **REACT_LEARNING_ROADMAP.md** (this file) - Overview and table of contents
2. **REACT_FUNDAMENTALS_EXAMPLES.md** - Detailed examples of React fundamentals, hooks, and patterns
3. **REACT_STATE_MANAGEMENT_EXAMPLES.md** - State management with Context, Jotai, and patterns
4. **REACT_DATA_FETCHING_EXAMPLES.md** - React Query, routing, and form management examples
5. **REACT_ADVANCED_EXAMPLES.md** - Performance optimization, UI libraries, and advanced features

---

## Table of Contents

### Part 1: Core React (See REACT_FUNDAMENTALS_EXAMPLES.md)
1. [React Fundamentals](#1-react-fundamentals)
2. [React Hooks (Core)](#2-react-hooks-core)
3. [Advanced React Hooks](#3-advanced-react-hooks)
4. [React Patterns & Best Practices](#4-react-patterns--best-practices)

### Part 2: State Management (See REACT_STATE_MANAGEMENT_EXAMPLES.md)
5. [State Management](#5-state-management)
   - Context API
   - Jotai Atoms
   - State Lifting Patterns

### Part 3: Data & Routing (See REACT_DATA_FETCHING_EXAMPLES.md)
6. [Data Fetching & Caching](#6-data-fetching--caching)
7. [Routing & Navigation](#7-routing--navigation)
8. [Form Management](#8-form-management)

### Part 4: Advanced Topics (See REACT_ADVANCED_EXAMPLES.md)
9. [Performance Optimization](#9-performance-optimization)
10. [UI Component Libraries](#10-ui-component-libraries)
11. [Advanced React Features](#11-advanced-react-features)
12. [Build Tools & Configuration](#12-build-tools--configuration)
13. [TypeScript with React](#13-typescript-with-react)

---

## Quick Reference: Key Technologies

### Core Stack
- **React**: 19.1.0 (Latest)
- **TypeScript**: 5.8.3
- **Node**: 18.x

### State Management
- **Jotai**: 2.12.1 (Atomic state management)
- **React Context API**: Built-in

### Data Fetching
- **React Query**: 3.39.3 (TanStack Query v3)
- **Axios**: 0.21.1

### Routing
- **React Router**: 6.21.3

### Forms
- **React Hook Form**: 7.25.0
- **Yup**: 0.32.11 (Validation)
- **@hookform/resolvers**: 2.8.8

### UI Libraries
- **Ant Design**: 5.26.3
- **React Select**: 5.10.1
- **React Datepicker**: 8.3.0
- **@dnd-kit** (Drag & Drop): 6.3.1

---

## 1. React Fundamentals

### What You'll Learn
- ✅ Functional Components
- ✅ JSX Syntax
- ✅ Props and Component Composition
- ✅ Event Handling
- ✅ Conditional Rendering
- ✅ Lists and Keys
- ✅ React 19 New Features

### Codebase Usage
- All components use functional components: `src/components/**/*.tsx`
- Extensive JSX throughout the application
- Component composition in UI libraries: `src/components/ui_v2/`, `src/components/common_v2/`

**📖 See detailed examples in: `REACT_FUNDAMENTALS_EXAMPLES.md`**

---

## 2. React Hooks (Core)

### Essential Hooks
1. **useState** - Component state management
2. **useEffect** - Side effects and lifecycle
3. **useContext** - Consume React context
4. **useRef** - DOM references and mutable values
5. **useMemo** - Memoize expensive calculations
6. **useCallback** - Memoize functions (CRITICAL in this codebase)

### Codebase Usage
- **useState**: Used everywhere for local component state
- **useEffect**: Side effects in most components
- **useCallback**: REQUIRED by coding standards for all event handlers
- **useMemo**: Performance optimization for derived values
- **useRef**: DOM access and storing mutable values

**📖 See detailed examples in: `REACT_FUNDAMENTALS_EXAMPLES.md`**

---

## 3. Advanced React Hooks

### Advanced Hooks
1. **useReducer** - Complex state management
2. **useLayoutEffect** - Synchronous DOM effects
3. **useImperativeHandle** - Expose methods to parent
4. **Custom Hooks** - Reusable hook logic

### Codebase Examples
- **useReducer**: `src/components/management_group_dashboard/roles_and_permissions/sections/hooks/use_modal_state.ts`
- **Custom Hooks**: Extensive library in `src/hooks/` (257 files!)
  - `src/hooks/modal.ts` - Modal state management
  - `src/hooks/popover.ts` - Popover management
  - `src/hooks/usePagination.ts` - Pagination logic
  - `src/hooks/use_drag_and_drop.ts` - File drag & drop

**📖 See detailed examples in: `REACT_FUNDAMENTALS_EXAMPLES.md`**

---

## 4. React Patterns & Best Practices

### Key Patterns
1. **Component Composition** - Building complex UIs from simple components
2. **Render Optimization** - React.memo, preventing re-renders
3. **forwardRef** - Passing refs to children
4. **Error Boundaries** - Catching and handling errors
5. **Controlled vs Uncontrolled Components**

### Codebase Usage
- **React.memo**: 744+ instances! Used extensively for performance
- **Error Boundaries**: `src/components/root.tsx` (line 77)
- **forwardRef**: `src/components/ui_v2/table/row.tsx` (line 28)

**📖 See detailed examples in: `REACT_FUNDAMENTALS_EXAMPLES.md`**

---

## 5. State Management

### Technologies Used

#### 5.1 React Context API
- Creating and consuming contexts
- Multiple context providers
- Performance optimization

#### 5.2 Jotai (Primary State Management)
- Atomic state management
- Basic atoms, derived atoms, atom families
- Resettable atoms with persistence
- Integration with URL params and localStorage

### Codebase Examples
- **Contexts**: `src/hooks/contexts/` (16+ context files)
  - BusinessContext, FluxAnalysisContext, BankAccountReconciliationContext
- **Jotai Atoms**: 
  - `src/components/ui_v2/filter/atoms.ts` - Filter state with persistence
  - `src/components/utils_v2/items_selector/atoms.ts` - Selection state
  - `src/components/business_dashboards/atoms.ts` - Dashboard state

**📖 See detailed examples in: `REACT_STATE_MANAGEMENT_EXAMPLES.md`**

---

## 6. Data Fetching & Caching

### React Query (TanStack Query v3)
- useQuery, useMutation, useInfiniteQuery
- Query keys and invalidation
- Optimistic updates
- Custom query hooks
- Bulk mutations
- Error handling

### Codebase Usage
- **Setup**: `src/components/root.tsx` (QueryClientProvider)
- **Query Hooks**: `src/hooks/queries/` (161 files!)
- **Query Keys**: Centralized in `src/constants/query_keys.ts`
- **Examples**:
  - `src/hooks/queries/documents.ts` - Document operations
  - `src/hooks/queries/data_exports.ts` - Infinite queries
  - `src/hooks/queries/flux_analysis.ts` - Complex queries

**📖 See detailed examples in: `REACT_DATA_FETCHING_EXAMPLES.md`**

---

## 7. Routing & Navigation

### React Router v6
- Routes, Route, Outlet components
- useNavigate, useParams, useSearchParams hooks
- Nested routing
- Programmatic navigation
- Route path helpers

### Codebase Usage
- **Router Setup**: `src/components/utils_v2/backbone_router/backbone_router.tsx`
- **Route Definitions**: `src/routes.ts` (325+ lines of path helpers)
- **Examples**:
  - `src/components/revenue_center/router.tsx` - Nested routes
  - `src/components/receipts/router.tsx` - Simple routing

**📖 See detailed examples in: `REACT_DATA_FETCHING_EXAMPLES.md`**

---

## 8. Form Management

### React Hook Form + Yup
- useForm, useController, useFieldArray
- Form validation with Yup schemas
- Dynamic form fields
- Form state management
- Error handling

### Codebase Usage
- **Examples**:
  - `src/components/banking_accounts/transactions/add_transaction/form.tsx`
  - `src/components/management_group_dashboard/roles_and_permissions/new_user_modal/new_user_form.tsx`
  - `src/components/integrations/config/form.tsx`

**📖 See detailed examples in: `REACT_DATA_FETCHING_EXAMPLES.md`**

---

## 9. Performance Optimization

### Techniques
1. **Memoization** - React.memo, useMemo, useCallback
2. **Code Splitting** - React.lazy and Suspense
3. **Debouncing & Throttling** - Input optimization
4. **Infinite Scrolling** - Virtualization patterns
5. **Lazy Loading** - Component and data lazy loading

### Codebase Usage
- **Debouncing**: `src/hooks/utils.ts` (useDebouncedEffect, useDebouncedCallback)
- **Pagination**: `src/hooks/usePagination.ts`
- **Lazy Loading**: `src/components/ui_v2/table/table.tsx` (React.lazy usage)
- **Intersection Observer**: `src/components/accounts_payable/invoice_queue/document_preview_modal/hooks/useLazyPageLoader.ts`

**📖 See detailed examples in: `REACT_ADVANCED_EXAMPLES.md`**

---

## 10. UI Component Libraries

### Major Libraries
1. **Ant Design** - Primary UI library
2. **React Select** - Advanced select components
3. **React Datepicker** - Date/time pickers
4. **@dnd-kit** - Drag and drop
5. **React Dropzone** - File uploads
6. **Chart.js / Recharts** - Data visualization
7. **React PDF Viewer** - PDF rendering

### Codebase Usage
- **Ant Design**: `src/components/ui_antd/`
- **Drag & Drop**: `src/components/ui_v2/table/sortable_table_wrapper.tsx`
- **Custom Components**: `src/components/ui_v2/` (latest patterns)

**📖 See detailed examples in: `REACT_ADVANCED_EXAMPLES.md`**

---

## 11. Advanced React Features

### Topics Covered
1. **React Portals** - Rendering outside DOM hierarchy
2. **React.StrictMode** - Development mode features
3. **Refs Forwarding** - Advanced ref patterns
4. **Web Workers** - Background processing
5. **Third-Party Integrations** - Stripe, Sendbird, AWS, Plaid

### Codebase Usage
- **Portals**: `src/components/ui/modal/root.tsx` (createPortal for modals)
- **StrictMode**: `src/components/root.tsx` (line 70)
- **Web Workers**: PDF.js worker integration

**📖 See detailed examples in: `REACT_ADVANCED_EXAMPLES.md`**

---

## 12. Build Tools & Configuration

### Technologies
- **Webpack 5** - Module bundler
- **TypeScript** - Type checking
- **Sass** - CSS preprocessing
- **ESLint** - Code linting

### Configuration Files
- `webpack.dev.js`, `webpack.prod.js`
- `tsconfig.json`
- `package.json`

---

## 13. TypeScript with React

### Key Concepts
- Component prop types
- Hook types
- Event types
- Generic components
- Utility types

### Codebase Standards
- Interface naming: `I[EntityName]` (e.g., `IModalProps`)
- Type naming: `T[TypeName]` (e.g., `TID`, `TUUID`)
- Common types: `src/types/common.ts`
- Feature types: `src/types/**/*.ts`

**📖 See detailed examples in: `REACT_ADVANCED_EXAMPLES.md`**

---

## Learning Path Recommendations

### Phase 1: Foundation (Weeks 1-2)
Focus on: **REACT_FUNDAMENTALS_EXAMPLES.md**
- React Fundamentals
- Core Hooks (useState, useEffect, useContext)
- TypeScript basics

### Phase 2: Intermediate (Weeks 3-4)
Focus on: **REACT_FUNDAMENTALS_EXAMPLES.md** + **REACT_STATE_MANAGEMENT_EXAMPLES.md**
- Advanced Hooks (useMemo, useCallback, useReducer)
- Custom Hooks patterns
- Jotai state management

### Phase 3: Data & Forms (Weeks 5-6)
Focus on: **REACT_DATA_FETCHING_EXAMPLES.md**
- React Query fundamentals
- React Router navigation
- React Hook Form + Yup validation

### Phase 4: Advanced (Weeks 7-8)
Focus on: **REACT_ADVANCED_EXAMPLES.md**
- Performance optimization
- UI component libraries
- Advanced patterns

### Phase 5: Integration (Weeks 9-10)
- Build tools understanding
- Codebase-specific patterns
- Third-party integrations

---

## Codebase-Specific Patterns (CRITICAL!)

### 1. Types → Requests → Hooks Workflow
**This is MANDATORY in the codebase!**

```
1. Define types in src/types/[feature].ts
2. Create API request functions in src/requests/[feature].ts
3. Create React Query hooks in src/hooks/queries/[feature].ts
4. Use hooks in components (NEVER call API directly!)
```

### 2. Component Discovery Before Creation
**Always check for existing components before creating new ones!**

Search order:
1. `src/components/ui_v2/` (Latest UI components)
2. `src/components/ui/` (Legacy UI components)
3. `src/components/common_v2/` (Latest shared business components)
4. `src/components/common/` (Shared business components)

### 3. useCallback is REQUIRED
**All event handlers MUST be wrapped with useCallback!**

This is enforced by coding standards.

### 4. CSS Variables Usage
**Always use existing SCSS variables!**

Never use hardcoded colors or font sizes. All variables are in:
- `src/styles/shared/variables2.scss`

### 5. Route Path Helpers
**Always use path helper functions from `src/routes.ts`**

Never hardcode URL paths in components!

---

## Resources for Learning

### Official Documentation
- [React Docs](https://react.dev/) - Official React documentation
- [React Router v6](https://reactrouter.com/) - Routing documentation
- [TanStack Query v3](https://tanstack.com/query/v3/docs/react/overview) - Data fetching
- [React Hook Form](https://react-hook-form.com/) - Form library
- [Jotai](https://jotai.org/) - Atomic state management
- [TypeScript Handbook](https://www.typescriptlang.org/docs/) - TypeScript guide
- [Ant Design](https://ant.design/) - UI component library

### Recommended Learning Approach
1. Read official React docs thoroughly
2. Study the detailed example files in order
3. Practice by reading actual codebase files
4. Build small features following codebase patterns
5. Always refer back to workspace rules

---

## Project Statistics

- **Total Components**: 4,656 files in `src/components/`
- **Custom Hooks**: 257 files in `src/hooks/`
- **React Query Hooks**: 161 files in `src/hooks/queries/`
- **Type Definitions**: 202 files in `src/types/`
- **Request Functions**: 160 files in `src/requests/`
- **React.memo Usage**: 744+ instances
- **Context Providers**: 16+ contexts

---

## Next Steps

1. **Read this overview** to understand the big picture
2. **Start with REACT_FUNDAMENTALS_EXAMPLES.md** for detailed examples
3. **Follow the learning path** phase by phase
4. **Practice with actual codebase files** as you learn
5. **Always follow workspace rules** (Types → Requests → Hooks workflow)

---

**Last Updated**: Based on codebase analysis of docyt-web  
**React Version**: 19.1.0  
**Node Version**: 18.x (as per engines in package.json)

---

## Quick Links to Example Files

- 📘 **[REACT_FUNDAMENTALS_EXAMPLES.md](./REACT_FUNDAMENTALS_EXAMPLES.md)** - React basics, hooks, and patterns
- 📗 **[REACT_STATE_MANAGEMENT_EXAMPLES.md](./REACT_STATE_MANAGEMENT_EXAMPLES.md)** - Context and Jotai examples  
- 📙 **[REACT_DATA_FETCHING_EXAMPLES.md](./REACT_DATA_FETCHING_EXAMPLES.md)** - React Query, routing, forms
- 📕 **[REACT_ADVANCED_EXAMPLES.md](./REACT_ADVANCED_EXAMPLES.md)** - Performance, UI libraries, advanced topics

