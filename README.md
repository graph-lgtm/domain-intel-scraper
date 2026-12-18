# Tech Stack Detector + WHOIS, DNS, SSL Lookup

Find out what a website is built with and who stands behind the domain, in one row per domain. The Actor detects the CMS, e-commerce platform, JavaScript framework, analytics, chat, payment and marketing tools from the homepage HTML and response headers, and enriches the same domain with RDAP/WHOIS registration data, DNS records (SPF, DMARC, email and DNS provider), the SSL certificate, homepage metadata and the public emails, phones and social profiles it finds.

It is a lightweight alternative to paid technology-lookup tools for lead enrichment, competitive research, security checks and domain portfolio monitoring. It reads HTML and headers directly without browser rendering, talks to the registries' RDAP servers, public DNS resolvers and the site's TLS endpoint, and needs no third-party API key. Every row carries `scrapedAt`.

**Where it runs:** [https://apify.com/graphphd/domain-intel-scraper](https://apify.com/graphphd/domain-intel-scraper) on the Apify platform. **Price:** $3 per 1,000 domains, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/domain-intel-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/domain-intel-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "domains": [
    "apify.com",
    "allbirds.com",
    "notion.so"
  ],
  "concurrency": 4
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `domains` (required) | list | prefilled: `["apify.com", "https://www.shopify.com", "notion.so"]` | Domains or URLs, one per line. Up to tens of thousands per run. |
| `includeWhois` | boolean | `true` | Registrar, creation and expiry dates, status, name servers, DNSSEC. |
| `includeDns` | boolean | `true` | A, AAAA, MX, NS, TXT, CNAME, SOA, SPF, DMARC, email and DNS provider detection. |
| `includeSsl` | boolean | `true` | Issuer, validity window, days left, SANs. |
| `includeWebsite` | boolean | `true` | Title, description, server, CDN, detected technologies, emails, phones, social links. |
| `concurrency` | integer | `5` | How many requests run in parallel. Lower it if the source starts blocking. |
| `maxResults` | integer | `10000` | Stop after saving this many rows in total. You pay per row saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per domain. Fields in the sample: `a`, `aaaa`, `cdn`, `checkedAt`, `dmarc`, `dnsProvider`, `dnssec`, `domain`, `domainAgeDays`, `domainStatus`, `emailProvider`, `emails`, `expiresAt`, `finalUrl`, `generator`, `hasDmarc`, `httpStatus`, `language`, `metaDescription`, `mx`, `nameservers`, `ns`, `phones`, `poweredBy`, `rdapServer`, `registeredAt`, `registrableDomain`, `registrar`, `registrarAbuseEmail`, `registrarIanaId`, `server`, `soa`, `social`, `spf`, `sslDaysLeft`, `sslIssuer`, `sslNotAfter`, `sslNotBefore`, `sslProtocol`, `sslSans`, `sslSubject`, `sslValid`, `technologies`, `title`, `txt`, `updatedAt`, `verifications`, `whoisError`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: public RDAP/WHOIS, DNS, TLS and homepage data. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
