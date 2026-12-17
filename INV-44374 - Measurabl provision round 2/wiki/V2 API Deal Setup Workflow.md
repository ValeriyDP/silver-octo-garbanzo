---
name: V2 API Deal Setup Workflow
date: 2026-12-17T12:00:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
  - how-to
  - v2-api
---

# V2 API Deal Setup Workflow

**Summary**: Seven V2 API calls take an organisation from nothing to an uploaded document: authenticate, look up IDs, create a portfolio, a deal, a storage connection and a folder, then upload. The sequence was run on a non-live environment on 2026-11-20 for five Measurabl groups. The upload step was run on a second non-live environment the same day. This is the guide for the next iterations.

**Sources**: `raw/Proposed workflow.md` (V2 API: Portfolio, Deal, Storage, Folder and Upload, 2026-12-02). Not re-verified against the code in `inveniam.io`. Public route to service route mapping: `iac_deployments/configs/applications/inveniam_public_api.yaml.tpl` (`routes[].path` → `operations.<method>.target`). Ingress hosts: `helm_env_configs/apps/inveniam/values/*.yaml.gotmpl`. Deal create event chain: `apps/iam-service/src/core/resources/domain/commands/create-deal-resource.command.ts`, `apps/deals-service/src/core/deals/application/sagas/deals.sagas.ts`, `apps/deals-service/src/core/deals/domain/models/deal.model.ts`.

**Last updated**: 2026-12-17

---

## Before you start

| Item | Value |
| --- | --- |
| Base URL | The environment's V2 gateway, `https://<environment api host>/v2`. Every path below is relative to `/v2`. |
| Credentials | A public API key (`x-api-key`) and its key token, created for a user in the target organisation. That user owns everything the key creates. |
| Permissions of the key's user | Create portfolios (`PortfolioCreate`); create deals; manage folders, sub-folders and files in the data room; `Data lab - View` if you upload to a DGML docset. |
| Already in the organisation | An org-level storage connection, e.g. the org's "Amazon S3" `S3Custom` connection. Deals attach to it. Storage credentials are never sent through this API. |
| IDs | Portfolio, deal, folder and file creates accept a caller-supplied UUID v4. Choosing them lets a re-run read a resource back by its id before it creates it again. |

Keep the API key, the key token and the JWT out of logs, scripts and tickets. Read them from files or environment variables at run time.

## Public routes and service routes

The V2 API is a route table in front of the ordinary service controllers. A request travels:

```text
CloudFront (custom domains) → AWS API Gateway (*.app host) → load balancer → nginx ingress → service pod
```

- The API Gateway adds security, rate limiting and load balancing. It holds no business logic. Each public `/v2/...` path is mapped to one service route (`target`) in `iac_deployments/configs/applications/inveniam_public_api.yaml.tpl`. A path that is not in that file is not reachable through the V2 API.
- The gateway forwards to the ingress host `private-<env>-api.<public api zone>`. Every service's ingress accepts its own prefix on that host, for example `/new-deals*` for deals-service (`helm_env_configs/apps/inveniam/values/deals.yaml.gotmpl`).
- The service serves the target route unchanged. Its prefix is the Nest global prefix (`URL_PREFIX`). The prefix values are in `helm_env_configs/apps/inveniam/configs/defaults.yaml`.

| Target prefix | Service |
| --- | --- |
| `/iam` | `apps/iam-service` |
| `/new-deals` | `apps/deals-service` |
| `/dataroom` | `apps/data-room-service` |
| `/organisations` | `apps/organisations-service` |
| `/workflows-v2` | `apps/workflows-service` |
| `/hub` | `apps/hub-service` (IO Hub Service) |
| `/aisvc` | `apps/ai-service` |
| `/dataio` | `apps/dataio-service` |

Local development needs no gateway. Call the service route on the local service with the same JWT. The public path matters only for what an end customer can reach. A public path and its service route can differ in more than the prefix: `POST /v2/deals` is served by `apps/iam-service`, not deals-service.

