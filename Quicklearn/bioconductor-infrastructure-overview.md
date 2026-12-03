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

# Fetch site content and data for one Bioconductor release.
python3 bioc.py all --bioc 3.23

cd astro
npm ci
npm run dev -- --host 127.0.0.1
```

Open <http://localhost:4321>. The first data fetch needs internet access and
may take some time. The release number above keeps the data preparation
smaller than the default two-release run; it is an example, not necessarily
the current release.

This is a local **site preview**, not a full copy of production. Some pages
fetch live registry data, and the preview does not reproduce the Cloudflare
Worker, the complete R2 mirror, or all background services. These commands
follow the repository's documented setup; they have not been verified on a
Mac in this session.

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
