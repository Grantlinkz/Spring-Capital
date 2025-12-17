# 📋 hotspot_deals - Integration with HubSpot CRM API v3

This document explains the HubSpot CRM REST API v3 endpoints required by the hotspot_deals service to extract deals data from HubSpot instances.

---

## 📋 Overview

The hotspot_deals service integrates with HubSpot CRM API v3 endpoints to extract deals information. Below are the required and optional endpoints:

### ✅ **Required Endpoint (Essential)**
| **API Endpoint**                    | **Purpose**                          | **Version** | **Required Permissions** | **Usage**    |
|-------------------------------------|--------------------------------------|-------------|--------------------------|--------------|
| `/crm/v3/objects/deals`             | Search and list all deals            | v3          | crm.objects.deals.read   | **Required** |

### 🔧 **Optional Endpoints (Advanced Features)**
| **API Endpoint**                    | **Purpose**                          | **Version** | **Required Permissions** | **Usage**    |
|-------------------------------------|--------------------------------------|-------------|--------------------------|--------------|
| `/crm/v3/objects/deals/{dealId}`    | Get detailed deal information        | v3          | crm.objects.deals.read   | Optional     |
| `/crm/v3/objects/deals/{dealId}/associations/contacts` | Get associated contacts      | v3          | crm.objects.deals.read   | Optional     |
| `/crm/v3/objects/deals/{dealId}/associations/companies` | Get associated companies      | v3          | crm.objects.deals.read   | Optional     |
| `/crm/v3/objects/deals/{dealId}/associations/line_items` | Get associated line items      | v3          | crm.objects.deals.read   | Optional     |

### 🎯 **Recommendation**
**Start with only the required endpoint.** The `/crm/v3/objects/deals` endpoint provides all essential deal data needed for basic deal analytics and extraction.

---

## 🔐 Authentication Requirements

### **Private App Token Authentication**
```http
Authorization: Bearer {your_private_app_token}
Content-Type: application/json
```

### **Required Permissions**
- **crm.objects.deals.read**: Read access to deals data
- **crm.objects.contacts.read**: Read access to contacts (if using associations)
- **crm.objects.companies.read**: Read access to companies (if using associations)
- **crm.objects.line_items.read**: Read access to line items (if using associations)

---

## 🌐 HubSpot CRM API v3 Endpoints

### 🎯 **PRIMARY ENDPOINT (Required for Basic Deal Extraction)**

### 1. **Search Deals** - `/crm/v3/objects/deals` ✅ **REQUIRED**

**Purpose**: Get paginated list of all deals - **THIS IS ALL YOU NEED FOR BASIC DEAL EXTRACTION**

**Method**: `GET`

**URL**: `https://api.hubapi.com/crm/v3/objects/deals`

**Query Parameters**:
```
?limit=100&after={pagination_cursor}&properties=dealname,dealstage,closedate,amount,createdate,hs_lastmodifieddate
```

**Request Example**:
```http
GET https://api.hubapi.com/crm/v3/objects/deals?limit=100&properties=dealname,dealstage,closedate,amount,createdate,hs_lastmodifieddate
Authorization: Bearer your_private_app_token
Content-Type: application/json
```

**Response Structure** (Contains ALL essential deal data):
```json
{
  "results": [
    {
      "id": "3759394992",
      "properties": {
        "dealname": "Sample Deal Name",
        "dealstage": "closedwon",
        "closedate": "2024-01-15T00:00:00.000Z",
        "amount": "50000",
        "createdate": "2024-01-01T12:30:00.000Z",
        "hs_lastmodifieddate": "2024-01-15T14:22:00.000Z"
      },
      "createdAt": "2024-01-01T12:30:00.000Z",
      "updatedAt": "2024-01-15T14:22:00.000Z",
      "archived": false
    },
    {
      "id": "3759394993",
      "properties": {
        "dealname": "Another Deal",
        "dealstage": "closedlost",
        "closedate": "2024-01-20T00:00:00.000Z",
        "amount": "75000",
        "createdate": "2024-01-05T09:15:00.000Z",
        "hs_lastmodifieddate": "2024-01-20T16:45:00.000Z"
      },
      "createdAt": "2024-01-05T09:15:00.000Z",
      "updatedAt": "2024-01-20T16:45:00.000Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "DAFRQU9TUklQVElPTkwvMzA=",
      "link": "https://api.hubapi.com/crm/v3/objects/deals?after=DAFRQU9TUklQVElPTkwvMzA=&limit=100"
    }
  }
}
```

