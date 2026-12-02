# AstraHex website

Static corporate website for AstraHex, introducing Fusolar as its lifestyle brand. English first, responsive, with local fonts and assets, an accessible mobile menu, website privacy information, and contact links.

## Run locally

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open http://127.0.0.1:4173. There is no build step or package installation.

## Publish

Organization: [`Astrahex`](https://github.com/Astrahex), verified with administrator access on December 2, 2026.
Repository: [`Astrahex/astrahex.github.io`](https://github.com/Astrahex/astrahex.github.io), public.

In repository Settings → Pages choose **GitHub Actions**. Push to `main`; `.github/workflows/pages.yml` deploys only the public website files. The source PDF, internal materials, and verification screenshots are not included.

The GitHub Pages address is https://astrahex.github.io/. The intended production URL is https://astrahex.com. Canonical URLs, social metadata and the sitemap already use the intended domain.

## Domain cutover: Namecheap

The existing astrahex.com site must only be replaced after the owner confirms the cutover. Keep a copy of existing web DNS records first. Do not modify mail records (MX, SPF, DKIM, DMARC) or unrelated subdomains.

1. Confirm organization ownership, repository deployment, and the Pages preview.
2. Where available, verify `astrahex.com` in the organization's Pages settings using the specific TXT value supplied by GitHub. Never invent the verification value.
3. Set the repository Pages **Custom domain** to `astrahex.com` **before** switching DNS. A `CNAME` file is not required for an Actions-based deployment; Pages settings control the domain.
4. In Namecheap → Domain List → Manage → Advanced DNS, replace only conflicting website records at `@` and `www` with the records below. If the organization uses a different handle, replace the CNAME target accordingly.

| Type | Host | Value | TTL |
| --- | --- | --- | --- |
| A | @ | 185.199.108.153 | Automatic |
| A | @ | 185.199.109.153 | Automatic |
| A | @ | 185.199.110.153 | Automatic |
| A | @ | 185.199.111.153 | Automatic |
| CNAME | www | astrahex.github.io | Automatic |

5. Remove or replace conflicting old web AAAA/ALIAS/CNAME/URL redirect records at those same hosts, as appropriate. Keep all email records.
6. Wait for DNS validation and HTTPS certificate issuance. Enable **Enforce HTTPS**, then verify the apex, www redirect, privacy page, images, and contact links from the public site.

Reference: [GitHub custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site), checked December 2, 2026. GitHub notes DNS propagation and HTTPS availability can take up to 24 hours.

## Content and brand decisions

- AstraHex is the parent/company brand; Fusolar is the featured lifestyle brand. The root domain is a company website, with `/#fusolar` as the product entry point. A future product site can use `fusolar.astrahex.com`.
- Broader brand narrative: human-centered AI, cultural perspectives, connected digital and physical experiences. Future company expansion is expressed as ambition, not existing operations.
- Source: user-supplied November 2026 Fusolar pitch deck. Only selected product visuals and brand illustrations are used.
- Founder/team profiles, investment metrics, market projections, internal admin screenshots, deck-template text, and the original full PDF are excluded.
- Product screens are explicitly labeled concepts and in development. No App Store badges, functioning-product claims, guaranteed results, or performance comparisons are invented.
- Contact email: `contact@astrahex.com` (provided by the owner; inbox deliverability has not been tested).
- Exact legal company name remains to be supplied. Do not invent a legal suffix, registered address, D-U-N-S number, or registration jurisdiction.

## Apple enrollment follow-up

Apple requires a publicly functional organization website with substantive content and an associated domain, and separately verifies the organization's legal identity and other enrollment information. This website is not a guarantee of approval. Add the owner's confirmed legal company name to the footer/company information before using the site for organization verification, so the brand and applying entity can be clearly connected.

Reference: [Apple organization enrollment](https://developer.apple.com/programs/enroll/), checked December 2, 2026.

## Privacy and assets

The website contains no accounts, forms, analytics, advertising scripts, or payment processing. Email buttons open the visitor's email client. The website privacy notice is scoped to this site, not the future app. The final operator identity and actual email-handling practices should be reflected when supplied by the owner.

Visuals extracted from the supplied pitch deck remain subject to their owners' rights. The AstraHex geometric mark is a new site design proposal, not a representation of a registered trademark. DM Sans is distributed under the SIL Open Font License; see `assets/FONT-LICENSE.txt`. Brand assets and site content are not offered under an open-source license.
