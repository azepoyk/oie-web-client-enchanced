# Fork Additions Documentation

This folder contains focused screenshots and short notes for the 4 features integrated into this fork of [gibson9583/oie-web-client](https://github.com/gibson9583/oie-web-client).

## Index

| Feature | Upstream PR | Screenshots |
|---|---|---|
| Editor URL parameters (`feat/editor-url-params`) | `#164` | *(no visual change — see [PLUGINS.md](../web-administrator/PLUGINS.md))* |
| Messages view URL parameters (`feat/messages-url-params`) | — | *(no visual change — see [PLUGINS.md](../web-administrator/PLUGINS.md))* |
| Sibling connectors on filtered messages (`feat/messages-sibling-connectors`, `WA-15`) | `#168` | [messages-sibling-connectors-before.png](images/messages-sibling-connectors-before.png), [messages-sibling-connectors-after.png](images/messages-sibling-connectors-after.png) |
| Mappings top-alignment & quick filters (`feat/mappings-table-filters`) | `#171` | [mappings-table-filters.png](images/mappings-table-filters.png) |

## Quick Notes

- **Deep-linking from Flow UI / plugins**: counters (`Sent`, `Filtered`, `Queued`, `Errored`) can link to `/messages/:channelId?metaDataId=<n>&status=<STATUS>` with the connector and status pre-selected; `Received` counters omit `status`.
- **On-demand loading (`Show All Connectors`)**: since `GET /api/channels/{channelId}/messages` only returns connectors matching the active filter, sibling connectors are loaded per message on demand (zero extra requests on search load) by reusing `GET /api/channels/{channelId}/messages/{messageId}` or the already-loaded detail payload.
- **Mappings tab**: `Scope`, `Variable`, and `Value` cells use `vertical-align: top` so multiline rows stay readable, and the text + scope filters run instantaneously client-side.
