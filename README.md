# Domain lists for Cloudflare Gateway

This study fork of [mrrfv/cloudflare-gateway-pihole-scripts](https://github.com/mrrfv/cloudflare-gateway-pihole-scripts) shows how Node.js processes Pi-hole-style lists. The useful distinction is between parsing a line of text and changing a remote DNS policy.

![The parser skips comment lines, normalizes domain names, and checks their format.](assets/portfolio-motion.svg)

## Trace a list entry

1. [`download_lists.js`](download_lists.js) keeps allowlist and blocklist input separate.
2. [`lib/utils.js`](lib/utils.js) defines the comment and domain checks. For example, a line beginning with `#` is a comment.
3. [`lib/helpers.js`](lib/helpers.js) defines `normalizeDomain`. The [list processor](cf_list_create.js) checks the resulting name before using it.

**Does a valid domain mean a site is safe?** The check only tests the format of a name. It makes no judgment about a site's content or reputation.

## Scope and license

Read the files directly for this example. The [default start script](package.json) can delete and recreate remote lists and rules. No account access is needed to follow the code. This fork provides no managed filtering service.

The original scripts are by mrrfv and contributors. The [MIT license](LICENSE) applies.
