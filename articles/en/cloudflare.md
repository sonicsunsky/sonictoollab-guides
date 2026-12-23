---
title: "Nuxt on Cloudflare Pages"
canonical_url: "https://sonictoollab.com/articles/cloudflare"
date_published: "2025-11-20"
date_modified: "2026-12-09"
category: "deployment"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/curl-builder"
  - "https://sonictoollab.com/tools/ip"
---

# Nuxt on Cloudflare Pages

This site uses a hybrid Nuxt 4 deployment: public pages are prerendered into `dist`, while a Pages Function forwards only `/api` requests to Nitro. That split lowers runtime work, but it makes static-output details such as `404.html`, `robots.txt`, redirects, and headers part of application correctness.

## 1\. Why Cloudflare Pages for Nuxt?

The repository builds Nuxt with Nitro's `cloudflare-pages` preset. Route rules prerender public pages, disable indexing for account and legal workflow pages where appropriate, and leave server endpoints dynamic. The generated Pages Function has routes for `/api` and `/api/*`; ordinary HTML and hashed assets are served as static files.

*   **Static delivery:** HTML, JavaScript, CSS, sitemap files, and policy files are deployed from `dist`.
*   **Dynamic API:** authentication, billing, AI, and other server endpoints execute through the Function and count against applicable Workers limits.
*   **Bindings:** D1 and other runtime values are read from the Cloudflare request context; local `process.env` assumptions are not sufficient in production.

## 2\. Edge Caching & Cache-Control

Hashed Nuxt assets can be cached for a long time because a content change creates a new filename. HTML and policy files need shorter, deliberate caching so fixes can propagate. This project gives `/robots.txt` a one-hour cache with revalidation and relies on Pages' static asset behavior for prerendered HTML.

### 🚀 Optimization Tip

Do not add one cache header to every route. Account state, checkout responses, and API output have different privacy and freshness requirements from immutable assets. Verify response headers on both the unique deployment URL and the custom domain.

## 3\. The 404 and robots.txt Trap

Cloudflare Pages documents that a project without a top-level `404.html` is treated as a single-page application: unknown paths fall back to the root page with a 200 response. That can turn a missing `/robots.txt` into HTML, and it can make nonexistent URLs look indexable. The fix is to ship a real top-level 404 file, prerender robots into the output, and define explicit legacy redirects in `_redirects`.

## 4\. Release Verification

1.  Build and inspect `dist/404.html`, `dist/robots.txt`, `dist/_headers`, and `dist/_redirects`.
2.  Confirm `/robots.txt` returns 200, `text/plain`, valid rules, and the sitemap URL for normal, Googlebot, and Mediapartners user agents.
3.  Confirm legacy `/en/...` routes return 301 to the default English path and an arbitrary unknown route returns 404.
4.  Compare the deployment URL and custom domain for status, current asset hashes, and a real tool interaction.
5.  Only then run Search Console live URL inspection and request indexing for representative pages.

## 5\. Security at the Edge

Cloudflare provides network security features, but availability is not guaranteed by deployment alone. WAF capabilities, rate limits, authentication, secrets management, and application-level validation must be configured and tested for the selected plan.

## Compare the deployment hostname and the production hostname

Start with the commit SHA and the immutable Pages deployment URL from the release output. Also record the production custom domain separately. Pick one newly edited article and locate an exact short sentence from the release in its raw HTML. Fetch the same canonical path on both hosts. A deployment marked successful gives you an artifact to inspect. Confirming that the production site serves that revision is a separate observation, because domain routing, redirects, or cache policy can affect what visitors receive.

Run `curl -sS -D headers.txt -o body.html https://example.com/articles/release-note` with a test route on each host. Capture headers and body separately. Check the status code before searching the body, then compare the expected copy and canonical. A login page, an error template, and a prerendered article can all contain navigation and share a title suffix. Searching for exact new content and checking the content type makes a smoke test better at distinguishing them. A preview hostname should usually name the production route as canonical when it delivers an identical article.

## Read mismatches as separate deployment problems

If the deployment host returns new HTML and the custom domain returns old HTML, inspect the production alias, redirects, and any cache rule you control before changing the build. If both return old HTML, inspect the output directory uploaded by CI and make sure it was created from the recorded commit. If the HTML is current but the browser fails to start a tool, load the exact static asset named by that HTML first. A new document referencing an old or missing asset is a different failure from a stale article.

