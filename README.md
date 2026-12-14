# Mark Shaw

Calgary, Canada. I run a Canadian web hosting company, and I do independent security research on the open-source software the hosting industry runs on.

Contact for security reports: github@markshaw.ca

## Security research

### Vendor confirmed or fixed

- **Dolibarr 24.0.4**: REST API ticket reads returned staff-private messages to external users on their own company tickets. Confirmed by the Dolibarr security team. Fix merged in [PR #43742](https://github.com/Dolibarr/dolibarr/pull/43742), shipping in 24.0.5. Credited in the PR.
- **Avril and AgencyUp WordPress themes**: an authenticated AJAX action with no nonce and no capability check before install could install the theme companion plugin. Lab proven in Avril and confirmed by ThemeAnsar for AgencyUp. Fixed in AgencyUp 1.47.
- **osTicket 1.18.4**: two narrow token expiry paths. Confirmation tokens had no expiry check, and a reset session started with a valid token was not properly rechecked at password change. Vendor confirmed and fixed in v1.17.9 and v1.18.5.
- **TeamPass**: data classification endpoints ignored per-item restrictions, so a signed-in folder member excluded from an item could read or change its classification. Published as [GHSA-xwqw-84jc-7mvr](https://github.com/nilsteampassnet/TeamPass/security/advisories/GHSA-xwqw-84jc-7mvr), medium, fixed in 3.2.5.0. Credited as reporter.
