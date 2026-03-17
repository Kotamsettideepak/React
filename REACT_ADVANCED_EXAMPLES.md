# React Advanced Topics with Code Examples

This document provides detailed explanations and real code examples from the Docyt-Web codebase for performance optimization, UI libraries, and advanced React features.

---

## Table of Contents

1. [Performance Optimization](#1-performance-optimization)
2. [Drag and Drop (@dnd-kit)](#2-drag-and-drop-dnd-kit)
3. [UI Component Libraries](#3-ui-component-libraries)
4. [Advanced React Patterns](#4-advanced-react-patterns)
5. [TypeScript with React](#5-typescript-with-react)

---

## 1. Performance Optimization

### 1.1 React.memo - Component Memoization

**Definition**: `React.memo` prevents component re-renders when props haven't changed.

**Basic Example**:

```typescript
const ExpensiveComponent = ({ data }: { data: string }) => {
  console.log('Rendering ExpensiveComponent');
  return <div>{data}</div>;
};

// Memoize component
export default React.memo(ExpensiveComponent);
```

**Custom Comparison**:

```typescript
const UserCard = React.memo(
  ({ user }: { user: IUser }) => {
    return <div>{user.name}</div>;
  },
  // Custom comparison function
  (prevProps, nextProps) => {
    // Return true if props are equal (skip re-render)
    return prevProps.user.id === nextProps.user.id &&
           prevProps.user.name === nextProps.user.name;
  }
);
```

**Real Example**: `src/components/revenue_center/router.tsx`

```typescript
const RevenueCenterRouter = (): JSX.Element | null => {
  return (
    <Routes>
      {/* Routes */}
    </Routes>
  );
};

// Memoized - only re-renders if routes change
export default React.memo(RevenueCenterRouter);
```

**Usage in Codebase**:
- 744+ instances across the codebase
- Applied to almost all components for performance
- Critical for components with expensive renders
- Works best with useCallback/useMemo

### 1.2 Debouncing User Input

**Definition**: Delay function execution until user stops typing for specified duration.

**Real Example**: `src/hooks/utils.ts`

```typescript
const useDebouncedEffect = (
  effect: EffectCallback,
  deps: DependencyList,
  delay: number,
) => {
  useEffect(() => {
    // Set timeout to execute effect after delay
    const handler = setTimeout(() => {
      effect();
    }, delay);

    // Cleanup: Cancel timeout if deps change before delay expires
    return () => {
      clearTimeout(handler);
    };
  }, [...(deps || []), delay]);
};

// Usage in search component
const SearchComponent = () => {
  const [searchTerm, setSearchTerm] = useState('');

  // Only search after user stops typing for 500ms
  useDebouncedEffect(
    () => {
      if (searchTerm) {
        performSearch(searchTerm);
      }
    },
    [searchTerm],
    500 // 500ms delay
  );

  return (
    <input
      value={searchTerm}
      onChange={e => setSearchTerm(e.target.value)}
      placeholder="Search..."
    />
  );
};
```

**Debounced Callback Version**:

```typescript
const useDebouncedCallback = (
  callback: (...args: any[]) => void,
  deps: DependencyList,
  delay: number,
) => {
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
    }

    timeout.current = setTimeout(later, delay);
  }, [callback, delay, ...(deps || [])]);
};

// Usage
const SearchInput = () => {
  const performSearch = useDebouncedCallback(
    (term: string) => {
      console.log('Searching for:', term);
      // API call here
    },
    [],
    300 // 300ms delay
  );

  return (
    <input onChange={e => performSearch(e.target.value)} />
  );
};
```

### 1.3 React.lazy and Suspense

**Definition**: Code splitting - load components only when needed.

**Real Example**: `src/components/ui_v2/table/table.tsx`

```typescript
import React, { lazy, Suspense, useMemo } from 'react';

const Table = ({
  isRowSortable,
  onRowSort,
  sortableProps,
  children,
  ...props
}: ITableProps) => {
  // Lazy load sortable wrapper only when needed
  const SortableTableWrapper = useMemo(() => {
    if (!isRowSortable) return null;
    
    // Component loaded on first use, then cached
    return lazy(() => import('./sortable_table_wrapper'));
  }, [isRowSortable]);

  const renderTable = () => {
    return <table>{children}</table>;
  };

  // If sortable enabled, wrap with lazy-loaded component
  if (isRowSortable && SortableTableWrapper && onRowSort) {
    return (
      <Suspense fallback={renderTable()}>
        <SortableTableWrapper
          items={sortableProps.sortableItems}
          onRowSort={onRowSort}
        >
          {renderTable()}
        </SortableTableWrapper>
      </Suspense>
    );
  }

  return renderTable();
};
```

**Route-Based Code Splitting**:

```typescript
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

// Lazy load route components
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Reports = lazy(() => import('./pages/Reports'));
const Settings = lazy(() => import('./pages/Settings'));

const App = () => {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/reports" element={<Reports />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
};
```

### 1.4 Intersection Observer for Lazy Loading

**Definition**: Detect when elements enter viewport and trigger actions (like loading images or data).

**Real Example**: `src/components/accounts_payable/invoice_queue/document_preview_modal/hooks/useLazyPageLoader.ts`

```typescript
export const useLazyPageLoader = ({
  loadPage,
  totalPages,
  preloadBuffer = 2,
}: IUseLazyPageLoaderProps) => {
  const observerRef = useRef<IntersectionObserver | null>(null);
  const observedElementsRef = useRef<Map<Element, number>>(new Map());

  // Initialize intersection observer
  useEffect(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            const elementIndex = observedElementsRef.current.get(entry.target);
            if (elementIndex !== undefined) {
              // Load current page and buffer ahead
              const endIndex = Math.min(elementIndex + preloadBuffer, totalPages - 1);
              for (let i = elementIndex; i <= endIndex; i += 1) {
                loadPage(i);
              }
            }
          }
        });
      },
      {
        // Start loading when element is 200px away from viewport
        rootMargin: '200px',
        threshold:  0.1,
      },
    );

    observerRef.current = observer;

    return () => {
      observer.disconnect();
    };
  }, [loadPage, totalPages, preloadBuffer]);

  // Register element for observation
  const registerPage = useCallback((element: Element | null, index: number) => {
    const observer = observerRef.current;
    if (!observer || !element) return;

    // Unobserve previous element at this index
    const existingElement = Array.from(observedElementsRef.current.entries())
      .find(([, elementIndex]) => elementIndex === index)?.[0];

    if (existingElement) {
      observer.unobserve(existingElement);
      observedElementsRef.current.delete(existingElement);
    }

    // Observe new element
    observer.observe(element);
    observedElementsRef.current.set(element, index);
  }, []);

  const unregisterPage = useCallback((element: Element) => {
    const observer = observerRef.current;
    if (observer && element) {
      observer.unobserve(element);
      observedElementsRef.current.delete(element);
    }
  }, []);

  return { registerPage, unregisterPage };
};

// Usage in component
const PDFViewer = () => {
  const { registerPage } = useLazyPageLoader({
    loadPage: (pageNum) => {
      console.log('Loading page:', pageNum);
      // Load PDF page
    },
    totalPages: 100,
    preloadBuffer: 3, // Preload 3 pages ahead
  });

  return (
    <div>
      {pages.map((page, index) => (
        <div
          key={index}
          ref={(el) => el && registerPage(el, index)}
          style={{ height: '1000px' }}
        >
          Page {index + 1}
        </div>
      ))}
    </div>
  );
};
```

**Key Features**:
- `rootMargin`: Load before element enters viewport
- `threshold`: % of element visible to trigger
- Preload buffer: Load multiple items ahead
- Cleanup on unmount

### 1.5 Virtualization Concepts

**Definition**: Only render visible items in long lists for better performance.

**Pattern** (concept - not directly in codebase but good to know):

```typescript
// Example pattern (not from codebase)
const VirtualList = ({ items, itemHeight, containerHeight }: Props) => {
  const [scrollTop, setScrollTop] = useState(0);
  
  // Calculate visible range
  const startIndex = Math.floor(scrollTop / itemHeight);
  const endIndex = Math.ceil((scrollTop + containerHeight) / itemHeight);
  
  // Only render visible items
  const visibleItems = items.slice(startIndex, endIndex + 1);
  
  return (
    <div 
      style={{ height: containerHeight, overflow: 'auto' }}
      onScroll={e => setScrollTop(e.currentTarget.scrollTop)}
    >
      <div style={{ height: items.length * itemHeight, position: 'relative' }}>
        {visibleItems.map((item, i) => (
          <div
            key={startIndex + i}
            style={{
              position: 'absolute',
              top: (startIndex + i) * itemHeight,
              height: itemHeight,
            }}
          >
            {item.content}
          </div>
        ))}
      </div>
    </div>
  );
};
```

**Libraries used** (check if react-window or react-virtual are in dependencies):
- React Window (lightweight)
- React Virtualized (feature-rich)

---

## 2. Drag and Drop (@dnd-kit)

### 2.1 What is @dnd-kit?

**Definition**: Modern drag and drop library for React with accessibility, TypeScript support, and zero dependencies.

**Packages in Codebase**:
- `@dnd-kit/core`: Core functionality
- `@dnd-kit/sortable`: Sortable lists
- `@dnd-kit/utilities`: Helper utilities

### 2.2 Basic Sortable Table

**Real Example**: `src/components/ui_v2/table/sortable_table_wrapper.tsx`

```typescript
import React, { ReactElement, useMemo } from 'react';
import {
  DndContext,
  closestCenter,
  KeyboardSensor,
  PointerSensor,
  useSensor,
  useSensors,
  DragEndEvent,
} from '@dnd-kit/core';
import {
  SortableContext,
  sortableKeyboardCoordinates,
  verticalListSortingStrategy,
  horizontalListSortingStrategy,
} from '@dnd-kit/sortable';

interface ISortableTableWrapperProps {
  children: ReactElement;
  onRowSort: (oldIndex: number, newIndex: number) => void;
  sortableItemId?: (item: any, index: number) => string | number;
  sortableStrategy?: 'vertical' | 'horizontal';
  sortableConstraints?: PointerActivationConstraint;
  items: any[];
}

const SortableTableWrapper: React.FC<ISortableTableWrapperProps> = ({
  children,
  onRowSort,
  sortableItemId = (item, index) => index,
  sortableStrategy = 'vertical',
  sortableConstraints = { distance: 8 },
  items,
}) => {
  // Determine sorting strategy
  const strategy = useMemo(() => {
    switch (sortableStrategy) {
      case 'horizontal':
        return horizontalListSortingStrategy;
      case 'vertical':
      default:
        return verticalListSortingStrategy;
    }
  }, [sortableStrategy]);

  // Configure sensors (input methods)
  const sensors = useSensors(
    useSensor(PointerSensor, {
      activationConstraint: sortableConstraints,
    }),
    useSensor(KeyboardSensor, {
      coordinateGetter: sortableKeyboardCoordinates,
    }),
  );

  // Handle drag end
  const handleDragEnd = (event: DragEndEvent) => {
    const { active, over } = event;

    if (over && active.id !== over.id) {
      const oldIndex = items.findIndex((item, index) => 
        sortableItemId(item, index) === active.id
      );
      const newIndex = items.findIndex((item, index) => 
        sortableItemId(item, index) === over.id
      );

      if (oldIndex !== -1 && newIndex !== -1) {
        onRowSort(oldIndex, newIndex);
      }
    }
  };

  // Generate item IDs
  const itemIds = items.map((item, index) => sortableItemId(item, index));

  return (
    <DndContext
      collisionDetection={closestCenter}
      sensors={sensors}
      onDragEnd={handleDragEnd}
    >
      <SortableContext items={itemIds} strategy={strategy}>
        {children}
      </SortableContext>
    </DndContext>
  );
};

export default SortableTableWrapper;
```

### 2.3 Sortable Row Component

**Example**: `src/components/ui_v2/table/sortable_row.tsx` (pattern)

```typescript
import { useSortable } from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';

interface ISortableRowProps {
  id: string | number;
  children: ReactNode;
}

const SortableRow = ({ id, children }: ISortableRowProps) => {
  const {
    attributes,
    listeners,
    setNodeRef,
    transform,
    transition,
    isDragging,
  } = useSortable({ id });

  const style = {
    transform: CSS.Transform.toString(transform),
    transition,
    opacity: isDragging ? 0.5 : 1,
  };

  return (
    <tr
      ref={setNodeRef}
      style={style}
      {...attributes}
      {...listeners}
    >
      {children}
    </tr>
  );
};
```

### 2.4 Drag Handle Pattern

**Real Example**: `src/components/ui_antd/components/table/drag-sort.tsx`

```typescript
import React, { useMemo } from 'react';
import { useSortable } from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';

// Context for passing drag handle props to children
const DragHandleContext = React.createContext<{
  attributes?: DraggableAttributes;
  listeners?: DraggableSyntheticListeners;
} | null>(null);

// Hook to use drag handle
export const useDragHandle = () => {
  const context = React.useContext(DragHandleContext);
  return context || { attributes: {}, listeners: {} };
};

// Sortable Row Component
interface ISortableRowProps {
  children: React.ReactNode;
  id: string | number;
}

export const SortableRow: React.FC<ISortableRowProps> = ({ children, id }) => {
  const {
    attributes,
    listeners,
    setNodeRef,
    transform,
    transition,
    isDragging,
  } = useSortable({ id });

  const style = {
    transform: CSS.Transform.toString(transform),
    transition,
    cursor: isDragging ? 'grabbing' : undefined,
  };

  // Pass drag handle props via context
  const contextValue = useMemo(() => ({
    attributes,
    listeners,
  }), [attributes, listeners]);

  return (
    <DragHandleContext.Provider value={contextValue}>
      <tr
        ref={setNodeRef}
        style={style}
      >
        {children}
      </tr>
    </DragHandleContext.Provider>
  );
};

// Drag Handle Component (used in cells)
const DragHandle = () => {
  const { attributes, listeners } = useDragHandle();

  return (
    <span
      {...attributes}
      {...listeners}
      style={{ cursor: 'grab' }}
    >
      ⋮⋮
    </span>
  );
};

// Usage
const MyTable = () => {
  const [items, setItems] = useState([...]);

  const handleSort = (oldIndex: number, newIndex: number) => {
    const newItems = arrayMove(items, oldIndex, newIndex);
    setItems(newItems);
  };

  return (
    <DragSortWrapper
      dataSource={items}
      rowKey="id"
      onDragEnd={handleSort}
    >
      <table>
        <tbody>
          {items.map(item => (
            <SortableRow key={item.id} id={item.id}>
              <td><DragHandle /></td>
              <td>{item.name}</td>
            </SortableRow>
          ))}
        </tbody>
      </table>
    </DragSortWrapper>
  );
};
```

**Key Concepts**:
- **DndContext**: Wraps draggable area
- **SortableContext**: Defines sortable items
- **useSortable**: Hook for sortable items
- **Sensors**: Input methods (mouse, keyboard, touch)
- **Collision Detection**: How items detect overlap
- **Activation Constraint**: Distance before drag starts

---

## 3. UI Component Libraries

### 3.1 Ant Design (Primary UI Library)

**Setup**: `src/components/root.tsx`

```typescript
import { ConfigProvider } from 'antd';
import { getAntdTheme } from '@src/utils/antd_theme';

const Root = ({ children }: IRootProps) => {
  const antdThemeTokens = getAntdTheme();

  return (
    <ConfigProvider theme={antdThemeTokens}>
      {children}
    </ConfigProvider>
  );
};
```

**Common Ant Design Components**:

1. **Table** - `src/components/ui_antd/components/table/`
2. **Form** - Form items, inputs, validation
3. **Modal** - Dialogs and popups
4. **Button** - Various button styles
5. **DatePicker** - Date selection
6. **Select** - Dropdowns with search
7. **Upload** - File uploads
8. **Spin** - Loading indicators
9. **Tooltip** - Hover tooltips
10. **Badge** - Count badges and dots

**Table with Drag Sort Example**:

```typescript
import { Table } from 'antd';
import { DragSortWrapper, SortableRow, useDragHandle } from './drag-sort';

const MyTable = () => {
  const [data, setData] = useState(initialData);

  const handleDragEnd = (oldIndex: number, newIndex: number) => {
    const newData = arrayMove(data, oldIndex, newIndex);
    setData(newData);
  };

  return (
    <DragSortWrapper
      dataSource={data}
      rowKey="id"
      onDragEnd={handleDragEnd}
    >
      <Table
        dataSource={data}
        columns={columns}
        components={{
          body: {
            row: SortableRow,
          },
        }}
      />
    </DragSortWrapper>
  );
};
```

### 3.2 React Select

**Basic Usage**:

```typescript
import Select from 'react-select';

const MyComponent = () => {
  const [selectedOption, setSelectedOption] = useState(null);

  const options = [
    { value: 'apple', label: 'Apple' },
    { value: 'banana', label: 'Banana' },
    { value: 'orange', label: 'Orange' },
  ];

  return (
    <Select
      value={selectedOption}
      onChange={setSelectedOption}
      options={options}
      placeholder="Select fruit..."
      isClearable
      isSearchable
    />
  );
};
```

**Async Select with Pagination**:

```typescript
import { AsyncPaginate } from 'react-select-async-paginate';

const AsyncSelect = () => {
  const loadOptions = async (searchQuery: string, loadedOptions: any[], { page }: any) => {
    const response = await fetchOptions(searchQuery, page);
    
    return {
      options: response.items,
      hasMore: response.hasMore,
      additional: {
        page: page + 1,
      },
    };
  };

  return (
    <AsyncPaginate
      loadOptions={loadOptions}
      additional={{ page: 1 }}
      placeholder="Search..."
    />
  );
};
```

### 3.3 React Datepicker

**Real Example**: `src/components/ui_v2/inputs/date_input/date_range_input.tsx`

```typescript
import DatePicker from 'react-datepicker';
import 'react-datepicker/dist/react-datepicker.css';

const DateRangeInput = ({ startDate, endDate, onChange }: Props) => {
  return (
    <div>
      <DatePicker
        selected={startDate}
        onChange={(date) => onChange({ start: date, end: endDate })}
        selectsStart
        startDate={startDate}
        endDate={endDate}
        placeholderText="Start Date"
      />
      <DatePicker
        selected={endDate}
        onChange={(date) => onChange({ start: startDate, end: date })}
        selectsEnd
        startDate={startDate}
        endDate={endDate}
        minDate={startDate}
        placeholderText="End Date"
      />
    </div>
  );
};
```

### 3.4 React Dropzone (File Upload)

**Pattern**:

```typescript
import { useDropzone } from 'react-dropzone';

const FileUpload = () => {
  const onDrop = useCallback((acceptedFiles: File[]) => {
    console.log('Files:', acceptedFiles);
    // Upload files
  }, []);

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept: {
      'application/pdf': ['.pdf'],
      'image/*': ['.png', '.jpg', '.jpeg'],
    },
    maxSize: 10 * 1024 * 1024, // 10MB
    multiple: true,
  });

  return (
    <div {...getRootProps()} style={{ border: '2px dashed #ccc', padding: '20px' }}>
      <input {...getInputProps()} />
      {isDragActive ? (
        <p>Drop files here...</p>
      ) : (
        <p>Drag files here or click to select</p>
      )}
    </div>
  );
};
```

---

## 4. Advanced React Patterns

### 4.1 React Portals

**Definition**: Render children into a DOM node outside the parent component hierarchy.

**Real Example**: `src/components/ui/modal/root.tsx`

```typescript
import ReactDOM from 'react-dom';
import { useRef } from 'react';

const findOrCreateModalContainer = (region: string): HTMLElement => {
  let modalRegion = document.getElementById(region);

  if (!modalRegion) {
    modalRegion = document.createElement('div');
    modalRegion.id = region;
    document.body.appendChild(modalRegion);
  }

  return modalRegion;
};

const ModalRoot = ({ show, region = 'modal-region', children, ...props }: IModalProps) => {
  const modalRegionRef = useRef<HTMLElement | null>(null);
  const nodeRef = useRef<HTMLDivElement | null>(null);

  return (
    <Transition
      nodeRef={nodeRef}
      mountOnEnter
      unmountOnExit
      in={show}
      timeout={150}
    >
      {(state) => {
        if (!modalRegionRef.current) {
          modalRegionRef.current = findOrCreateModalContainer(region);
        }

        return ReactDOM.createPortal(
          <Dialog state={state} {...props}>
            {children}
          </Dialog>,
          modalRegionRef.current,
        );
      }}
    </Transition>
  );
};
```

**Why Portals?**:
- Render modals at document root (avoid z-index issues)
- Break out of overflow:hidden containers
- Tooltips and popovers
- React Select's `menuPortalTarget={document.body}`

### 4.2 Compound Components Pattern

**Definition**: Components that work together, sharing implicit state.

**Example**:

```typescript
// Modal compound component
const Modal = ({ children, isOpen, onClose }: Props) => {
  const context = { isOpen, onClose };

  return (
    <ModalContext.Provider value={context}>
      {children}
    </ModalContext.Provider>
  );
};

Modal.Header = ({ children }: Props) => {
  const { onClose } = useContext(ModalContext);
  return (
    <div>
      {children}
      <button onClick={onClose}>×</button>
    </div>
  );
};

Modal.Body = ({ children }: Props) => {
  return <div>{children}</div>;
};

Modal.Footer = ({ children }: Props) => {
  return <div>{children}</div>;
};

// Usage
<Modal isOpen={isOpen} onClose={handleClose}>
  <Modal.Header>Title</Modal.Header>
  <Modal.Body>Content</Modal.Body>
  <Modal.Footer>
    <button>Cancel</button>
    <button>Save</button>
  </Modal.Footer>
</Modal>
```

---

## 5. TypeScript with React

### 5.1 Component Props Types

**Naming Convention**: `I[ComponentName]Props`

**Example**:

```typescript
interface IUserCardProps {
  user: IUser;
  onEdit?: (user: IUser) => void;
  onDelete?: (userId: string) => void;
  className?: string;
  children?: React.ReactNode;
}

const UserCard: React.FC<IUserCardProps> = ({
  user,
  onEdit,
  onDelete,
  className,
  children,
}) => {
  return (
    <div className={className}>
      <h3>{user.name}</h3>
      {children}
      {onEdit && <button onClick={() => onEdit(user)}>Edit</button>}
      {onDelete && <button onClick={() => onDelete(user.id)}>Delete</button>}
    </div>
  );
};
```

### 5.2 Generic Components

**Example**: Reusable List Component

```typescript
interface IListProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  keyExtractor: (item: T) => string | number;
  emptyMessage?: string;
}

const List = <T,>({
  items,
  renderItem,
  keyExtractor,
  emptyMessage = 'No items',
}: IListProps<T>) => {
  if (items.length === 0) {
    return <div>{emptyMessage}</div>;
  }

  return (
    <div>
      {items.map((item, index) => (
        <div key={keyExtractor(item)}>
          {renderItem(item, index)}
        </div>
      ))}
    </div>
  );
};

// Usage
<List<IUser>
  items={users}
  renderItem={(user) => <UserCard user={user} />}
  keyExtractor={(user) => user.id}
  emptyMessage="No users found"
/>
```

### 5.3 Common Type Patterns

**Codebase Types**: `src/types/common.ts`

```typescript
// ID types
export type TID = number;
export type TUUID = string;
export type TMongoID = string;

// Date types
export type TDate = string; // Format: YYYY-MM-DD
export type TDateTime = string; // ISO 8601 format

// Amount type
export type TAmount = string; // Decimal string

// Year type
export type TYear = number;

// Section type (for filters, atoms, etc.)
export type TSection = {
  name: string;
  skipURLParams?: boolean;
};

// Option type (for selects)
export type TOption = {
  label: string;
  value: string | number;
};
```

**Interface Naming**:

```typescript
// ✅ GOOD
interface IUser {
  id: TID;
  name: string;
  email: string;
}

interface IGetUsersParams {
  businessId: TID;
  search?: string;
  page?: number;
}

interface IGetUsersResponse {
  users: IUser[];
  total: number;
}

// Type for simple types
type TUserStatus = 'active' | 'inactive' | 'pending';
type TUserRole = 'admin' | 'user' | 'viewer';

// ❌ BAD
interface User { } // Missing I prefix
type UsersResponse { } // Should be interface
```

### 5.4 Event Types

**Common Event Types**:

```typescript
// Form events
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};

// Input events
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};

// Click events
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  console.log('Clicked');
};

// Keyboard events
const handleKeyPress = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (e.key === 'Enter') {
    // Handle enter
  }
};

// Generic event handler
const handleEvent = (e: React.SyntheticEvent) => {
  e.preventDefault();
};
```

### 5.5 Ref Types

```typescript
// DOM element refs
const inputRef = useRef<HTMLInputElement>(null);
const divRef = useRef<HTMLDivElement>(null);
const buttonRef = useRef<HTMLButtonElement>(null);

// Custom component ref with forwardRef
interface ICustomInputProps {
  value: string;
  onChange: (value: string) => void;
}

const CustomInput = forwardRef<HTMLInputElement, ICustomInputProps>(
  ({ value, onChange }, ref) => {
    return (
      <input
        ref={ref}
        value={value}
        onChange={e => onChange(e.target.value)}
      />
    );
  }
);

// Usage
const Parent = () => {
  const inputRef = useRef<HTMLInputElement>(null);

  const focusInput = () => {
    inputRef.current?.focus();
  };

  return <CustomInput ref={inputRef} value="" onChange={() => {}} />;
};
```

---

## Summary

This document covered:

✅ **Performance**: React.memo, debouncing, lazy loading, intersection observer  
✅ **Drag & Drop**: @dnd-kit sortable tables and lists  
✅ **UI Libraries**: Ant Design, React Select, React Datepicker, Dropzone  
✅ **Advanced Patterns**: Portals, compound components  
✅ **TypeScript**: Props types, generics, event types, naming conventions  

**Key Takeaways**:
1. **React.memo** everywhere for performance (744+ instances!)
2. **Debounce** search inputs (500ms delay standard)
3. **Lazy load** heavy components with React.lazy
4. **@dnd-kit** for all drag & drop functionality
5. **Ant Design** is primary UI library
6. **React Portals** for modals (escape DOM hierarchy)
7. **TypeScript naming**: `I[Name]` for interfaces, `T[Name]` for types
8. **Generic components** for reusability

**Complete Learning Path**:
1. ✅ **REACT_LEARNING_ROADMAP.md** - Overview
2. ✅ **REACT_FUNDAMENTALS_EXAMPLES.md** - Basics and hooks
3. ✅ **REACT_STATE_MANAGEMENT_EXAMPLES.md** - Context and Jotai
4. ✅ **REACT_DATA_FETCHING_EXAMPLES.md** - React Query and forms
5. ✅ **REACT_ADVANCED_EXAMPLES.md** - This file

**Next Steps**:
- Review all files in order
- Practice with actual codebase files
- Follow workspace rules (Types → Requests → Hooks workflow)
- Build small features following these patterns
- Always use useCallback for event handlers!

---

**Project Resources**:
- Workspace Rules: Always follow Types → Requests → Hooks workflow
- Component Discovery: Check `ui_v2/` and `common_v2/` before creating new components
- CSS Variables: Always use variables from `variables2.scss`
- Path Helpers: Always use functions from `src/routes.ts`

**Good luck with your React learning journey at Docyt! 🚀**