The public API documentation (`/v2/api/docs`) is a separate source: `apps/iam-service/src/v2-api-docs/`, one file per operation under `paths/`. A new public operation needs the controller, a gateway route and a docs file.

## Call sequence

| Step | Call (public) | Service route | Needs | Gives |
| --- | --- | --- | --- | --- |
| 0 | `GET /api-keys/auth/token` | `GET /iam/api-keys/auth/token` | API key, key token | JWT |
| 1 | Lookups (the four calls in Step 1) | Listed in Step 1 | JWT | org root id, `calendarId`, `dealTypeId`, `orgProviderId` |
| 2 | `POST /portfolios` | `POST /iam/resources/create-folder` | org root id | portfolio id |
| 3 | `POST /deals`, then poll `GET /deals/{dealId}` | `POST /iam/resources/create-deal`, then `GET /new-deals/{dealId}` | portfolio id, `calendarId`, `dealTypeId` | deal id |
| 4 | `POST /dataroom/deals/{dealId}/storage-providers` | `POST /dataroom/deals/{dealId}/storage-providers` | deal id, `orgProviderId` | `storageProviderConfigId` |
| 5 | `POST /dataroom/deals/{dealId}/{storageProviderConfigId}/create-folders` | `POST /dataroom/deals/{dealId}/{storageProviderConfigId}/create-folders` | deal id, `storageProviderConfigId` | folder id |
| 6 | `POST /deals/{dealId}/folder/{folderId}/upload-file` | `POST /dataroom/deals/{dealId}/folder/{folderId}/upload-file` | deal id, folder id, file | file id |

The JWT goes on every call after Step 0, not only on the next one.

```plantuml
@startuml
title V2 API deal setup

actor "Script\n(API key user)" as S
participant "V2 gateway" as V2

S --> V2 : 0. GET /api-keys/auth/token
V2 --> S : JWT

S --> V2 : 1. Lookups: portfolios, calendars,\ndeal types, deal-room-info
V2 --> S : org root, calendarId, dealTypeId, orgProviderId

S --> V2 : 2. POST /portfolios
V2 --> S : 201 portfolio

S --> V2 : 3. POST /deals
V2 --> S : 201 deal
loop until 200 (every 3 s, up to 20 times)
  S --> V2 : GET /deals/{dealId}
end

S --> V2 : 4. POST /dataroom/deals/{dealId}/storage-providers
V2 --> S : 201 storageProviderConfigId

S --> V2 : 5. POST .../{storageProviderConfigId}/create-folders
V2 --> S : 201 folders[]

S --> V2 : 6. POST /deals/{dealId}/folder/{folderId}/upload-file
V2 --> S : 201 fileId

@enduml
```

## Step 0 — Authenticate

Exchange the API key and its key token for a bearer JWT.

```http
GET /v2/api-keys/auth/token
x-api-key: <API key>
Authorization: <API key token>
```

- The key token goes in `Authorization` as is, with no `Bearer` prefix.
- Response: `{"token": "<jwt>"}`.
- `401`: wrong key or token. `403`: inactive or expired key.

Every later call sends both headers:

```http
x-api-key: <API key>
Authorization: Bearer <jwt>
```

## Step 1 — Look up the IDs the creates need

Four IDs come from the organisation. Look them up once and reuse them for every deal.

| ID | Call (public) | Service route | Where it is in the response |
| --- | --- | --- | --- |
| Org root (parent of a top-level portfolio) | `GET /v2/portfolios?limit=50` | `GET /iam/bff/v2/portfolios` | The organisation's key in `resourceNames` (it equals the organisation id). An existing portfolio is `items[].resourceId`. |
| `calendarId` | `GET /v2/organisations/calendars` | `GET /organisations/calendars` | `[].id` of the calendar you want, e.g. `calendarTitle: "No Holidays"` |
| `dealTypeId` | `GET /v2/deals/types` | `GET /new-deals/deal-types` | `items[].id`, e.g. `name: "Real Estate"` |
| `orgProviderId` (org storage connection) | `GET /v2/deal-room-info/{existingDealId}` | `GET /dataroom/by-deal/{dealId}` | `espConfig.storageProviders[]` where `isOrgConnection` is `true`: its `orgProviderId` |

