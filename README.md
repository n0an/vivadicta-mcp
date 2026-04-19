# vivadicta-mcp

Tiny bash shim that launches [VivaDicta for Mac](https://vivadicta.com) in MCP-server mode. Distributed via Homebrew so the install command stays short and stable:

```bash
brew install n0an/tap/vivadicta-mcp
claude mcp add --scope user vivadicta -- vivadicta-mcp
```

That's equivalent to:

```bash
claude mcp add --scope user vivadicta -- \
    /Applications/VivaDicta.app/Contents/MacOS/VivaDicta --mcp-server
```

The shim expects VivaDicta.app to live at `/Applications/VivaDicta.app`. Install the app from a DMG at https://vivadicta.com first; the shim itself has no other dependencies.

## Why a separate repo?

The main VivaDicta for Mac source lives in a private repo. Homebrew formulae need publicly-fetchable source URLs, so this tiny repo carries the shim and tags it for brew to pin against. The shim content is mirrored in the main repo's `scripts/vivadicta-mcp` for day-to-day development; this repo is the distribution canonical.

## MCP tool reference

See the [MCP server docs](https://github.com/n0an/VivaDictaMac/blob/main/docs/mcp-server.md) (link resolves once the VivaDictaMac repo is public; for now, the docs ship inside the notarized app bundle under `Contents/Resources/docs/`).

## License

MIT. See `LICENSE`.
