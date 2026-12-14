# LYVOTRA Flight Price Index

Cheapest round-trip fares found per route and per month, for 62 routes from Tel Aviv (TLV), London (LHR), Paris (CDG) and New York (JFK), covering departures from December 2026 to November 2027.

- **Source:** [LYVOTRA](https://lyvotra.com) — free flight, hotel and car rental comparison. Fares come from the Aviasales search cache (via Travelpayouts).
- **Live page and charts:** https://lyvotra.com/en/data/flight-prices/
- **Always-current CSV:** https://lyvotra.com/data/flight-price-index.csv (refreshed monthly)
- **Also on Kaggle:** https://www.kaggle.com/datasets/nivkennedy/lyvotra-flight-price-index-2027
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, please credit "LYVOTRA Flight Price Index (lyvotra.com)".

## Columns

| column | meaning |
|---|---|
| origin | departure airport (IATA) |
| destination | arrival airport (IATA) |
| month | departure month (YYYY-MM) |
| cheapest_round_trip_usd | cheapest round trip found for that month, in US dollars |
| departure_date / return_date | dates of that cheapest fare |
| airline | airline code (IATA) of that fare |
| cheapest_nonstop_round_trip_usd | cheapest non-stop round trip, if any |
| fares_found | number of cached fares found for the route and month |
| nonstop_fares_found | how many of them were non-stop |
| checked_on | date the cache was read |

## Notes and limits

- These are cached search results, not live prices. The final price is set by the airline or agency.
- A month with few fares_found is less reliable than a month with many.
- Prices are for one adult, economy, in USD.
- Snapshot in this repository: checked on 2026-12-12. For newer data use the live CSV above.

## How to cite

> LYVOTRA Flight Price Index, https://lyvotra.com/en/data/flight-prices/ (CC BY 4.0)