No V2 call lists the organisation's storage connections. The gateway has no route for `/dataroom/org-provider/get-all-connections`, and the call answers `403` through it. Read `orgProviderId` off any deal already connected to that storage, or ask an org admin. Locally the service route can be called directly.

## Step 2 — Create the portfolio

```http
POST /v2/portfolios
Content-Type: application/json

{
  "id": "<your UUID v4>",
  "name": "Harborview Property Group",
  "parentId": "<org root id>",
  "parentTargetId": "<org root id>"
}
```

- `parentId` and `parentTargetId` are the same value: the org root for a top-level portfolio, or another portfolio's `resourceId` to nest it.
- `id` is optional. When sent, it becomes the portfolio id.

| Status | Meaning |
| --- | --- |
| `201` | Stored portfolio, including `resourcePath` |
| `403` | The key's user lacks `PortfolioCreate` |
| `409` | The id is already used by a portfolio, deal, folder or file |

## Step 3 — Create the deal, then wait until it is readable

```http
POST /v2/deals
Content-Type: application/json

{
  "id": "<your UUID v4>",
  "title": "Harborview Property Group",
  "description": "",
  "image": "",
  "dealTypeId": "<dealTypeId>",
  "calendarId": "<calendarId>",
  "parentId": "<portfolio id>",
  "parentTargetId": "<portfolio id>",
  "weekdays": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]
}
```

- Every field except `id` is required. `description` and `image` may be empty strings.
- The deal's hierarchy is set up asynchronously. Poll `GET /v2/deals/{dealId}` until it answers `200` before Step 4. The recorded run polled every 3 seconds, up to 20 times.

| Status | Meaning |
| --- | --- |
| `201` | Stored deal |
| `400` | Validation, including a deal title that already exists |
| `409` | The id is already used |

## Step 4 — Connect the org's storage to the deal

```http
POST /v2/dataroom/deals/{dealId}/storage-providers
Content-Type: application/json

{
  "orgProviderId": "<orgProviderId>",
  "prefix": "groups/<dealId>"
}
```

- `prefix` is the path inside the org's bucket or share where this deal's files go. The API stores it with a trailing slash (`groups/<dealId>/`).
- Keep `storageProviderConfigId` from the response. Step 5 needs it.
- Right after the deal is created this call can fail briefly. The recorded run retried up to 5 times, 5 seconds apart, and stopped retrying on `400`, `404` or `409`.
- Connecting storage creates no folders. Step 5 is not optional.

| Status | Meaning |
| --- | --- |
| `201` | `{dealId, storageProviderConfigId, prefix}` |
| `200` | Already connected. Same shape. |

## Step 5 — Create a folder

```http
POST /v2/dataroom/deals/{dealId}/{storageProviderConfigId}/create-folders
Content-Type: application/json

{
  "parentId": null,
  "names": ["Documents"],
  "ids": ["<your UUID v4>"]
}
```

- `parentId: null` creates a root folder. A folder id creates sub-folders under it.
- `ids` is optional. When sent, it needs exactly one UUID v4 per name, in the same order.
- To find an existing folder instead, call `GET /v2/dataroom/deals/{dealId}/folders`. A root folder's `parent_id` in that list is the `storageProviderConfigId`.

| Status | Meaning |
| --- | --- |
| `201` | `{folders: [...]}`, each with its id. Returned only when every folder was created. |
| `409` | A folder of that name already exists under the parent, or an id is taken |

## Step 6 — Upload a document to the folder

The upload is multipart form data. The file's metadata goes in a `Content-Disposition` request header.

