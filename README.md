# CapitalCompass

**Research with context. Decide with care.**

CapitalCompass is an open-source Python personal-finance research agent with a
local web UI and CLI. This repository hosts its static landing page, not the
application or a hosted investment service.

- [Visit the website](https://limingchen-restart.github.io/capital-compass-public/)
- [Browse the public application source](https://github.com/limingchen-restart/capital-compass)
- [Follow the Windows setup guide](https://github.com/limingchen-restart/capital-compass#run-on-windows)
- [Explore the architecture](https://github.com/limingchen-restart/capital-compass/blob/main/ARCHITECTURE.md)

The application source is now public under
[Apache-2.0](https://github.com/limingchen-restart/capital-compass/blob/main/LICENSE).
No access request, invitation or manual approval is needed to browse or clone it.
This replaces the previous private-repository access-request process.

## Current application

- Local, tool-capable Ollama models, with model changes between messages.
  Remote inference is currently disabled; external research tools can still
  contact network services.
- Six progressively loaded skills for financial profiles, portfolio analysis,
  investment research, buy/sell decision support, retirement planning and news.
- Yahoo Finance research, SEC filings/company facts, FRED indicators and optional
  Tavily search, with cited evidence, assumptions, risks and data dates.
- Confirmed, dated manual financial records through a JSON editor, plus optional
  read-only Plaid holdings. Manual and broker records are not automatically merged.
- Deterministic calculations for allocation, gains, retirement scenarios,
  illustrative US capital-gains estimates, valuation and performance.
- Exact-call approval or denial for protected tools, optional per-message source
  preapproval, live SSE execution updates, Stop, and recoverable checkpoints.
- Encrypted sensitive stored fields, OS credential storage, a separate financial
  decision journal and opt-in monitoring.

The [application README](https://github.com/limingchen-restart/capital-compass#readme)
is the detailed setup and capability reference. Python 3.12 or newer is required.

## Scope, privacy and financial risk

**No trades, money movement, tax filing or tax-document download workflow.**
Suggestions and illustrative calculations are research aids, not orders,
suitability determinations, professional financial/legal/tax advice or guarantees.
AI output and market data may be inaccurate, incomplete or outdated. Investing
involves risk of loss.

Model licenses, provider credentials, broker permissions and market-data rights
remain separate from the project license. Read the application's
[financial-risk notice](https://github.com/limingchen-restart/capital-compass/blob/main/src/capital_compass/static/FINANCIAL_RISK_NOTICE.md)
and [privacy notice](https://github.com/limingchen-restart/capital-compass/blob/main/src/capital_compass/static/PRIVACY_NOTICE.md).
Deleting a chat does not delete separate financial records or journal entries.
Do not post credentials, account numbers, holdings, tax records or other private
personal information in public issues or pull requests.

## Contributing

For application changes, fork or create a feature branch in the
[application repository](https://github.com/limingchen-restart/capital-compass),
then open a pull request targeting `main`. For website changes, use a feature
branch and pull request in this repository. No access-request form is needed.

## Publishing

The site is plain HTML/CSS in [index.html](index.html), with no build step,
JavaScript, external fonts, analytics or signup backend.

GitHub Pages is published from `main`, `/(root)` under **Settings > Pages >
Build and deployment > Deploy from a branch**. Merge a reviewed website PR into
`main`, then check the Pages deployment and the live site. Publish only website
files; never copy chat databases, credentials or financial records into this
repository.

### Local preview

This serves only the static website, not the CapitalCompass application:

```powershell
Set-Location "C:\Code\capital-compass-public"
python -m http.server 8001 --bind 127.0.0.1
```

Open http://127.0.0.1:8001/ and stop the server with Ctrl+C when finished.
Choose another unused port if necessary; do not stop another application to
preview this page. GitHub Pages serves the published site without a local server.
