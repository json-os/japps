# japps — JSON-LD Apps on Solid with Nostr Auth

Build decentralized apps where users log in with Nostr keys and read/write JSON-LD data on Solid pods.

## Skills

These four skills compose the full stack. Fetch each for detailed API reference:

- https://nip07.github.io/SKILL.md — Identity (key management)
- https://nip98.com/SKILL.md — Authentication (HTTP request signing)
- https://webacl.github.io/SKILL.md — Authorization (.acl permissions)
- https://jsonos.com/SKILL.md — Presentation (JSON-LD rendering)

## The Stack

```
┌─────────────┐
│   jsonos     │  Render JSON-LD as UI via @view panes
├─────────────┤
│   webacl     │  .acl files control who can Read/Write/Append/Control
├─────────────┤
│   nip98      │  Authorization: Nostr <base64(kind:27235)>
├─────────────┤
│   nip07      │  window.nostr — keys in browser
└─────────────┘
```

## Quick Start: Login + PUT

### 1. Add login (nip07)

```html
<script src="https://unpkg.com/nip07"></script>
```

User gets a login button. After login, `window.nostr` is available with:
- `window.nostr.getPublicKey()` → hex pubkey
- `window.nostr.signEvent(event)` → signed Nostr event

### 2. PUT data with auth (nip98)

```js
async function authFetch(url, options = {}) {
  const event = {
    kind: 27235,
    created_at: Math.floor(Date.now() / 1000),
    tags: [
      ['u', url],
      ['method', options.method || 'GET']
    ],
    content: ''
  }
  const signed = await window.nostr.signEvent(event)
  const token = btoa(JSON.stringify(signed))
  return fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      Authorization: `Nostr ${token}`
    }
  })
}
```

### 3. Write JSON-LD to a Solid pod

```js
const data = {
  "@context": "https://schema.org",
  "@type": "Article",
  "name": "Hello World",
  "author": {
    "@type": "Person",
    "name": "Alice"
  }
}

await authFetch('https://alice.pod/blog/hello.jsonld', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/ld+json' },
  body: JSON.stringify(data)
})
```

### 4. Set permissions (webacl)

```bash
# Give everyone read access
npx wchmod +r public ./blog/hello.jsonld

# Give a specific user write access
npx wchmod +rw https://bob.pod/card#me ./blog/hello.jsonld

# Set container defaults for inheritance
npx wchmod +r public -d ./blog/
```

Or programmatically:

```js
import { readAcl, writeAcl, resolveAgent, resolveMode } from 'wchmod'

const { doc } = await readAcl('./blog/hello.jsonld')
doc.grant(resolveAgent('public'), resolveMode('r'), './blog/hello.jsonld')
await writeAcl('./blog/hello.jsonld', doc)
```

### 5. Render with jsonos

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "name": "Hello World",
  "author": { "@type": "Person", "name": "Alice" }
}
</script>
<script src="https://jsonos.com/jsonos.js"></script>
```

Or fetch from pod and render:

```html
<script src="https://jsonos.com/examples/embed.js"
  data-subject="https://alice.pod/blog/hello.jsonld"
  data-theme="light">
</script>
```

## Recipes

### Public blog

```bash
# Set up container with public read, owner write
npx wchmod init --owner https://me.pod/card#me -d ./blog/
npx wchmod +r public -d ./blog/
```

```js
// Publish a post
await authFetch('https://me.pod/blog/2024-01-15.jsonld', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/ld+json' },
  body: JSON.stringify({
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    "headline": "My First Post",
    "datePublished": "2024-01-15",
    "author": { "@type": "Person", "name": "Me" }
  })
})
```

### Append-only inbox

```bash
npx wchmod init --owner https://me.pod/card#me -d ./inbox/
npx wchmod +a authenticated -d ./inbox/
```

```js
// Anyone authenticated can POST
await authFetch('https://me.pod/inbox/', {
  method: 'POST',
  headers: { 'Content-Type': 'application/ld+json' },
  body: JSON.stringify({
    "@context": "https://schema.org",
    "@type": "Message",
    "text": "Hey, are you free Friday?"
  })
})
```

### Collaborative document

```bash
npx wchmod init --owner https://me.pod/card#me ./docs/project.jsonld
npx wchmod +rw https://alice.pod/card#me ./docs/project.jsonld
npx wchmod +rw https://bob.pod/card#me ./docs/project.jsonld
npx wchmod +r public ./docs/project.jsonld
```

### Private data, app-rendered

```bash
# Only owner can access
npx wchmod init --owner https://me.pod/card#me ./private/health.jsonld
```

```js
// Fetch own data (auth required)
const res = await authFetch('https://me.pod/private/health.jsonld')
const data = await res.json()

// Render locally — nobody else can see this data
document.getElementById('app').innerHTML = renderHealthDashboard(data)
```

## Full Example: Minimal App

```html
<!DOCTYPE html>
<html>
<head>
  <title>My japp</title>
  <script src="https://unpkg.com/nip07"></script>
</head>
<body>
  <h1>My japp</h1>
  <button id="save">Save</button>
  <div id="output"></div>

  <script type="module">
    import { authFetch } from 'https://nip98.com/nip98.js'

    const POD = 'https://me.pod'

    document.getElementById('save').onclick = async () => {
      const data = {
        "@context": "https://schema.org",
        "@type": "Article",
        "name": "Written by a japp",
        "dateCreated": new Date().toISOString()
      }

      const res = await authFetch(`${POD}/articles/draft.jsonld`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/ld+json' },
        body: JSON.stringify(data)
      })

      document.getElementById('output').textContent =
        res.ok ? 'Saved!' : `Error: ${res.status}`
    }
  </script>
</body>
</html>
```

## How the Pieces Connect

```
User clicks login → nip07 provides window.nostr
App calls authFetch() → nip98 signs kind:27235 with window.nostr.signEvent()
Signed request hits Solid pod → server checks Authorization header
Server reads .acl file → webacl rules determine if request is allowed
Data is stored/retrieved → jsonos renders JSON-LD as rich UI
```

## Key Design Points

- **No accounts** — identity is a Nostr keypair
- **No sessions** — every request is independently signed (60s replay window)
- **No central server** — data lives on user's Solid pod
- **Self-describing data** — JSON-LD with schema.org types
- **Progressive** — start with just nip07 + nip98, add webacl and jsonos as needed

## License

AGPL-3.0