**✅ This endpoint provides ALL the default deal fields:**
- Deal ID, Deal Name, Deal Stage
- Close Date, Amount, Create Date
- Last Modified Date
- Archived status
- Timestamps for creation and updates

**Rate Limit**: 100 requests per 10 seconds per API token

---

## 🔧 **OPTIONAL ENDPOINTS (Advanced Features Only)**

> **⚠️ Note**: These endpoints are NOT required for basic deal extraction. Only implement if you need advanced deal analytics like detailed properties, associated contacts, or company information.

### 2. **Get Deal Details** - `/crm/v3/objects/deals/{dealId}` 🔧 **OPTIONAL**

**Purpose**: Get detailed information for a specific deal

**When to use**: Only if you need additional deal metadata and all custom properties

**Method**: `GET`

**URL**: `https://api.hubapi.com/crm/v3/objects/deals/{dealId}`

**Request Example**:
```http
GET https://api.hubapi.com/crm/v3/objects/deals/3759394992?properties=dealname,dealstage,closedate,amount,dealtype,createdate,hs_lastmodifieddate,hubspotownerid,description
Authorization: Bearer your_private_app_token
Content-Type: application/json
```

**Response Structure**:
```json
{
  "id": "3759394992",
  "properties": {
    "dealname": "Sample Deal Name",
    "dealstage": "closedwon",
    "closedate": "2024-01-15T00:00:00.000Z",
    "amount": "50000",
    "dealtype": "newbusiness",
    "createdate": "2024-01-01T12:30:00.000Z",
    "hs_lastmodifieddate": "2024-01-15T14:22:00.000Z",
    "hubspotownerid": "12345",
    "description": "Deal description here"
  },
  "createdAt": "2024-01-01T12:30:00.000Z",
  "updatedAt": "2024-01-15T14:22:00.000Z",
  "archived": false
}
```

---

### 3. **Get Deal Associated Contacts** - `/crm/v3/objects/deals/{dealId}/associations/contacts` 🔧 **OPTIONAL**

**Purpose**: Get contacts associated with a deal

**When to use**: Only if you need contact analysis and deal-contact relationship tracking

**Method**: `GET`

**URL**: `https://api.hubapi.com/crm/v3/objects/deals/{dealId}/associations/contacts`

**Query Parameters**:
```
?limit=100&after={pagination_cursor}
```

**Request Example**:
```http
GET https://api.hubapi.com/crm/v3/objects/deals/3759394992/associations/contacts?limit=100
Authorization: Bearer your_private_app_token
Content-Type: application/json
```

**Response Structure**:
```json
{
  "results": [
    {
      "id": "1001",
      "type": "deals_to_contacts"
    },
    {
      "id": "1002",
      "type": "deals_to_contacts"
    }
  ],
  "paging": {
    "next": {
      "after": "DAFRQU9TUklQVElPTkwvMjA=",
      "link": "https://api.hubapi.com/crm/v3/objects/deals/3759394992/associations/contacts?after=DAFRQU9TUklQVElPTkwvMjA=&limit=100"
    }
  }
}
```

---

### 4. **Get Deal Associated Companies** - `/crm/v3/objects/deals/{dealId}/associations/companies` 🔧 **OPTIONAL**

**Purpose**: Get companies associated with a deal

**When to use**: Only if you need company-level deal analytics

**Method**: `GET`

**URL**: `https://api.hubapi.com/crm/v3/objects/deals/{dealId}/associations/companies`

**Request Example**:
```http
GET https://api.hubapi.com/crm/v3/objects/deals/3759394992/associations/companies
Authorization: Bearer your_private_app_token
Content-Type: application/json
```

**Response Structure**:
```json
{
  "results": [
    {
      "id": "5001",
      "type": "deals_to_companies"
    }
  ],
  "paging": {}
}
```

