# @ai-native-solutions/vercel-sdk

Sovereign wrapper for **Vercel** · Serverless

**100 endpoints** wrapped from OpenAPI spec.

## Install
```bash
npm install @ai-native-solutions/vercel-sdk
```

## Use
```js
import Vercel from '@ai-native-solutions/vercel-sdk';
const client = new Vercel({ apiKey: process.env.VERCEL_KEY });
```

## Endpoints (100)
- `GET /v1/access-groups/{idOrName}` · Reads an access group
- `POST /v1/access-groups/{idOrName}` · Update an access group
- `DELETE /v1/access-groups/{idOrName}` · Deletes an access group
- `GET /v1/access-groups/{idOrName}/members` · List members of an access group
- `GET /v1/access-groups` · List access groups for a team, project or member
- `POST /v1/access-groups` · Creates an access group
- `GET /v1/access-groups/{idOrName}/projects` · List projects of an access group
- `POST /v1/access-groups/{accessGroupIdOrName}/projects` · Create an access group project
- `GET /v1/access-groups/{accessGroupIdOrName}/projects/{projectId}` · Reads an access group project
- `PATCH /v1/access-groups/{accessGroupIdOrName}/projects/{projectId}` · Update an access group project
- `DELETE /v1/access-groups/{accessGroupIdOrName}/projects/{projectId}` · Delete an access group project
- `POST /v8/artifacts/events` · Record an artifacts cache usage event
- `GET /v8/artifacts/status` · Get status of Remote Caching for this principal
- `GET /v8/artifacts/{hash}` · Download a cache artifact
- `PUT /v8/artifacts/{hash}` · Upload a cache artifact
- `POST /v8/artifacts` · Query information about an artifact
- `DELETE /v8/artifacts` · Delete all cache artifacts
- `GET /v1/billing/charges` · List FOCUS billing charges
- `GET /v1/billing/contract-commitments` · List FOCUS contract commitments
- `POST /v1/billing/buy` · Purchase credits
_...and 80 more_

## License
MIT · Copyright 2026 AI-Native Solutions

## Upstream
- Docs: https://vercel.com/docs/rest-api
- Homepage: https://vercel.com