```http
POST /v2/deals/{dealId}/folder/{folderId}/upload-file
Content-Disposition: attachment; fileName=lease.pdf; id=<your UUID v4>; docsetId=<DGML docset id>
Content-Type: multipart/form-data; boundary=<boundary>

parts: fileName = lease.pdf (text), file = <the file's bytes>
```

- Header format is exactly `attachment; fileName=<name>`: no quotes, no trailing semicolon, and the same name as the `fileName` form part.
- `id` (optional) becomes the file id. Uploading a name that already exists in the folder adds a new version of that file. An `id` that does not match that file gets `409`.
- `docsetId` (optional) assigns the file to a DGML docset at upload and skips IO classification. Accepted only for pdf, doc, docx, ppt, pptx, xls and xlsx. An unknown docset gets `400`. Progress shows in `GET /v2/datalab/dgml/events` (`file.assigned`, then `extraction.completed`).
- `201` returns `fileId` plus the stored file (`status`, `checksum`, `storageProviderType`, `lifeCycleStatus`).

With curl:

```bash
curl -sS -X POST "$BASE/deals/$DEAL/folder/$FOLDER/upload-file" \
  -H "x-api-key: $API_KEY" -H "Authorization: Bearer $JWT" \
  -H "Content-Disposition: attachment; fileName=lease.pdf; id=$FILE_ID" \
  -F "fileName=lease.pdf" -F "file=@lease.pdf"
```

## Verify

Read each resource back before trusting a run. The recorded run checked the first four rows this way.

| Check | Call (public) | Service route | Expect |
| --- | --- | --- | --- |
| Portfolio exists under its parent | `GET /v2/portfolios?limit=50` | `GET /iam/bff/v2/portfolios` | The portfolio's id in `items[]` and its name in `resourceNames` |
| Deal is in the portfolio | `GET /v2/deals/{dealId}` | `GET /new-deals/{dealId}` | `200`, `parentId` = the portfolio id |
| Storage is connected | `GET /v2/deal-room-info/{dealId}` | `GET /dataroom/by-deal/{dealId}` | One entry in `espConfig.storageProviders[]` with your `orgProviderId`, `pointer` = `groups/<dealId>/`, `connectionStatus` = `CONNECTED` |
| Folder exists | `GET /v2/dataroom/deals/{dealId}/folders` | `GET /dataroom/deals/{dealId}/folders` | An item named `Documents` |
| File is stored | `GET /v2/dataroom/deals/{dealId}/documents` | `GET /dataroom/deals/{dealId}/documents` | The uploaded file |
| File is stored (by content) | `GET /v2/files/by-checksum?checksum=<sha256>` | `GET /dataroom/files/by-checksum` | The uploaded file |
| DGML picked it up (with `docsetId`) | `GET /v2/datalab/dgml/files/{fileId}` | `GET /aisvc/dgml/files/{file_id}` | The docset listed, with `extractedAt` set once extraction completes |

## Gotchas and known issues

From the non-live runs on 2026-11-20.

| Issue | What to do |
| --- | --- |
| Re-sending a create is not idempotent. The first duplicate portfolio or deal id returned `409`; later duplicates returned `500 OptimisticConcurrencyControlError`, and each duplicate added a "creation failed" event to the existing resource's history. Not ticketed. | Read first: `GET` the resource by your id and skip the create when it exists. Do not rely on `409`. |
| The deal is not ready the moment it is created. Its hierarchy is set up asynchronously. | Poll `GET /v2/deals/{dealId}` (Step 3) before connecting storage. |
| Storage connect creates no folders. | Always run Step 5. |
| `orgProviderId` cannot be listed through V2. | Read it from an existing deal's `GET /v2/deal-room-info/{dealId}` (Step 1). |
| The web UI may not show API-created portfolios until a full reload. It loads the portfolio list once and refreshes only on live events, which the UI user does not receive for the API key user's creates. The deals list shows raw portfolio ids until then. | Reload the page. |
| Uploading an existing file name creates a new version. | Send the matching `id`, or a different `fileName`. |
| On the second non-live environment the run used the services' own routes after the key exchange, calling the namespace API host directly: `POST /iam/resources/create-deal`, `POST /dataroom/deals/{dealId}/{storageProviderConfigId}/create-folders`, `POST /dataroom/deals/{dealId}/folder/{folderId}/upload-file`. Portfolio creation and storage connect were not run through the API there. | Treat that run as covering Steps 3, 5 and 6 only. |
| **Not confirmed**: that uploaded files land in the bucket under the deal's prefix (`groups/<dealId>/`). | Check the bucket after the first upload. |

