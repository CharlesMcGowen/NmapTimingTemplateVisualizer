# Security Tools Hub

A collection of static browser-based security utilities and reference articles. All interactive tools run client-side in HTML, CSS, and JavaScript with no backend server required.

## Included Tools

- **Hub** (`index.html`): Landing page linking to each tool and article, with shared font-size controls (`css/font-size-control.css`, `js/font-size-control.js`).
- **Nmap Timing Template Visualizer** (`nmap_generator/`): Interactive pages for Nmap `T0`-`T5` timing templates, host discovery, evasion, and scripting (`index.html`, `timing.html`, `host-discovery.html`, `evasion-and-firewall-bypassing.html`, `scripting-and-automation.html`).
- **Hashcat Mask Generator** (`hashcat_generator/`): Browser-based mask builder, pattern analyzer, and wordlist helper for Hashcat command generation.
- **OSINT Intelligence Report Generator** (`osint_tool/`): Client-side form and report generator with SpiderFoot source metadata (`js/spiderfoot-sources.json`).
- **PowerShell Dashboard** (`powershell_dashboard/index.html`): Browser reference page for PowerShell commands and views.
- **da signature parser** (`DaSignatureParser/`): Client-side SIEM rule parser, validator, analyzer, and converter.
- **Blog** (`blog/`): Static writeups on GCP Elasticsearch setup and detecting fake recruiters.

## Local Usage

Serve the repository root with any static HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` in a browser.

## Client-Side Security Posture

`index.html` sets a restrictive `Content-Security-Policy` meta tag:

```text
default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'none'; object-src 'none'; base-uri 'self';
```

That policy blocks outbound network requests (`connect-src 'none'`), inline script execution, and plugin objects on the landing page.

## License

MIT License. See [LICENSE](LICENSE).
