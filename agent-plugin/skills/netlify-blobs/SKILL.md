---
name: netlify-blobs
description: Store and serve unstructured objects with Netlify Blobs (the @netlify/blobs key/value store) from Netlify Functions, Edge Functions, build plugins, or file-based uploads at build time. Activate whenever someone wants to save user uploads from a form or accept image and document uploads for product reviews or galleries. Also activate to persist the output of a background function such as a site map or processed media, cache API responses with a client-side expiry, or ship build-time data alongside a deploy. It also covers picking a store region for data residency, choosing eventual or strong consistency, debugging a blob that comes back null or stale, and migrating stores written with old @netlify/blobs versions.
---

# Netlify Blobs

## Use this / not that

- **Use** `@netlify/blobs` 7.0.0 or later: `import { getStore, getDeployStore, listStores } from "@netlify/blobs"`.
- **Avoid** `@netlify/blobs` ≤ 6.5.0. After you upgrade, site-wide stores written by those versions become unreadable until you migrate each store with the latest CLI:
  ```sh
  netlify recipes blobs-migrate YOUR_STORE_NAME
  ```
- Handler shape for both Functions and Edge Functions: `export default async (req: Request, context: Context) => Response`. Import `Context` from `@netlify/functions` or `@netlify/edge-functions`. The code is otherwise identical.
- `siteID`, `token`, and `deployID` are injected automatically in Functions, Edge Functions, and build plugins. Don't pass them unless you are targeting another site you own.

## ⚠️ Footguns

- **Site-wide stores silently live in `us-east-2`.** `getStore` does NOT follow your functions region. To pin a region, pass the same `region` on **every** `getStore` call for that store (reads, writes, and deletes). A call that omits it reads `us-east-2`, finds nothing, and raises no error.
- **Changing a region does not move data.** The store looks empty in the new region. Copy each entry to the new region, then delete it from the old one.
- **Missing keys return `null`, not an error.** This applies to `get`, `getWithMetadata`, and `getMetadata`. Null-check before you destructure.
- **Eventual consistency is the default.** New keys are visible immediately, but updates and deletes can take up to 60 s to propagate. Use `consistency: "strong"` when a reader must see a write right away.
- **Last write wins.** There is no concurrency control. `onlyIfNew` is fine for "create once" semantics such as dedup.
- **Build plugins: use `getDeployStore` for writes.** Some docs samples call `getStore` inside a plugin; don't copy them.
- **No built-in TTL.** Expire entries yourself (see the expiration example below).
- **Never key reads directly on user input when data is sensitive.** Scope keys with something callers can't tamper with, such as an authenticated user ID prefix.
- **Go functions cannot access Blobs.** Node.js functions, Edge Functions, and build plugins can.
- **Netlify Dev uses a sandboxed local store.** You won't see production data locally, and file-based uploads don't run locally.
- **Not HIPAA-eligible.** Blobs isn't part of Netlify's HIPAA-compliant hosting.
- **Runtime needs a global `fetch`** (Node.js 18 or later). Otherwise pass one in: `getStore({ name, fetch })`.

## Install

```bash
npm install @netlify/blobs
```

## Pick a store

| | `getStore(name)` site-wide | `getDeployStore(name)` deploy-specific |
|---|---|---|
| Lifetime | Persists across deploys | Tied to one deploy; follows rollbacks; removed with deploy deletion |
| Default region | `us-east-2` always | Your functions region |
| Writable from build plugins / file uploads | No | Yes |
| Listed by `listStores` | Yes | No |
| Netlify CLI | Yes (CLI uses site-wide only) | No |

Deploy-specific gotchas:
- Locking a published deploy does **not** block writes to its deploy store.
- Downloading a deploy does not include its deploy-specific blobs.

## Examples

### Save an upload (function)

```ts
import { getStore } from "@netlify/blobs";
import type { Context } from "@netlify/functions";
import { v4 as uuid } from "uuid";

export default async (req: Request, context: Context) => {
  const form = await req.formData();
  const file = form.get("file") as File;
  const key = uuid();

  await getStore("file-uploads").set(key, file, {
    metadata: { country: context.geo.country.name },
  });
  return new Response(`Saved ${key}`);
};
```

