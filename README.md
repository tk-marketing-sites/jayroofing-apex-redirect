# jayroofing-apex-redirect

Temporary redirect from the bare domain jayroofingwiltshire.com to https://www.jayroofingwiltshire.com, preserving path, query and hash.

This exists only because the domain's nameservers cannot yet be switched. Once the bare domain is served by the same host as www, this repository can be unpublished and the four apex A records removed.

Rollback: remove the four apex A records at the domain registrar, then disable Pages on this repository.
