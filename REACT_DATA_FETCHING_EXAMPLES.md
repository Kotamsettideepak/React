# React Data Fetching, Routing & Forms with Code Examples

This document provides detailed explanations and real code examples from the Docyt-Web codebase for React Query, React Router, and Form management.

---

## Table of Contents

1. [React Query (TanStack Query v3)](#1-react-query-tanstack-query-v3)
2. [React Router v6](#2-react-router-v6)
3. [Form Management](#3-form-management)

---

## 1. React Query (TanStack Query v3)

### 1.1 What is React Query?

**Definition**: React Query is a data fetching and state management library that handles server state. It provides caching, background updates, and synchronization out of the box.

**Key Features**:
- Automatic caching
- Background refetching
- Optimistic updates
- Query invalidation
- Loading and error states
- Infinite scrolling
- Parallel and dependent queries

### 1.2 Setup

**Real Example**: `src/components/root.tsx`

```typescript
import { QueryClient, QueryClientProvider } from 'react-query';

// Handle authentication errors globally
const handleAuthError = (error: any) => {
  if (error?.response?.status === 401) {
    const baseRequest = new BaseRequest();
    baseRequest.goToSignInPage();
  }
};

// Create QueryClient with default options
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      refetchOnWindowFocus: false,  // Don't refetch on window focus
      retry:                false,   // Don't retry failed requests
      staleTime:            5 * 60 * 1000, // Data stays fresh for 5 minutes
      onError:              handleAuthError,
    },
    mutations: {
      onError: handleAuthError,
    },
  },
});

// Wrap app with provider
const Root = ({ children }: IRootProps): JSX.Element => {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};
```

**Key Configuration Options**:
- `refetchOnWindowFocus`: Auto-refetch when window gains focus
- `retry`: Number of retry attempts for failed queries
- `staleTime`: How long data is considered fresh
- `cacheTime`: How long unused data stays in cache (default: 5 minutes)
- `onError`: Global error handler

### 1.3 useQuery - Fetching Data

**Definition**: `useQuery` fetches data and handles loading, error, and success states automatically.

**Syntax**:
```typescript
const { data, isLoading, error } = useQuery(queryKey, queryFn, options);
```

**Real Example 1: Basic Query** - `src/hooks/queries/documents.ts`

```typescript
import { useQuery } from 'react-query';
import { QueryKey } from '@src/constants/query_keys';

const useGetDocument = (documentId: TID) => {
  return useQuery<IDocument, Error>(
    [QueryKey.document, documentId],  // Query key (array format recommended)
    () => getDocument(documentId),     // Query function
    {
      enabled: !!documentId,            // Only run if documentId exists
    },
  );
};

// Usage in component
const DocumentView = ({ documentId }: { documentId: TID }) => {
  const { data: document, isLoading, error } = useGetDocument(documentId);

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  if (!document) return <div>No document found</div>;

  return (
    <div>
      <h1>{document.name}</h1>
      <p>{document.description}</p>
    </div>
  );
};
```

**Real Example 2: Query with Parameters**

```typescript
export const useGetDocuments = (params: IGetDocumentsParams) => {
  return useQuery<IGetDocumentsResponse, Error>(
    // Query key includes params - refetches when params change
    [QueryKey.documents, params],
    () => getDocuments(params),
    {
      // Only fetch if businessId exists
      enabled: !!params.businessId,
      // Keep previous data while fetching new data
      keepPreviousData: true,
      // Custom stale time for this query
      staleTime: 10 * 60 * 1000, // 10 minutes
    },
  );
};
```

**Query States**:
- `isLoading`: First-time loading (no cached data)
- `isFetching`: Currently fetching (may have cached data)
- `isError`: Query failed
- `isSuccess`: Query succeeded
- `data`: The query result
- `error`: Error object if query failed

### 1.4 useMutation - Updating Data

**Definition**: `useMutation` performs create, update, or delete operations.

**Syntax**:
```typescript
const { mutate, mutateAsync } = useMutation(mutationFn, options);
```

**Real Example**: `src/hooks/queries/documents.ts`

```typescript
const useUploadDocument = () => {
  const queryClient = useQueryClient();

  return useMutation<
    IDocument,              // Success response type
    Error,                  // Error type
    IUploadDocumentParams   // Variables type
  >(
    uploadDocument,         // Mutation function
    {
      onSuccess: (data, variables) => {
        // Invalidate queries to refetch
        queryClient.invalidateQueries(QueryKey.documents);
        queryClient.invalidateQueries([QueryKey.inboxServiceDocuments]);
        
        // Show success message
        toastr.success('Document uploaded successfully');
      },
      onError: (error) => {
        // Show error message
        toastr.error('Failed to upload document');
      },
    },
  );
};

// Usage in component
const UploadButton = () => {
  const { mutate: uploadDocument, isLoading } = useUploadDocument();

  const handleUpload = (file: File) => {
    uploadDocument({
      file,
      businessId: 123,
    });
  };

  return (
    <button onClick={() => handleUpload(file)} disabled={isLoading}>
      {isLoading ? 'Uploading...' : 'Upload Document'}
    </button>
  );
};
```

**Mutation with Async/Await**:

```typescript
const handleUpload = async (file: File) => {
  try {
    const result = await mutateAsync({
      file,
      businessId: 123,
    });
    console.log('Upload successful:', result);
  } catch (error) {
    console.error('Upload failed:', error);
  }
};
```

### 1.5 Query Invalidation

**Definition**: Query invalidation marks queries as stale, triggering a refetch.

**Real Example**:

```typescript
const useDeleteDocument = () => {
  const queryClient = useQueryClient();

  return useMutation(
    deleteDocument,
    {
      onSuccess: () => {
        // Method 1: Invalidate all documents queries
        queryClient.invalidateQueries(QueryKey.documents);
        
        // Method 2: Invalidate specific query
        queryClient.invalidateQueries([QueryKey.document, documentId]);
        
        // Method 3: Invalidate with filter
        queryClient.invalidateQueries({
          predicate: (query) => 
            query.queryKey[0] === QueryKey.documents &&
            query.queryKey[1].businessId === businessId,
        });
      },
    },
  );
};
```

**Manual Refetch**:

```typescript
const { data, refetch } = useQuery(queryKey, queryFn);

// Manually trigger refetch
<button onClick={() => refetch()}>Refresh</button>
```

### 1.6 Optimistic Updates

**Definition**: Update UI immediately before server confirms, then rollback on error.

**Real Example**: `src/hooks/queries/documents.ts`

```typescript
const useMarkDocumentsAsRead = () => {
  const queryClient = useQueryClient();

  return useMutation<
    IMarkAsReadDocumentsResponse,
    Error,
    IMarkAsReadDocumentsParams
  >(
    markDocumentAsRead,
    {
      onMutate: async (params) => {
        // Cancel outgoing refetches
        await queryClient.cancelQueries(QueryKey.inboxServiceDocuments);

        // Snapshot previous value
        const previousData = queryClient.getQueryData(
          QueryKey.inboxServiceDocuments
        );

        // Optimistically update UI
        queryClient.setQueriesData(
          QueryKey.inboxServiceDocuments,
          (old?: InfiniteData<IGetInboxServiceDocumentsResponse>) => {
            if (!old) return old;

            return {
              ...old,
              pages: old.pages.map((page) => ({
                ...page,
                documents: page.documents.map((doc) =>
                  params.documentIds.includes(doc.id)
                    ? { ...doc, isRead: true }
                    : doc
                ),
              })),
            };
          }
        );

        // Return context for rollback
        return { previousData };
      },
      onError: (err, params, context) => {
        // Rollback on error
        queryClient.setQueryData(
          QueryKey.inboxServiceDocuments,
          context?.previousData
        );
        toastr.error('Failed to mark documents as read');
      },
      onSettled: () => {
        // Refetch to sync with server
        queryClient.invalidateQueries(QueryKey.inboxServiceDocuments);
      },
    },
  );
};
```

### 1.7 useInfiniteQuery - Infinite Scrolling

**Definition**: `useInfiniteQuery` fetches paginated data with automatic "load more" functionality.

**Real Example**: `src/hooks/queries/infinite_collection_queries.ts`

```typescript
import { useInfiniteQuery, UseInfiniteQueryResult } from 'react-query';

// Helper to create infinite query hooks
export const createUseGetInfiniteCollection = <
  TItem,
  TParams extends { page?: number },
  TResponse extends { items: TItem[]; total: number }
>({
  queryKey,
  request,
}: {
  queryKey: string;
  request: (params: TParams) => Promise<TResponse>;
}) => {
  return (params: Omit<TParams, 'page'>) => {
    return useInfiniteQuery<TResponse, Error>(
      [queryKey, params],
      ({ pageParam = 1 }) =>
        request({ ...params, page: pageParam } as TParams),
      {
        // Determine if there are more pages
        getNextPageParam: (lastPage, allPages) => {
          const hasMore = allPages.flatMap(p => p.items).length < lastPage.total;
          return hasMore ? allPages.length + 1 : undefined;
        },
      }
    );
  };
};

// Usage
const useGetDataExports = createUseGetInfiniteCollection<
  IDataExport,
  IGetDataExportsParams,
  IGetDataExportsResponse
>({
  queryKey: 'data_exports',
  request:  getDataExports,
});
```

**Using Infinite Query in Component**:

```typescript
const InfiniteList = () => {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isLoading,
  } = useGetDataExports({ businessId: 123 });

  if (isLoading) return <div>Loading...</div>;

  return (
    <div>
      {data?.pages.map((page, i) => (
        <React.Fragment key={i}>
          {page.items.map((item) => (
            <div key={item.id}>{item.name}</div>
          ))}
        </React.Fragment>
      ))}
      
      {hasNextPage && (
        <button 
          onClick={() => fetchNextPage()}
          disabled={isFetchingNextPage}
        >
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </button>
      )}
    </div>
  );
};
```

### 1.8 Dependent Queries

**Definition**: Queries that depend on data from another query.

**Example**:

```typescript
const ReportDetails = ({ businessId }: { businessId: TID }) => {
  // First query
  const { data: reportService } = useQuery(
    ['reportService', businessId],
    () => getReportServiceByBusinessId(businessId),
    {
      enabled: !!businessId,
    }
  );

  // Second query depends on first
  const { data: report } = useQuery(
    ['report', reportService?.id],
    () => getReportById(reportService!.id),
    {
      // Only run if reportService exists
      enabled: !!reportService?.id,
    }
  );

  return <div>{report?.name}</div>;
};
```

### 1.9 Parallel Queries

**Definition**: Run multiple queries simultaneously.

**Example**:

```typescript
const Dashboard = ({ businessId }: { businessId: TID }) => {
  // All run in parallel
  const documentsQuery = useGetDocuments({ businessId });
  const reportsQuery = useGetReports({ businessId });
  const transactionsQuery = useGetTransactions({ businessId });

  // Check if any are loading
  const isLoading = documentsQuery.isLoading || 
                    reportsQuery.isLoading || 
                    transactionsQuery.isLoading;

  if (isLoading) return <div>Loading...</div>;

  return (
    <div>
      <Documents data={documentsQuery.data} />
      <Reports data={reportsQuery.data} />
      <Transactions data={transactionsQuery.data} />
    </div>
  );
};
```

### 1.10 Query Keys Best Practices

**Query Key Structure**:

```typescript
// src/constants/query_keys.ts
export const QueryKey = {
  // Simple keys
  businesses: 'businesses',
  documents: 'documents',
  
  // Nested keys
  document: 'document',
  documentPages: 'documentPages',
  
  // Complex keys with parameters
  // Use array format: [key, params]
  // Example: ['documents', { businessId: 123, type: 'invoice' }]
};
```

**Key Patterns**:

```typescript
// ✅ GOOD - Hierarchical keys
['documents']                              // All documents
['documents', { businessId: 123 }]        // Business documents
['documents', { businessId: 123, type }]  // Filtered documents
['document', documentId]                  // Single document

// ❌ BAD - Flat string concatenation
`documents-${businessId}`
`documents-${businessId}-${type}`

// Why? Can't partially invalidate with array format
```

**Invalidation with Key Hierarchy**:

```typescript
// Invalidate ALL document queries
queryClient.invalidateQueries(['documents']);

// Invalidate only business 123 documents
queryClient.invalidateQueries(['documents', { businessId: 123 }]);

// Invalidate specific document
queryClient.invalidateQueries(['document', documentId]);
```

---

## 2. React Router v6

### 2.1 What is React Router?

**Definition**: React Router enables client-side routing with nested routes, dynamic segments, and programmatic navigation.

### 2.2 Basic Routing Setup

**Real Example**: `src/components/revenue_center/router.tsx`

```typescript
import React from 'react';
import { Routes, Route } from 'react-router-dom';

const RevenueCenterRouter = (): JSX.Element | null => {
  return (
    <Routes>
      {/* Parent route */}
      <Route path="/businesses/:businessId/revenue_service">
        
        {/* Nested routes */}
        <Route element={<RevenueSystemProvider />} path=":revenueSystemId">
          <Route element={<RevenueCapture />} path="revenue_capture">
            {/* Deep nested route */}
            <Route 
              element={<ResolveRevenueReport />} 
              path=":revenueServiceDocumentId/resolve" 
            />
          </Route>
          <Route element={<DepositTracking />} path="deposit_tracking" />
          <Route element={<PaymentProcessorProvider />} path="reconcile/:paymentProcessorId?">
            {/* Index route (default) */}
            <Route index element={<ReconcilePage />} />
          </Route>
        </Route>
        
        <Route element={<NewSystem />} path="add_system" />
        <Route element={<UnassignedRevenue />} path="unassigned" />
        
        {/* Index route for parent */}
        <Route index element={<Root />} />
      </Route>
    </Routes>
  );
};

export default React.memo(RevenueCenterRouter);
```

**Route Patterns**:
- `:param` - Dynamic segment (required)
- `:param?` - Optional dynamic segment
- `*` - Catch-all route
- `index` - Default child route

### 2.3 Route Parameters (useParams)

**Definition**: `useParams` extracts dynamic segments from URL.

**Example**:

```typescript
import { useParams } from 'react-router-dom';

// URL: /businesses/123/documents/456
const DocumentView = () => {
  const { businessId, documentId } = useParams<{
    businessId: string;
    documentId: string;
  }>();

  // Use in queries
  const { data: document } = useGetDocument(documentId);

  return <div>{document?.name}</div>;
};
```

### 2.4 Query Parameters (useSearchParams)

**Definition**: `useSearchParams` reads and updates URL query string.

**Example**:

```typescript
import { useSearchParams } from 'react-router-dom';

// URL: /documents?search=invoice&status=pending
const DocumentList = () => {
  const [searchParams, setSearchParams] = useSearchParams();

  const search = searchParams.get('search') || '';
  const status = searchParams.get('status') || 'all';

  const handleSearchChange = (newSearch: string) => {
    setSearchParams({
      search: newSearch,
      status, // Keep existing status
    });
  };

  return (
    <div>
      <input 
        value={search}
        onChange={e => handleSearchChange(e.target.value)}
      />
    </div>
  );
};
```

### 2.5 Programmatic Navigation (useNavigate)

**Definition**: `useNavigate` enables navigation in code (not links).

**Example**:

```typescript
import { useNavigate } from 'react-router-dom';

const CreateDocument = () => {
  const navigate = useNavigate();
  const { mutate: createDocument } = useCreateDocument();

  const handleSubmit = (data: IDocumentData) => {
    createDocument(data, {
      onSuccess: (newDocument) => {
        // Navigate to new document
        navigate(`/document/${newDocument.id}`);
        
        // Or navigate with state
        navigate(`/document/${newDocument.id}`, {
          state: { fromCreate: true },
        });
        
        // Or go back
        navigate(-1);
        
        // Or replace (no history entry)
        navigate(`/document/${newDocument.id}`, { replace: true });
      },
    });
  };

  return <form onSubmit={handleSubmit}>{/* form fields */}</form>;
};
```

### 2.6 Route Path Helpers

**Definition**: Centralized path generator functions prevent typos and make refactoring easier.

**Real Example**: `src/routes.ts` (excerpt)

```typescript
import { TID, TUUID, TMongoID } from '@src/types/common';

// Document paths
export const documentPath = (documentId: TID | string) => `/document/${documentId}`;
export const documentChatPath = (documentId: TID) => `/document/${documentId}/chat`;

// Revenue center paths
export const revenueServicePath = (businessId: TID) => 
  `/businesses/${businessId}/revenue_service`;

export const revenueServicePathRevenueCapturePath = (
  businessId: TID,
  revenueSystemId: TUUID
) => `/businesses/${businessId}/revenue_service/${revenueSystemId}/revenue_capture`;

export const revenueServiceReportPath = (
  businessId: TID,
  revenueServiceDocumentId: TID,
  tab?: string
) => `/businesses/${businessId}/revenue_service/reports/${revenueServiceDocumentId}${tab ? `/${tab}` : ''}`;

// With query parameters
export const revenueServiceSettingsReportTypesPath = (
  businessId: TID,
  type: 'active' | 'archived' = 'active'
) => {
  return `/businesses/${businessId}/revenue_service/settings/report_types?type=${type}`;
};
```

**Usage**:

```typescript
import { useNavigate } from 'react-router-dom';
import { documentPath, revenueServicePath } from '@src/routes';

const MyComponent = ({ businessId, documentId }: Props) => {
  const navigate = useNavigate();

  // ✅ GOOD - Use path helpers
  navigate(documentPath(documentId));
  navigate(revenueServicePath(businessId));

  // ❌ BAD - Hardcoded paths
  navigate(`/document/${documentId}`);
  navigate(`/businesses/${businessId}/revenue_service`);
};
```

---

## 3. Form Management

### 3.1 React Hook Form Basics

**Definition**: React Hook Form provides performant form management with minimal re-renders.

**Setup**:

```typescript
import { useForm } from 'react-hook-form';
import { yupResolver } from '@hookform/resolvers/yup';
import * as yup from 'yup';

// 1. Define validation schema
const schema = yup.object({
  name: yup.string().required('Name is required'),
  email: yup.string().email('Invalid email').required('Email is required'),
  amount: yup.number().min(0, 'Must be positive').required('Amount is required'),
}).required();

// 2. Define TypeScript interface
interface IFormData {
  name: string;
  email: string;
  amount: number;
}

// 3. Use in component
const MyForm = () => {
  const {
    register,
    handleSubmit,
    formState: { errors, isValid },
  } = useForm<IFormData>({
    resolver: yupResolver(schema),
    mode: 'onChange', // Validate on every change
  });

  const onSubmit = (data: IFormData) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} />
      {errors.name && <span>{errors.name.message}</span>}

      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}

      <input type="number" {...register('amount')} />
      {errors.amount && <span>{errors.amount.message}</span>}

      <button type="submit" disabled={!isValid}>Submit</button>
    </form>
  );
};
```

### 3.2 Real Example - Complex Form

**Example**: `src/components/banking_accounts/transactions/add_transaction/form.tsx`

```typescript
import { useForm, useFieldArray } from 'react-hook-form';
import { yupResolver } from '@hookform/resolvers/yup';

interface IFormValues {
  newTransactions: IAddTransactionInput[];
}

const AddTransactionsForm = ({
  formId,
  onSubmit,
  businessId,
}: IAddTransactionsFormProps): JSX.Element => {
  // Setup form with validation
  const {
    control,
    handleSubmit,
    formState: { errors },
    setValue,
    getValues,
    watch,
    reset,
  } = useForm<IFormValues>({
    defaultValues: {
      newTransactions: [defaultTransaction],
    },
    resolver: yupResolver(transactionsSchema),
  });

  // Field array for dynamic transactions
  const { fields, append, remove } = useFieldArray({
    control,
    name: 'newTransactions',
  });

  const { mutate } = useRemoveMissingTransaction();

  const handleAddAnotherTransaction = useCallback((txn?: IAddTransactionInput) => {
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

  const removeFormRow = useCallback((index: number, missId: string) => {
    if (missId) {
      // For missing transactions, call API first
      mutate(
        { businessId, bankStatementId, transactionId: missId },
        {
          onSuccess: () => {
            const currentData = getValues();
            const updatedTransactions = currentData.newTransactions.filter(
              (txn) => txn.missId !== missId
            );
            reset({ newTransactions: updatedTransactions });
          },
        },
      );
    } else {
      // For manual transactions, remove immediately
      const currentData = getValues();
      const updatedTransactions = currentData.newTransactions.filter(
        (_, i) => i !== index
      );
      reset({ newTransactions: updatedTransactions });
    }
  }, [businessId, bankStatementId, mutate, getValues, reset]);

  return (
    <form id={formId} onSubmit={handleSubmit(onSubmit)}>
      {fields.map((field, index) => (
        <TransactionRow
          key={field.id}
          control={control}
          index={index}
          errors={errors}
          onRemove={() => removeFormRow(index, field.missId)}
        />
      ))}
      <button type="button" onClick={() => handleAddAnotherTransaction()}>
        Add Transaction
      </button>
    </form>
  );
};
```

### 3.3 useController for Custom Inputs

**Definition**: `useController` integrates custom input components with React Hook Form.

**Example**:

```typescript
import { useController, Control } from 'react-hook-form';
import { DatePicker } from '@src/components/ui_v2';

interface IDateFieldProps {
  name: string;
  control: Control<any>;
  label: string;
}

const DateField = ({ name, control, label }: IDateFieldProps) => {
  const {
    field: { value, onChange },
    fieldState: { error },
  } = useController({
    name,
    control,
    rules: { required: 'Date is required' },
  });

  return (
    <div>
      <label>{label}</label>
      <DatePicker
        value={value}
        onChange={onChange}
      />
      {error && <span className="error">{error.message}</span>}
    </div>
  );
};

// Usage
const MyForm = () => {
  const { control, handleSubmit } = useForm();

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <DateField name="startDate" control={control} label="Start Date" />
    </form>
  );
};
```

### 3.4 Form with React Query Mutation

**Complete Pattern**:

```typescript
import { useForm } from 'react-hook-form';
import { yupResolver } from '@hookform/resolvers/yup';
import { useMutation } from 'react-query';

const DocumentForm = ({ onSuccess }: Props) => {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    reset,
  } = useForm<IDocumentFormData>({
    resolver: yupResolver(documentSchema),
  });

  const { mutate: createDocument, isLoading } = useCreateDocument();

  const onSubmit = useCallback((data: IDocumentFormData) => {
    createDocument(data, {
      onSuccess: (newDocument) => {
        reset(); // Reset form
        onSuccess(newDocument);
      },
      onError: (error) => {
        // Handle error
        console.error(error);
      },
    });
  }, [createDocument, reset, onSuccess]);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} />
      {errors.name && <span>{errors.name.message}</span>}

      <input {...register('description')} />
      {errors.description && <span>{errors.description.message}</span>}

      <button 
        type="submit" 
        disabled={isLoading || isSubmitting}
      >
        {isLoading ? 'Creating...' : 'Create Document'}
      </button>
    </form>
  );
};
```

---

## Summary

This document covered:

✅ **React Query**: Queries, mutations, optimistic updates, infinite scrolling  
✅ **React Router**: Routes, navigation, params, path helpers  
✅ **React Hook Form**: Form management, validation, dynamic fields  

**Key Takeaways**:
1. **React Query** is mandatory for ALL server data (never call APIs directly!)
2. **Query keys** must be hierarchical arrays
3. **Always invalidate** related queries after mutations
4. **useNavigate** for programmatic navigation
5. **Path helpers** from `src/routes.ts` (never hardcode paths!)
6. **React Hook Form + Yup** for all forms
7. **useFieldArray** for dynamic form fields

**Next Steps**:
- 📕 Continue to **REACT_ADVANCED_EXAMPLES.md** for performance optimization, UI libraries, and advanced patterns


