# MAX API Authentication

All private endpoints require these 3 HTTP headers:

| Header | Value |
|--------|-------|
| `X-MAX-ACCESSKEY` | Your API access key |
| `X-MAX-PAYLOAD` | Base64-encoded JSON payload |
| `X-MAX-SIGNATURE` | HMAC-SHA256 hex digest of the payload |

## Signature Flow

```
1. Build payload JSON object:
   {
     "nonce": <current_unix_milliseconds>,
     "path": "/api/v3/...",
     ...request_params
   }

2. (Optional, for SDK parity) Sort payload object keys lexicographically — the server does NOT validate key order, but the official Node.js SDK sorts for deterministic output

3. JSON encode → Base64 encode → this is X-MAX-PAYLOAD

4. HMAC-SHA256(secret_key, base64_string) → hex string → this is X-MAX-SIGNATURE
```

## Important Notes

- `nonce` must be monotonically increasing (use unix milliseconds)
- For GET requests: params go in query string AND in the payload JSON, and the actual query string should also include `nonce`
- For POST/DELETE requests: params go in JSON body AND in the payload JSON, and the actual request body should also include `nonce`
- The `path` in the payload must match the actual request path exactly
- Sorting payload keys is **not** required by the server (verified empirically: unsorted keys return HTTP 200). The official Node.js SDK does it for determinism; mirror that if you need byte-for-byte parity, otherwise skip
- Content-Type: `application/json` for POST/DELETE bodies
- If `nonce` is missing from the actual query/body, or `path`/params don't match the X-MAX-PAYLOAD content, MAX returns HTTP 401 with error code `2014` and message `Payload is not consistent with body or wrong path in payload.`

## Reference Implementation (Python)

The algorithm below is language-agnostic — translate the same steps (assemble payload → JSON+Base64 → HMAC-SHA256) into Rust, TypeScript, Go, etc. Python is shown for clarity. The `sorted()` call on line 58 mirrors the official Node.js SDK but is not required by the server.

```python
import time, json, hashlib, hmac, base64, requests

API_KEY = "your_access_key"
SECRET_KEY = "your_secret_key"
BASE_URL = "https://max-api.maicoin.com"

def send_private_request(method, path, params=None):
    nonce = int(time.time() * 1000)
    params = params or {}

    # 1. Request params/body must also carry nonce
    signed_params = {**params, "nonce": nonce}

    # 2. Build payload: path + nonce + request params
    payload = {"path": path, **signed_params}
    payload = dict(sorted(payload.items()))  # optional, SDK parity only

    # 3. JSON → Base64
    payload_json = json.dumps(payload)
    payload_b64 = base64.b64encode(payload_json.encode()).decode()

    # 4. HMAC-SHA256 sign the base64 string
    signature = hmac.new(
        SECRET_KEY.encode(), payload_b64.encode(), hashlib.sha256
    ).hexdigest()

    headers = {
        "X-MAX-ACCESSKEY": API_KEY,
        "X-MAX-PAYLOAD": payload_b64,
        "X-MAX-SIGNATURE": signature,
        "Content-Type": "application/json",
    }

    url = BASE_URL + path
    if method == "GET":
        return requests.get(url, headers=headers, params=signed_params)
    elif method == "POST":
        return requests.post(url, headers=headers, json=signed_params)
    elif method == "DELETE":
        return requests.delete(url, headers=headers, json=signed_params)

# Example: get spot accounts
resp = send_private_request("GET", "/api/v3/wallet/spot/accounts")
print(resp.json())

# Example: place a limit buy order
resp = send_private_request("POST", "/api/v3/wallet/spot/order", {
    "market": "btcusdt",
    "side": "buy",
    "volume": "0.001",
    "price": "60000",
    "ord_type": "limit",
})
print(resp.json())
```
