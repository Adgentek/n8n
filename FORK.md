# Adgentek fork of n8n

**This is a modified copy of n8n.** It is a fork of [n8n-io/n8n](https://github.com/n8n-io/n8n), changed by Adgentek. It is not n8n's official release, and n8n GmbH does not support it.

## License

This repository keeps n8n's licenses unchanged: [LICENSE.md](LICENSE.md) (the Sustainable Use License) and [LICENSE_EE.md](LICENSE_EE.md) (the n8n Enterprise License). We use it for Adgentek's own internal business purposes. We do not sell it or host it for anyone else.

- Files with `.ee.` in the name or `.ee` in a directory name are not under the Sustainable Use License. Do not use them in production without an n8n Enterprise license, do not copy their code into other files, and do not change the license checks.
- A feature that behaves like an enterprise one must be written from scratch in non-`.ee` files, without copying `.ee` code.
- Keep every license and copyright notice, and keep this file's modified-copy notice.

## What differs from upstream

Nothing yet. List each change here when it lands.

## Working in the fork

- `master` tracks upstream plus our changes. Work on a branch and open a PR.
- `.github/workflows/` holds only our `ci.yml`, a self-contained secret scan of the commits a PR or push adds. It does not call our shared reusable workflows, because this repo is public and cannot use a private repo's. Upstream's workflows were removed because they need n8n's own infrastructure. After merging upstream, remove any that come back: `git rm -r --cached .github/workflows` then restore `ci.yml` from our last commit.
- To take upstream changes: `git remote add upstream https://github.com/n8n-io/n8n.git`, `git fetch upstream master`, merge on a branch, then open a PR.
- This repository is public. Never commit credentials, hostnames or anything internal.
