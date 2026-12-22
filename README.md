# Amira Analyze API Documentation

Public API reference documentation for Amira Analyze, built with [Mintlify](https://mintlify.com).

## What's included

- **109 API endpoints**: 104 in the main API and 5 in the Reporting API
- Quick Start guide with cURL, JavaScript, and Python examples
- Error handling reference
- Interactive API playground
- Guides for the Reporting API and webhooks
- OpenAPI specifications for both APIs

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint):

```bash
npm i -g mint
```

Preview locally:

```bash
mint dev
```

View at `http://localhost:3000`.

## Deployment

Changes pushed to `main` are automatically deployed via the Mintlify GitHub app.

The app needs access to this repository. It reports each deployment as a check on the commit and skips commits that change no files.

## Structure

```
├── docs.json                  # Site configuration
├── index.mdx                  # Landing page
├── global.css                 # Custom styles
├── logo/                      # Amira Analyze logo for light and dark mode
└── api-reference/
    ├── introduction.mdx       # API overview
    ├── quickstart.mdx         # Quick start guide
    ├── errors.mdx             # Error handling
    ├── openapi.json           # OpenAPI spec of the main API
    ├── reporting-v1.openapi.json  # OpenAPI spec of the Reporting API
    ├── reporting/             # Reporting API guide and endpoints
    ├── webhooks/              # Webhook guides
    └── [endpoints]/           # One folder per resource
```

## Keeping the docs up to date

- `reporting-v1.openapi.json` is a copy of `docs/api/reporting-v1.openapi.json` in the backend repository, with the public server address, API key authentication only, and shorter titles.
- `openapi.json` is maintained here. Update it when a release adds, changes, or removes an endpoint.
- Run `mint broken-links` before you push.
