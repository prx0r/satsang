# Keeper report

Updated 2026-12-16T01:10:11Z for https://tantrafiles.xyz. State branch: `keeper-state`. Agents: see keeper/AGENTS.md.

**Open findings:** 386 (error 133, warn 26, info 227). **Uptime (30 d):** 100%. **Down now:** nothing.
**Dead:** 115 clips (115 videos), 17 external URLs. **Re-verify queue:** 499.

## By check

| check | open | error | warn | info | last run | checked |
|---|---:|---:|---:|---:|---|---:|
| bundle | 0 | 0 | 0 | 0 | 2026-12-13T19:19:50Z | 2 |
| integrity | 6 | 0 | 0 | 6 | 2026-12-15T23:46:29Z | 2849 |
| jsonld | 0 | 0 | 0 | 0 | 2026-12-15T23:46:30Z | 45 |
| leaks | 0 | 0 | 0 | 0 | 2026-12-15T23:46:35Z | 1228 |
| linkrot | 43 | 17 | 26 | 0 | 2026-12-15T23:47:49Z | 700 / 2090 |
| links | 1 | 1 | 0 | 0 | 2026-12-15T23:47:52Z | 383 / 383 |
| oembed | 115 | 115 | 0 | 0 | 2026-12-15T23:54:14Z | 2500 / 9777 |
| perf | 0 | 0 | 0 | 0 | 2026-12-13T19:19:55Z | 5 |
| provenance | 221 | 0 | 0 | 221 | 2026-12-15T23:54:14Z | 2490 |
| robots | 0 | 0 | 0 | 0 | 2026-12-15T23:54:15Z | 18 |
| sitemap | 0 | 0 | 0 | 0 | 2026-12-16T01:10:09Z | 120 / 2264 |
| uptime | 0 | 0 | 0 | 0 | 2026-12-16T01:10:10Z | 12 |

## Top problems

- `935fe75cc296` **error** links: Internal link broken: HTTP 404 — https://tantrafiles.xyz/favicon.svg (59× in a row)
- `c8df15076389` **error** linkrot: External link failing: UND_ERR_CONNECT_TIMEOUT: fetch failed — https://maisondelinspir.org/2024/04/2.1-retraites-et-journees-de-pleine-conscience.html (54× in a row)
- `95eb0ca067c1` **error** linkrot: External link failing: ENOTFOUND: fetch failed — https://namgyalmonastery.org (53× in a row)
- `a6593c26e706` **error** linkrot: External link failing: ENOTFOUND: fetch failed — https://namgyalmonastery.org/contact/ (53× in a row)
- `e8f8fee79110` **error** linkrot: External link failing: HTTP 503 — https://publications.efeo.fr/en/livres/840_tantric-studies (53× in a row)
- `63df07ee2310` **error** oembed: YouTube video is private or not embeddable — V-KnyhNmBB8 (51× in a row)
- `658479fff7de` **error** oembed: YouTube video is private or not embeddable — LlPLpEpl-Wc (51× in a row)
- `8dbee8f2fee1` **error** oembed: YouTube video is private or not embeddable — PJUVYlR9V6I (51× in a row)
- `d40a378198fc` **error** oembed: YouTube video is private or not embeddable — V7zBzS1vRE4 (51× in a row)
- `df0d2637603b` **error** oembed: YouTube video is private or not embeddable — OI0JS0ojrF8 (51× in a row)
- `165f629b9ea5` **error** oembed: YouTube video is private or not embeddable — kffSFvuQ9Lg (50× in a row)
- `16fdef44f3b8` **error** oembed: YouTube video is private or not embeddable — fEIC_tfDCIM (50× in a row)
- `208405d68232` **error** oembed: YouTube video is private or not embeddable — dy2A8pfI6dg (50× in a row)
- `23d2f206e938` **error** oembed: YouTube video is private or not embeddable — lIgt8-CygDs (50× in a row)
- `3251c58a1b67` **error** oembed: YouTube video is private or not embeddable — boZnvNHqJBE (50× in a row)
- `418ad364f4df` **error** oembed: YouTube video is private or not embeddable — jar-5yKZU9A (50× in a row)
- `51e33a88fb9e` **error** oembed: YouTube video is private or not embeddable — acIxZR6DV6U (50× in a row)
- `55514016e963` **error** oembed: YouTube video is private or not embeddable — iCgRb1rgdzA (50× in a row)
- `5fb0b0c46648` **error** oembed: YouTube video is private or not embeddable — dqs8pGdp8EM (50× in a row)
- `747e7c272b23` **error** oembed: YouTube video is private or not embeddable — dTQh9mqyrTM (50× in a row)
- `7ce34e9a1813` **error** oembed: YouTube video is private or not embeddable — g3C8_cOKxXM (50× in a row)
- `7d243ac50cd3` **error** linkrot: External link failing: ERR_TLS_CERT_ALTNAME_INVALID: fetch failed — https://www.abadiamontserrat.net/ (50× in a row)
- `81da6e476e72` **error** oembed: YouTube video is private or not embeddable — _SNO8mZV8rc (50× in a row)
- `827c5c3677cc` **error** oembed: YouTube video is private or not embeddable — gb6d26mdAEI (50× in a row)
- `8ebe0c0a194a` **error** oembed: YouTube video is private or not embeddable — jjzNQ9pEkPk (50× in a row)

## Uptime by probe (30 d)

| probe | up % | avg ms | last |
|---|---:|---:|---|
| api-health | 100.0 | 154 | up 2026-12-16T01:10:09Z |
| home | 100.0 | 25 | up 2026-12-16T01:10:09Z |
| hub:/person/ajahn-chah | 100.0 | 20 | up 2026-12-16T01:10:09Z |
| hub:/topic/rebirth | 100.0 | 23 | up 2026-12-16T01:10:09Z |
| hub:/tradition/buddhism | 100.0 | 22 | up 2026-12-16T01:10:09Z |
| llms.txt | 100.0 | 17 | up 2026-12-16T01:10:10Z |
| mcp-initialize | 100.0 | 481 | up 2026-12-16T01:10:09Z |
| mcp-tool-call | 100.0 | 42 | up 2026-12-16T01:10:10Z |
| mcp-tools-list | 100.0 | 36 | up 2026-12-16T01:10:10Z |
| openapi.json | 100.0 | 34 | up 2026-12-16T01:10:10Z |
| sitemap | 100.0 | 21 | up 2026-12-16T01:10:10Z |
| well-known-mcp | 100.0 | 19 | up 2026-12-16T01:10:10Z |

## Performance (key pages)

- /: TTFB 52 ms, 0.76 MB (2 assets)
- /topic/rebirth: TTFB 26 ms, 0.76 MB (2 assets)
- /person/ajahn-chah: TTFB 16 ms, 0.76 MB (2 assets)
- /place/amaravati: TTFB 38 ms, 0.01 MB (0 assets)
- /agents: TTFB 31 ms, 0.01 MB (0 assets)

## Worker bundles

- site: 0.76 MB gzip (3.69 MB raw), estimate from tracked inputs (build output absent; KV-served files excluded)
- mcp: 1.13 MB gzip (7.27 MB raw), estimate (data + src + discovery)
