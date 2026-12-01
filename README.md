# Mark Shaw

Calgary, Canada. I run DotMoose, a Canadian web hosting company, and I do independent security research on the open-source software the hosting industry runs on.

## Security research

I find, validate, and privately report vulnerabilities in widely used open-source software. Every finding below was reproduced on a local install before it was reported. Contact for security reports: github@markshaw.ca

### Confirmed and fixed

- **Dolibarr 24.0.4**: REST API ticket reads returned staff-private messages to external users. Confirmed by the Dolibarr security team; fix in [PR #43742](https://github.com/Dolibarr/dolibarr/pull/43742), shipping in Dolibarr 24.0.5, with reporter credit in the pull request.
- **AgencyUp WordPress theme (ThemeAnsar)**: an unguarded AJAX action let any logged-in low-privilege user install the theme's companion plugin, and let a cross-site request install and activate it with an administrator's cookies. The same handler shipped in a 14-theme family. Confirmed and fixed by the vendor; patched release 1.47 on the way, and the sibling themes are being audited and fixed the same way.

### Published

- **phpBB 3.3.19**: remote avatar upload follows redirects to internal addresses (SSRF). The vendor closed the report as out of scope for their program. Full write-up and the direct CVE request to MITRE (tracking CAN-2026-2045994): [security-disclosures](https://github.com/gitupofftheflooranddosomework/security-disclosures)

### In coordinated disclosure

Further validated reports are currently with the maintainers of GStreamer, PrestaShop, OpenCart, SuiteCRM, Mautic, TeamPass, phpMyAdmin, Exim, CyberPanel, osTicket, GLPI, phpList, and Moodle, including five GitHub advisories where reporter credit has been accepted. Details will be added here as fixes ship.