---

### 5. **Get Deal Associated Line Items** - `/crm/v3/objects/deals/{dealId}/associations/line_items` 🔧 **OPTIONAL**

**Purpose**: Get line items associated with a deal

**When to use**: Only if you need product/service breakdown and revenue analytics

**Method**: `GET`

**URL**: `https://api.hubapi.com/crm/v3/objects/deals/{dealId}/associations/line_items`

**Query Parameters**:
```
?limit=100&after={pagination_cursor}
```

**Request Example**:
```http
GET https://api.hubapi.com/crm/v3/objects/deals/3759394992/associations/line_items?limit=100
Authorization: Bearer your_private_app_token
Content-Type: application/json
```

**Response Structure**:
```json
{
  "results": [
    {
      "id": "7001",
      "type": "deals_to_line_items"
    },
    {
      "id": "7002",
      "type": "deals_to_line_items"
    }
  ],
  "paging": {
    "next": {
      "after": "DAFRQU9TUklQVElPTkwvMTU=",
      "link": "https://api.hubapi.com/crm/v3/objects/deals/3759394992/associations/line_items?after=DAFRQU9TUklQVElPTkwvMTU=&limit=100"
    }
  }
}
```

---

## 📊 Data Extraction Flow

### 🎯 **SIMPLE FLOW (Recommended - Using Only Required Endpoint)**

### **Single Endpoint Approach - `/crm/v3/objects/deals` Only**
```python
def extract_all_deals_simple():
    """Extract all deals using only the /crm/v3/objects/deals endpoint"""
    after = None
    batch_size = 100
    all_deals = []
    
    base_url = "https://api.hubapi.com"
    headers = {
        "Authorization": f"Bearer {HUBSPOT_PRIVATE_APP_TOKEN}",
        "Content-Type": "application/json"
    }
    
    while True:
        params = {
            "limit": batch_size,
            "properties": [
                "dealname",
                "dealstage", 
                "closedate",
                "amount",
                "createdate",
                "hs_lastmodifieddate"
            ]
        }
        
        if after:
            params["after"] = after
        
        response = requests.get(
            f"{base_url}/crm/v3/objects/deals",
            params=params,
            headers=headers
        )
        
        data = response.json()
        deals = data.get("results", [])
        
        if not deals:  # No more deals
            break
            
        all_deals.extend(deals)
        
        # Check if there's a next page
        paging = data.get("paging", {})
        if "next" not in paging:
            break
            
        after = paging["next"].get("after")
    
    return all_deals

# This gives you ALL essential deal data:
# - Deal ID, Deal Name, Deal Stage (closedwon, closedlost, negotiation, etc.)
# - Close Date, Amount, Create Date
# - Last Modified Date
# - Archived status
```

---

### 🔧 **ADVANCED FLOW (Optional - Multiple Endpoints)**

> **⚠️ Only use this if you need associated contacts, companies, or line items data**

### **Step 1: Batch Deal Retrieval**
```python
# Get deals in batches of 100
after = None
while True:
    response = requests.get(
        "https://api.hubapi.com/crm/v3/objects/deals",
        params={
            "limit": 100,
            "after": after,
            "properties": ["dealname", "dealstage", "closedate", "amount"]
        },
        headers=headers
    )
    deals_data = response.json()
    deals = deals_data.get("results", [])
    
    # Process deals
    for deal in deals:
        process_deal(deal)
    
    # Check for next page
    if "next" not in deals_data.get("paging", {}):
        break
    after = deals_data["paging"]["next"]["after"]
```

### **Step 2: Deal Details (Optional)**
```python
# Get detailed information for each deal
for deal in deals:
    response = requests.get(
        f"https://api.hubapi.com/crm/v3/objects/deals/{deal['id']}",
        params={"properties": ["dealname", "dealstage", "closedate", "amount", "dealtype", "hubspotownerid"]},
        headers=headers
    )
    detailed_deal = response.json()
```

