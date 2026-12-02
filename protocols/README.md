# CUB protocol library

The library lives in the Ursa website repository. Its pages use relative URLs so the same files work at the root of protocols.ursalabs.ai and at www.ursalabs.ai/protocols/.

## Review a contribution

The contribution editor keeps drafts on the contributor's device. The contributor chooses whether to open a public GitHub issue and share their method with maintainers.

For an accepted method, publish the reviewed YAML in its source repository. Copy that exact revision into files/ with its license notice. Add its title, stable slug, category, equipment, materials, method stages, validation notes and pinned source URL to data/catalog.js. Keep offline fixtures explicitly identified. The revision date is the source snapshot date.

Regenerate the pages from the website repository root.

```sh
node protocols/build.mjs
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/protocols/ to review your changes. Include the generated library index, method pages and sitemap in the website commit. GitHub Pages serves the committed files. The Vercel project ursa-cub-protocols serves these same published pages through the routes in scripts/protocols-domain/vercel.json. Catalog updates reach both addresses through the normal website release. Only changes to the domain routing need a separate Vercel deployment.
