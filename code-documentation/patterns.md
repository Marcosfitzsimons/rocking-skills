# Documentation Patterns by File Type

Complete templates and examples for each file type in a JS/TS + React + Node stack.
Copy and adapt these templates — don't start from scratch.

---

## Table of Contents

1. [React Component (Functional)](#react-component)
2. [Express API Route](#express-api-route)
3. [Service Class](#service-class)
4. [Utility Module](#utility-module)
5. [Database Model (Prisma / Sequelize)](#database-model)
6. [Migration File](#migration-file)
7. [Configuration File](#configuration-file)
8. [Test File](#test-file)
9. [Script / CLI Tool](#script-cli-tool)
10. [React Custom Hook](#react-custom-hook)
11. [Middleware](#middleware)
12. [Event Handler / Queue Consumer](#event-handler)

---

## 1. React Component (Functional) {#react-component}

```tsx
/**
 * @file InvoiceTable
 * @description Renders a paginated, sortable table of invoices with status indicators
 *   and bulk action support. Used in the billing dashboard and the admin panel.
 *
 *   Handles three states: loading (skeleton), empty (CTA to create first invoice),
 *   and populated (table with pagination).
 *
 * @module billing/components
 * @seeAlso
 *   - InvoiceService — data source for this component
 *   - BillingDashboard — parent container
 *   - docs/design/billing-table-spec.md — original design spec
 */

import React, { useState, useMemo, useCallback } from 'react';
import { useInvoices } from '@hooks/useInvoices';
import { InvoiceRow } from './InvoiceRow';
import { Pagination } from '@components/shared/Pagination';
import type { Invoice, SortField, SortDirection } from '@types/billing';

/**
 * Props for InvoiceTable.
 *
 * The component is controlled externally for filtering (via `filters`)
 * but manages its own pagination and sort state internally.
 */
interface InvoiceTableProps {
  /** Active filters applied by the parent (status, date range, client) */
  filters: InvoiceFilters;

  /** Called when user clicks an invoice row — navigates to detail view */
  onInvoiceSelect: (invoiceId: string) => void;

  /**
   * Maximum rows per page. Defaults to 25.
   * Admin panel uses 50; billing dashboard uses 25.
   */
  pageSize?: number;
}

/**
 * Paginated invoice table with sort and bulk actions.
 *
 * @example
 * <InvoiceTable
 *   filters={{ status: 'pending', dateRange: last30Days }}
 *   onInvoiceSelect={(id) => navigate(`/invoices/${id}`)}
 * />
 */
export default function InvoiceTable({
  filters,
  onInvoiceSelect,
  pageSize = 25,
}: InvoiceTableProps) {
  const [page, setPage] = useState(1);
  const [sort, setSort] = useState<{ field: SortField; dir: SortDirection }>({
    field: 'createdAt',
    dir: 'desc',
  });

  // Reset to page 1 when filters change, otherwise user can end up on
  // a page that no longer exists with the new result set.
  const { invoices, total, isLoading } = useInvoices({
    filters,
    page,
    pageSize,
    sort,
  });

  /**
   * Toggle sort direction if same field, otherwise sort descending by new field.
   * Descending-first matches user expectation: "show me the newest/biggest first."
   */
  const handleSort = useCallback((field: SortField) => {
    setSort((prev) => ({
      field,
      dir: prev.field === field && prev.dir === 'desc' ? 'asc' : 'desc',
    }));
    setPage(1); // Reset pagination on sort change
  }, []);

  // ... render logic
}
```

---

## 2. Express API Route {#express-api-route}

```typescript
/**
 * @file Invoice Routes
 * @description REST endpoints for invoice CRUD and lifecycle operations.
 *   Handles creation, retrieval, status transitions (draft → sent → paid),
 *   and PDF generation.
 *
 *   All routes require authentication. Write operations (POST, PATCH, DELETE)
 *   also require the 'billing:write' permission.
 *
 * @module billing/routes
 * @dependencies
 *   - InvoiceService — business logic layer
 *   - authMiddleware — JWT validation
 *   - permissionMiddleware — RBAC check
 *
 * @seeAlso
 *   - docs/api/billing.md — OpenAPI spec for these endpoints
 *   - InvoiceService — contains the business rules
 */

import { Router } from 'express';
import { InvoiceService } from '@services/InvoiceService';
import { authMiddleware } from '@middleware/auth';
import { requirePermission } from '@middleware/permissions';
import { validateBody } from '@middleware/validation';
import { CreateInvoiceSchema, UpdateInvoiceSchema } from './schemas';

const router = Router();

// All invoice routes require authentication
router.use(authMiddleware);

/**
 * POST /invoices
 *
 * Creates a new invoice in 'draft' status. Does NOT send it — the client
 * must explicitly call PATCH /invoices/:id/send to transition to 'sent'.
 *
 * Body: { clientId, lineItems, currency, dueDate?, notes? }
 *
 * @returns 201 with the created invoice
 * @throws 400 if validation fails (missing required fields, invalid currency)
 * @throws 404 if clientId doesn't match an existing client
 * @throws 403 if user lacks 'billing:write' permission
 */
router.post(
  '/',
  requirePermission('billing:write'),
  validateBody(CreateInvoiceSchema),
  async (req, res, next) => {
    try {
      const invoice = await InvoiceService.create({
        ...req.body,
        createdBy: req.user.id, // From authMiddleware
      });
      res.status(201).json(invoice);
    } catch (error) {
      next(error); // Global error handler formats the response
    }
  }
);

/**
 * PATCH /invoices/:id/send
 *
 * Transitions invoice from 'draft' to 'sent'. Triggers email notification
 * to the client and starts the payment due date countdown.
 *
 * This is idempotent: calling it on an already-sent invoice returns 200
 * without sending a duplicate email.
 *
 * @returns 200 with the updated invoice
 * @throws 404 if invoice doesn't exist or doesn't belong to user's org
 * @throws 409 if invoice is in 'paid' or 'canceled' status (terminal states)
 */
router.patch(
  '/:id/send',
  requirePermission('billing:write'),
  async (req, res, next) => {
    try {
      const invoice = await InvoiceService.send(req.params.id, req.user.orgId);
      res.json(invoice);
    } catch (error) {
      next(error);
    }
  }
);
```

---

## 3. Service Class {#service-class}

```typescript
/**
 * @file InvoiceService
 * @description Core business logic for invoice operations. This is the single
 *   source of truth for invoice rules — routes and controllers delegate here.
 *
 *   Key responsibilities:
 *   - Invoice lifecycle state machine (draft → sent → paid | canceled | overdue)
 *   - Line item calculation (subtotal, tax, total)
 *   - Idempotent payment recording
 *   - PDF generation delegation
 *
 * @module billing/services
 * @architecture
 *   Stateless service — all state lives in the database. Every method receives
 *   the data it needs via params (no internal caches or singletons).
 *   This makes it safe for concurrent requests and easy to test.
 *
 * @seeAlso
 *   - InvoiceModel — database schema and queries
 *   - PaymentProcessor — Stripe integration for payment recording
 *   - docs/architecture/billing-state-machine.md — lifecycle diagram
 */

export class InvoiceService {
  /**
   * Creates a new invoice in 'draft' status.
   *
   * Calculates line item totals and applies tax rules based on the client's
   * jurisdiction. Tax calculation uses the tax rate valid at creation time —
   * if rates change later, existing invoices keep their original rate.
   *
   * @param data - Invoice creation payload (validated upstream by route)
   * @returns The persisted invoice with calculated totals
   * @throws {ValidationError} If line items are empty or amounts are negative
   */
  static async create(data: CreateInvoiceInput): Promise<Invoice> {
    // Tax rules vary by client jurisdiction. We resolve the rate at creation
    // time and store it on the invoice so it's immutable after creation.
    const taxRate = await TaxService.resolveRate(data.clientId);

    const lineItems = data.lineItems.map((item) => ({
      ...item,
      total: item.quantity * item.unitPrice,
    }));

    const subtotal = lineItems.reduce((sum, item) => sum + item.total, 0);

    return InvoiceModel.create({
      ...data,
      lineItems,
      subtotal,
      taxRate,
      taxAmount: Math.round(subtotal * taxRate), // Round to avoid floating point cents
      total: subtotal + Math.round(subtotal * taxRate),
      status: 'draft',
    });
  }

  /**
   * Transitions an invoice from 'draft' to 'sent'.
   *
   * Idempotent: re-sending an already-sent invoice returns it unchanged
   * without triggering a duplicate email.
   *
   * @param invoiceId - The invoice to send
   * @param orgId - Caller's org, used to verify ownership
   * @returns The updated invoice
   * @throws {NotFoundError} If invoice doesn't exist or belongs to another org
   * @throws {ConflictError} If invoice is in a terminal state (paid, canceled)
   */
  static async send(invoiceId: string, orgId: string): Promise<Invoice> {
    const invoice = await InvoiceModel.findByIdAndOrg(invoiceId, orgId);
    if (!invoice) throw new NotFoundError('Invoice not found');

    // Idempotent: already sent, just return it
    if (invoice.status === 'sent') return invoice;

    // Terminal states can't transition
    if (['paid', 'canceled'].includes(invoice.status)) {
      throw new ConflictError(
        `Cannot send invoice in '${invoice.status}' status`
      );
    }

    const updated = await InvoiceModel.updateStatus(invoiceId, 'sent');

    // Fire-and-forget: email failure shouldn't block the status transition.
    // Failed emails are retried by the email queue's own retry mechanism.
    EmailService.sendInvoiceNotification(updated).catch((err) =>
      logger.error('Failed to send invoice email', { invoiceId, error: err })
    );

    return updated;
  }
}
```

---

## 4. Utility Module {#utility-module}

```typescript
/**
 * @file Currency Utilities
 * @description Pure functions for currency formatting, conversion, and validation.
 *   Used across billing, reporting, and the client-facing invoice portal.
 *
 *   All functions are stateless and side-effect-free. Safe to call from any context.
 *
 * @module shared/utils/currency
 */

/**
 * Formats a cent amount into a human-readable currency string.
 *
 * Uses Intl.NumberFormat for locale-aware formatting. Always displays
 * exactly 2 decimal places (financial standard).
 *
 * @param cents - Amount in the smallest currency unit (e.g., 1500 = $15.00)
 * @param currency - ISO 4217 code (e.g., 'USD', 'ARS', 'EUR')
 * @param locale - BCP 47 locale string. Defaults to 'en-US'.
 *
 * @returns Formatted string like "$15.00" or "€15,00"
 *
 * @example
 * formatCurrency(1500, 'USD') // → "$15.00"
 * formatCurrency(1500, 'EUR', 'de-DE') // → "15,00 €"
 * formatCurrency(0, 'ARS', 'es-AR') // → "$ 0,00"
 */
export function formatCurrency(
  cents: number,
  currency: string,
  locale: string = 'en-US'
): string {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  }).format(cents / 100);
}

/**
 * Validates that a string is a supported ISO 4217 currency code.
 *
 * We only support a subset of currencies — those enabled in our Stripe account.
 * This list is maintained manually because Stripe's supported currencies vary
 * by country and we need a stable, predictable set.
 *
 * @param code - The currency code to validate
 * @returns true if the code is in our supported set
 *
 * AI-CONTEXT: If adding a new currency, also update the Stripe dashboard
 * settings and the CurrencySelector component's options array.
 */
export function isSupportedCurrency(code: string): boolean {
  return SUPPORTED_CURRENCIES.has(code.toUpperCase());
}

// Maintained manually — must match Stripe dashboard configuration.
// Last updated: 2025-05-15 by @fran
const SUPPORTED_CURRENCIES = new Set([
  'USD', 'ARS', 'BRL', 'EUR', 'GBP', 'MXN',
]);
```

---

## 5. Database Model {#database-model}

```typescript
/**
 * @file Invoice Model (Prisma)
 * @description Database access layer for the invoices table.
 *   Wraps Prisma queries with domain-specific methods and enforces
 *   multi-tenant isolation (every query scopes by orgId).
 *
 * @module billing/models
 * @architecture
 *   Multi-tenant isolation: Every query method requires orgId as a parameter
 *   and includes it in the WHERE clause. There is no way to query across orgs
 *   through this model — that's intentional.
 *
 * @seeAlso
 *   - prisma/schema.prisma — table definition
 *   - InvoiceService — business logic consumer
 */
```

---

## 6. Migration File {#migration-file}

```typescript
/**
 * @file 20250601_add_tax_fields_to_invoices
 * @description Adds taxRate and taxAmount columns to the invoices table.
 *
 *   Context: We're moving from a flat-fee model to jurisdiction-based taxation.
 *   These fields store the tax rate and computed tax amount at invoice creation
 *   time (immutable after that — rate changes don't affect existing invoices).
 *
 *   Backfill: Existing invoices get taxRate=0 and taxAmount=0 (they were
 *   created under the flat-fee model where tax was handled externally).
 *
 * @ticket JIRA-789
 * @rollback Safe — dropping these columns doesn't affect existing functionality
 *   since the application code checks for their existence before using them.
 */
```

---

## 7. Configuration File {#configuration-file}

```typescript
/**
 * @file Application Configuration
 * @description Centralized config loaded from environment variables.
 *   Every env var is validated at startup — the app crashes immediately
 *   if a required variable is missing, rather than failing later at runtime.
 *
 * @module config
 * @architecture
 *   Config is loaded once at startup and frozen. Modules import the config
 *   object rather than reading process.env directly. This makes dependencies
 *   explicit and testing easy (mock the config object, not process.env).
 */

/** Stripe configuration. All values required in production. */
export const stripe = {
  /** Stripe secret key. Starts with 'sk_test_' in dev, 'sk_live_' in prod. */
  secretKey: requireEnv('STRIPE_SECRET_KEY'),

  /**
   * Webhook signing secret. Used to verify that incoming webhook events
   * actually come from Stripe and haven't been tampered with.
   * Generate at: https://dashboard.stripe.com/webhooks
   */
  webhookSecret: requireEnv('STRIPE_WEBHOOK_SECRET'),
};
```

---

## 8. Test File {#test-file}

```typescript
/**
 * @file InvoiceService Tests
 * @description Unit tests for invoice business logic.
 *   Tests are organized by method, then by scenario (happy path first,
 *   then edge cases, then error cases).
 *
 * @module billing/services/__tests__
 *
 * @testStrategy
 *   - Database: In-memory SQLite via Prisma test client
 *   - External services: Mocked (Stripe, email)
 *   - Time: Frozen via jest.useFakeTimers where relevant
 */

describe('InvoiceService.create', () => {
  /**
   * Base case: valid input produces a draft invoice with correct totals.
   * Verifies the tax calculation and line item aggregation.
   */
  it('creates a draft invoice with calculated totals', async () => {
    // Arrange: client in a 21% tax jurisdiction (Argentina IVA)
    const input = buildCreateInput({
      clientId: argentinaClient.id,
      lineItems: [
        { description: 'Dev hours', quantity: 10, unitPrice: 5000 },
      ],
    });

    // Act
    const invoice = await InvoiceService.create(input);

    // Assert
    expect(invoice.status).toBe('draft');
    expect(invoice.subtotal).toBe(50000); // 10 * 5000 cents
    expect(invoice.taxRate).toBe(0.21);
    expect(invoice.taxAmount).toBe(10500); // 50000 * 0.21
    expect(invoice.total).toBe(60500); // 50000 + 10500
  });

  /**
   * Edge case: zero-value line items are valid (e.g., free tier credits).
   * The system should not reject them or produce NaN totals.
   */
  it('handles zero-amount line items without errors', async () => {
    // ...
  });
});
```

---

## 9. Script / CLI Tool {#script-cli-tool}

```typescript
#!/usr/bin/env ts-node
/**
 * @file backfill-tax-fields
 * @description One-time migration script to populate taxRate and taxAmount
 *   on existing invoices after the 20250601 migration.
 *
 *   - Processes invoices in batches of 100 to avoid memory issues
 *   - Idempotent: safe to re-run (skips invoices that already have taxRate > 0)
 *   - Dry-run mode available via --dry-run flag
 *
 * @usage
 *   npx ts-node scripts/backfill-tax-fields.ts --dry-run  # Preview changes
 *   npx ts-node scripts/backfill-tax-fields.ts             # Execute
 *
 * @ticket JIRA-789
 * @author fran
 * @date 2025-06-02
 *
 * AI-CONTEXT: This script should only run once after the migration. If you're
 * seeing this in the codebase, it may be safe to delete — check if JIRA-789
 * is marked as done.
 */
```

---

## 10. React Custom Hook {#react-custom-hook}

```typescript
/**
 * @file useInvoices Hook
 * @description Data-fetching hook for invoice lists with pagination, filtering,
 *   and sort. Handles loading states, error states, and automatic refetch
 *   when parameters change.
 *
 *   Uses SWR under the hood for caching and revalidation. Cache key is derived
 *   from the full parameter set, so different filter combinations are cached
 *   independently.
 *
 * @module billing/hooks
 * @seeAlso
 *   - InvoiceTable — primary consumer
 *   - GET /api/invoices — backend endpoint this hook calls
 */

/**
 * Fetches a paginated list of invoices matching the given parameters.
 *
 * @param params - Filter, pagination, and sort configuration
 * @returns Object with invoices array, total count, loading flag, and error
 *
 * @example
 * const { invoices, total, isLoading } = useInvoices({
 *   filters: { status: 'pending' },
 *   page: 1,
 *   pageSize: 25,
 *   sort: { field: 'createdAt', dir: 'desc' },
 * });
 */
export function useInvoices(params: UseInvoicesParams): UseInvoicesResult {
  // SWR cache key includes all params — changing any param triggers a new fetch.
  // We serialize to a stable string so SWR correctly detects changes.
  const cacheKey = `/api/invoices?${serializeParams(params)}`;

  const { data, error, isValidating } = useSWR(cacheKey, fetcher, {
    // Don't refetch on window focus for billing data — it changes infrequently
    // and refetching causes a jarring loading flash in the table.
    revalidateOnFocus: false,
  });

  return {
    invoices: data?.items ?? [],
    total: data?.total ?? 0,
    isLoading: !data && !error,
    error,
  };
}
```

---

## 11. Middleware {#middleware}

```typescript
/**
 * @file Rate Limiter Middleware
 * @description Limits request rates per client IP using a sliding window algorithm.
 *   Applied globally but with per-route overrides for endpoints that need
 *   different limits (e.g., auth endpoints are stricter).
 *
 * @module middleware
 * @architecture
 *   Uses Redis for distributed counting across multiple server instances.
 *   Falls back to in-memory counting if Redis is unavailable (logs a warning).
 *   The fallback means rate limits are per-instance, not global — acceptable
 *   for short Redis outages but not for permanent disconnection.
 *
 * @seeAlso
 *   - docs/architecture/rate-limiting.md — strategy and thresholds
 *   - config/rateLimits.ts — per-route limit configuration
 */
```

---

## 12. Event Handler / Queue Consumer {#event-handler}

```typescript
/**
 * @file Invoice Payment Webhook Handler
 * @description Processes Stripe webhook events for invoice payments.
 *   Listens for 'payment_intent.succeeded' events and transitions the
 *   corresponding invoice from 'sent' to 'paid'.
 *
 * @module billing/webhooks
 * @architecture
 *   - Idempotent: processing the same event twice is safe (checks invoice status first)
 *   - Ordering: events may arrive out of order. We only process if the invoice
 *     is in 'sent' status — other statuses are silently ignored.
 *   - Failure: throws on transient errors (DB down) to trigger Stripe retry.
 *     Swallows permanent errors (invoice not found) to prevent infinite retries.
 *
 * @seeAlso
 *   - Stripe docs: https://stripe.com/docs/webhooks
 *   - InvoiceService.recordPayment — business logic for payment recording
 *
 * AI-CONTEXT: Stripe retries failed webhooks for up to 3 days with exponential
 * backoff. Throwing an error here triggers a retry; returning 200 acknowledges
 * the event permanently. Be intentional about which you choose.
 */
```
