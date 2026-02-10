# TypeScript JSDoc Conventions

Style guide for inline JSDoc in TypeScript projects. JSDoc should **complement** the type system — explain intent and behavior, not restate type signatures.

---

## General Rules

- Write the summary line in plain English. Lead with *what it does*, not *how*.
- Only document **exported** symbols. Internal helpers don't need JSDoc unless they're complex.
- Don't duplicate type information the compiler already provides. If a param is `userId: string`, don't write `@param {string} userId` — write `@param userId - The authenticated user's unique identifier`.
- Keep descriptions to one line when possible. Use a second line only for edge cases or important context.

---

## Tags Reference

| Tag | When to use |
|-----|------------|
| `@param` | Always for function parameters. Describe *what* it represents, not the type. |
| `@returns` | Always when the return value isn't obvious from the function name. |
| `@example` | For non-obvious usage — especially utilities, hooks with complex args, or functions with multiple valid call patterns. |
| `@throws` | Only when the function explicitly throws (not for unhandled runtime errors). |
| `@see` | Cross-reference to related functions, especially in other modules. |
| `@deprecated` | When a function still exists but shouldn't be used. Include what to use instead. |

---

## React Component

```tsx
/**
 * Renders a filterable data table with sortable columns and pagination.
 *
 * Expects pre-fetched rows — does not fetch data internally.
 * Columns are auto-generated from the data shape unless overridden via `columns` prop.
 */
export function DataTable({ rows, columns, pageSize = 25 }: DataTableProps) {
```

- One-line summary of what the component renders.
- Note data expectations (does it fetch? does it expect pre-loaded data?).
- Document the Props interface separately — no need to `@param` each prop on the component.

---

## React Hook

```tsx
/**
 * Fetches and caches the current user's profile from the database.
 *
 * Returns `null` during initial load. Refreshes automatically on window focus.
 *
 * @returns The user profile, loading state, and manual refresh function
 * @see useAuth - for authentication state (login/logout)
 */
export function useUserProfile() {
```

- Explain what data it provides and where it comes from.
- Note caching behavior, refresh triggers, and loading states.
- Use `@see` to link related hooks.

---

## Utility Function

```tsx
/**
 * Formats a duration in milliseconds to a human-readable string.
 *
 * @param ms - Duration in milliseconds (must be non-negative)
 * @returns Formatted string like "2h 5m" or "< 1m" for short durations
 * @example
 * formatDuration(7500000) // "2h 5m"
 * formatDuration(30000)   // "< 1m"
 */
export function formatDuration(ms: number): string {
```

- `@param` describes what the value represents, not its type.
- `@returns` describes the format/shape of the output.
- `@example` shows 2 cases: a typical one and an edge case.

---

## Type / Interface

```tsx
/** Configuration for the data refresh pipeline. */
export interface RefreshConfig {
  /** Database table to write results into */
  targetTable: string
  /** Maximum rows per batch insert (default: 1000) */
  batchSize?: number
  /** Skip writes and log what would change */
  dryRun?: boolean
}
```

- One-line summary on the interface.
- Document each property inline — especially optionals and defaults.
- Don't document properties whose names are completely self-explanatory (e.g., `id`, `name`, `createdAt`).

---

## Exported Constant

```tsx
/** Maximum number of retry attempts before failing the request. */
export const MAX_RETRIES = 3

/** HTTP status codes that trigger automatic retry. */
export const RETRYABLE_STATUSES = [408, 429, 502, 503, 504] as const
```

- One-line summary explaining what the constant controls or represents.
- For arrays/objects, describe the pattern or purpose — don't list every value.

---

## Class

```tsx
/**
 * Manages WebSocket connections with automatic reconnection and heartbeat.
 *
 * Emits `message`, `connected`, and `disconnected` events.
 * Reconnects with exponential backoff up to 30 seconds.
 */
export class ConnectionManager extends EventEmitter {
  /**
   * Opens a new connection to the specified endpoint.
   *
   * @param url - WebSocket endpoint URL
   * @param options - Connection options (timeout, headers)
   * @throws If a connection is already active — call `disconnect()` first
   */
  connect(url: string, options?: ConnectOptions): Promise<void> {
```

- Class-level JSDoc: what it manages, key behaviors, events emitted.
- Method-level JSDoc: same rules as utility functions.
- Skip documenting trivial getters/setters.

---

## API Route Handler

```tsx
/**
 * Creates a new task and returns it with a generated ID.
 *
 * @param request - Must include `title` in the JSON body. Optional: `description`, `due_date`.
 * @returns The created task object with `id`, `title`, `created_at`
 * @throws 401 if no valid session, 400 if title is missing
 */
export async function POST(request: NextRequest) {
```

- State the HTTP method in the function name or summary.
- Document required vs optional fields in the request body.
- Document error responses with `@throws`.