Use one harmless known API request to check dynamic routing after testing static content. Pick a request that returns a deterministic success or validation response and requires no test account or secret. Check its response type and expected field. A generic page served as HTML means the browser hit the wrong route; a structured validation response at least establishes that the intended handler is reachable. Keep these checks out of the public caching rules for HTML and immutable JavaScript.

On this site's December release, the immutable Pages host and the custom domain both served the canonical sitemap index in `robots.txt`. A production smoke check still expected the site's older sitemap address and initially failed. Updating that assertion to match the generated crawler contract resolved the disagreement. The useful part of the exercise was comparing the output artifact and the two actual responses before deciding whether to change production. Record the same three pieces of evidence in the release log even for a small content update.

## Conclusion

Cloudflare Pages and Workers are one deployment option for Nuxt. Evaluate build limits, Worker quotas, bindings, observability, regional dependencies, and cost against the needs of the application.

## Official References

*   [Cloudflare Pages — Nuxt](https://developers.cloudflare.com/pages/framework-guides/deploy-a-nuxt-site/)
*   [Cloudflare Pages Limits](https://developers.cloudflare.com/pages/platform/limits/)
*   [Pages Functions Pricing](https://developers.cloudflare.com/pages/functions/pricing/)

### Related articles

[Nuxt Framework

Nuxt 4 Guide

](https://sonictoollab.com/articles/nuxt-4-guide)

## Check policy files, a legacy redirect and a genuine 404

A successful deployment must serve text policy files as text, redirect a known legacy URL, and return 404 for a missing route. The response snapshot records these independent checks instead of treating a dashboard success label as serving proof.

Recorded: 2026-11-13 · Public synthetic inputs created by this site, not real customer records. Download the actual inputs and outputs to repeat the task.

### Repeat the task and compare the result

1.  Request /robots.txt and /ads.txt and inspect status plus Content-Type. Ensure the body is the intended text, not the application shell.
2.  Use curl -I on /en/tools/base64?source=public-example without following redirects; compare the recorded Location.
3.  Request a clearly nonexistent path and confirm HTTP 404. Compare http-observations.json and repeat on the exact deployment you promote.

<table><thead><tr><th>Requested path</th><th>HTTP</th><th>Content-Type</th><th>Location</th></tr></thead><tbody><tr><td><code>/articles/developer-productivity</code></td><td>200</td><td>text/html; charset=utf-8</td><td>—</td></tr><tr><td><code>/tools/json-formatter</code></td><td>200</td><td>text/html; charset=utf-8</td><td>—</td></tr><tr><td><code>/robots.txt</code></td><td>200</td><td>text/plain; charset=utf-8</td><td>—</td></tr><tr><td><code>/ads.txt</code></td><td>200</td><td>text/plain; charset=utf-8</td><td>—</td></tr><tr><td><code>/en/tools/base64?source=public-example</code></td><td>301</td><td>text/plain;charset=UTF-8</td><td>/tools/base64?source=public-example</td></tr><tr><td><code>/__publisher_example_missing_20261113</code></td><td>404</td><td>text/html; charset=utf-8</td><td>—</td></tr></tbody></table>

### What this observation establishes, and its limits

Status 200 does not reveal cache hit rate or prove that a Worker did not execute. Immutable deployment domains may deliberately be noindex while retaining the formal canonical. Recheck headers after platform or routing changes.

### Download the exact input and output

*   [http-observations.json](https://sonictoollab.com/examples/publisher-2026-11-13/http-observations.json)

[Run provenance and SHA-256 hashes](https://sonictoollab.com/examples/publisher-2026-11-13/results.json) · [CC0 license and scope](https://sonictoollab.com/examples/publisher-2026-11-13/README.txt) · [Download all files and the offline verifier](https://sonictoollab.com/examples/publisher-2026-11-13/publisher-examples.zip)

Unzip into one folder and run node verify.mjs with Node installed to check file hashes, encoding, number behavior and demo signatures. Use the steps above for Word layout and browser interaction.

[Cloudflare Pages: redirects](https://developers.cloudflare.com/pages/configuration/redirects/)[Cloudflare Pages: headers](https://developers.cloudflare.com/pages/configuration/headers/)

[Different result or an error? Contact the author with steps and a non-sensitive sample.](https://sonictoollab.com/contact)

---

## Try the Online Tools Mentioned in This Guide

- **[API & cURL Converter](https://sonictoollab.com/tools/curl-builder)** — Convert HTTP requests between cURL, fetch, Axios, Python, Go and PHP. Draft requests and response types from API documentation with optional AI.
- **[IP Lookup](https://sonictoollab.com/tools/ip)** — Query detailed IP info including location and ISP

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/cloudflare). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