### **Step 3: Associated Contacts (Optional)**
```python
# Get associated contacts for each deal
for deal in deals:
    response = requests.get(
        f"https://api.hubapi.com/crm/v3/objects/deals/{deal['id']}/associations/contacts",
        params={"limit": 100},
        headers=headers
    )
    contacts_data = response.json()
    contact_ids = [c["id"] for c in contacts_data.get("results", [])]
```

### **Step 4: Associated Companies (Optional)**
```python
# Get associated companies for each deal
for deal in deals:
    response = requests.get(
        f"https://api.hubapi.com/crm/v3/objects/deals/{deal['id']}/associations/companies",
        headers=headers
    )
    companies_data = response.json()
    company_ids = [c["id"] for c in companies_data.get("results", [])]
```

### **Step 5: Associated Line Items (Optional)**
```python
# Get associated line items for each deal
for deal in deals:
    response = requests.get(
        f"https://api.hubapi.com/crm/v3/objects/deals/{deal['id']}/associations/line_items",
        params={"limit": 100},
        headers=headers
    )
    line_items_data = response.json()
    line_item_ids = [li["id"] for li in line_items_data.get("results", [])]
```

---

## ⚡ Performance Considerations

### **Rate Limiting**
- **Default Limit**: 100 requests per 10 seconds per API token
- **Burst Limit**: 600 requests per minute (short duration)
- **Best Practice**: Implement exponential backoff on 429 (Too Many Requests) responses

### **Batch Processing**
- **Recommended Batch Size**: 100 deals per request
- **Concurrent Requests**: Max 5 parallel requests (deals are complex objects)
- **Request Interval**: 100ms between requests to stay under rate limits

### **Error Handling**
```http
# Rate limit exceeded
HTTP/429 Too Many Requests
Retry-After: 10

# Authentication failed  
HTTP/401 Unauthorized

# Insufficient permissions
HTTP/403 Forbidden

# Deal not found
HTTP/404 Not Found
```

---

## 🔒 Security Requirements

### **API Token Permissions**

#### ✅ **Required (Minimum Permissions)**
```
Required Scopes:
- crm.objects.deals.read (for basic deal information)
```

#### 🔧 **Optional (Advanced Features)**
```
Additional Scopes (only if using optional endpoints):
- crm.objects.contacts.read (for associated contacts)
- crm.objects.companies.read (for associated companies)
- crm.objects.line_items.read (for associated line items)
```

### **User Permissions**

#### ✅ **Required (Minimum)**
The API token user must have:
- **Deals View** permission (to read deals)
- **Contacts View** permission (recommended for associated contacts)

#### 🔧 **Optional (Advanced Features)**
Additional permissions (only if using optional endpoints):
- **Companies View** permission (for associated companies)
- **Line Items View** permission (for associated line items)

---

## 📈 Monitoring & Debugging

### **Request Headers for Debugging**
```http
Authorization: Bearer your_private_app_token
Content-Type: application/json
User-Agent: hotspot_deals/1.0
X-Request-ID: deals-scan-001-batch-1
```

### **Response Validation**
```python
def validate_deal_response(deal_data):
    required_fields = ["id", "properties", "createdAt", "updatedAt"]
    for field in required_fields:
        if field not in deal_data:
            raise ValueError(f"Missing required field: {field}")
    
    # Validate deal properties
    props = deal_data.get("properties", {})
    if not props.get("dealname"):
        raise ValueError("Missing required property: dealname")
```

### **API Usage Metrics**
- Track requests per 10 seconds
- Monitor response times
- Log rate limit headers (X-RateLimit-*)
- Track authentication failures
- Monitor 4xx and 5xx errors

---

## 🧪 Testing API Integration

### **Test Authentication**
```bash
curl -X GET \
  "https://api.hubapi.com/crm/v3/objects/deals?limit=1" \
  -H "Authorization: Bearer your_private_app_token" \
  -H "Content-Type: application/json"
```

### **Test Deal Search**
```bash
curl -X GET \
  "https://api.hubapi.com/crm/v3/objects/deals?limit=5&properties=dealname,dealstage,closedate,amount" \
  -H "Authorization: Bearer your_private_app_token" \
  -H "Content-Type: application/json"
```

