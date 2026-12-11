<div align="center">

# ₿ Cryptic
### Cryptocurrency Prices & News Dashboard

Explore cryptocurrency market data, compare coin performance, visualize historical prices, and stay informed with crypto news — all in one responsive React application.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-RTK_Query-764ABC?logo=redux&logoColor=white)](https://redux-toolkit.js.org/)
[![Ant Design](https://img.shields.io/badge/UI-Ant_Design-0170FE?logo=antdesign&logoColor=white)](https://ant.design/)
[![Chart.js](https://img.shields.io/badge/Charts-Chart.js-FF6384?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)

</div>

---

## Overview

**Cryptic** is a React-based dashboard that brings cryptocurrency market information and crypto-related news into a single interface. It uses the **CoinRanking API** for market data and historical coin information, and **NewsData.io** for news articles.

## Features

- **Market overview** — View global cryptocurrency statistics, including market capitalization, 24-hour volume, exchanges, and markets.
- **Cryptocurrency explorer** — Browse and search a list of coins with their rank, current price, market cap, and daily change.
- **Coin details** — Explore individual cryptocurrencies, their market statistics, supply information, descriptions, and useful external links.
- **Historical price charts** — Visualize coin price history with selectable time ranges using Chart.js.
- **Crypto news** — Read crypto-related articles with source information, publication time, and links to the original stories.
- **Responsive interface** — Navigate the dashboard across desktop and mobile layouts with Ant Design components.

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | React 19, Vite |
| State management & data fetching | Redux Toolkit, RTK Query |
| UI | Ant Design |
| Charts | Chart.js, react-chartjs-2 |
| Routing | React Router |
| APIs | CoinRanking (RapidAPI), NewsData.io |
| Utilities | Axios, Moment.js, Millify, HTML React Parser |

## Application Flow

```mermaid
flowchart TD
    A[React Application] --> B[Redux Store]
    B --> C[RTK Query - CoinRanking]
    B --> D[RTK Query - NewsData.io]
    C --> E[Market Overview & Coin Data]
    C --> F[Coin History]
    D --> G[Crypto News]
    E --> H[Dashboard & Coin Explorer]
    F --> I[Chart.js Visualizations]
    G --> J[News Feed]
```

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- API keys for [CoinRanking via RapidAPI](https://rapidapi.com/) and [NewsData.io](https://newsdata.io/)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ajinkya-nit/cryptic-cyrptoPricesNews-React.git
   cd cryptic-cyrptoPricesNews-React
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root:

   ```env
   VITE_CRYPTO_API_KEY=your_coinranking_rapidapi_key
   VITE_CRYPTO_NEWS_API_KEY=your_newsdata_api_key
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Main Routes

| Route | Description |
|---|---|
| `/` | Market overview, trending cryptocurrencies, and news preview |
| `/cryptocurrencies` | Search and browse cryptocurrencies |
| `/crypto/:coinId` | Individual coin statistics and historical price chart |
| `/news` | Crypto news feed |
| `/exchanges` | Placeholder page for a future exchanges feature |

## Project Structure

```text
src/
├── app/                 # Redux store configuration
├── components/          # Pages and reusable UI components
├── services/            # CoinRanking and NewsData.io RTK Query APIs
├── images/              # Application images and icons
├── App.jsx              # Application routes and layout
├── App.css              # Application styling
└── main.jsx             # React entry point
```

## API Integrations

- **CoinRanking API:** Retrieves global statistics, coin listings, individual coin details, and historical price data.
- **NewsData.io API:** Retrieves cryptocurrency-related news articles displayed in the news feed.

API requests are defined as RTK Query endpoints, allowing the UI to consume data through generated React hooks.

## Security Note

Do not commit API keys or other secrets. Keep local credentials in `.env`, add `.env` to `.gitignore`, and use placeholder values in any example environment file. **Vite variables prefixed with `VITE_` are included in the client-side bundle and can be viewed by users**; for production use, move authenticated API requests behind a backend proxy and rotate any key that has already been exposed in a public repository.

## Future Improvements

- Implement exchange listings and exchange-specific details.
- Make the news category selector filter the returned articles.
- Add pagination and more advanced coin filters.
- Add a backend proxy to keep third-party API credentials out of the browser bundle.

---

<div align="center">

**Cryptic** · Built with React, Redux Toolkit, and public cryptocurrency APIs.

</div>