### Serve a blob with not-found handling

```ts
import { getStore } from "@netlify/blobs";
import type { Context } from "@netlify/functions";

export default async (req: Request, context: Context) => {
  const { key } = context.params;
  const entry = await getStore("file-uploads").getWithMetadata(key, { type: "stream" });
  if (entry === null) return new Response("Not found", { status: 404 });

  return new Response(entry.data, {
    headers: { "X-Country": entry.metadata.country as string },
  });
};
```

### Create-once write (`onlyIfNew`)

```ts
const { modified } = await getStore("emails").set("jane@netlify.com", "Jane Doe", {
  onlyIfNew: true,
});
if (!modified) return new Response("Email already exists", { status: 400 });
```

### Client-side expiration

```ts
import { getStore } from "@netlify/blobs";

export default async (req: Request) => {
  const store = getStore("cache");
  const key = "my-key";

  if (req.method === "POST") {
    await store.set(key, await req.text(), {
      metadata: { expiration: Date.now() + 60 * 60 * 1000 }, // one hour
    });
    return new Response("Blob saved");
  }

  // Strong read so a recent POST is always visible.
  const entry = await store.getWithMetadata(key, { consistency: "strong" });
  if (entry === null) return new Response("Missing", { status: 404 });

  const { expiration } = entry.metadata;
  if (typeof expiration === "number" && expiration > Date.now()) {
    return new Response(entry.data); // still fresh
  }

  await store.delete(key);
  return new Response("Expired", { status: 410 });
};
```

### Conditional read with a cached ETag

```ts
const res = await store.getWithMetadata("my-key", { etag: cachedETag });
if (res === null) { /* key deleted */ }
else if (res.etag === cachedETag) { /* res.data is null — cache still fresh */ }
else { /* res.data is new; store it alongside res.etag */ }
```

Compare ETags as whole strings, including the surrounding quotes and any `W/` weakness prefix.

### Hierarchical listing

```ts
const animals = getStore("animals");
const { blobs } = await animals.list(); // every key
const { blobs: top, directories } = await animals.list({ directories: true }); // ["cats","dogs"]
const cats = await animals.list({ directories: true, prefix: "cats/" }); // keep the trailing slash
```

Without the trailing slash, `cats` would also match keys like `catsuit`.

### Manual pagination (pages of up to 1,000)

```ts
let n = 0;
for await (const page of store.list({ paginate: true })) n += page.blobs.length;
for await (const page of listStores({ paginate: true })) console.log(page.stores);
```

Without `paginate`, both calls fetch every page and resolve to `{ blobs, directories }` or `{ stores }`.

### Build plugin

```js
import { readFile } from "node:fs/promises";
import { getDeployStore } from "@netlify/blobs";
import { v4 as uuid } from "uuid";

export const onPostBuild = async () => {
  const file = await readFile("some-file.txt", "utf8");
  const key = uuid();
  await getDeployStore("file-uploads").set(key, file, { metadata: { country: "Spain" } });
  // JSON: await getDeployStore("json-uploads").setJSON(key, JSON.parse(file));
};
```

### File-based uploads (frameworks/tools, no plugin)

During the build, write files under `.netlify/blobs/deploy/` in the base directory. They upload to the deploy store after the build and before the deploy, and their relative paths become keys.

```
.netlify/blobs/deploy/
├─ dogs/good-boy.jpg        → key "dogs/good-boy.jpg"
├─ dogs/$good-boy.jpg.json  → metadata for it
└─ cat.jpg                  → key "cat.jpg", no metadata
```

- Metadata file name: `$` + blob filename + `.json`. Invalid JSON **fails the deploy**.
- The directory is **wiped before each build**. Committed or pre-existing files are never uploaded.
- Requires continuous deployment or CLI deploys.

## API