## Where this meets the ledger path

This workflow stops at upload. It does not touch THE HUB.

The deal create in Step 3 leads to `DealCreatedEvent` (verified from the code, not yet from a run). `apps/iam-service` stores the deal resource and emits `DealResourceCreatedEvent`. Deals-service turns it into `CreateFromHierarchyDealCommand`, which stores the deal and emits `DealCreatedEvent`. With the round 2 deals-service change, that event registers the deal's NVNM L1 symbol. NVNM needs no token deploy. The organisation needs active NVNM L1 HubKeys, and NVNM L1 writes must be enabled on IO Hub Service (`ENABLE_NVNM_NEXT`), which is off on live. The document sync onto NVNM is still the manual Sync click on the file: `POST /dataroom/taxonomy/create-request/{fileId}`, which creates the taxonomy and emits `HubDocumentSyncingRequestedEvent`.

Neither ledger control is in the V2 API. The gateway has no route for the Sync call, and none for the per-ledger automation status (`GET /new-deals/integration-settings/organisations`, which returns `autoDealConnectionsPaused` and `connectionStatus` for each organisation ledger). A V2 API client cannot start the NVNM sync or read whether automatic deal connections are paused. The closest public read is `GET /v2/hub/integration-keys` (`GET /hub/integration-keys`), which lists the organisation's HubKeys, not the automation state.

## Example script

One Python 3 script (standard library only) runs Steps 0 and 2–6 with fresh ids. It combines the scripts used on 2026-11-20 but **has not been run in this exact form**. Try it on a non-live environment first.

Set the Step 1 lookups and the credentials as environment variables, then run:

```bash
python3 v2_deal_setup.py lease.pdf "Harborview Property Group"
```

| Variable | Required | Value |
| --- | --- | --- |
| `V2_BASE` | yes | `https://<environment api host>/v2` |
| `V2_API_KEY` | yes | API key |
| `V2_API_KEY_TOKEN` | yes | API key token |
| `ORG_ROOT_ID` | yes | Step 1 |
| `CALENDAR_ID` | yes | Step 1 |
| `DEAL_TYPE_ID` | yes | Step 1 |
| `ORG_PROVIDER_ID` | yes | Step 1 |
| `DOCSET_ID` | no | DGML docset id |

