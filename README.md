# Contact Center Leadership Toolkit

A dependency-free, browser-based collection of six calculators for contact center and service operations leaders.

## Run locally
Open `index.html` in a desktop browser. No installation, API key, account, or server needed. Example inputs are fictional. Change the inputs to model your scenario; export a CSV or print the current calculator.

## Deploy with GitHub Pages
1. Create a **new** repository called `contact-center-toolkit`. Use a public repository for free GitHub Pages hosting only if you are comfortable sharing the source and site. Keep the repository private while developing if preferred.
2. Upload `index.html` and `README.md` to the root of the repository and commit to `main`.
3. In repository Settings → Pages, select **Deploy from a branch**, `main`, `/ (root)`, then Save.
4. Once deployed, open the site URL shown in Settings → Pages.

GitHub documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Volume period (version 1.1)
AHT and AI calculators accept monthly, quarterly or annual contact volumes. The entered number stays unchanged when you switch periods; it is interpreted using the selected period. Annual projections assume constant contact volume and performance (monthly × 12, quarterly × 4). Selected-period hours and benefits are shown alongside annual results. FTE capacity and AI ROI/costs remain annualized; CSV exports include the selected period.

## Calculators
- Inbound voice staffing: Erlang C, service level, occupancy, ASA, shrinkage
- AHT and capacity value
- Shrinkage and interval scheduling
- Attrition and replacement expense
- Onshore/BPO cost comparison
- AI automation benefit, ROI and payback

Each calculator explains assumptions. Models are illustrative, not a WFM system or a financial forecast. FTE capacity is not guaranteed cash savings; validate service and cost assumptions. Erlang C assumes a steady single queue, random arrivals, exponentially distributed handling times, no abandonment. Reference: https://www.resolutionindex.com/tools/erlang-c-calculator

All calculations run locally in the browser. No inputs are sent to a server or stored by the application. Exported CSVs and printouts may contain sensitive inputs, so use synthetic or approved data for demos.

## Next steps
Add scenario comparison, multiqueue interval planning, sensitivity analysis and more operational scorecard tools. Validate against actual WFM outputs before operational use.
