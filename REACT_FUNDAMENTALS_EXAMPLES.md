# React Fundamentals with Code Examples

This document provides detailed explanations and real code examples from the Docyt-Web codebase for React fundamentals, core hooks, advanced hooks, and patterns.

---

## Table of Contents

1. [React Fundamentals](#1-react-fundamentals)
2. [Core React Hooks](#2-core-react-hooks)
3. [Advanced React Hooks](#3-advanced-react-hooks)
4. [React Patterns & Best Practices](#4-react-patterns--best-practices)

---

## 1. React Fundamentals

### 1.1 Functional Components

**Definition**: Functional components are JavaScript functions that return JSX. They are the modern way to create React components.

**Basic Syntax**:
```typescript
const ComponentName = (props) => {
  return <div>Content</div>;
};
```

**Real Example from Codebase**: `src/components/revenue_center/router.tsx`

```typescript
const RevenueCenterRouter = (): JSX.Element | null => {
  return (
    <Routes>
      <Route path="/businesses/:businessId/revenue_service">
        <Route element={ <RevenueSystemProvider /> } path=":revenueSystemId">
          <Route element={ <RevenueCapture /> } path="revenue_capture">
            <Route element={ <ResolveRevenueReport /> } path=":revenueServiceDocumentId/resolve" />
          </Route>
          <Route element={ <DepositTracking /> } path="deposit_tracking" />
        </Route>
        <Route element={ <NewSystem /> } path="add_system" />
        <Route index element={ <Root /> } />
      </Route>
    </Routes>
  );
};

export default React.memo(RevenueCenterRouter);
```

**Key Points**:
- TypeScript interface for props
- JSX return type specified (`:JSX.Element`)
- Exported with `React.memo` for performance
- Uses nested Route components for routing hierarchy

---

### 1.2 Props and TypeScript Interfaces

**Definition**: Props are arguments passed to components. In TypeScript, we define interfaces to type-check props.

**Naming Convention in Codebase**: `I[ComponentName]Props`

**Real Example**: `src/hooks/usePagination.ts`

```typescript
interface IPaginationState {
  page: number;
  isLoadingMore: boolean;
  hasMore: boolean;
}

interface UsePaginationProps {
  initialPage?: number;
  initialHasMore?: boolean;
  scrollBuffer?: number;
}

interface UsePaginationReturn extends IPaginationState {
  loadMore: () => void;
  resetPagination: () => void;
  setHasMore: (hasMore: boolean) => void;
  setIsLoadingMore: (isLoading: boolean) => void;
  handleScroll: (scrollRef: RefObject<HTMLElement | null>, isFetching: boolean) => void;
}
```

**Key Points**:
- Separate interfaces for props, state, and return types
- Optional props marked with `?`
- TypeScript provides autocomplete and type safety

---

### 1.3 JSX and Conditional Rendering

**Definition**: JSX is a syntax extension that looks like HTML but is transformed into JavaScript. Conditional rendering shows different UI based on conditions.

**Real Example**: `src/components/ui_v2/table/table.tsx`

```typescript
const Table = ({ query, isRegionScroll, isRowSortable, onRowSort, sortableProps, children, ...props }: ITableProps) => {
  // Lazy load sortable wrapper only when needed
  const SortableTableWrapper = useMemo(() => {
    if (!isRowSortable) return null;
    return React.lazy(() => import('./sortable_table_wrapper'));
  }, [isRowSortable]);

  const renderTable = () => {
    if (query && 'fetchNextPage' in query) {
      if (isRegionScroll) {
        return (
          <InfiniteRegionScrollTable {...commonProps} infiniteQuery={query}>
            {children}
          </InfiniteRegionScrollTable>
        );
      }
      return (
        <InfiniteScrollTable {...commonProps} infiniteQuery={query}>
          {children}
        </InfiniteScrollTable>
      );
    }
    
    return <NoScrollTable query={query} {...commonProps}>{children}</NoScrollTable>;
  };

  // If sortable is enabled, wrap with sortable functionality
  if (isRowSortable && SortableTableWrapper && onRowSort && sortableProps?.sortableItems) {
    return (
      <Suspense fallback={renderTable()}>
        <SortableTableWrapper {...sortableProps} onRowSort={onRowSort}>
          {renderTable()}
        </SortableTableWrapper>
      </Suspense>
    );
  }

  return renderTable();
};
```

**Key Concepts Demonstrated**:
- Conditional rendering with `if` statements
- Nested conditional logic
- JSX spread operator `{...props}`
- Conditional wrapping with Suspense
- Optional chaining `sortableProps?.sortableItems`

---

## 2. Core React Hooks

### 2.1 useState Hook

**Definition**: `useState` manages local component state. It returns an array with the current state value and a setter function.

**Syntax**:
```typescript
const [state, setState] = useState(initialValue);
```

**Real Example**: `src/hooks/usePagination.ts`

```typescript
export const usePagination = ({
  initialPage = 1,
  initialHasMore = true,
  scrollBuffer = 20,
}: UsePaginationProps = {}): UsePaginationReturn => {
  // Single useState managing complex state object
  const [state, setState] = useState<IPaginationState>({
    page:          initialPage,
    isLoadingMore: false,
    hasMore:       initialHasMore,
  });

  // Load the next page
  const loadMore = useCallback(() => {
    if (state.isLoadingMore || !state.hasMore) return;

    setState((prev) => ({
      ...prev,
      isLoadingMore: true,
      page:          prev.page + 1,
    }));
  }, [state.isLoadingMore, state.hasMore]);

  // Reset pagination to initial state
  const resetPagination = useCallback(() => {
    setState({
      page:          initialPage,
      isLoadingMore: false,
      hasMore:       initialHasMore,
    });
  }, [initialPage, initialHasMore]);

  // Update hasMore state
  const setHasMore = useCallback((hasMore: boolean) => {
    setState((prev) => ({ ...prev, hasMore }));
  }, []);

  return {
    ...state,
    loadMore,
    resetPagination,
    setHasMore,
    setIsLoadingMore,
    handleScroll,
  };
};
```

**Key Points**:
- Object state with TypeScript interface
- **Functional updates**: `setState((prev) => ({ ...prev, newValue }))` - Use this when new state depends on previous state
- Multiple related values in single state object
- Spread operator to update only specific properties

---

### 2.2 useEffect Hook

**Definition**: `useEffect` runs side effects after render. It can sync with external systems, fetch data, set up subscriptions, or manually change the DOM.

**Syntax**:
```typescript
useEffect(() => {
  // Effect logic
  return () => {
    // Cleanup logic (optional)
  };
}, [dependencies]);
```

**Real Example**: `src/hooks/usePagination.ts`

```typescript
// Reset loading state when page changes
useEffect(() => {
  if (state.isLoadingMore) {
    setState((prev) => ({ ...prev, isLoadingMore: false }));
  }
}, [state.page, state.isLoadingMore]);
```

**Advanced Example with Cleanup**: `src/hooks/utils.ts` (useDebouncedEffect)

```typescript
const useDebouncedEffect = (
  effect: EffectCallback,
  deps: DependencyList,
  delay: number,
) => {
  useEffect(() => {
    // Update debounced value after delay
    const handler = setTimeout(() => {
      effect();
    }, delay);

    // Cancel the timeout if value changes (also on delay change or unmount)
    // This is how we prevent debounced value from updating if value is changed
    // within the delay period. Timeout gets cleared and restarted.
    return () => {
      clearTimeout(handler);
    };
  // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [...(deps || []), delay]);
};
```

**Key Points**:
- **Dependency array**: Effect re-runs when dependencies change
- **Cleanup function**: Returned function runs before next effect or unmount
- **Empty array `[]`**: Effect runs only once on mount
- **No array**: Effect runs after every render (usually avoid this!)
- **Debouncing pattern**: Clear timeout in cleanup to prevent memory leaks

---

### 2.3 useCallback Hook

**Definition**: `useCallback` memoizes functions so they don't get recreated on every render. **CRITICAL in this codebase** - required by coding standards for all event handlers!

**Syntax**:
```typescript
const memoizedCallback = useCallback(
  (args) => {
    // Function logic
  },
  [dependencies]
);
```

**Real Example**: `src/hooks/modal.ts`

```typescript
const useModal = <
  TOnDone extends Function = TDefaultModalOnDone,
  TValue extends object | undefined = undefined,
>({
    onCancel,
    onDone,
  }: IUseModalParams<TOnDone> = {}): IUseModalReturn<TValue> => {
  const [openValue, setOpenValue] = useState<TValue | boolean | undefined>(undefined);

  // All handlers wrapped with useCallback
  const handleOpen = useCallback(() => {
    setOpenValue(true);
  }, []);

  const handleOpenWithValue = useCallback((value: TValue) => {
    setOpenValue(value);
  }, []);

  const handleCancel = useCallback(() => {
    setOpenValue(undefined);
    if (onCancel) onCancel();
  }, [onCancel]);

  const handleDone = useCallback((...params) => {
    setOpenValue(undefined);
    if (onDone) onDone(...params);
  }, [onDone]);

  const props = useMemo(() => ({
    isOpen:    Boolean(openValue),
    openValue: typeof openValue === 'boolean' ? undefined : openValue,
    onCancel:  handleCancel,
    onDone:    handleDone,
  }), [openValue, handleCancel, handleDone]);

  return useMemo(() => ({
    open:          handleOpen,
    openWithValue: handleOpenWithValue,
    props,
  }), [handleOpen, handleOpenWithValue, props]);
};
```

**Key Points**:
- **Empty dependency array `[]`**: Function never changes
- **With dependencies**: Function only changes when dependencies change
- **Prevents re-renders**: Child components won't re-render if they use React.memo
- **Codebase requirement**: ALL event handlers must use useCallback!

**Complex Example**: `src/components/banking_accounts/transactions/add_transaction/form.tsx`

```typescript
const handleAddAnotherTransaction = useCallback((txn?: IAddTransactionInput) => {
  setUserIntentionallyEmptied(false);
  
  append({
    transactionDate: txn?.transactionDate || '',
    description:     txn?.description || '',
    amount:          txn?.amount || '',
    amountType:      txn?.amountType || '',
    selectedAccount: {
      reconciliationPaymentAccountId: txn?.selectedAccount.reconciliationPaymentAccountId || undefined,
      paymentAccountId: txn?.selectedAccount.paymentAccountId || undefined,
      accountType:      txn?.selectedAccount.accountType || undefined,
    },
    missId: txn?.missId || undefined,
  }, { shouldFocus: false });
}, [append]);

const handleChange = useCallback(() => {
  onChange(getValues());
}, [getValues, onChange]);
```

---

### 2.4 useMemo Hook

**Definition**: `useMemo` memoizes expensive calculations. It only recalculates when dependencies change.

**Syntax**:
```typescript
const memoizedValue = useMemo(() => {
  return expensiveCalculation(a, b);
}, [a, b]);
```

**Real Example**: `src/components/flux_analysis/context.tsx`

```typescript
export const FluxAnalysisProvider: FC<{children: ReactNode}> = ({ children }) => {
  const [counts, setCounts] = useState<Record<string, FluxSummary | undefined>>({});

  const updateCount = useCallback((pageKey: PageKey, summary: FluxSummary) => {
    setCounts((prevCounts) => {
      // Only update if values actually changed
      if (prevCounts[pageKey]?.total === summary.total && 
          prevCounts[pageKey]?.cleared === summary.cleared) {
        return prevCounts;
      }
      return {
        ...prevCounts,
        [pageKey]: summary,
      };
    });
  }, []);

  // Memoize context value to prevent unnecessary re-renders
  const contextValue = useMemo(() => ({ 
    counts, 
    setCounts, 
    updateCount 
  }), [counts, setCounts, updateCount]);

  return <FluxAnalysisContext.Provider value={contextValue}>{children}</FluxAnalysisContext.Provider>;
};
```

**Another Example**: `src/components/ui_v2/table/sortable_table_wrapper.tsx`

```typescript
const SortableTableWrapper: React.FC<ISortableTableWrapperProps> = ({
  sortableStrategy = 'vertical',
  items,
  onRowSort,
  sortableItemId = (item, index) => index,
  sortableConstraints = { distance: 8 },
  children,
}) => {
  // Memoize strategy calculation
  const strategy: SortingStrategy = useMemo(() => {
    switch (sortableStrategy) {
      case 'horizontal':
        return horizontalListSortingStrategy;
      case 'vertical':
      default:
        return verticalListSortingStrategy;
    }
  }, [sortableStrategy]);

  // Memoize item IDs extraction
  const itemIds = useMemo(() => {
    return items.map((item, index) => sortableItemId(item, index));
  }, [items, sortableItemId]);

  return (
    <DndContext sensors={sensors} onDragEnd={handleDragEnd}>
      <SortableContext items={itemIds} strategy={strategy}>
        {children}
      </SortableContext>
    </DndContext>
  );
};
```

**Key Points**:
- Use for expensive calculations, not simple values
- Dependencies must be stable or the memoization is useless
- Memoize objects/arrays passed to Context to prevent re-renders
- Don't overuse - has its own performance cost!

---

### 2.5 useContext Hook

**Definition**: `useContext` accesses data from a React Context without prop drilling.

**Syntax**:
```typescript
const value = useContext(MyContext);
```

**Real Example**: `src/components/flux_analysis/context.tsx`

```typescript
import React, { createContext, useContext, useState, useCallback, useMemo } from 'react';

// 1. Create Context
export const FluxAnalysisContext = createContext<FluxAnalysisContextType | undefined>(undefined);

// 2. Create Provider Component
export const FluxAnalysisProvider: FC<{children: ReactNode}> = ({ children }) => {
  const [counts, setCounts] = useState<Record<string, FluxSummary | undefined>>({});

  const updateCount = useCallback((pageKey: PageKey, summary: FluxSummary) => {
    setCounts((prevCounts) => {
      if (prevCounts[pageKey]?.total === summary.total && 
          prevCounts[pageKey]?.cleared === summary.cleared) {
        return prevCounts;
      }
      return { ...prevCounts, [pageKey]: summary };
    });
  }, []);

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

// 3. Create Custom Hook to use Context
export const useFluxAnalysisContext = () => {
  const context = useContext(FluxAnalysisContext);

  if (!context) {
    throw new Error('useFluxAnalysisContext must be used within a FluxAnalysisProvider');
  }

  return context;
};
```

**Usage in Component**:
```typescript
const MyComponent = () => {
  const { counts, updateCount } = useFluxAnalysisContext();
  
  // Use the context values
  return <div>{counts.someKey?.total}</div>;
};
```

**Key Points**:
- Create context with `createContext`
- Provide value with `Context.Provider`
- Consume with `useContext` hook
- Always create custom hook with error checking
- Memoize context value to prevent unnecessary re-renders

---

### 2.6 useRef Hook

**Definition**: `useRef` creates a mutable ref object that persists across renders. Used for DOM access and storing mutable values without causing re-renders.

**Syntax**:
```typescript
const ref = useRef(initialValue);
```

**Example 1: DOM Reference** - `src/components/ui_v2/table/row.tsx`

```typescript
const Row = React.forwardRef<HTMLTableRowElement, Omit<IRowProps, 'ref'>>(({
  children,
  className,
  ...props
}, ref) => {
  return (
    <tr
      ref={ref}
      className={classNames(styles.row, className)}
      {...props}
    >
      {children}
    </tr>
  );
});
```

**Example 2: Storing Mutable Values** - `src/hooks/utils.ts`

```typescript
const useDebouncedCallback = (
  callback: (...args: any[]) => void,
  deps: DependencyList,
  delay: number,
) => {
  // Use a ref to store the timeout between renders
  // and prevent changes to it from causing re-renders
  const timeout = useRef<ReturnType<typeof setTimeout> | null>(null);

  return useCallback((...args) => {
    const later = () => {
      if (timeout.current) {
        clearTimeout(timeout.current);
        timeout.current = null;
      }
      callback(...args);
    };

    if (timeout.current) {
      clearTimeout(timeout.current);
      timeout.current = null;
    }

    timeout.current = setTimeout(later, delay);
  }, [callback, delay, ...(deps || [])]);
};
```

**Key Points**:
- `.current` property holds the mutable value
- Changing `.current` doesn't trigger re-render
- Persists across renders
- Perfect for timers, intervals, DOM elements
- Use with `forwardRef` to pass refs to children

---

## 3. Advanced React Hooks

### 3.1 useReducer Hook

**Definition**: `useReducer` manages complex state logic with a reducer function. Similar to Redux but local to component.

**Syntax**:
```typescript
const [state, dispatch] = useReducer(reducer, initialState);
```

**Real Example**: `src/components/management_group_dashboard/roles_and_permissions/sections/hooks/use_modal_state.ts`

```typescript
// 1. Define Action Types
export const MODAL_ACTIONS = {
  SET_SHOW_CANCEL_MODAL:   'SET_SHOW_CANCEL_MODAL',
  SET_NO_CONFIRM_REQUIRED: 'SET_NO_CONFIRM_REQUIRED',
  SET_BOOLEAN_STATE:       'SET_BOOLEAN_STATE',
  SET_OPEN_MODAL:          'SET_OPEN_MODAL',
  RESET_ALL_STATES:        'RESET_ALL_STATES',
} as const;

// 2. Define State Interface
export interface IModalState {
  showCancelModal: TCancelTypes | null;
  noConfirmRequired: boolean;
  isAccessControlsReady: boolean;
  isAdvisorIdsReady: boolean;
  isAllReset: boolean;
  isDontSaveClicked: boolean;
  openModal: TOpenModal | null;
  isResetButtonClicked: boolean;
  isCancelClicked: boolean;
}

// 3. Define Action Types
export type TModalStateActionType =
  | { type: typeof MODAL_ACTIONS.SET_SHOW_CANCEL_MODAL; payload: TCancelTypes | null }
  | { type: typeof MODAL_ACTIONS.SET_NO_CONFIRM_REQUIRED; payload: boolean }
  | { type: typeof MODAL_ACTIONS.SET_OPEN_MODAL; payload: TOpenModal | null }
  | { type: typeof MODAL_ACTIONS.RESET_ALL_STATES }
  | {
      type: typeof MODAL_ACTIONS.SET_BOOLEAN_STATE;
      payload: { key: TBooleanStateKey; value: boolean }
    };

// 4. Define Initial State
export const initialModalState: IModalState = {
  showCancelModal:       null,
  noConfirmRequired:     false,
  isAccessControlsReady: false,
  isAdvisorIdsReady:     false,
  isAllReset:            false,
  isDontSaveClicked:     false,
  openModal:             null,
  isResetButtonClicked:  false,
  isCancelClicked:       false,
};

// 5. Create Reducer Function
const modalStateReducer = (state: IModalState, action: TModalStateActionType): IModalState => {
  switch (action.type) {
    case MODAL_ACTIONS.SET_SHOW_CANCEL_MODAL:
      return { ...state, showCancelModal: action.payload };
    
    case MODAL_ACTIONS.SET_NO_CONFIRM_REQUIRED:
      return { ...state, noConfirmRequired: action.payload };
    
    case MODAL_ACTIONS.SET_OPEN_MODAL:
      return { ...state, openModal: action.payload };
    
    case MODAL_ACTIONS.SET_BOOLEAN_STATE:
      // Generic boolean setter handles all boolean state properties
      return { ...state, [action.payload.key]: action.payload.value };
    
    case MODAL_ACTIONS.RESET_ALL_STATES:
      return initialModalState;
    
    default:
      return state;
  }
};

// 6. Create Custom Hook with useReducer
export const useModalState = () => {
  const [modalState, dispatch] = useReducer(modalStateReducer, initialModalState);

  // Create action creator functions wrapped with useCallback
  const setBooleanState = useCallback((key: TBooleanStateKey, value: boolean) => {
    dispatch({ type: MODAL_ACTIONS.SET_BOOLEAN_STATE, payload: { key, value } });
  }, []);

  const setShowCancelModal = useCallback((value: TCancelTypes | null) => {
    dispatch({ type: MODAL_ACTIONS.SET_SHOW_CANCEL_MODAL, payload: value });
  }, []);

  const setNoConfirmRequired = useCallback((value: boolean) => {
    setBooleanState('noConfirmRequired', value);
  }, [setBooleanState]);

  const resetAllStates = useCallback(() => {
    dispatch({ type: MODAL_ACTIONS.RESET_ALL_STATES });
  }, []);

  // Return state and action creators
  return {
    ...modalState,
    setShowCancelModal,
    setNoConfirmRequired,
    setIsAccessControlsReady,
    setIsAdvisorIdsReady,
    setIsAllReset,
    setIsDontSaveClicked,
    setOpenModal,
    setIsResetButtonClicked,
    resetAllStates,
    setIsCancelClicked,
  };
};
```

**Usage**:
```typescript
const MyComponent = () => {
  const {
    openModal,
    noConfirmRequired,
    setOpenModal,
    setNoConfirmRequired,
    resetAllStates,
  } = useModalState();

  return (
    <div>
      <button onClick={() => setOpenModal('add')}>Open Add Modal</button>
      <button onClick={resetAllStates}>Reset</button>
    </div>
  );
};
```

**Key Points**:
- Use when state logic is complex with many sub-values
- Reducer keeps related state updates together
- Action types provide clear intent
- Wrap dispatch calls in useCallback action creators
- TypeScript discriminated unions for type-safe actions

**When to use useReducer vs useState**:
- **useState**: Simple state, independent values
- **useReducer**: Complex state logic, related state values, state transitions

---

### 3.2 Custom Hooks

**Definition**: Custom hooks are functions that use React hooks to create reusable stateful logic. They always start with "use".

**Pattern**:
```typescript
const useSomething = (params) => {
  // Use React hooks
  // Return values/functions
  return { value, setValue };
};
```

**Real Example 1: Simple Custom Hook** - `src/hooks/usePagination.ts` (Complete)

```typescript
/**
 * A reusable hook for managing pagination state
 *
 * @param initialPage - The initial page number (default: 1)
 * @param initialHasMore - Whether there are more items to load initially (default: true)
 * @param scrollBuffer - Buffer distance from bottom to trigger loading more (default: 20px)
 * @returns Pagination state and utility functions
 */
export const usePagination = ({
  initialPage = 1,
  initialHasMore = true,
  scrollBuffer = 20,
}: UsePaginationProps = {}): UsePaginationReturn => {
  const [state, setState] = useState<IPaginationState>({
    page:          initialPage,
    isLoadingMore: false,
    hasMore:       initialHasMore,
  });

  // Reset loading state when page changes
  useEffect(() => {
    if (state.isLoadingMore) {
      setState((prev) => ({ ...prev, isLoadingMore: false }));
    }
  }, [state.page, state.isLoadingMore]);

  // Load the next page
  const loadMore = useCallback(() => {
    if (state.isLoadingMore || !state.hasMore) return;

    setState((prev) => ({
      ...prev,
      isLoadingMore: true,
      page:          prev.page + 1,
    }));
  }, [state.isLoadingMore, state.hasMore]);

  // Reset pagination to initial state
  const resetPagination = useCallback(() => {
    setState({
      page:          initialPage,
      isLoadingMore: false,
      hasMore:       initialHasMore,
    });
  }, [initialPage, initialHasMore]);

  // Update hasMore state
  const setHasMore = useCallback((hasMore: boolean) => {
    setState((prev) => ({ ...prev, hasMore }));
  }, []);

  // Update isLoadingMore state
  const setIsLoadingMore = useCallback((isLoadingMore: boolean) => {
    setState((prev) => ({ ...prev, isLoadingMore }));
  }, []);

  // Handle scroll event for pagination
  const handleScroll = useCallback((
    scrollRef: RefObject<HTMLElement | null>,
    isFetching: boolean,
  ) => {
    if (!scrollRef.current || state.isLoadingMore || isFetching || !state.hasMore) return;

    const { scrollTop, scrollHeight, clientHeight } = scrollRef.current;

    // If scrolled to bottom (with configurable buffer)
    if (scrollTop + clientHeight >= scrollHeight - scrollBuffer) {
      loadMore();
    }
  }, [state.isLoadingMore, state.hasMore, scrollBuffer, loadMore]);

  return {
    ...state,
    loadMore,
    resetPagination,
    setHasMore,
    setIsLoadingMore,
    handleScroll,
  };
};
```

**Usage**:
```typescript
const MyList = () => {
  const { page, hasMore, isLoadingMore, loadMore, handleScroll } = usePagination({
    initialPage: 1,
    scrollBuffer: 50,
  });

  const scrollRef = useRef<HTMLDivElement>(null);

  return (
    <div ref={scrollRef} onScroll={() => handleScroll(scrollRef, false)}>
      {/* List items */}
      {isLoadingMore && <div>Loading...</div>}
    </div>
  );
};
```

**Real Example 2: Complex Custom Hook with State Callback** - `src/hooks/utils.ts`

```typescript
type TUseStateCallback<T> = (s: T) => void;

/**
 * useState with callback - executes callback after state updates
 */
function useStateCallback<T>(
  initialState: T,
): [T, (state: T | ((oldState: T) => T), cb?: TUseStateCallback<T>) => void] {
  const [state, setState] = useState(initialState);
  // init mutable ref container for callbacks
  const cbRef = useRef<TUseStateCallback<T> | undefined>(undefined);

  const setStateCallback = useCallback((
    newState: T | ((oldState: T) => T),
    cb?: TUseStateCallback<T>,
  ) => {
    cbRef.current = cb; // store current, passed callback in ref
    setState(newState);
  }, []); // keep object reference stable, exactly like `useState`

  useEffect(() => {
    // cb.current is `undefined` on initial render,
    // so we only invoke callback on state *updates*
    if (cbRef.current) {
      cbRef.current(state);
      cbRef.current = undefined; // reset callback after execution
    }
  }, [state]);

  return [state, setStateCallback];
}
```

**Key Points**:
- Name starts with "use"
- Can use other hooks inside
- Returns useful values/functions
- Reusable across components
- Document with JSDoc comments
- TypeScript for type safety

---

## 4. React Patterns & Best Practices

### 4.1 React.memo for Performance

**Definition**: `React.memo` is a higher-order component that memoizes a component. It only re-renders if props change.

**Syntax**:
```typescript
export default React.memo(Component);
```

**Real Example**: `src/components/revenue_center/router.tsx`

```typescript
const RevenueCenterRouter = (): JSX.Element | null => {
  return (
    <Routes>
      <Route path="/businesses/:businessId/revenue_service">
        {/* Routes */}
      </Route>
    </Routes>
  );
};

// Memoize the router component
export default React.memo(RevenueCenterRouter);
```

**With Custom Comparison Function**:
```typescript
const MyComponent = React.memo(
  Component,
  (prevProps, nextProps) => {
    // Return true if props are equal (don't re-render)
    // Return false if props are different (re-render)
    return prevProps.id === nextProps.id;
  }
);
```

**Key Points**:
- Used 744+ times in this codebase!
- Prevents unnecessary re-renders
- Default comparison is shallow equality
- Works best with useCallback/useMemo
- Don't overuse on simple components

---

### 4.2 Error Boundaries

**Definition**: Error boundaries catch JavaScript errors in component tree and display fallback UI.

**Real Example**: `src/components/root.tsx`

```typescript
import { ErrorBoundary } from '@rollbar/react';

const Root = ({ children, location }: IRootProps): JSX.Element => {
  const antdThemeTokens = getAntdTheme();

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

**Key Points**:
- Catches errors in child component tree
- Shows fallback UI on error
- Logs errors to error tracking service (Rollbar)
- Place at strategic levels in component tree
- Cannot catch errors in event handlers (use try-catch)

---

### 4.3 forwardRef Pattern

**Definition**: `forwardRef` lets components pass refs to their children.

**Real Example**: `src/components/ui_v2/table/row.tsx`

```typescript
const Row = React.forwardRef<HTMLTableRowElement, Omit<IRowProps, 'ref'>>(({
  children,
  className,
  ...props
}, ref) => {
  return (
    <tr
      ref={ref}
      className={classNames(styles.row, className)}
      {...props}
    >
      {children}
    </tr>
  );
});

Row.displayName = 'Row';

export default Row;
```

**Usage**:
```typescript
const MyComponent = () => {
  const rowRef = useRef<HTMLTableRowElement>(null);

  return (
    <table>
      <tbody>
        <Row ref={rowRef}>
          <td>Content</td>
        </Row>
      </tbody>
    </table>
  );
};
```

**Key Points**:
- Required when component needs to expose DOM ref
- TypeScript: first generic is ref type, second is props type
- Set `displayName` for debugging
- Omit `ref` from props interface (provided by forwardRef)

---

## Summary

This document covered:

✅ **React Fundamentals**: Components, Props, JSX, Conditional Rendering  
✅ **Core Hooks**: useState, useEffect, useCallback, useMemo, useContext, useRef  
✅ **Advanced Hooks**: useReducer, Custom Hooks  
✅ **Patterns**: React.memo, Error Boundaries, forwardRef  

**Next Steps**:
- 📗 Continue to **REACT_STATE_MANAGEMENT_EXAMPLES.md** for Jotai and Context patterns
- 📙 Then **REACT_DATA_FETCHING_EXAMPLES.md** for React Query
- 📕 Finally **REACT_ADVANCED_EXAMPLES.md** for performance and UI libraries

**Key Takeaways for This Codebase**:
1. **Always use useCallback** for event handlers (coding standard!)
2. **Always use React.memo** for components (744+ instances)
3. **TypeScript interfaces** for all props: `I[ComponentName]Props`
4. **Custom hooks** for reusable logic
5. **useReducer** for complex state logic

