# Mark Shaw

Calgary, Canada. I run DotMoose, a Canadian web hosting company, and I do independent security research on the open-source software the hosting industry runs on.

Contact for security reports: github@markshaw.ca

## Security research

Every finding below was reproduced on a local install before it was reported. Statuses are updated as vendors respond.

- **Dolibarr 24.0.4**: REST API ticket reads returned staff-private messages to external users. Status: confirmed by the Dolibarr security team. Fix merged in [PR #43742](https://github.com/Dolibarr/dolibarr/pull/43742), shipping in 24.0.5. Credited in the PR.
- **AgencyUp WordPress theme, and 13 sibling themes**: an AJAX action with no nonce and no capability check installs the theme's companion plugin; a cross-site request with an admin's cookies installs and activates it. Status: confirmed by ThemeAnsar, fixed in AgencyUp 1.47. The other theme shops have the report.
- **phpBB 3.3.19**: remote avatar upload follows redirects to internal addresses (SSRF). Status: vendor closed it as out of scope. Write-up published in [security-disclosures](https://github.com/gitupofftheflooranddosomework/security-disclosures). CVE requested from MITRE, tracking CAN-2026-2045994.
- **GStreamer gst-plugins-bad (MXF demuxer)**: out-of-bounds read and NULL dereference when seeking in crafted MXF files. Status: reported in a confidential issue. A core maintainer has it assigned, with a security label.
- **AlmaLinux 9 rsync 3.2.7**: I reported on Dec 1 that the October 2026 rebase appeared to drop the security fixes for three known CVEs. AlmaLinux showed the fixes ship inside the package's patch tarball, and I verified that myself on Dec 5: the report was wrong and I have withdrawn it.
- **Ubuntu 24.04 PHP 8.3.6**: Ubuntu's backport of CVE-2025-1218 (MySQLnd packet overreads) fixed two of the three spots upstream patched and missed the handshake parser, so a malicious MySQL server can make PHP read past the end of a network packet. Proven with a fake server against a sanitizer build of the exact Ubuntu source. Four smaller missing filter and phar backports were proven on the shipped binary in the same audit. Status: reported to the Ubuntu security team.
- **sudo (Ubuntu 24.04 and AlmaLinux 9 builds)**: the two 2025 sudo CVEs are genuinely fixed in both builds, but three authentication checks upstream has fixed only in unreleased code are still missing, including a conditional bypass of the shipped CVE-2025-32462 fix and two ways a password prompt gets skipped entirely. All three proven in a local lab against a control build. Status: reported to the sudo maintainers, Ubuntu security team copied on the noble side.
- **aaPanel 8.29.0**: a restricted panel sub-account can read any file on the server, including /etc/shadow, the panel's own API token config, and other tenants' site configs. The download handler only blocks paths containing "..", so absolute paths pass straight through, and the sub-account permission system allows that route by default. It is the same class the vendor fixed before, with the absolute-path form left open. Status: reported to the aaPanel security team.
- **WooCommerce 11.3.1**: the November security fix added an order item type check to the old REST API only. The newer API versions never got it, so a shop manager can overwrite a product line's name and total through the fee lines and drive an order total negative. Status: reported to the vendor.
- **Duplicator 5.2.0**: the installer writes its live security tokens to a plain text file at a web address derived from the archive filename. Anyone who learns the archive name can fetch the tokens and pass the installer's security check. Status: reported to the plugin authors through the WordPress plugin team.
- **BackWPup 5.7.9**: the backup job restart path runs before the login token check, so anyone can restart a stalled backup job with no account at all. Status: reported to the plugin authors through the WordPress plugin team.
- **PrestaShop 9.2.1**: the legacy webservice returns password hashes, customer secure keys, and live password-reset tokens on GET requests. Status: reported. Vendor assessment in progress. CVE requested.
- **OpenCart 4.1.0.4**: oc_get_ip() trusts forwarding headers from anyone, which defeats the customer login lockout and the API IP whitelist. Status: GitHub advisory [GHSA-82fc-97r7-r3ch](https://github.com/opencart/opencart/security/advisories/GHSA-82fc-97r7-r3ch), in triage.
- **SuiteCRM 7.15.2**: the REST get_relationships call returns records from modules the caller is denied access to. Status: GitHub advisory [GHSA-jc6c-xhx3-7q4v](https://github.com/SuiteCRM/SuiteCRM/security/advisories/GHSA-jc6c-xhx3-7q4v), in triage.
- **Mautic 7.2.3**: the REST API file endpoints run with no authorization checks. Status: GitHub advisory [GHSA-7pc2-8xc4-fmpw](https://github.com/mautic/mautic/security/advisories/GHSA-7pc2-8xc4-fmpw), in triage.
- **Mautic 7.2.3**: the GrapesJs builder file manager runs with no authorization checks. Status: GitHub advisory [GHSA-hvh9-gx3c-4xjv](https://github.com/mautic/mautic/security/advisories/GHSA-hvh9-gx3c-4xjv), in triage.
- **TeamPass 3.2.4.6**: the data classification handlers ignore per-item restrictions. Status: GitHub advisory [GHSA-xwqw-84jc-7mvr](https://github.com/nilsteampassnet/TeamPass/security/advisories/GHSA-xwqw-84jc-7mvr), in triage.
- **phpList 3.6.17**: a restricted admin can rewrite and re-target any campaign through the storemessage action. Status: reported to the phpList security team.
- **Moodle 5.3.1**: the mod_data mapping webservice returns database activity data with no capability check. Status: reported through Moodle's security process.
- **osTicket 1.18.4**: password reset tokens stay valid past their expiry in one code path. Status: vendor confirmed and fixed in v1.17.9 and v1.18.5, reporter credit retained.
- **GLPI 12.0.2**: the legacy REST API stops validating search criteria after the first nested group. Status: reported to the GLPI security team.
- **CyberPanel 3.0**: the backup destination form builds a server path from an unvalidated field, allowing path traversal. Status: reported to the CyberPanel security team.
- **CyberPanel 3.0**: the AI scanner live-progress endpoint answers without any login. Status: reported to the CyberPanel security team.
- **phpMyAdmin 5.2.3**: SQL injection through the ORDER BY direction and LIMIT handling in table operations. Status: reported to the phpMyAdmin security team.
- **Exim 4.99.1**: the fix for CVE-2025-67896 is incomplete; the ACL code trusts a stored length field it never checks. Status: reported to the Exim security team.
- **Graphene WordPress theme 2.9.6**: the settings reset AJAX action checks the user's role but never checks a nonce, so a cross-site request from a logged-in admin's browser deletes all theme settings. Status: Wordfence closed it as out of scope for their bounty program (it needs an admin account). The full report is going to the theme author directly.
