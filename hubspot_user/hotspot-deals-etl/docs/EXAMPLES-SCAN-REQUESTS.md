 # Examples: Start a Scan, Poll Status, and Fetch Results

This file contains ready-to-copy examples (curl, PowerShell, Python) showing the common workflow:

1. Trigger an extraction scan (`POST /api/v1/scan`)  
2. Poll the scan status (`GET /api/v1/scan/{scan_id}`)  
3. Fetch results from the local store (`GET /api/v1/deals`) — optionally filter by `scan_id` or time window

Replace placeholders (`<TOKEN>`, `<TENANT_ID>`, `<SCAN_ID>`, `<SERVICE_HOST>`) before running.

---

## 1) Trigger a scan

Curl (Linux/macOS):

```bash
curl -sS -X POST "https://<SERVICE_HOST>/api/v1/scan" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "<TENANT_ID>",
    "start_from": "2025-01-01T00:00:00Z",
    "properties": ["dealname","amount","dealstage","close_date"],
    "full_refresh": false
  }'

# Response (202 Accepted)
# { "scan_id": "e7b7b7f0-1234-4c19-8f3a-abcdef012345", "status":"queued" }
```

PowerShell (Windows):

```powershell
$body = @{
  tenant_id = '<TENANT_ID>'
  start_from = '2025-01-01T00:00:00Z'
  properties = @('dealname','amount','dealstage','close_date')
  full_refresh = $false
} | ConvertTo-Json -Depth 4

Invoke-RestMethod -Uri "https://<SERVICE_HOST>/api/v1/scan" -Method Post -Headers @{ 'Authorization' = 'Bearer <TOKEN>' } -Body $body -ContentType 'application/json'

# Response body same as curl example
```

Python (requests):

```python
import requests

url = 'https://<SERVICE_HOST>/api/v1/scan'
headers = {'Authorization': 'Bearer <TOKEN>', 'Content-Type': 'application/json'}
payload = {
    'tenant_id': '<TENANT_ID>',
    'start_from': '2025-01-01T00:00:00Z',
    'properties': ['dealname','amount','dealstage','close_date'],
    'full_refresh': False
}
resp = requests.post(url, json=payload, headers=headers)
resp.raise_for_status()
print(resp.json())  # {"scan_id": "...", "status": "queued"}
```

---

## 2) Poll scan status

Use the returned `scan_id` to check progress. The endpoint is `GET /api/v1/scan/{scan_id}`.

Curl example:

```bash
curl -sS -X GET "https://<SERVICE_HOST>/api/v1/scan/e7b7b7f0-1234-4c19-8f3a-abcdef012345" \
  -H "Authorization: Bearer <TOKEN>"

# Example response:
# {"scan_id":"e7b7b7f0-1234-4c19-8f3a-abcdef012345","status":"running","processed":1200,"errors":3,"started_at":"2025-12-15T10:00:00Z","finished_at":null}
```

PowerShell example:

```powershell
Invoke-RestMethod -Uri "https://<SERVICE_HOST>/api/v1/scan/e7b7b7f0-1234-4c19-8f3a-abcdef012345" -Method Get -Headers @{ 'Authorization' = 'Bearer <TOKEN>' }
```

Python polling pattern (simple):

```python
import time
import requests

scan_id = 'e7b7b7f0-1234-4c19-8f3a-abcdef012345'
url = f'https://<SERVICE_HOST>/api/v1/scan/{scan_id}'
headers = {'Authorization': 'Bearer <TOKEN>'}

for _ in range(60):  # poll up to 60 times
    r = requests.get(url, headers=headers)
    r.raise_for_status()
    j = r.json()
    print(j)
    if j.get('status') in ('finished','failed','cancelled'):
        break
    time.sleep(5)
```

---

## 3) Fetch scan results

There are two common ways to fetch results after a scan:

- Query the normalized local store by `scan_id` (if supported) or time window.  
- Use the `GET /api/v1/deals` endpoint with filters.

Examples below assume the service supports `scan_id` filter on `/api/v1/deals`.

Curl (get deals for a scan):

```bash
curl -sS -X GET "https://<SERVICE_HOST>/api/v1/deals?scan_id=e7b7b7f0-1234-4c19-8f3a-abcdef012345&limit=200" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "X-Tenant-ID: <TENANT_ID>"

# Response: { "count": 200, "results": [ {...}, {...} ] }
```

PowerShell example (paged):

```powershell
$limit = 100
$offset = 0
do {
  $uri = "https://<SERVICE_HOST>/api/v1/deals?scan_id=e7b7b7f0-1234-4c19-8f3a-abcdef012345&limit=$limit&offset=$offset"
  $resp = Invoke-RestMethod -Uri $uri -Method Get -Headers @{ 'Authorization' = 'Bearer <TOKEN>'; 'X-Tenant-ID' = '<TENANT_ID>' }
  $items = $resp.results
  foreach ($i in $items) { Write-Output $i }
  $offset += $limit
} while ($resp.count -gt $offset)
```

Python example (streaming):

```python
import requests

url = 'https://<SERVICE_HOST>/api/v1/deals'
headers = {'Authorization': 'Bearer <TOKEN>', 'X-Tenant-ID': '<TENANT_ID>'}
params = {'scan_id': 'e7b7b7f0-1234-4c19-8f3a-abcdef012345', 'limit': 100, 'offset': 0}

while True:
    r = requests.get(url, headers=headers, params=params)
    r.raise_for_status()
    j = r.json()
    for item in j.get('results', []):
        # process item
        print(item['hubspot_id'], item.get('dealname'))
    if len(j.get('results', [])) < params['limit']:
        break
    params['offset'] += params['limit']
```

---

## Error handling tips (client side)

- If you receive `202 Accepted` after triggering a scan, treat the operation as asynchronous — poll or subscribe to events/logs.  
- On `429`, respect `Retry-After` and back off with jitter.  
- On `401/403` when triggering scans, verify the internal token and HubSpot credentials for the tenant — surface a clear admin error.

## Quick checklist before running examples

- Replace `<SERVICE_HOST>` with your service endpoint.  
- Replace `<TOKEN>` with a valid bearer token and ensure it has the proper scopes for the endpoint.  
- Replace `<TENANT_ID>` with the tenant UUID you are operating on.  
- For production, use HTTPS and rotate tokens regularly.
