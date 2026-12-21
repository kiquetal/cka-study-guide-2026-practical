# scripts

## `export-drawio.sh` — draw.io → PNG with Docker

```bash
scripts/export-drawio.sh domains/05-troubleshooting/diagrams/05-static-pods-debug.drawio
scripts/export-drawio.sh domains/*/diagrams/*.drawio      # re-export all
```

Writes `<name>.png` next to each `<name>.drawio` (first page). Needs Docker and the
`rlespinasse/drawio-export:v4.5.0` image (`docker pull` it once). Override with
`DRAWIO_EXPORT_IMAGE=...` or `DRAWIO_BORDER=...`.

### Diagram workflow (how the troubleshooting diagrams are made)

1. **Build** with the draw.io MCP server (`@drawio/mcp`, configured in
   `.kiro/agents/cka-expert-teacher.json`). `create_drawio_file` writes a new
   `.drawio`; it won't overwrite, so later edits rewrite the XML directly.
2. **Route edges by hand**: set `exitX/exitY/entryX/entryY` on every edge. Automatic
   routing tangled the connectors. Split long labels with `<br>`.
3. **Export** with this script.
4. **Look at the PNG** before committing. Image viewers can cache, so open a fresh copy.
5. **Link** it from the matching note (e.g. `notes-troubleshooting.md` §9).

**Pitfall:** `rlespinasse/drawio-desktop-headless` with `-w /data` exits silently with
no output, because it overrides the image's working dir (`/opt/drawio-desktop`). Use
`drawio-export` as this script does.
