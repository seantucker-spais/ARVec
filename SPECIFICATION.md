
# OpenARVec 1.0 — Specification (Draft)

**Status:** Draft • **License:** CC-BY 4.0 (text), MIT (reference code) • **Last Updated:** 2025‑11‑07

## 1. Purpose
OpenARVec defines a **model-agnostic, deterministic standard** for representing imagery (or any resolution‑dependent data) as *scale‑conditioned embeddings* that are interoperable across AI, GIS, and vector‑database systems.

## 2. Core Object
An OpenARVec record describes a bounded spatial region and its multiscale embedding.

### Minimal JSON
```json
{
  "arvec_version": "1.0.0",
  "id": "string",
  "anchor": {"lat": 0.0, "lon": 0.0, "alt": 0.0, "time": "ISO8601 optional"},
  "scale": 16,
  "arvec_vector": [0.0],
  "embedding_model": "openarvec.org/models/ARVec-SIM-v1",
  "bounds": {"type":"Polygon","coordinates":[[[0,0],[1,0],[1,1],[0,1],[0,0]]]} ,
  "source": "string optional",
  "metadata": {"projection":"EPSG:4326","license":"ODbL 1.0"}
}
```

### Required Fields
- `arvec_version` (string) — spec version, e.g., `1.0.0`
- `id` (string) — unique record id
- `anchor` (object) — coordinate/time reference
- `scale` (number) — zoom/resolution indicator
- `arvec_vector` (array<float32>) — latent embedding
- `embedding_model` (string) — model id/URI

## 3. Mathematical Contract
Let \(E\) be the embedding function:
\[
E(x,y,z,t,s) = g(\text{anchor}(x,y,z,t),\; \phi(s),\; f(I_s))
\]
Compliant implementations MUST ensure **continuity in scale**:
\[
\|\mathbf{v}(s+\delta) - \mathbf{v}(s)\| < \epsilon
\]
for small \(\delta\). The embedding dimension \(d\) MUST be declared.

## 4. Serialization Formats
- `.arvec.json` — human‑readable (`application/vnd.arvec+json`)
- `.arvec.bin` — binary msgpack (`application/vnd.arvec+binary`)
- `.arvec.parquet` — columnar storage (`application/vnd.arvec+parquet`)

## 5. Interoperability
- Vectors SHOULD be normalized for cosine/dot similarity.
- Records MUST include `embedding_model` for versioning.
- Optional traceability fields (`stem_vector`, `scale_code`, `feature_vector`) MAY be included.

## 6. Registry
Models are referenced by a global name/URI, e.g.:
```
openarvec.org/models/ARVec-SIM-v1
```

## 7. Reference Implementation
The **ARVec-SIM** deterministic encoder is provided in `./arvec-sim` (MIT licensed).

## 8. Governance
Proposed under an open, community‑governed process. Issues and PRs welcome.
