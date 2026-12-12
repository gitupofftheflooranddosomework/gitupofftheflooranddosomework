# Mark Shaw

Calgary, Canada. I run a Canadian web hosting company, and I do independent security research on the open-source software the hosting industry runs on.

Contact for security reports: github@markshaw.ca

## Security research

This list was cut back on December 11, 2026 after an evidence audit.

It now names only vendor confirmed, advisory accepted, or fixed work. Pending reports and their technical details are not listed. Known CVE patch lag is not a discovery credit.

An earlier version listed pending and weak items beside real ones, used inflated counts, and claimed every finding was reproduced on a local install. That methodology claim was false. Some work used harnesses, stubs, copied logic, or source reading. I am not keeping credits the evidence does not support.

### Vendor confirmed or fixed

- **Dolibarr 24.0.4**: REST API ticket reads returned staff-private messages to external users on their own company tickets. Confirmed by the Dolibarr security team. Fix merged in [PR #43742](https://github.com/Dolibarr/dolibarr/pull/43742), shipping in 24.0.5. Credited in the PR.
- **Avril and AgencyUp WordPress themes**: an authenticated AJAX action with no nonce and no capability check before install could install the theme companion plugin. Lab proven in Avril. ThemeAnsar received the full AgencyUp report on November 30, 2026 and confirmed it. Twelve other themes were source checked only. I have no proof here that AgencyUp 1.47 shipped or that sibling themes were fixed.
- **osTicket 1.18.4**: two narrow token expiry paths. Confirmation tokens had no expiry check, and a reset session started with a valid token was not properly rechecked at password change. Vendor confirmed and fixed in v1.17.9 and v1.18.5.

### Corrections and withdrawals

- **phpBB remote avatars**: known, off by default, out of scope for the vendor program, removal planned, and image limited. MITRE tracking CAN-2026-2045994 is not a CVE. This is not a security credit. Corrected write-up: [security-disclosures](https://github.com/gitupofftheflooranddosomework/security-disclosures).
- **UpdraftPlus**: withdrawn as a vulnerability. The vendor was right. The report needed an administrator to scan or restore an attacker authored, untrusted backup, which already assumes the kind of compromise that makes the claim invalid. At most it was output escaping hardening.
- **WooCommerce order item type confusion**: withdrawn. An authorized order editor can already set the same line name and totals through the normal API. A separate follow-up remains pending and is not claimed here, with no technical detail.
- **CyberPanel AI scanner**: CVE-2026-142507 was assigned to other researchers. It is not my CVE.
- **AlmaLinux 9 rsync 3.2.7**: wrong and withdrawn. The fixes ship inside the package patch tarball, which I verified after AlmaLinux pointed it out.
- Other pending, weak, unverified, and known CVE items that used to be listed here have been removed. Removal is not a claim that every pending report is false. It means they do not belong on a public credit list.