| Call | Notes |
|---|---|
| `getStore(name, { region, siteID, token })` or `getStore({ name, region, consistency, fetch })` | Site-wide store. Both forms are valid. |
| `getDeployStore(name, { deployID, region, siteID, token })` or object form | Deploy-specific store. |
| `store.set(key, value, { metadata, onlyIfMatch, onlyIfNew })` | `value`: `ArrayBuffer`, `Blob`, or string. Overwrites by default. Resolves `{ modified, etag? }`. |
| `store.setJSON(key, value, opts)` | Same as `set`, but `JSON.stringify`s the value. |
| `store.get(key, { consistency, type })` | `type`: `text` (default), `json`, `arrayBuffer`, `blob`, or `stream`. Returns `null` if missing. |
| `store.getWithMetadata(key, { consistency, etag, type })` | Resolves `{ data, etag, metadata }` or `null`. `data` is `null` when the passed `etag` matches. |
| `store.getMetadata(key, { consistency, etag })` | Resolves `{ metadata, etag }` or `null`. Cheap existence check that skips the download. |
| `store.list({ directories, paginate, prefix })` | Resolves `{ blobs: [{ key, etag }], directories: string[] }`. |
| `listStores({ paginate })` | Top-level export. Resolves `{ stores }`. Excludes deploy stores. |
| `store.delete(key)` | Resolves `undefined`. No error if the key is missing. |
| `store.deleteAll()` | Resolves `{ deletedBlobs }`. Deletes the store itself. |

Errors: `InvalidBlobsRegionError` is thrown before any request when `region` isn't a supported code.

## Configuration

There is no `netlify.toml` config; set everything through options.

- **Consistency:** the precedence is per-operation `{ consistency }`, then store-level `getStore({ name, consistency })`, then the default `eventual`. The CLI always reads strongly.
- **Regions** use AWS codes, not functions airport codes. Supported: `us-east-1`, `us-east-2`, `eu-central-1`, `ap-southeast-1`, `ap-southeast-2`.
- **Explicit options win:** an explicit `region`, `siteID`, `deployID`, or `token` overrides the injected value.

## Limits

| Item | Limit |
|---|---|
| Store name | ≤ 64 bytes; no `/` or `:` |
| Key | Non-empty; ≤ 600 bytes; no leading `/`; any Unicode |
| Object size | ≤ 5 GB |
| Metadata per object | ≤ 2 KB |
| List / listStores page | 1,000 entries |

Byte limits are roughly character limits, but multibyte characters such as `à` (2 bytes) count more.

## Links

- Docs: https://docs.netlify.com/build/data-and-storage/netlify-blobs/
- Data & storage overview: https://docs.netlify.com/build/data-and-storage/overview/
- CLI `netlify blobs` commands: https://cli.netlify.com/commands/blobs/
- Netlify Database: https://docs.netlify.com/build/data-and-storage/netlify-database/
- Browse and download blobs in the UI: **Data & Storage > Blobs** for the project.

<!-- gaps: the docs don't say how getDeployStore picks a region when the functions region has no Blobs equivalent, how to enumerate deploy-specific stores, whether paginated list pages include directories, or what `type` does on getMetadata. -->

<!-- system: agent-context/blobs/system.md — human-owned, merged by ctx-gen; edit system.md, not this section -->
# Netlify house rules (blobs)

These are org conventions, not docs facts — merged into the rendered skill by
ctx-gen and never generated. Owned by the skills maintainer.

1. Blobs is not a database. For dynamic, per-user, or transactional data,
   use Netlify DB — Blobs is for objects, files, and cache-like state.
2. When a store operation fails, surface the error and read the function
   logs — do not invent REST endpoints or side-channel APIs to retry.
3. `netlify blobs:list/get/set/delete` exist for inspection; the CLI
   reference is their source of truth — link, don't restate.
4. Blobs have no built-in access control — the serving function is the gate.
   When in doubt, default to private: gate reads behind an authenticated
   function rather than exposing blobs publicly.
5. Site-scoped stores are shared across ALL deploy contexts — code on a
   deploy preview reads, overwrites, and deletes production data. Never run
   destructive tests or seed throwaway data from previews; use
   `getDeployStore()` or a context-specific store name for isolation.
6. Don't build counters, balances, or read-modify-write logic on a blob key —
   even with `onlyIfMatch` retries. That's transactional data; use Netlify DB.
7. Build plugins: state BOTH halves — they can read from any of the site's
   stores, but write only to deploy-specific stores (`getDeployStore`).
