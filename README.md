# genomi-exploration-20260613

This repo is a learning experiment by Steven Li based on [exon-research/genomi](https://github.com/exon-research/genomi).

It is not affiliated with the original project. It records one day's experiment with the codebase.

## What's different from upstream

- Added a `preflight_check()` function in `scripts/_install_for_agents_downloads.py`. It checks Python version (3.10+), pip availability, and git availability, and prints a warning for each missing item.
- Called that function at the top of `main()` in `scripts/install_for_agents.py`, before any installation step runs.
- Two files modified, roughly 30 lines added (net diff).

## Status

This repo is not maintained. Issues filed here will not be addressed. If you want the maintained version of the project, use [the upstream repo](https://github.com/exon-research/genomi).

If something here is useful, port it upstream yourself or open an issue on the upstream repo with a link to this work.

The original project workflow files are stored in `UPSTREAM_WORKFLOWS_DISABLED/` for reference. They are not active in this snapshot.

## License

The original LICENSE file is preserved verbatim in this repository.

## Upstream attribution

Original project: exon-research/genomi
Upstream commit at fork time: f65ec367011f8c8de60d2d006ad8aa2a1d88bb66
