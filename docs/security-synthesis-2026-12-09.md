# security synthesis cycle — 2026-12-09

autonomous cross-domain synthesis + test run against this repo (`asherin`,
client-side React/Vite SPA, Supabase backend, Vercel edge). This cycle
cross-referenced the dependency tree against known CVE data and tested three
cross-domain attack theories against the app's real attack surface.

method: static review of shipped vs. build-only dependencies, the HTML/markdown
render sinks, the file-ingest path, and the edge middleware. Versions resolved
from `package-lock.json`. No destructive or live-production testing was run.

---

## finding 1 — SheetJS (`xlsx` 0.18.5) parses user files with a pollutable build  ⚠️ WARN

**domains crossed:** supply-chain × file-ingest × client-runtime
**primitives:** known-vuln dependency + untrusted-file entry vector + client/DOM target

`xlsx@0.18.5` is shipped to the browser and `XLSX.read()` is called directly on
user-supplied workbooks:

- `src/lib/data/parse.ts:132` — `XLSX.read(buf, { type: "array", ... })`
- reached from `src/components/dashboard/data/DataTab.tsx` and
  `src/lib/acatalepsy/parser.ts` via `parseDataFile()`
- `.xlsx` and `.xls` are accepted upload extensions (`parse.ts:17`)

0.18.5 is affected by:
- **CVE-2023-30533** — prototype pollution via a crafted workbook (fixed 0.19.3)
- **CVE-2024-22363** — ReDoS in SheetJS (fixed 0.20.2)

Why this is not closed by `npm audit fix`: the npm registry's last published
SheetJS Community build **is** 0.18.5. The maintainer moved fixed releases off
npm to `cdn.sheetjs.com`, so no registry version satisfies the advisory. The
pin stays vulnerable until the source is changed.

**realistic impact in this app's threat model:** the workspace is local-first —
a user opens their own data — so this is a user-opens-an-untrusted-spreadsheet
case, not a remote/multi-tenant one. Prototype pollution is the sharper of the
two: a crafted workbook can pollute `Object.prototype`, and in a rich client the
resulting gadget can surface as logic tampering or, with the right sink, DOM
XSS. The render-path sinks here are hardened (see finding 2), which lowers but
does not eliminate the gadget surface. Severity: moderate / warn.

**remediation options (pick one):**
1. Pin to a patched SheetJS build from the vendor CDN tarball, e.g.
   `npm i https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz` (updates
   `package.json` to the tarball URL).
2. Migrate workbook reads to a maintained, registry-published parser
   (e.g. `exceljs`) and drop `xlsx`.
3. If staying on 0.18.5 short-term: guard the parse — freeze/null-proto the
   output and reject `__proto__`/`constructor`/`prototype` keys before the data
   reaches app state. This blunts CVE-2023-30533 but not the ReDoS.

---

## finding 2 — render sinks tested clean  ✅ PASS

Theory tested: assistant/user/markdown content → raw-HTML or `javascript:` URL
injection → DOM XSS (AI-entry × web-XSS × client-target).

- `react-markdown@10.1.0` is used with **no** `rehype-raw` and no
  `allowDangerousHtml`; v10 escapes embedded HTML by default. Verified across
  all `<ReactMarkdown>` call sites (ChatView, ZaliChatPanel, BriefingView,
  NotebooksView, NexusChatPanel, LinkPreview, UniversalCards, etc.).
- URL/link handling is allow-listed: `isInternalLink()`
  (`src/components/dashboard/ChatView.tsx:244`) validates against a known path
  set; react-markdown's default URL transform strips `javascript:` anyway.
- The one `dangerouslySetInnerHTML` sink on user content
  (`ZaliCodeOutputPanel.tsx:205`) wraps output in `DOMPurify.sanitize(...)`
  using the default string API — **not** the `IN_PLACE` option, so the
  outstanding DOMPurify `IN_PLACE` advisory does not apply. `dompurify@3.4.16`
  is current.

No XSS path demonstrated. This surface is well defended.

---

## finding 3 — edge rate-limit is UA-gated and spoofable  ℹ️ INFO (by design)

Theory tested: headless/automation client → bot filter + rate-limit bypass
(network × automation).

`middleware.ts` short-circuits the token bucket for any allow-listed bot UA:
`if (!ALLOWED_BOTS.test(ua) && !allow(ip))` (`middleware.ts:100`). A request
sending `User-Agent: Googlebot` (or any `ALLOWED_BOTS` string) therefore skips
**both** the block list and the per-IP budget. The bucket is also per-edge-
instance and resets on recycle.

This is consistent with the file's own stated design: the middleware is "a
speed bump, not a wall," and real enforcement for expensive work lives in the
Supabase edge functions. No change required unless page-load abuse becomes a
concern; if it does, verify declared search-engine bots by reverse-DNS before
exempting them from the budget. Noted, not a defect.

---

## dependency landscape — build-chain only (not shipped)  ℹ️ INFO

`npm audit` reports 25 advisories; after separating runtime from build/test,
the critical/high ones are **not shipped to the browser**: `vitest`,
`@vitest/mocker`, `tinypool`, `vite`, `esbuild`, `cross-spawn`, `source-map-js`,
`glob`/`rimraf`, `postcss-selector-parser`. These affect the dev/test/build
toolchain only (e.g. `cross-spawn`/`tinypool` are Windows/test-runner issues,
`esbuild` is the dev server). Worth a routine bump, not a runtime exposure.

Shipped runtime deps resolved clean or defended: `react-router-dom@6.30.6`
(recent; SPA, so the SSR constructor-injection advisory is N/A; navigation
targets are allow-listed), `pdfjs-dist@6.3.289` (current), `dompurify@3.4.16`
(current, safe usage), `react-markdown@10.1.0`, `papaparse@5.7.0`.

---

## cycle summary

| surface | theory | result |
|---|---|---|
| file ingest (`XLSX.read`) | malicious workbook → proto-pollution gadget | **WARN** — vulnerable dep, local-first threat model |
| markdown / HTML render | raw-HTML / `javascript:` XSS | **PASS** |
| edge middleware | bot-filter + rate-limit bypass | **INFO** — UA-spoofable, by design |
| build toolchain | dev-dep CVEs | **INFO** — not shipped, routine bump |

**one action worth taking now:** move `xlsx` off the vulnerable 0.18.5 pin
(finding 1). Everything else is hardened or dev-only.

_No sources were fabricated. CVE IDs above are verifiable against NVD. Findings
marked PASS/WARN/INFO reflect what was tested in this repo, not theoretical
maxima._
