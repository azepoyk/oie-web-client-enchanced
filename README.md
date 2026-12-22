# oie-web-client-enchanced

Personal fork of [gibson9583/oie-web-client](https://github.com/gibson9583/oie-web-client) integrating 4 UX and URL deep-linking improvements, designed to work smoothly with monitoring plugins such as **Flow UI**.

See [web-administrator/PLUGINS.md](web-administrator/PLUGINS.md) for the complete URL parameter reference for plugin authors, and [doc/README.md](doc/README.md) for the screenshot index.

---

## Integrated Additions

### 1. Editor URL parameters (`feat/editor-url-params`)

Open a specific channel-editor tab, destination, script, or filter/transformer step directly from a link or plugin:

- `/channels/:id/edit?tab=summary|source|destinations|scripts|<pluginId>&metaDataId=<id>&script=<key>`
- `/channels/:id/{filter|transformer|response}/:metaDataId?step=<indexPath>` (**0-based** index or iterator path, e.g. `1.1`)

Unknown or out-of-bounds values fall back safely to the first item or the `Summary` tab.

![Channel editor opened via URL parameters](doc/images/editor-url-params.png)

---

### 2. Messages view URL parameters (`feat/messages-url-params`)

Share links or navigate directly to **Messages** with search criteria pre-filled and executed on load (`/messages/:channelId?...`):

- **Search toolbar**: `metaDataId`, `status` (case-insensitive, comma-separated or repeated), `startDate`, `endDate`, `textSearch`, `textSearchRegex`, `messageId`.
- ***Advanced* filters**: `minMessageId`, `maxMessageId`, `minOriginalId`, `maxOriginalId`, `minImportId`, `maxImportId`, `serverId`, `excludedMetaDataId`, `minSendAttempts`, `maxSendAttempts`, `attachment`, `error`.

Example: `/messages/c-started?status=ERROR&textSearch=^MSH&textSearchRegex=true&metaDataId=2`

![Messages view pre-filled via URL parameters](doc/images/messages-url-params.png)

---

### 3. Show All Connectors on filtered messages (`feat/messages-sibling-connectors`)

When a search is filtered by `Status` or `Connector` (e.g. `status=ERROR`), the OIE API only returns matching connectors, hiding `Source` and sibling destinations.

A **Show All Connectors** action is available on demand (zero extra requests when loading search results) from:
- the icon beside the message ID,
- the row right-click context menu,
- the **Message Tasks** rail.

Clicking it hydrates the full message in place, expands all sibling connectors, and preserves PHI auditing.

**Before** (`Source` and 3 sibling destinations hidden — icon and rail button highlighted):

![Filtered message before loading sibling connectors](doc/images/messages-sibling-connectors-before.png)

**After** clicking **Show All Connectors** (`Source` + 3 sibling destinations loaded in place):

![Filtered message after loading all sibling connectors](doc/images/messages-sibling-connectors-after.png)

---

### 4. Mappings top-alignment and quick filters (`feat/mappings-table-filters`)

In the message detail **Mappings** tab:
- `Scope`, `Variable`, and `Value` cells are top-aligned (`vertical-align: top`) so multiline values (such as `headers`) stay readable,
- a quick filter bar filters by **scope** (`All`, `Source`, `Connector`, `Channel`, `Response`) and by **text** (variable or value, case-insensitive), displaying a `X / Y` count.

![Mappings tab with quick filters and top-aligned cells highlighted](doc/images/mappings-table-filters.png)

---

## GitHub Builds (WAR & Node.js)

The [build-war.yml](.github/workflows/build-war.yml) workflow builds, checks, and packages artifacts without relying on Docker Hub:

- **Automatic artifact**: on every push to `main` or manual run (*Actions → Build WAR (Fork) → Run workflow*), download the `oie-webadmin-build` artifact containing:
  - `oie-webadmin.war` (embedded OIE deployment)
  - `oie-webadmin-node.tar.gz` (standalone Node.js deployment)
  - `release-receipt.json` and SHA-256 checksums
- **GitHub Release**: push a `vX.Y.Z` tag matching the version in `package.json` to automatically publish these files to a Release.

## Local Development

Requirements: Node.js `22.23.4+` (and JDK `17+` for `build:war` only).

```bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build:war
```
