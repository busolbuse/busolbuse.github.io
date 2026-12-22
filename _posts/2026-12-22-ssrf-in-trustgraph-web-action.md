---
title: "SSRF in the TrustGraph web-action (fixed same day)"
severity: Medium
translation: /tr/2026/12/22/trustgraph-web-action-ssrf/
---

The `fetch` operation of TrustGraph's `web` remote-action service — the tool that gives agents web access —
fetched a caller-supplied URL server-side with **no scheme, host, or IP validation**, followed redirects, and
returned the fetched content to the caller. This was a **Server-Side Request Forgery (SSRF)**. I reported it
privately and the project accepted and fixed it the **same day** (PR #1441).

## Summary

| | |
|---|---|
| Project | [trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) |
| Component | `web` remote-action, `fetch` operation (`action_service/web/service.py`) |
| Type | CWE-918 Server-Side Request Forgery |
| Tested on | commit `c3f4487` |
| Report → fix | [issue #1439](https://github.com/trustgraph-ai/trustgraph/issues/1439) · fix [PR #1441](https://github.com/trustgraph-ai/trustgraph/pull/1441) (merged 2026-12-22) |

## An honesty note first

This is **not** a "default install, everyone affected" bug. As the maintainer noted, the web remote-action
service is **beta** and runs in no standard build configuration; it has to be **explicitly registered by an
operator/admin** to run, so there is no default attack path. It is still a legitimate, accepted SSRF: an
agent tool made outbound requests without validating the input. No CVE was assigned; it was handled as a
public issue with a merged fix and credit.

## What TrustGraph is, and what this does

TrustGraph is an ontology-native AI/RAG graph-processing platform. Its "remote action services" are tools an
agent can call. The `web` service offers two operations: `search` (fixed to DuckDuckGo — not SSRF) and
**`fetch`**, which retrieves the content of a given URL and returns it to the agent. That is where the bug
lived.

## Root cause

`fetch` passed the user/agent input straight into the HTTP client (`action_service/web/service.py`):

```python
async def _fetch(self, inputs):
    url = inputs["url"][0].get("text", "")          # source: tool argument, unvalidated
    ...
    async with httpx.AsyncClient() as client:
        response = await client.get(
            url,                                     # SINK — no scheme / host / IP check
            headers={"User-Agent": USER_AGENT},
            follow_redirects=True,                   # redirects followed
            timeout=30.0,
        )
        response.raise_for_status()
    ...
    if len(text) > 8000:
        text = text[:8000] + "... [content truncated]"
    return text                                      # fetched content returned
```

The `url` flowed from the tool call to `httpx.get()` with no allowlist, scheme check, or IP validation, and
there was no SSRF guard anywhere in the backend. Because `follow_redirects=True`, validating only the
submitted URL would not be enough — a permitted host can 302-redirect to an internal address.

## Verification (local only)

I tested only against a listener on `127.0.0.1`; no third-party host or real metadata endpoint was contacted.
I copied the HTTP core of `_fetch` verbatim from the code and ran it against a local server:

```
[1] url = http://127.0.0.1:<port>/probe        -> request reached the listener; content returned  (loopback SSRF + full read)
[2] url = http://127.0.0.1:<port>/redirect     -> 302 followed; internal endpoint's content returned (redirect SSRF)
[3] url = file:///etc/hostname                 -> UnsupportedProtocol (httpx only does http/https → no local file read)
```

All requests arrived at the listener with the server's hardcoded User-Agent, proving the **server process**
made them. On a cloud host, `url=http://169.254.169.254/latest/meta-data/` would return the metadata body.

## The fix

The maintainer shipped a quick fix along the lines I suggested
([PR #1441](https://github.com/trustgraph-ai/trustgraph/pull/1441)):

- Explicitly reject non-`http`/`https` schemes (httpx already did; added as defense-in-depth).
- **Core fix:** resolve the host and reject it if the address is loopback/private/link-local/metadata
  (Python's `ipaddress`).
- Rather than a custom transport for per-hop checks, **disable `follow_redirects` entirely** — removing
  redirect-based bypass without the extra complexity.
- An operator allowlist/denylist was deferred for now, as the service isn't in active use.

## Takeaways

- Even an agent's "fetch a web page" tool is an SSRF surface. Fetching external content may be the point, but
  reaching **internal** addresses (loopback, private, cloud metadata) is not — so an IP guard is expected.
- You can't fix SSRF by validating only the first URL; with `follow_redirects` on, a permitted host can
  redirect to an internal one. Turning redirects off when they aren't needed is a clean mitigation.
- The maintainer made a nice general point: **every** action service that makes outbound requests on a
  caller's behalf carries this risk, so a shared URL-validation utility is worth having.

## Timeline

- 2026-12-22: Reported privately to `info@trustgraph.ai`.
- 2026-12-22: Accepted the same day; issue #1439 opened, fix PR #1441 merged, issue closed.
- 2026-12-22: This write-up published.

Thanks to the TrustGraph team for the fast, open and constructive response.
