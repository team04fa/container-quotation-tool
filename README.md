# Container Trucking Quotation Tool

An Excel-based tool that calculates the cost of container trucking routes and produces customer quotes, built for small and mid-size logistics teams that still price trips by hand.

> All data in this repository is **fictional sample data**. No real customer prices or personal information is included.

## Why this project

In container trucking, a dispatcher often has to quote dozens of routes a day: port to warehouse, warehouse to port, empty container returns, and so on. Doing this by hand is slow and easy to get wrong, especially when the fuel price changes and every route has to be recalculated.

This tool puts the whole calculation in one workbook so a quote can be produced in seconds and updated in one place.

## What it does

- Calculates the cost of each route from its main components:
  - Fuel (distance x fuel consumption norm x fuel price)
  - Electronic toll fees (ETC)
  - Loading / unloading (handling) fees
  - Driver wages (varies with distance)
  - Driver meal allowance
- Shows two fuel consumption norms (L/100 km) side by side so the user can compare the result.
- Changes the fuel price in **one single cell** and updates every route sheet automatically.
- Converts a trip price into a **price per ton** (trip price / payload) for customers who quote by weight.
- Estimates a price for a route that is not in the list, using the distance and cost data of similar routes.

## Workbook structure

| Sheet | Purpose |
|---|---|
| `QUOTE` | Main sheet: route, distance, cost breakdown, suggested price |
| `ROUTES_<customer>` | Route lists imported from a customer's price request |
| `PER_TON` | Price per ton, derived from trip prices |
| `DRIVER_LOG` | Driver and trip tracking: driver, truck plate, route, date |

## How to use

1. Open the workbook in Excel.
2. Enter the current fuel price in the fuel price cell on the `QUOTE` sheet.
3. Add or edit a route: pickup, delivery, distance.
4. Read the cost breakdown and the suggested price.
5. Copy the result into the customer's quote template.

## Driver and trip log

The `DRIVER_LOG` sheet records driver name, truck plate and phone number, and each trip (from where to where, on which date), so the dispatcher can later look up which driver ran which route and when.

## Roadmap

- [ ] Python script to generate quotes for many routes in one run
- [ ] Automatic data checks (missing distance, duplicated routes)
- [ ] Simple dashboard: cost per km, cost per ton, most used routes
- [ ] English / Vietnamese templates for customer quotes

## About the author

I am a Logistics and Supply Chain Management student at [University name], and I work as a container dispatcher alongside my studies. This project comes from my daily work, and I use it to practice cost analysis and process automation in transport operations.

## License

MIT License. Free to use and adapt.
