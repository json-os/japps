# japps

JSON-LD Apps — build decentralized apps with Nostr login and Solid storage.

## What is a japp?

A **japp** is a web app where:
- Users log in with **Nostr keys** (no accounts, no passwords)
- Data is stored as **JSON-LD** on **Solid pods** (user-owned)
- Permissions are managed with **WebACL** (.acl files)
- UI is rendered from **schema.org** types

## The Stack

| Layer | Skill | What it does |
|-------|-------|-------------|
| Identity | [nip07](https://nip07.github.io/) | `window.nostr` — key management |
| Auth | [nip98](https://nip98.com/) | Sign HTTP requests with Nostr events |
| Permissions | [webacl](https://webacl.github.io/) / [wchmod](https://www.npmjs.com/package/wchmod) | `.acl` files — who can do what |
| Rendering | [jsonos](https://jsonos.com/) | JSON-LD → rich UI via `@view` panes |

## Quick Start

```html
<!-- 1. Login -->
<script src="https://unpkg.com/nip07"></script>

<!-- 2. Write data -->
<script type="module">
  import { authFetch } from 'https://nip98.com/nip98.js'

  await authFetch('https://me.pod/data.jsonld', {
    method: 'PUT',
    headers: { 'Content-Type': 'application/ld+json' },
    body: JSON.stringify({
      "@context": "https://schema.org",
      "@type": "Article",
      "name": "Hello from a japp"
    })
  })
</script>

<!-- 3. Render -->
<script src="https://jsonos.com/jsonos.js"></script>
```

```bash
# 4. Set permissions
npx wchmod +r public ./data.jsonld
```

## SKILL.md

See [SKILL.md](SKILL.md) for the complete recipe — designed for AI agents to build japps.

## License

AGPL-3.0
