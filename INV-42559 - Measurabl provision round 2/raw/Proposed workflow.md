---
name: Proposed workflow
date: 2026-12-16T09:24:30.391Z
tags:
---
V2 API: Portfolio, Deal, Storage, Folder and Upload
Dec 2, 2026 · @Someone
Overview
Seven V2 API calls take an organisation from nothing to an uploaded document: authenticate, look up IDs, then create a portfolio, a deal, a storage connection and a folder, then upload. This sequence was run on UAT on 2026-11-20 for five Measurabl groups; the upload step was run on dev21 the same day.
• Base URL: the environment's V2 gateway, e.g. https://uat-api.inveniam.app/v2 on UAT. Every path below is relative to /v2.
• Credentials: a public API key (x-api-key) and its key token, created for a user in the target organisation. The key's user owns everything it creates.
• Permissions the key's user needs: create portfolios (PortfolioCreate), create deals, manage folders, sub-folders and files in the data room, and Data lab - View if you upload to a DGML docset.
• Already in the organisation: an org-level storage connection (e.g. the org's "Amazon S3" S3Custom connection). Deals attach to it; credentials are never sent through this API.
• IDs are yours to choose: portfolio, deal, folder and file creates all accept a caller-supplied UUID v4. Choosing them makes a re-run safe to check (see Gotchas).
Call sequence at a glance
The JWT goes on every call, not just the next one. dealId is also in the folder and upload paths, and "config id" is the storageProviderConfigId from Step 4.
Step 0 — Authenticate
Exchange the API key and its key token for a bearer JWT, then send the key and the JWT on every later call.
GET /v2/api-keys/auth/token
x-api-key: <API key>
Authorization: <API key token>
The key token goes in Authorization as is, with no Bearer prefix. The response is {"token": "<jwt>"}; 401 means a wrong key or token, 403 an inactive or expired key.
Every later call sends both headers:
x-api-key: <API key>
Authorization: Bearer <jwt>
Keep the key, key token and JWT out of logs, scripts and tickets. Read them from files or environment variables at run time.
Step 1 — Look up the IDs the creates need
Four IDs come from the organisation; look them up once and reuse them for every deal.
ID
Call
Where it is in the response
Org root (parent of a top-level portfolio)
GET /v2/portfolios?limit=50
the organisation's key in resourceNames (it equals the organisation id); an existing portfolio is items[].resourceId
calendarId
GET /v2/organisations/calendars
[].id of the calendar you want, e.g. calendarTitle: "No Holidays"
dealTypeId
GET /v2/deals/types
items[].id, e.g. name: "Real Estate"
orgProviderId (org storage connection)
GET /v2/deal-room-info/{existingDealId}
espConfig.storageProviders[] where isOrgConnection is true: its orgProviderId
There is no V2 call that lists the organisation's storage connections; /dataroom/org-provider/get-all-connections answers 403 through the V2 gateway. Read orgProviderId off any deal already connected to that storage, or ask an org admin for it.
Step 2 — Create the portfolio
POST /v2/portfolios
Content-Type: application/json

{
  "id": "<your UUID v4>",
  "name": "Harborview Property Group",
  "parentId": "<org root id>",
  "parentTargetId": "<org root id>"
}
• parentId and parentTargetId are the same value: the org root for a top-level portfolio, or another portfolio's resourceId to nest it.
• id is optional; when sent, it becomes the portfolio id.
• 201 returns the stored portfolio, including resourcePath. 409 means the id is already used by a portfolio, deal, folder or file. 403 means the key's user lacks PortfolioCreate.
Step 3 — Create the deal, then wait until it is readable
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
• All fields except id are required; description and image may be empty strings.
• 201 returns the stored deal. 400 covers validation, including a deal title that already exists. 409 means the id is already used.
• The deal's hierarchy is set up asynchronously. Poll GET /v2/deals/{dealId} until it answers 200 before the next step; the UAT run polled every 3 seconds, up to 20 times.
Step 4 — Connect the org's storage to the deal
POST /v2/dataroom/deals/{dealId}/storage-providers
Content-Type: application/json

{
  "orgProviderId": "<orgProviderId>",
  "prefix": "groups/<dealId>"
}
• prefix is the path inside the org's bucket or share where this deal's files go. The API stores it with a trailing slash (groups/<dealId>/).
• 201 returns {dealId, storageProviderConfigId, prefix}; 200 means it was already connected and returns the same shape. Keep storageProviderConfigId: the folder call needs it.
• Straight after the deal is created this call can fail briefly. The UAT run retried up to 5 times, 5 seconds apart, and stopped retrying on 400, 404 or 409.
• Connecting storage creates no folders. The upload needs a folder, so Step 5 is not optional.
Step 5 — Create a folder
POST /v2/dataroom/deals/{dealId}/{storageProviderConfigId}/create-folders
Content-Type: application/json

{
  "parentId": null,
  "names": ["Documents"],
  "ids": ["<your UUID v4>"]
}
• parentId: null creates a root folder; a folder id creates sub-folders under it.
• ids is optional; when sent, it needs exactly one UUID v4 per name, in the same order.
• 201 returns {folders: [...]}, each with its id, only when every folder was created. 409 means a folder of that name already exists under the parent, or an id is taken.
• To find an existing folder instead, call GET /v2/dataroom/deals/{dealId}/folders. A root folder's parent_id in that list is the storageProviderConfigId.
Step 6 — Upload a document to the folder
The upload is multipart form data, with the file's metadata in a Content-Disposition request header.
POST /v2/deals/{dealId}/folder/{folderId}/upload-file
Content-Disposition: attachment; fileName=lease.pdf; id=<your UUID v4>; docsetId=<DGML docset id>
Content-Type: multipart/form-data; boundary=<boundary>

parts: fileName = lease.pdf (text), file = <the file's bytes>
• Header format: attachment; fileName=<name> exactly: no quotes, no trailing semicolon, and the same name as the fileName form part.
• id (optional) becomes the file id. Uploading a name that already exists in the folder adds a new version of that file; an id that doesn't match that file gets 409.
• docsetId (optional) assigns the file to a DGML docset at upload and skips IO classification. It is accepted only for pdf, doc, docx, ppt, pptx, xls and xlsx; an unknown docset gets 400. Progress shows in GET /v2/datalab/dgml/events (file.assigned, then extraction.completed).
• 201 returns fileId plus the stored file (status, checksum, storageProviderType, lifeCycleStatus).
With curl:
curl -sS -X POST "$BASE/deals/$DEAL/folder/$FOLDER/upload-file" \
  -H "x-api-key: $API_KEY" -H "Authorization: Bearer $JWT" \
  -H "Content-Disposition: attachment; fileName=lease.pdf; id=$FILE_ID" \
  -F "fileName=lease.pdf" -F "file=@lease.pdf"
Verify
Read each resource back before trusting a run. The UAT run checked the first four rows this way.
Check
Call
Expect
Portfolio exists under its parent
GET /v2/portfolios?limit=50
the portfolio's id in items[] and its name in resourceNames
Deal is in the portfolio
GET /v2/deals/{dealId}
200, parentId = the portfolio id
Storage is connected
GET /v2/deal-room-info/{dealId}
one entry in espConfig.storageProviders[] with your orgProviderId, pointer = groups/<dealId>/, connectionStatus = CONNECTED
Folder exists
GET /v2/dataroom/deals/{dealId}/folders
an item named Documents
File is stored
GET /v2/dataroom/deals/{dealId}/documents
the uploaded file, or look it up by content with GET /v2/files/by-checksum?checksum=<sha256>
DGML picked it up (with docsetId)
GET /v2/datalab/dgml/files/{fileId}
the docset listed, with extractedAt set once extraction completes
Gotchas and known issues
These came up running the sequence on UAT and dev21 on 2026-11-20.
• Don't re-send a create to make a run idempotent; read first. On UAT the first duplicate portfolio or deal id correctly returned 409, but later duplicates returned 500 OptimisticConcurrencyControlError. Each duplicate also added a "creation failed" event to the existing resource's history. It came in with INV-43697 (PR #9842) and was not ticketed at the time; check before relying on 409. Safer: GET the resource by your id and skip the create when it exists.
• The deal isn't ready the moment it's created. Its hierarchy is set up asynchronously; connecting storage too early fails. Poll GET /v2/deals/{dealId} (Step 3).
• Storage connect creates no folders. Upload needs a folder id, so always run Step 5.
• orgProviderId can't be listed through V2. Read it from an existing deal's GET /v2/deal-room-info/{dealId} (Step 1).
• The web UI may not show API-created portfolios until a full reload. It loads its portfolio list once and refreshes it only on live events, which the UI user doesn't receive for the API key user's creates. The deals list shows raw portfolio ids until then.
• Upload with an existing file name = new version. Send the matching id, or a different fileName.
• On dev21 the run used the services' own routes. After the key exchange at /v2/api-keys/auth/token, it called https://<namespace>-api.dev21.inveniam.io directly: POST /iam/resources/create-deal, POST /dataroom/deals/{dealId}/{storageProviderConfigId}/create-folders and POST /dataroom/deals/{dealId}/folder/{folderId}/upload-file. Portfolio creation and storage connect were not run through the API on dev21.
• Not yet confirmed: that uploaded files land in the bucket under the deal's prefix (groups/<dealId>/). Check the bucket after the first upload.
Example script
One Python 3 script (standard library only) runs Steps 0 and 2–6 with fresh ids. It combines the scripts used on 2026-11-20 but has not been run in this exact form; try it on UAT first.
Set the Step 1 lookups and credentials as environment variables, then run python3 v2_deal_setup.py lease.pdf "Harborview Property Group". DOCSET_ID is optional.
"""Portfolio -> deal -> storage connection -> folder -> upload, through the V2 API.

Environment: V2_BASE (e.g. https://uat-api.inveniam.app/v2), V2_API_KEY, V2_API_KEY_TOKEN,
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
