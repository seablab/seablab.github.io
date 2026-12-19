# Seabrook Lab (`lab.seabrook.co`)

Static landing hub for [lab.seabrook.co](https://lab.seabrook.co/), published from `seablab/seablab.github.io`.

Because `CNAME` is configured at this root repository (`lab.seabrook.co`), sibling Pages-enabled repositories under `seablab/` automatically publish as clean subpaths:

- `seablab/research` → `https://lab.seabrook.co/research/`
- `seablab/tornus` → `https://lab.seabrook.co/tornus/`

## Updating Research Entries

The research bibliography block inside `index.html` is delimited by `<!-- BEGIN:RESEARCH_ENTRIES -->` and `<!-- END:RESEARCH_ENTRIES -->`. Whenever a new paper or field report is added to `seablab/research`, run:

```bash
cd ../seablab-research
python3 -B tools/build_pages.py --out-dir _site --sync-hub ../seablab-hub/index.html
```

This keeps the homepage list synchronized with `/research/` without creating any build-time coupling between repositories in GitHub Actions.