### **Test Deal Details**
```bash
curl -X GET \
  "https://api.hubapi.com/crm/v3/objects/deals/{dealId}?properties=dealname,dealstage,closedate,amount,hubspotownerid" \
  -H "Authorization: Bearer your_private_app_token" \
  -H "Content-Type: application/json"
```

### **Test Associated Contacts**
```bash
curl -X GET \
  "https://api.hubapi.com/crm/v3/objects/deals/{dealId}/associations/contacts" \
  -H "Authorization: Bearer your_private_app_token" \
  -H "Content-Type: application/json"
```

---

## 🚨 Common Issues & Solutions

### **Issue**: 401 Unauthorized
**Solution**: Verify your private app token is correct and not expired
```bash
# Check if token is valid
curl -X GET \
  "https://api.hubapi.com/crm/v3/objects/deals?limit=1" \
  -H "Authorization: Bearer your_private_app_token"
```

### **Issue**: 403 Forbidden
**Solution**: Check your private app token has "crm.objects.deals.read" scope

### **Issue**: 429 Rate Limited
**Solution**: Implement retry with exponential backoff
```python
import time
import random

def retry_with_backoff(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return func()
        except Exception as e:
            if hasattr(e, 'status_code') and e.status_code == 429:
                wait_time = (2 ** attempt) + random.uniform(0, 1)
                print(f"Rate limited. Waiting {wait_time:.2f} seconds...")
                time.sleep(wait_time)
            else:
                raise
    raise Exception("Max retries exceeded")
```

### **Issue**: Empty Deal List
**Solution**: Check if your HubSpot account has any deals created in the deals view

### **Issue**: Need Associated Data But Want to Keep It Simple**
**Solution**: Start with `/crm/v3/objects/deals` only. Add optional association endpoints later if needed for advanced analytics

---

## 💡 **Implementation Recommendations**

### 🎯 **Phase 1: Start Simple (Recommended)**
1. Implement only `/crm/v3/objects/deals`
2. Extract basic deal data (ID, Name, Stage, Close Date, Amount)
3. This covers 90% of deal analytics needs

### 🔧 **Phase 2: Add Advanced Features (If Needed)**
1. Add `/crm/v3/objects/deals/{dealId}` for detailed deal information
2. Add `/crm/v3/objects/deals/{dealId}/associations/contacts` for contact relationships
3. Add `/crm/v3/objects/deals/{dealId}/associations/companies` for company relationships
4. Add `/crm/v3/objects/deals/{dealId}/associations/line_items` for product/service breakdown

### ⚡ **Performance Tip**
- **Simple approach**: 1 API call per 100 deals
- **Advanced approach**: 1 + N API calls (N = number of deals for details/associations)
- Start simple to minimize API usage and complexity!

---

## 📞 Support Resources

- **HubSpot CRM API v3 Documentation**: https://developers.hubspot.com/docs/api/crm/deals
- **HubSpot Rate Limiting Guide**: https://developers.hubspot.com/docs/api/usage/rate-limits
- **HubSpot Authentication Guide**: https://developers.hubspot.com/docs/api/private-apps
- **HubSpot Deals Properties Reference**: https://developers.hubspot.com/docs/api/crm/properties
- **Authentication Guide**: [AUTH_DOCS_URL]
- **[Object Type] Permissions Reference**: [PERMISSIONS_DOCS_URL]

**Service REST API**

This section documents the REST endpoints exposed by the `hotspot_deals` service for operational control, data access, and ingestion management. All operational endpoints are versioned under `/api/v1`.

- Security: All endpoints require authentication. For multi-tenant usage, include the tenant id via the `X-Tenant-ID` header or ensure it is present in your bearer token claims. Admin endpoints require an admin API key or role.

Endpoints

- `GET /health` — Service health
  - Purpose: quick service liveness check.
  - Response: 200 OK with JSON `{ "status": "ok", "uptime": "PTxxH" }`.

- `GET /metrics` — Prometheus metrics
  - Purpose: expose Prometheus metrics for scraping (if enabled).

