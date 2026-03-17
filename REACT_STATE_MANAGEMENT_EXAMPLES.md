# React State Management with Code Examples

This document provides detailed explanations and real code examples from the Docyt-Web codebase for state management using Context API and Jotai.

---

## Table of Contents

1. [React Context API](#1-react-context-api)
2. [Jotai Atomic State Management](#2-jotai-atomic-state-management)
3. [State Management Patterns](#3-state-management-patterns)
4. [When to Use Which](#4-when-to-use-which)

---

## 1. React Context API

### 1.1 What is Context API?

**Definition**: Context provides a way to pass data through the component tree without manually passing props at every level. It's designed to share data that can be considered "global" for a tree of React components.

### 1.2 Creating Context Step-by-Step

**Complete Real Example**: `src/components/flux_analysis/context.tsx`

```typescript
// Step 1: Import required hooks
import React, { createContext, useContext, useState, useCallback, useMemo, FC, ReactNode } from 'react';

// Step 2: Define the data types
export interface FluxSummary {
  total: number;
  cleared: number;
}

// Step 3: Define the context value interface
interface FluxAnalysisContextType {
  counts: Record<string, FluxSummary | undefined>;
  setCounts: (counts: Record<string, FluxSummary | undefined>) => void;
  updateCount: (pageKey: PageKey, summary: FluxSummary) => void;
}

// Step 4: Create the Context with undefined initial value
export const FluxAnalysisContext = createContext<FluxAnalysisContextType | undefined>(undefined);

// Step 5: Create the Provider Component
export const FluxAnalysisProvider: FC<{children: ReactNode}> = ({ children }) => {
  // State management
  const [counts, setCounts] = useState<Record<string, FluxSummary | undefined>>({});

  // Create memoized update function
  const updateCount = useCallback((pageKey: PageKey, summary: FluxSummary) => {
    setCounts((prevCounts) => {
      // Optimization: only update if values actually changed
      if (prevCounts[pageKey]?.total === summary.total && 
          prevCounts[pageKey]?.cleared === summary.cleared) {
        return prevCounts; // Return same reference to prevent re-renders
      }
      return {
        ...prevCounts,
        [pageKey]: summary,
      };
    });
  }, []);

  // IMPORTANT: Memoize context value to prevent unnecessary re-renders
  const contextValue = useMemo(() => ({ 
    counts, 
    setCounts, 
    updateCount 
  }), [counts, setCounts, updateCount]);

  return (
    <FluxAnalysisContext.Provider value={contextValue}>
      {children}
    </FluxAnalysisContext.Provider>
  );
};

// Step 6: Create custom hook to consume context
export const useFluxAnalysisContext = () => {
  const context = useContext(FluxAnalysisContext);

  // Always validate context exists
  if (!context) {
    throw new Error('useFluxAnalysisContext must be used within a FluxAnalysisProvider');
  }

  return context;
};
```

### 1.3 Using Context in Your App

**Wrapping App with Provider**:
```typescript
const App = () => {
  return (
    <FluxAnalysisProvider>
      <YourComponents />
    </FluxAnalysisProvider>
  );
};
```

**Consuming Context in Components**:
```typescript
const FluxSummaryComponent = () => {
  // Use the custom hook (not useContext directly!)
  const { counts, updateCount } = useFluxAnalysisContext();

  const handleUpdate = () => {
    updateCount('page1', { total: 10, cleared: 5 });
  };

  return (
    <div>
      <p>Total: {counts.page1?.total}</p>
      <p>Cleared: {counts.page1?.cleared}</p>
      <button onClick={handleUpdate}>Update Count</button>
    </div>
  );
};
```

### 1.4 Multiple Contexts in Codebase

**List of Contexts in `src/hooks/contexts/`**:

1. **BusinessContext** - Current business data
2. **BankAccountReconciliationContext** - Bank reconciliation state
3. **FluxAnalysisContext** - Flux analysis counts
4. **DocumentForwardingStatusContext** - Document forwarding status
5. **RevenueServiceContext** - Revenue service data
6. **InboxServiceContext** - Inbox service data
7. **ReconciliationCenterContext** - Reconciliation data
8. **BudgetContext** - Budget data
9. **ReportContext** - Report data
10. **VendorsServiceContext** - Vendors data
11. **AccountsPayableServiceContext** - AP data
12. **JournalEntriesContext** - Journal entries
13. **MetricsServiceContext** - Metrics data
14. **ExpenseReportContext** - Expense reports
15. **BankStatementContext** - Bank statements
16. **ReconciliationPaymentAccountContext** - Payment accounts

**Nested Providers Example**: `src/components/root.tsx`

```typescript
const Root = ({ children, location }: IRootProps): JSX.Element => {
  return (
    <QueryClientProvider client={queryClient}>
      <RollbarProvider instance={window.rollbar}>
        <Provider>
          <BackboneRouter location={location}>
            <React.StrictMode>
              <ConfigProvider theme={antdThemeTokens}>
                <ToastrBridgeProvider>
                  <QueryCacheClear />
                  <Worker workerUrl={`/${PDFJS_WORKER_NAME}`}>
                    <ErrorBoundary>
                      {children}
                    </ErrorBoundary>
                  </Worker>
                </ToastrBridgeProvider>
              </ConfigProvider>
            </React.StrictMode>
          </BackboneRouter>
        </Provider>
      </RollbarProvider>
    </QueryClientProvider>
  );
};
```

### 1.5 Context Performance Optimization

**Problem**: Every context value change re-renders all consumers, even if they only use part of the data.

**Solution 1: Memoize Context Value**

```typescript
// ❌ BAD - Creates new object every render
const contextValue = { counts, setCounts, updateCount };

// ✅ GOOD - Memoized, only changes when dependencies change
const contextValue = useMemo(() => ({ 
  counts, 
  setCounts, 
  updateCount 
}), [counts, setCounts, updateCount]);
```

**Solution 2: Split Contexts**

```typescript
// Instead of one large context
const AppContext = createContext({ user, settings, theme, notifications });

// Split into multiple contexts
const UserContext = createContext(user);
const SettingsContext = createContext(settings);
const ThemeContext = createContext(theme);
const NotificationsContext = createContext(notifications);
```

**Solution 3: Use Context Selectors (with Jotai or Zustand)**

---

## 2. Jotai Atomic State Management

### 2.1 What is Jotai?

**Definition**: Jotai is an atomic state management library. Instead of one global store, you have many small atoms that can be composed together. It's React-friendly and TypeScript-first.

**Key Concepts**:
- **Atom**: A piece of state
- **useAtom**: Read and write an atom (like useState)
- **useAtomValue**: Read-only access to atom
- **useSetAtom**: Write-only access to atom
- **Derived Atoms**: Atoms computed from other atoms
- **Atom Families**: Create atoms dynamically

### 2.2 Basic Atoms

**Simple Atom Example**: `src/components/business_dashboards/atoms.ts`

```typescript
import { atom } from 'jotai';

// Boolean state atoms
const toggleViewState = atom<boolean>(true);
const toggleTargetsState = atom<boolean>(true);

export {
  toggleViewState,
  toggleTargetsState,
};
```

**Usage in Component**:

```typescript
import { useAtom, useAtomValue, useSetAtom } from 'jotai';
import { toggleViewState, toggleTargetsState } from './atoms';

const DashboardComponent = () => {
  // Option 1: Read and write (like useState)
  const [viewState, setViewState] = useAtom(toggleViewState);

  // Option 2: Read-only (performance optimization)
  const targetsState = useAtomValue(toggleTargetsState);

  // Option 3: Write-only (when component only updates)
  const setTargetsState = useSetAtom(toggleTargetsState);

  return (
    <div>
      <button onClick={() => setViewState(!viewState)}>
        Toggle View: {viewState ? 'On' : 'Off'}
      </button>
      <button onClick={() => setTargetsState(!targetsState)}>
        Toggle Targets: {targetsState ? 'On' : 'Off'}
      </button>
    </div>
  );
};
```

### 2.3 Complex Atoms with Objects

**Real Example**: `src/components/ui_v2/filter/atoms.ts`

```typescript
import { atom } from 'jotai';
import { atomFamily, atomWithReset, RESET } from 'jotai/utils';

// Simple atoms
const searchColumnValueType = atom<string>('');
const multiSelectAddValueType = atom<string[]>([]);
const budgetsSelectAddValueType = atom<string[]>([]);
const forecastSelectAddValueType = atom<string[]>([]);
const hideZeroRowsType = atom<boolean>(false);

export {
  searchColumnValueType,
  multiSelectAddValueType,
  hideZeroRowsType,
  budgetsSelectAddValueType,
  forecastSelectAddValueType,
};
```

**Usage**:

```typescript
import { useAtom } from 'jotai';
import { multiSelectAddValueType, hideZeroRowsType } from './atoms';

const FilterComponent = () => {
  const [selectedValues, setSelectedValues] = useAtom(multiSelectAddValueType);
  const [hideZeroRows, setHideZeroRows] = useAtom(hideZeroRowsType);

  const handleAddValue = (value: string) => {
    setSelectedValues([...selectedValues, value]);
  };

  const handleRemoveValue = (value: string) => {
    setSelectedValues(selectedValues.filter(v => v !== value));
  };

  return (
    <div>
      <label>
        <input 
          type="checkbox" 
          checked={hideZeroRows}
          onChange={e => setHideZeroRows(e.target.checked)}
        />
        Hide Zero Rows
      </label>
      {/* Multi-select component */}
    </div>
  );
};
```

### 2.4 Advanced: Writable Derived Atoms with Side Effects

**Real Example**: `src/components/ui_v2/filter/atoms.ts`

```typescript
import { atom } from 'jotai';
import { atomFamily, atomWithReset, RESET } from 'jotai/utils';
import { TSection } from '@src/types/common';
import { TFilterData } from '@src/types/filter';
import {
  restoreFilterFromStorage,
  storeFilterToStorage,
  overrideFromURLParams,
  reflectToURLParams,
} from '@src/utils/filter';

/**
 * Creates an atom that:
 * 1. Syncs with localStorage
 * 2. Syncs with URL params
 * 3. Can be reset to initial value
 */
const makeSyncFilterWithStorageEffect = (section: TSection) => {
  // Base resettable atom with data from localStorage
  const baseAtom = atomWithReset<TFilterData>(
    restoreFilterFromStorage(section) as TFilterData
  );

  // Derived atom with read/write logic
  return atom(
    // READ: Get value from baseAtom and override with URL params
    (get) => overrideFromURLParams(section, get(baseAtom)),
    
    // WRITE: Handle updates, RESET, and sync with storage/URL
    (get, set, update: TFilterData | typeof RESET | ((prev: TFilterData) => TFilterData)) => {
      if (update === RESET) {
        // Reset to empty state
        set(baseAtom, {});
        storeFilterToStorage(section, get(baseAtom));
        if (!section.skipURLParams) {
          reflectToURLParams(section, get(baseAtom));
        }
      } else {
        // Update state
        const newValue = typeof update === 'function' ? update(get(baseAtom)) : update;
        storeFilterToStorage(section, newValue);
        if (!section.skipURLParams) {
          reflectToURLParams(section, newValue);
        }
        set(baseAtom, newValue);
      }
    },
  );
};
```

**Key Points**:
- **First function (get)**: Read logic - transforms base value
- **Second function (set)**: Write logic - handles updates and side effects
- **Side effects**: localStorage sync, URL params sync
- **atomWithReset**: Creates resettable atom (can use RESET symbol)

### 2.5 Atom Families (Dynamic Atoms)

**Real Example**: `src/components/ui_v2/filter/atoms.ts`

```typescript
import { atomFamily } from 'jotai/utils';

// Create atom family - generates atom for each unique section
const filterData = atomFamily((section: TSection) => 
  makeSyncFilterWithStorageEffect(section)
);
```

**What is Atom Family?**  
Creates atoms on-demand based on a parameter. Each unique parameter gets its own atom instance.

**Usage**:

```typescript
import { useAtom } from 'jotai';
import { filterData } from './atoms';
import { Section } from '@src/constants/sections';

const InvoiceFilterComponent = () => {
  // Gets/creates atom for InvoiceQueue section
  const [invoiceFilter, setInvoiceFilter] = useAtom(
    filterData(Section.InvoiceQueue)
  );

  return (
    <div>
      {/* Filter UI */}
    </div>
  );
};

const ReceiptFilterComponent = () => {
  // Gets/creates DIFFERENT atom for Receipts section
  const [receiptFilter, setReceiptFilter] = useAtom(
    filterData(Section.Receipts)
  );

  return (
    <div>
      {/* Filter UI */}
    </div>
  );
};
```

**Another Example**: `src/components/utils_v2/items_selector/atoms.ts`

```typescript
import { atom } from 'jotai';
import { atomFamily } from 'jotai/utils';
import { TSection } from '@src/types/common';
import { TItemsSelectorState } from './types';

// Atom family for item selection per section
const itemsSelector = atomFamily((section: TSection) => 
  atom<TItemsSelectorState>({
    all:      [],
    selected: [],
  })
);

export { itemsSelector };
```

**Usage**:

```typescript
const DocumentSelector = () => {
  const [items, setItems] = useAtom(itemsSelector(Section.Documents));

  const handleSelectAll = () => {
    setItems({ ...items, selected: items.all });
  };

  const handleSelectItem = (id: string) => {
    setItems({
      ...items,
      selected: [...items.selected, id],
    });
  };

  return (
    <div>
      <button onClick={handleSelectAll}>Select All</button>
      {/* Item list */}
    </div>
  );
};
```

### 2.6 Computed/Derived Atoms

**Real Example**: `src/components/ui_v2/filter/atoms.ts`

```typescript
import { atom } from 'jotai';
import { atomFamily } from 'jotai/utils';
import forEach from 'lodash/forEach';

// Atom family that computes filter count from filter data
const filterCounter = atomFamily((section: TSection) => 
  atom((get) => {
    // Read from another atom
    const filter = get(filterData(section));

    if (!filter) return 0;

    let count = 0;
    forEach(filter, (value, key) => {
      if (key === 'transaction_date' || key === 'invoice_date') {
        const filterValue = filter[key] as TDateFilter;
        if (!filterValue) return;

        if (filterValue.gte && filterValue.gte !== '') count += 1;
        if (filterValue.lte && filterValue.lte !== '') count += 1;
      } else if (key === 'amount') {
        const filterValue = filter[key] as TAmountFilter;
        if (!filterValue) return;

        if (
          (filterValue.val && filterValue.val !== '')
            || (filterValue.gte && filterValue?.gte !== '')
            || (filterValue.lte && filterValue?.lte !== '')
        ) {
          count += 1;
        }
      } else if (key === 'excluded') {
        if (filter[key] === 'true') count += 1;
      } else if (filter[key]) count += 1;
    });

    return count;
  })
);

export { filterCounter };
```

**Usage**:

```typescript
const FilterBadge = ({ section }: { section: TSection }) => {
  // Read-only - automatically recomputes when filterData changes
  const count = useAtomValue(filterCounter(section));

  if (count === 0) return null;

  return <span className="badge">{count}</span>;
};
```

**Key Points**:
- Read-only (no setter)
- Automatically recomputes when dependencies change
- Memoized - only recalculates when needed
- Can read from multiple atoms

---

## 3. State Management Patterns

### 3.1 State Colocation

**Definition**: Keep state as close as possible to where it's used.

**Bad Example** - Global state for local UI:
```typescript
// ❌ Bad - Accordion state doesn't need to be global
const accordionOpenAtom = atom<boolean>(false);
```

**Good Example** - Local state for local UI:
```typescript
// ✅ Good - Accordion state is local to component
const Accordion = () => {
  const [isOpen, setIsOpen] = useState(false);
  return <div>{/* ... */}</div>;
};
```

### 3.2 Lifting State Up

**Definition**: When multiple components need the same state, lift it to their common parent.

**Example**:

```typescript
// ❌ Bad - Duplicated state
const ComponentA = () => {
  const [filter, setFilter] = useState('');
  // Uses filter
};

const ComponentB = () => {
  const [filter, setFilter] = useState(''); // Same state!
  // Uses filter
};

// ✅ Good - Shared state in parent
const Parent = () => {
  const [filter, setFilter] = useState('');
  
  return (
    <>
      <ComponentA filter={filter} setFilter={setFilter} />
      <ComponentB filter={filter} setFilter={setFilter} />
    </>
  );
};
```

### 3.3 URL State Sync Pattern

**Real Implementation**: `src/components/ui_v2/filter/atoms.ts`

State synced with URL params for:
- Shareable links
- Browser back/forward
- Refresh persistence

```typescript
const makeSyncFilterWithStorageEffect = (section: TSection) => {
  const baseAtom = atomWithReset<TFilterData>(restoreFilterFromStorage(section) as TFilterData);

  return atom(
    // READ: Override with URL params
    (get) => overrideFromURLParams(section, get(baseAtom)),
    
    // WRITE: Update URL params
    (get, set, update) => {
      const newValue = typeof update === 'function' ? update(get(baseAtom)) : update;
      storeFilterToStorage(section, newValue);
      
      // Sync with URL
      if (!section.skipURLParams) {
        reflectToURLParams(section, newValue);
      }
      
      set(baseAtom, newValue);
    },
  );
};
```

### 3.4 Optimistic Updates Pattern

**With React Query** (covered in next file):

```typescript
const { mutate } = useMutation(updateItem, {
  onMutate: async (newItem) => {
    // Cancel outgoing queries
    await queryClient.cancelQueries(['items']);

    // Snapshot previous value
    const previousItems = queryClient.getQueryData(['items']);

    // Optimistically update
    queryClient.setQueryData(['items'], (old) => [...old, newItem]);

    // Return context for rollback
    return { previousItems };
  },
  onError: (err, newItem, context) => {
    // Rollback on error
    queryClient.setQueryData(['items'], context.previousItems);
  },
  onSettled: () => {
    // Refetch after error or success
    queryClient.invalidateQueries(['items']);
  },
});
```

---

## 4. When to Use Which?

### 4.1 Decision Matrix

| Scenario | Solution | Reason |
|----------|----------|--------|
| Local UI state (toggle, input) | `useState` | Simple, fast, localized |
| Form state | React Hook Form | Optimized, validation built-in |
| Shared UI state (theme, sidebar) | Jotai atom | Simple, no prop drilling |
| Feature state (filters, selections) | Jotai atom family | Scoped per feature |
| Server data | React Query | Caching, sync, refetch |
| Feature-specific provider | Context API | Scoped to feature subtree |
| URL-synced state | Jotai + URL utils | Shareable, persistent |
| Global app state | Jotai atoms | Atomic, composable |
| Complex state transitions | useReducer | Predictable state changes |

### 4.2 Codebase Usage Patterns

**Pattern 1: Jotai for Filters** - `src/components/ui_v2/filter/atoms.ts`
```typescript
// Filter state persisted to localStorage and URL
const filterData = atomFamily((section: TSection) => 
  makeSyncFilterWithStorageEffect(section)
);
```

**Pattern 2: Context for Feature Data** - `src/hooks/contexts/`
```typescript
// Business data shared across business features
export const BusinessContext = createContext<IBusiness | undefined>(undefined);
export const useBusinessContext = () => useContext(BusinessContext);
```

**Pattern 3: React Query for Server Data** - `src/hooks/queries/`
```typescript
// Document queries with caching and sync
export const useGetDocuments = (params) => {
  return useQuery(['documents', params], () => getDocuments(params));
};
```

**Pattern 4: useState for Local UI**
```typescript
// Component-local state
const [isOpen, setIsOpen] = useState(false);
const [activeTab, setActiveTab] = useState('details');
```

### 4.3 Anti-Patterns to Avoid

**❌ Don't: Store server data in Context**
```typescript
// Bad - Server data in context (use React Query instead)
const [documents, setDocuments] = useState([]);
useEffect(() => {
  fetchDocuments().then(setDocuments);
}, []);
```

**❌ Don't: Prop drill through many levels**
```typescript
// Bad - Props passed through 5 levels
<A data={data}>
  <B data={data}>
    <C data={data}>
      <D data={data}>
        <E data={data} /> {/* Finally uses it */}
```

**❌ Don't: Put everything in global state**
```typescript
// Bad - Accordion state doesn't need to be global
const accordionStateAtom = atom(false);
```

**✅ Do: Choose right tool for the job**
```typescript
// Good - Local state for UI
const [isOpen, setIsOpen] = useState(false);

// Good - Jotai for shared state
const themeAtom = atom('light');

// Good - React Query for server data
const { data } = useQuery(['documents'], getDocuments);

// Good - Context for feature scope
const { business } = useBusinessContext();
```

---

## Summary

This document covered:

✅ **Context API**: Creating providers, consuming context, performance optimization  
✅ **Jotai**: Basic atoms, derived atoms, atom families, writable atoms  
✅ **Patterns**: State colocation, lifting state, URL sync, optimistic updates  
✅ **Decision Making**: When to use which state management solution  

**Key Takeaways**:
1. **Jotai** is primary global state solution in codebase
2. **Context** for feature-scoped providers
3. **useState** for local component state
4. **React Query** for server state (next file!)
5. Always **memoize context values** with useMemo
6. Use **atom families** for dynamic state
7. **Colocate state** when possible

**Next Steps**:
- 📙 Continue to **REACT_DATA_FETCHING_EXAMPLES.md** for React Query patterns
- 📕 Then **REACT_ADVANCED_EXAMPLES.md** for performance and UI libraries


