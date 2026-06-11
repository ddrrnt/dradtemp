# Decision Radar — Coming Soon

Static pre-launch landing page for **Decision Radar**, a show on decision intelligence.

- Single page (`index.html`), no build step — plain HTML/CSS/JS.
- Brand: Decision Radar design system (navy `#0A1628` + orange `#F68D1E`, DM Serif Display / Instrument Sans / JetBrains Mono).
- Two forms (launch-list signup + advertiser inquiry) deliver to **DecisionRadar@gmail.com** via [Web3Forms](https://web3forms.com).

## Form setup
Set `WEB3FORMS_KEY` in `index.html` to the access key Web3Forms emails to DecisionRadar@gmail.com.
Until a key is set, forms fall back to a `mailto:` so no submission is lost.

Served via GitHub Pages from the `main` branch root.
