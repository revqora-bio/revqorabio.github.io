# REVQORA BIO legacy links

The [primary website](https://revqora-bio.github.io/revqora.github.io/) is the canonical destination. This repository is only for [previously published links](https://revqora-bio.github.io/revqorabio.github.io/).

Publish with GitHub Pages from main, root directory. Keep index.html and 404.html identical. The first handles the homepage and the second handles missing paths, including former article pages. Both use location.replace() to preserve the remaining path, query and fragment without adding a history entry. The destination host is fixed. With scripts disabled, use the visible homepage link.

This is a client-side redirect. GitHub Pages may return HTTP 404 for a deep link before its script runs. Crawlers that do not execute JavaScript may see that status. Paths absent from the primary site can still end in a 404 there. A true HTTP 301 would require server-side redirect support at a host controlling the source URL.
