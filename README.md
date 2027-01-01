# LaunchIX website

Static marketing website for [launchix.in](https://launchix.in). Built with HTML, CSS and vanilla JavaScript; no runtime server, external UI library, or build process required.

## Local preview

Run `python3 -m http.server 8080` in the repository root and open http://localhost:8080.

## GitHub Pages deployment

1. In the repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
2. Verify the domain in the GitHub account's Pages settings using its provided TXT record. Set the repository custom domain to `launchix.in` (also declared in `CNAME`).
3. Wait for the default Pages deployment to succeed before changing DNS. At the DNS provider, replace only the existing website records for the apex (@) with the GitHub Pages A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. Optionally set the corresponding AAAA records `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`. Replace old conflicting web records, not MX, SPF, DKIM, DMARC or other service records.
4. Configure `www` as a CNAME to `mahefooz.github.io`. GitHub Pages will redirect www to the configured apex domain. If proxied by a DNS provider, start with DNS-only mode while verifying and provisioning HTTPS.
5. When the DNS check succeeds, enable **Enforce HTTPS**, then test apex, www, privacy, terms and mobile navigation. Keep the previous hosting running until the new site is confirmed.

Consult [GitHub's custom domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

The site uses direct mailto links; no contact form endpoint or backend is required. The current privacy and terms text remains substantially intact, with contact details corrected. Review legal content before public launch.
