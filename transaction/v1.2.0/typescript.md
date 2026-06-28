# Transaction Protocol (ATP) v1.2.0 — TypeScript Example

```typescript
/**
 * Transaction Protocol (ATP) v1.2.0 — TypeScript Reference Implementation
 */

const API = "https://workswithagents.dev";

async function post(path: string, body: Record<string, unknown>): Promise<Record<string, unknown>> {
  const r = await fetch(`${API}${path}`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(body),
  });
  if (!r.ok) throw new Error(`Error ${r.status}: ${(await r.json()).detail}`);
  return r.json();
}

async function get(path: string): Promise<Record<string, unknown>> {
  const r = await fetch(`${API}${path}`);
  if (!r.ok) throw new Error(`Error ${r.status}: ${(await r.json()).detail}`);
  return r.json();
}

export class Client {
  async createTransaction(kwargs: Record<string, unknown>) {
    return post("/v1/transaction/create-transaction", kwargs);
  }
  async commit(kwargs: Record<string, unknown>) {
    return post("/v1/transaction/commit", kwargs);
  }
  /** Append-only compensation: creates a NEW event pointing back to the original.
      The original action's COMPLETED record is never mutated. */
  async compensate(actionId: string, kwargs?: Record<string, unknown>) {
    return post("/v1/transaction/compensate", { compensates: actionId, ...kwargs });
  }
  async getStatus(actionId: string) {
    return get(`/v1/transaction/${actionId}/status`);
  }
  /** Returns MATCH | DRIFT | UNVERIFIABLE for an action's trail. */
  async verify(actionId: string) {
    return get(`/v1/transaction/${actionId}/verify`);
  }
}
```
