# CostCompass

**See what really changes your purchase costs: supplier prices or exchange rates.**

CostCompass is a Power BI dashboard for companies that buy in foreign currencies. It turns a simple
list of purchase lines into cost, currency risk and quoting insight, in OMR, AED, QAR, SAR or USD.

## The questions it answers
- Did costs rise because suppliers charged more, or because the currency moved?
- What does each item cost after freight, insurance and duty?
- How much currency buffer should a new quote carry?
- Which currencies push your costs up or down?
- Can these numbers be trusted?

## Dashboard pages

### 1. Overview
Total spend, the supplier price effect, the currency effect and the change against the previous period.
A bridge chart shows what moved the cost, an item chart splits price from currency, and a monthly view
shows the spend trend. **Built for:** a quick management view and the start of supplier talks.

![Overview](screenshots/01-overview.png)

### 2. Landed Cost
Goods value, add-on costs and landed cost, per item and per unit. Freight, insurance, duty and other
costs are shared across a shipment's items by goods value. **Built for:** pricing and margin decisions
based on the delivered cost, not the invoice price.

![Landed Cost](screenshots/02-landed-cost.png)

### 3. Quote Safety
Pick a supplier currency, days to payment, confidence level, target margin and history length. The page
shows a recommended buffer, how far the currency can move before the margin is gone, how often history
went beyond that, and the worst past move. **Built for:** safer quotes. It works from exchange-rate
history alone, without purchase data.

![Quote Safety](screenshots/03-quote-safety.png)

### 4. Currency Pulse
Currency movements weighted by your own purchases: strongest and weakest currency, share of spend in
floating currencies, a currency index, and each currency's contribution. **Built for:** knowing which
exposure deserves attention.

![Currency Pulse](screenshots/04-currency-pulse.png)

### 5. Data Quality
Share of clean rows, rows converted to the base currency, rows to review with the reason, and the date
of the newest published rate. **Built for:** trust. Problems are listed instead of hidden.

![Data Quality](screenshots/05-data-quality.jpg)

## Value
- Separates supplier price changes from currency changes.
- Shows the true delivered cost of each item.
- Replaces guesswork in quote buffers with historical evidence.
- Lets you check the data behind every report.

## How it works
1. A small local Python service collects daily ECB reference rates (through Frankfurter) and the official
   Gulf currency pegs, from 2008 onward. Weekends and holidays carry the last published rate and are
   marked as such. It refreshes hourly, and stops serving rates that are too old.
2. Power BI reads those rates and your Excel purchase file.
3. The data model converts, allocates and compares the costs.

**Technical summary**
- Power BI: 5 pages, 111 DAX measures, automatic data quality checks, selectable base currency.
- Python: FastAPI service, two main scripts, one-click start on Windows.
- Floating currencies: CNY, EUR, INR, JPY, GBP, TRY. Pegged: OMR, AED, QAR, SAR, USD.
- Your purchase file stays on your computer.

*Rates are reference rates, not bank rates. Buffers describe past movements and are not a forecast.
Screenshots use sample data with invented prices.*

## Buy CostCompass
The dashboard template and source code are not included in this repository.

The package includes:
- **One year of free support**
- **Data preparation help**, if needed
- **Exchange-rate sources that can be changed** on request

Branding with your company's colours, logo and style is available at an additional cost.

For pricing, a demo or questions:
- **Email:** `matin.samavatian@gmail.com`
- **Phone:** `+98 930 184 5807`