- `GET /api/v1/deals` — List deals from the local store
  - Purpose: query normalized deals stored in the service database.
  - Query params: `limit` (int), `offset` (int), `stage` (string), `owner_id` (int), `from` (ISO datetime), `to` (ISO datetime), `archived` (boolean)
  - Tenant scoping: requires `X-Tenant-ID` header (or token-scoped tenant)
  - Response example:
    ```json
    {
      "count": 2,
      "results": [
        {"id": 1, "hubspot_id": 3759394992, "dealname": "ACME Deal", "amount": 10000.00, "dealstage": "closedwon", "retrieved_at": "2025-12-01T12:00:00Z"}
      ]
    }
    ```

- `GET /api/v1/deals/{id}` — Get a single deal
  - Purpose: fetch a single deal record by local `id` (or support `?hubspot_id=` query param for external id lookups).
  - Response: raw normalized row including `properties`, `associations`, and `raw` payload.

- `GET /api/v1/deals/{id}/associations` — Get associations for a deal
  - Purpose: return contacts, companies, and line items associated with the deal from the `associations` JSONB or via a live HubSpot call if requested.

- `POST /api/v1/deals/upsert` — Manual upsert / replay
  - Purpose: accept a HubSpot deal payload (or minimal property set) and upsert it into `deal_results`.
  - Body: JSON `{ "tenant_id": "...", "payload": { /* hubspot object */ } }`
  - Auth: admin or internal client only (used for replays or webhook delivery).

- `POST /api/v1/scan` — Trigger an extraction job (scan)
  - Purpose: start a background job that pages HubSpot and writes results to the DB.
  - Body: JSON
    ```json
    {
      "tenant_id": "...",
      "start_from": "2025-01-01T00:00:00Z", // optional
      "properties": ["dealname","amount","dealstage"], // optional
      "full_refresh": false // optional
    }
    ```
  - Response: 202 Accepted `{ "scan_id": "<uuid>", "status": "queued" }`.

- `GET /api/v1/scan/{scan_id}` — Scan status
  - Purpose: return status, progress, counts, and links to logs for a given scan job.
  - Response example:
    ```json
    {"scan_id":"...","status":"running","processed":1200,"errors":3,"started_at":"...","finished_at":null}
    ```

- `POST /api/v1/scan/{scan_id}/cancel` — Cancel a running scan
  - Purpose: cancel a queued/running extraction job.
  - Auth: admin or job-owner.

- `POST /api/v1/admin/reprocess` — Admin reprocess (bulk replay)
  - Purpose: request reprocessing of a range or set of HubSpot records (admin-only).
  - Body: `{ "tenant_id": "...", "scan_id": "...", "hubspot_ids": [123,456], "properties": [...] }`

- `GET /api/v1/openapi.json` and `GET /api/v1/docs` — OpenAPI / Swagger UI
  - Purpose: machine-readable API spec and interactive docs.

Headers and security

- `Authorization: Bearer <token>` — required for most endpoints.
- `X-Tenant-ID: <uuid>` — strongly recommended when using a multi-tenant setup. If your token carries tenant claims, this header may be optional.
- Admin endpoints require an admin-scoped token or an API key (kept out-of-band).

Examples

- Trigger a scan (PowerShell/cURL example):

```powershell
curl -X POST \
  "https://your-service.example.com/api/v1/scan" \
  -H "Authorization: Bearer <INTERNAL_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"tenant_id":"00000000-0000-0000-0000-000000000000","full_refresh":false}'
```

- List deals for a tenant (example):

```bash
curl -X GET \
  "https://your-service.example.com/api/v1/deals?limit=50&stage=closedwon" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "X-Tenant-ID: 00000000-0000-0000-0000-000000000000"
```

Notes

- Implement strict tenant scoping: API handlers must validate the `X-Tenant-ID` against the token claims and never return rows for other tenants.
- Admin endpoints should be rate-limited and audited (write scan_id, user, timestamp to an audit log).
- Long-running scan jobs should be handled by a background worker (Celery/RQ/Cloud Task) with progress stored in a `scans` table; the `scan_id` returned by `/api/v1/scan` maps to that table.

Open question: do you want a webhook endpoint to accept HubSpot change notifications (webhooks) for near-real-time updates? If yes, I will add `/webhook/hubspot` and webhook handling docs.
