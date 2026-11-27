# renovate-config

The inherited config the Mend-hosted Renovate app applies to every repo of this account it is installed on:
[`org-inherited-config.json`](org-inherited-config.json). Each repo's own `renovate.json` overrides it.

The app reads this file only if it is installed on this repo when the file is committed: after a new
install, push a commit that touches the file.
