# Corporate Finance Intelligence

Two-page Power BI portfolio for a fictional operating company. All data is synthetic. The silver-blue and champagne background follows the supplied design references, cleaned of baked-in data so that visuals are native and editable.

[Download the Power BI Desktop report (.pbix)](Corporate-Finance-Intelligence.pbix) · [Download the editable source and test package](Corporate-Finance-PBIP-Source.zip)

- **Executive Overview:** operating revenue, costs, profit and margin; P&L snapshot; revenue vs budget; unit profitability; cash and collections.
- **13-Week Cash Flow & Debt:** weekly cash flows and closing cash; debt service, four upcoming invoices, liquidity floor, runway, and a scenario that shifts expected receipts two weeks without moving confirmed receipts.

## Preview

![Executive overview, offline draw using synthetic fixtures](executive-preview.png)

![Cash forecast, offline draw using synthetic fixtures](cash-flow-preview.png)

## Desktop validation

The Windows project opened and refreshed from its embedded data. The report displayed November revenue of **$237,670** and profit of **$89,350**. Switching to delayed collections changed week-13 cash from **$238,650** to **$214,250**, and weeks under the **$225,000** reserve from **0** to **5**. The PBIX is a Power BI Desktop Save As export containing the imported model and Deneb visual. The previews above are fixture-backed Vega renders, not Desktop screenshots.

Open the PBIX with Power BI Desktop for Windows. A local installation that blocks custom visuals may need Deneb enabled. This is not a production financial model. No employer, client or production data is included.