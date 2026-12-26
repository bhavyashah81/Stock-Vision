# Stock Vision

A React dashboard for exploring stocks, maintaining a watchlist and tracking a personal portfolio alongside charts, news and Reddit discussions.

![Stock Vision dashboard](https://github.com/user-attachments/assets/c66eed0a-315a-470c-b6ee-931e38821679)

## How to Run

```sh
git clone https://github.com/bhavyashah81/Stock-Vision.git
cd Stock-Vision
npm install
npm start
```

Open http://localhost:3000.

## Example Use Case

1. Search for a ticker such as AAPL.
2. Explore the price chart and add the ticker to your watchlist.
3. Add a sample holding to the portfolio and review its value.
4. Browse related discussions and save research notes.

The dashboard uses browser storage for personal state. Market prices, news and discussions depend on external providers, credentials and rate limits. The original Bing News integration may no longer be available. This project is a learning tool, not a trading platform or a guaranteed live market feed.

![Portfolio management](https://github.com/user-attachments/assets/e08e9e1a-ebaa-49f3-9f5f-38d0cd7a2d64)

## Technologies Used

React 18, JavaScript, Axios, Highcharts and browser localStorage. External integrations include Twelve Data, Bing News and Reddit.

## Build

```sh
npm run build
```

Do not put private API credentials in a frontend bundle or commit them to the repository. A production deployment should proxy authenticated provider requests through a backend.
