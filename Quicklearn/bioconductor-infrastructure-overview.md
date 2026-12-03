# Bioconductor website infrastructure

This note summarizes the architecture documented in
[`vjcitn/bioc-infrastructure`](https://github.com/vjcitn/bioc-infrastructure)
and the related [`seandavi/bioc-website`](https://github.com/seandavi/bioc-website)
repository. It describes the repositories' documented design, not an
independent inspection of production services.

## How the website is built and served

**Astro** is the static-site framework, not a separate service called Astra.
The website renderer and its data pipeline live in `bioc-website`; the
infrastructure repository contains the edge-serving layer, registry, and
other supporting services.

1. **Collect inputs.** A Python pipeline gathers prose and assets from the
   existing [Bioconductor website repository](https://github.com/Bioconductor/bioconductor.org),
   package metadata from r-universe and package tarballs, and other data from
   supporting sources. Newer pages can also use the registry data plane.
2. **Render pages.** Astro turns those inputs into static HTML and assets.
   The pipeline writes data into `astro/data/`, the interface between data
   collection and rendering.
3. **Publish builds.** GitHub Actions builds the site from a stored data
   snapshot and publishes versioned builds to Cloudflare R2. Pull requests
   can also publish preview builds. A pointer identifies the selected build.
4. **Serve requests.** A Cloudflare Worker routes requests to content in R2,
   handles redirects and caching, and can serve the mirrored legacy site for
   routes not using the new build.
5. **Keep content fresh.** Scheduled jobs refresh the data snapshot and
   mirror the legacy docroot into R2. The registry tracks package builds and
   decides which artifacts propagate.

The migration is incremental: edge delivery and the transition from legacy
pages to Astro-rendered pages are separate concerns. The repository
documentation describes a mixture of generated and mirrored content, rather
than a complete replacement of every legacy route.

## Try the website locally on a Mac

The simplest way to explore the rendered site is to clone **`bioc-website`**,
which is separate from `bioc-infrastructure`. Install Git, Python 3, and
Node.js 22 first, then run:

```bash
git clone https://github.com/seandavi/bioc-website.git
cd bioc-website

# The pipeline needs PyYAML; a virtual environment avoids system-Python limits.
python3 -m venv .venv
.venv/bin/pip install pyyaml

# Fetch site content and data for one Bioconductor release.
.venv/bin/python bioc.py all --bioc 3.23

cd astro
npm ci
npm run dev -- --host 127.0.0.1
```

The first data fetch needs internet access and may take some time. The release
number keeps data preparation smaller than the default two-release run; it is
an example, not necessarily the current release.

### Which URLs work

In the dev server the home page is served at **`/index`**, not `/`, so
<http://127.0.0.1:4321/> returns **404**. Use:

- <http://127.0.0.1:4321/index>
- <http://127.0.0.1:4321/about/index>

The astro build is configured to emit `<slug>.html` files, and the production
Cloudflare Worker maps `/` and trailing-slash URLs to `index.html`; the dev
server does not. Package pages (for example `/packages/3.23/...`) exist only
if the package-data steps (`bioc.py packages` and `bioc.py tree`, run by
`bioc.py all`) succeeded.

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `ModuleNotFoundError: No module named 'yaml'` | PyYAML is missing, so the prose-content step fails and no pages are generated. Install it in a virtual environment as above. System `pip install` may be blocked by PEP 668. |
| Dev server error `missing site data ... pages.json` (HTTP 500) | The content step has not run. Run `bioc.py content` (or `all`), then restart the dev server. |
| Every URL 404s, including `/index` | Content was generated after the server started. Restart `npm run dev`. |
| `/` or `/about/` returns 404 | Expected in dev; use `/index` or `/about/index`. |
| Warnings such as `bad sidecar ... found character '\t'` | Malformed YAML in a few upstream pages; they are skipped and the rest are generated. |

Observed during testing: with only the prose content generated (no package
data), `npm run build` failed in the `help/search` page. This was not
investigated further, and `build` plus `preview` has not been verified with
full data. `npm run dev` is the verified path (tested on Linux with prose
content generated: 519 of 537 pages renderable).

This is a local **site preview**, not a full copy of production. Some pages
fetch live registry data, and the preview does not reproduce the Cloudflare
Worker, the complete R2 mirror, or all background services. These steps were
tested on Linux, not macOS.

## Explore the infrastructure repository

The [registry development instructions](https://github.com/vjcitn/bioc-infrastructure/tree/main/packages/registry#development)
describe starting its Worker locally with `npm run dev`. The
[edge contributing guide](https://github.com/vjcitn/bioc-infrastructure/blob/main/packages/edge/CONTRIBUTING.md)
describes exercising edge routing and sync logic without Cloudflare
credentials. These are individual components, not a one-command local
deployment of the entire production stack.

## Further reading

- [Website renderer and pipeline](https://github.com/seandavi/bioc-website)
- [Infrastructure overview](https://github.com/vjcitn/bioc-infrastructure)
- [Edge Worker and legacy mirror](https://github.com/vjcitn/bioc-infrastructure/tree/main/packages/edge)
- [Package registry](https://github.com/vjcitn/bioc-infrastructure/tree/main/packages/registry)
