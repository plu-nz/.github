# Metrolist fork redirect on metrolist.plu.nz

- **Date:** 2026-12-04
- **Status:** Accepted.

## Context

Henrique maintains a personal fork of Metrolist, a YouTube Music client, with an Arch Linux package and an installer script. The script lives in the fork's repository, and its raw GitHub URL is long and tied to the fork's branch layout. Henrique owns `plu.nz` and chose to use it for a short install link.

## Decision

- **Not a PLUNZ product:** Metrolist is a third-party app and its fork is personal. Using a `plu.nz` hostname for it does not make it part of the PLUNZ toolbox, and it does not follow the PLUNZ stack, localization, or design decisions.
- **Hostname:** `metrolist.plu.nz` redirects to the fork. `/install.sh` goes to `https://raw.githubusercontent.com/xonha/metrolist/base/packaging/fork/install.sh`; every other path goes to `https://github.com/xonha/metrolist`. Both redirects are 302 and drop the query string, so the targets can change later without browser caching.
- **Install command:** `curl -LsSf https://metrolist.plu.nz/install.sh | sh`.
- **Implementation:** two Cloudflare Single Redirect rules in the `plu.nz` zone's `http_request_dynamic_redirect` ruleset (`metrolist_install_script`, then `metrolist_repo_redirect`), plus a proxied placeholder `AAAA metrolist 100::` record so the hostname resolves through Cloudflare. No Worker and no hosted content.

## Consequences

The zone is not managed as code, so these rules and the record exist only in Cloudflare. Rule order matters: the `/install.sh` rule must stay before the catch-all. If the fork's repository, branch, or installer path moves, update the redirect target. The redirect shares the zone's ruleset with the Passage installer rule (`passage.plu.nz`) and must not alter it.
