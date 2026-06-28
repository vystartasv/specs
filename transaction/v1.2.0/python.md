# Transaction Protocol (ATP) v1.2.0 — Python Example

```python
"""Transaction Protocol (ATP) v1.2.0 — Python Reference Implementation"""
import json, urllib.request, urllib.error

class Client:
    def __init__(self, api: str = "https://workswithagents.dev"):
        self.api = api.rstrip("/")
    def _post(self, path, body):
        d = json.dumps(body).encode()
        r = urllib.request.Request(f"{self.api}{path}", data=d, method="POST", headers={"Content-Type":"application/json"})
        try:
            with urllib.request.urlopen(r) as resp: return json.loads(resp.read())
        except urllib.error.HTTPError as e:
            raise RuntimeError(f"Error {e.code}: {json.loads(e.read()).get('detail')}")
    def _get(self, path):
        with urllib.request.urlopen(f"{self.api}{path}") as r: return json.loads(r.read())

    def create_transaction(self, **kwargs):
        return self._post("/v1/transaction/create-transaction", kwargs)
    def commit(self, **kwargs):
        return self._post("/v1/transaction/commit", kwargs)
    def compensate(self, action_id, **kwargs):
        """Append-only compensation: creates a NEW event pointing back to the original.
           The original action's COMPLETED record is never mutated."""
        return self._post("/v1/transaction/compensate", {"compensates": action_id, **kwargs})
    def get_status(self, action_id):
        return self._get(f"/v1/transaction/{action_id}/status")
    def verify(self, action_id):
        """Returns MATCH | DRIFT | UNVERIFIABLE for an action's trail."""
        return self._get(f"/v1/transaction/{action_id}/verify")

if __name__ == "__main__":
    c = Client()
    print("===Transaction Protocol (ATP) v1.2.0 ===")
    ops = ['create_transaction', 'commit', 'compensate', 'get_status', 'verify']
    print(f"{len(ops)} operations: {', '.join(ops)}")
    print("=== Complete ===")
```
