# Dataverse Previewers Docker Image

This Docker image bundles file previewers and uploaders for Dataverse.

## Contents

### File Previewers

Based on https://github.com/gdcc/dataverse-previewers - provides in-browser previews for various file types (images, PDFs, text, spreadsheets, GeoJSON, etc.)

### DVWebloader V1

The original vanilla JavaScript file uploader. Located at `/dvwebloader/dvwebloader.html`.

- **Technology**: jQuery + vanilla JavaScript
- **Source**: https://github.com/libis/dvwebloader

### DVWebloader V2

A React-based file uploader that reuses components from `dataverse-frontend`. Located at `/dvwebloader/dvwebloaderV2.html` (full page, e.g. as `:WebloaderUrl`) and `/dvwebloader/embeddedDvWebloader.html` (iframe mode; sends `dvwebloader-resize` messages with its height to the parent).

- **Technology**: React 18, TypeScript, Vite
- **Source**: the `dv-uploader` reusable component of https://github.com/IQSS/dataverse-frontend (`src/standalone-uploader/`)
- **Bundle**: `dist/reusable-components/` holds `dv-uploader.js`, its `chunks/` and the `shared` translations (~1.6MB, CSS included in the JS)
- **Authentication**: the `key` URL parameter is passed to the bundle as `apiKey` and sent as `X-Dataverse-Key`
- **S3 tagging**: no client setting; single-part uploads send `x-amz-tagging` only when Dataverse signed the upload URL for it (i.e. unless the store has `disable-tagging=true`)

## DVWebloader URL Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `siteUrl` | Yes | - | The Dataverse installation URL |
| `datasetPid` | Yes | - | The dataset's persistent identifier |
| `key` | Yes | - | User's API token for authentication |
| `dvLocale` | No | `en` | Language locale (e.g., `en`, `de`, `fr`) |

V2 ignores any other parameters (the old `useS3Tagging`, `maxRetries`, `uploadTimeoutMs` and `disableMD5Checksum` options no longer exist). If `siteUrl` is missing, V2 uses the origin it is served from.

## Usage Examples

```
# DVWebloader V1
https://previewers.example.com/dvwebloader/dvwebloader.html?siteUrl=https://dataverse.example.edu&datasetPid=doi:10.5072/FK2/XXXXX&key=your-api-key

# DVWebloader V2
https://previewers.example.com/dvwebloader/dvwebloaderV2.html?siteUrl=https://dataverse.example.edu&datasetPid=doi:10.5072/FK2/XXXXX&key=your-api-key&dvLocale=en
```

## Building

The image is built via the Makefile in the parent directory:

```bash
make build-previewers
```

This will:
1. Clone/update the dataverse-previewers repository
2. Clone/update the dvwebloader repository
3. Clone/update and build the CDI Viewer
4. Build the Docker image

The DVWebloader V2 bundle is committed in `dvwebloader-v2/dist` and is not built by the Makefile. To refresh it, run `npm run build-reusable-components` in `dataverse-frontend` and copy `dv-uploader.js`, `chunks/*.js` and `locales/{en,es}/shared.json` from `dist-reusable-components/reusable-components/` into `dvwebloader-v2/dist/reusable-components/`, replacing the old chunks.
