# Sats Are The Standard

A standalone, interactive Bitcoin widget that visualizes prices **priced in sats** over time.

Instead of asking "how many dollars is one bitcoin?", this tool flips the question: **how many sats does it take to buy a dollar, a coffee, or anything else?** As Bitcoin's purchasing power grows, the sat-denominated cost of goods and services falls — and this widget makes that trend visible.

Learn more at [what is bitcoin](https://www.whatisbitcoin.com).

## Live Demo

🚀 **Try it now:** https://jon-hodl.github.io/Sats-Are-The-Standard/

Or open `index.html` locally in any modern web browser. No build step or server required.

## Features

- **Inverse Bitcoin price chart** — see the USD/BTC price inverted and plotted over time
- **Sat-denominated pricing** — convert any fiat amount into its historical sat cost
- **Interactive date range** — zoom in on specific time periods
- **Standalone HTML file** — works entirely client-side with no backend
- **Bitcoin-first design** — dark theme matching the WhatIsBitcoin.com design system

## How It Works

The widget uses historical Bitcoin price data to calculate how many satoshis were required to purchase a given amount of USD at any point in time. As the bitcoin price rises, the sat cost of the same fiat amount falls — demonstrating why "sats are the standard."

## Usage

1. Clone or download this repository.
2. Open `index.html` in your browser.
3. Enter a USD amount and date range.
4. Watch the chart show how many sats that purchase required over time.

## Files

| File | Description |
|------|-------------|
| `index.html` | The complete standalone widget (HTML, CSS, and JavaScript) |
| `README.md` | This file |
| `LICENSE` | MIT license |

## Dependencies

This project loads the following libraries from CDN:

- [Chart.js](https://www.chartjs.org/) — for rendering the price chart
- [chartjs-adapter-date-fns](https://github.com/chartjs/chartjs-adapter-date-fns) — for time-series support

## Data Source

Bitcoin price data is sourced from the [Bitcoin Price Archive](https://github.com/Jon-Hodl/Bitcoin-Price-Archive).

## License

[MIT License](./LICENSE) — see the LICENSE file for full terms.

## Contributing

This is a single-file widget. Improvements, bug fixes, and design refinements are welcome via pull request.

## Author

Built by [Jon Hodl](https://github.com/Jon-Hodl) for [WhatIsBitcoin.com](https://www.whatisbitcoin.com).
