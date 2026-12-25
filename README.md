# cache

Use when a desktop app needs a persistent byte cache with LRU eviction, a byte budget, TTL expiry, and atomic writes.

Status: v0.1.0 (Blood 0.0.19).

## Contract

Public types:

```blood
pub struct CacheOpts { root: str, budget_bytes: u64, ttl_ms: u64 }
@derive(Copy, Eq) pub struct EntryMeta { size: u64, stored_at_ms: u64, last_used_ms: u64 }
pub struct Entry { meta: EntryMeta, data: Vec<u8> }
pub struct LruItem { name: str, size: u64, last_used_ms: u64 }
@derive(Copy, Eq) pub struct CacheStats { entries: u64, bytes: u64, budget_bytes: u64, ttl_ms: u64 }
pub struct Cache { ... } // open handle, private fields

@derive(Eq) pub enum CacheError { InvalidRoot, Io { op: str }, TooLarge { size: u64, budget: u64 } }
```

Public API:

```blood
pub fn open(opts: CacheOpts) -> Cache needs { std.sys.Fs, std.sys.Clock } fails { CacheError }
pub fn get(mut c: Cache, key: str) -> Option<Vec<u8>> needs { std.sys.Fs, std.sys.Clock }
pub fn put(mut c: Cache, key: str, value: [u8]) -> () needs { std.sys.Fs, std.sys.Clock } fails { CacheError }
pub fn remove(mut c: Cache, key: str) -> bool needs { std.sys.Fs }
pub fn evict(mut c: Cache) -> u64 needs { std.sys.Fs }
pub fn rebuild_index(mut c: Cache) -> u64 needs { std.sys.Fs, std.sys.Clock } fails { CacheError }
pub fn stats(c: Cache) -> CacheStats
```

Pure logic (no `needs`, unit-testable without IO):

```blood
pub fn entry_filename(key: str) -> str
pub fn is_entry_filename(name: str) -> bool
pub fn encode_entry(stored_at_ms: u64, last_used_ms: u64, value: [u8]) -> Vec<u8>
pub fn decode_entry(data: [u8]) -> Option<Entry>
pub fn ttl_expired(now_ms: u64, stored_at_ms: u64, ttl_ms: u64) -> bool
pub fn next_stamp(max_stamp_ms: u64, now_ms: u64) -> u64
pub fn lru_eviction_plan(items: Vec<LruItem>, protected: str, budget_bytes: u64) -> Vec<str>
```

Constants: `ENTRY_MAGIC = "BLCACHE1"`, `ENTRY_HEADER_LEN = 32`.

Guarantees:

- Keys hash (BLAKE3, 64 lowercase hex chars + `.bin`) to filenames; key text never appears on disk.
- One file per entry, written with `std.sys.Fs.write_atomic`: a sibling temp file (`CreateNew`, mode 0644 masked by umask), full write, close, then rename over the target. Any failure before the rename unlinks the temp and leaves the old file intact (`fsync`/power-loss durability is not promised). `put` fails `.TooLarge` before writing if a value exceeds `budget_bytes`.
- Budget counts value payload bytes. After `put`, `evict`, `open`, or `rebuild_index`, `stats().bytes <= budget_bytes` (assuming deletions succeed).
- Eviction is LRU, not FIFO: `get` and `put` stamp a strictly increasing `last_used_ms`; `get` persists the refreshed stamp in the entry header. Ties break by entry name.
- TTL: `ttl_ms == 0` disables expiry. Expired entries are treated as missing on `get`, deleted, and dropped from the index; `open`/`rebuild_index` also purge them.
- Corruption/missing tolerance: bad magic, short header, length mismatch, truncated payload, or a vanished file make `get` return `.None` and delete the file; `open`/`rebuild_index` reconstruct the index from disk and delete corrupt or oversized entries. No panics on corrupt or missing entries.
- Header layout: `BLCACHE1` (8 B), `stored_at_ms` u64 LE, `last_used_ms` u64 LE, `value_len` u64 LE, payload.

Limits:

- Single-process use; no cross-process locking or concurrency guarantees.
- `get` rewrites the entry atomically on a hit to persist recency (best effort: a failed recency rewrite does not fail the read).
- Budget accounting excludes the 32-byte header and filesystem block overhead; zero-length values count 0 bytes.
- Rename-atomic writes only; no `fsync`/power-loss durability claim.
- Empty `root` fails `.InvalidRoot`; other files in `root` are ignored, never deleted.
- BLAKE3 is used only for filename mapping; no cryptographic security is claimed.
- No in-memory value cache; every hit reads from disk.

Non-goals:

- No network cache, HTTP client, compression, encryption, key iteration, or multi-process index.
- No eviction policy other than LRU, no size-weighted scores, no TTL refresh-on-get extension.

Named second consumer: a desktop app caching API responses, map tiles, or generated thumbnails keyed by URL or content id, bounded by a byte budget and TTL.

## Example

`examples/basic.blood` is a complete runnable example; run it from the repo root with `blood run cache.example.main`:

```blood
namespace cache.example

fn run() -> bool needs { std.sys.Fs, std.sys.Clock } fails { cache.CacheError } {
    let opts = cache.CacheOpts { root: "/tmp/blood-cache-example".clone(), budget_bytes: 64u64, ttl_ms: 60_000u64 }
    let c = cache.open(opts)?
    cache.put(mut c, "greeting", b"hello, cache")?
    let got = cache.get(mut c, "greeting")
    let ok = if got is .Some(bytes) {
        let s = cache.stats(c)
        bytes.len() == 12u64 && s.entries >= 1u64 && s.bytes <= 64u64
    } else {
        false
    }
    let _ = cache.remove(mut c, "greeting")
    let _ = cache.evict(mut c)
    ok
}

pub fn main() -> u8 {
    provide { std.sys.Host } {
        let ok = try { run()?; true } catch {
            cache.CacheError.Io { .. } => false
            cache.CacheError.InvalidRoot => false
            cache.CacheError.TooLarge { .. } => false
        }
        if ok { 0u8 } else { 1u8 }
    }
}
```

In a host-wired root (`main` or a test), the core flow is:

```blood
let c = cache.open(cache.CacheOpts { root: "".clone(), budget_bytes: 1_048_576u64, ttl_ms: 86_400_000u64 })?
cache.put(mut c, "https://api.example/items?page=1", body_bytes)?
if cache.get(mut c, "https://api.example/items?page=1") is .Some(bytes) {
    // use bytes
}
let s = cache.stats(c)
```

## Testing

`blood check .` and `blood test .` in this repo. Pure tests cover filename mapping, entry codec/corruption cases, TTL boundaries, monotonic recency stamps, and LRU eviction plans. IO tests run in a `std.r#test.TempDir` with `provide { std.sys.SystemFs, std.sys.Env.Snapshot, std.sys.Clock.Test }` and cover `open`/`put`/`get`, overwrite, budget eviction, LRU refresh vs FIFO, TTL expiry, corruption recovery, missing files, rebuild from disk, restart budget, and key safety. `blood run cache.example.main` runs the example binary.
