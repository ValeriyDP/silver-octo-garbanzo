---
name: Public API Gateway on Floci
date: 2026-12-17T20:20:00.000Z
tags:
  - technical-stuff
  - floci
  - public-api
  - api-gateway
  - local-dev
---

# Public API Gateway on Floci

**Summary**: The V2 public API routes can be reproduced locally on floci-aws, which runs both API Gateway flavours. The route table is the public API config template; each route becomes an HTTP proxy integration to the local service route. Open points: which gateway flavour and auth production uses, and how the template conditionals are rendered.

**Sources**: local floci-aws health endpoint (2026-12-17); `iac_deployments/configs/applications/inveniam_public_api.yaml.tpl`; `iac_deployments/apps/aws/inveniam_public_api.hcl`; `inveniam.io/docker-compose.override.yml`.

**Last updated**: 2026-12-17

## Floci-aws

- Image `floci/floci:latest-compat`, container `inv-floci-aws`, version 2.5.0 (community edition).
- Host port `127.0.0.1:4567`, mapped to container port `4566`. Inside the compose network: `inv-floci-aws:4566`.
- Health: `GET http://127.0.0.1:4567/_floci/health` (also answers on `/_localstack/health`).
- Both API Gateway services run: `apigateway` (REST API, v1) and `apigatewayv2` (HTTP API).

## Route table

`iac_deployments/configs/applications/inveniam_public_api.yaml.tpl` maps each public path and method to a service route:

```yaml
routes:
  - path: "/v2/api/docs/{proxy+}"
    operations:
      any:
        target: "/iam/external-api/{proxy}"
        authenticated: false
  - path: "/v2/deals/{dealId}/folder/{folderId}/upload-file"
    operations:
      post:
        target: "/dataroom/deals/{dealId}/folder/{folderId}/upload-file"
```

- `{proxy+}`, `any` and the per-route `authenticated` flag fit both API Gateway flavours.
- The file is a Terraform template: `urls` uses `%{if env == ...}` blocks. A local generator renders them or skips `urls`.
- A path missing from the file is not reachable through the public API.

## Local setup shape

1. Read the rendered route table.
2. For each route and method, create an API Gateway route on floci with an HTTP proxy integration to `http://inv-api-ngx/<target>` inside the compose network.
3. Leave routes with `authenticated: false` open; apply the chosen auth to the rest.
4. Unlisted paths then answer 403/404, as on the real gateway.

Alternative without AWS emulation: generate nginx `location` blocks from the same file in `inveniam.io/dev-tools/local-proxy/nginx.conf/core.conf`, rewriting `/v2/...` to the target and returning 403 for anything else. This reproduces routing only, not API keys or rate limits.

## Open points

- Production gateway flavour (REST or HTTP API) and auth (authorizer, API keys, usage plans). Defined in the Terraform module `git::git@github.com:inveniamcapital/iac_modules//apps/aws/inveniam_public_api`, which is not cloned locally.
- Backend reach in AWS (likely a VPC link to the load balancer) versus a direct proxy to `inv-api-ngx` locally.

## Related pages

- [V2 API Deal Setup Workflow](../INV-44374%20-%20Measurabl%20provision%20round%202/wiki/V2%20API%20Deal%20Setup%20Workflow.md)