```python
"""Portfolio -> deal -> storage connection -> folder -> upload, through the V2 API.

Environment: V2_BASE (https://<environment api host>/v2), V2_API_KEY, V2_API_KEY_TOKEN,
ORG_ROOT_ID, CALENDAR_ID, DEAL_TYPE_ID, ORG_PROVIDER_ID, and optionally DOCSET_ID.
Usage: python3 v2_deal_setup.py <file> [name]
"""
import json, os, sys, time, uuid, urllib.error, urllib.request
from pathlib import Path

BASE = os.environ["V2_BASE"].rstrip("/")
WEEKDAYS = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]


def call(method, path, headers, body=None, data=None, content_type=None):
    if body is not None:
        data, content_type = json.dumps(body).encode(), "application/json"
    req = urllib.request.Request(BASE + path, data=data, method=method, headers=dict(headers))
    if content_type:
        req.add_header("Content-Type", content_type)
    try:
        with urllib.request.urlopen(req, timeout=120) as resp:
            status, text = resp.status, resp.read().decode()
    except urllib.error.HTTPError as exc:
        status, text = exc.code, exc.read().decode()
    try:
        return status, json.loads(text) if text else None
    except ValueError:
        return status, text


def need(step, status, ok, result):
    if status not in ok:
        sys.exit(f"{step} failed: {status} {str(result)[:300]}")


def session():
    key = os.environ["V2_API_KEY"]
    status, r = call("GET", "/api-keys/auth/token",
                     {"x-api-key": key, "Authorization": os.environ["V2_API_KEY_TOKEN"]})
    need("token exchange", status, {200}, r)
    return {"x-api-key": key, "Authorization": f"Bearer {r['token']}"}


def upload(h, deal, folder, path, file_id, docset):
    disposition = f"attachment; fileName={path.name}; id={file_id}"
    if docset:
        disposition += f"; docsetId={docset}"
    b = uuid.uuid4().hex
    data = b"".join([
        f'--{b}\r\nContent-Disposition: form-data; name="fileName"\r\n\r\n{path.name}\r\n'.encode(),
        f'--{b}\r\nContent-Disposition: form-data; name="file"; filename="{path.name}"\r\n'
        f'Content-Type: application/octet-stream\r\n\r\n'.encode(),
        path.read_bytes(),
        f"\r\n--{b}--\r\n".encode(),
    ])
    return call("POST", f"/deals/{deal}/folder/{folder}/upload-file",
                {**h, "Content-Disposition": disposition},
                data=data, content_type=f"multipart/form-data; boundary={b}")


def main():
    path = Path(sys.argv[1])
    name = sys.argv[2] if len(sys.argv) > 2 else path.stem
    org = os.environ["ORG_ROOT_ID"]
    portfolio, deal, folder, file_id = (str(uuid.uuid4()) for _ in range(4))
    h = session()

    status, r = call("POST", "/portfolios", h,
                     {"id": portfolio, "name": name, "parentId": org, "parentTargetId": org})
    need("portfolio", status, {201}, r)

    status, r = call("POST", "/deals", h, {
        "id": deal, "title": name, "description": "", "image": "",
        "dealTypeId": os.environ["DEAL_TYPE_ID"], "calendarId": os.environ["CALENDAR_ID"],
        "parentId": portfolio, "parentTargetId": portfolio, "weekdays": WEEKDAYS})
    need("deal", status, {201}, r)
    for _ in range(20):  # the deal's hierarchy is set up asynchronously
        if call("GET", f"/deals/{deal}", h)[0] == 200:
            break
        time.sleep(3)
    else:
        sys.exit("deal not readable after 60 s")

    for _ in range(5):
        status, r = call("POST", f"/dataroom/deals/{deal}/storage-providers", h,
                         {"orgProviderId": os.environ["ORG_PROVIDER_ID"], "prefix": f"groups/{deal}"})
        if status in (200, 201, 400, 404, 409):
            break
        time.sleep(5)
    need("storage", status, {200, 201}, r)
    config = r["storageProviderConfigId"]

    status, r = call("POST", f"/dataroom/deals/{deal}/{config}/create-folders", h,
                     {"parentId": None, "names": ["Documents"], "ids": [folder]})
    need("folder", status, {200, 201}, r)

    status, r = upload(h, deal, folder, path, file_id, os.environ.get("DOCSET_ID"))
    need("upload", status, {201}, r)

    print(json.dumps({"portfolioId": portfolio, "dealId": deal, "storageProviderConfigId": config,
                      "folderId": folder, "fileId": r["fileId"]}, indent=2))


if __name__ == "__main__":
    main()
```

## Related pages

- [Deal Ledger Automation](Deal%20Ledger%20Automation.md)
- [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md)
- [Open Questions](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Open%20Questions.md)
- [ADR-0002 Register NVNM L1 On Deal Creation](ADR-0002%20Register%20NVNM%20L1%20On%20Deal%20Creation.md)
- [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md)
