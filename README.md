# Hotel Bookings Analysis (Excel)

An Excel project that looks at hotel booking data to understand why guests cancel and how much money it costs.

![Dashboard](dashboard.png)

## Questions I looked at
- Which hotel has more cancellations?
- Does booking early affect cancellations?
- Which deposit type and market segment cancel the most?
- When is revenue highest?
- Where is the most revenue lost?
- Which guest type brings the most revenue?

## What I found
- Overall cancellation rate: 37.04% (119,390 bookings).
- City Hotel cancels more (41.7%) than Resort Hotel (27.8%).
- Booked 90+ days ahead: 50.7% cancelled. Under 30 days: 18.3%.
- Non Refund bookings were cancelled 99.4% of the time.
- Groups cancel the most (61.1%).
- Online TA lost the most revenue: about 10.2M of 16.7M.
- Revenue peaks in summer, with August the highest.

## What I did
1. Cleaned the data: checked duplicates on Booking_ID, handled missing values, standardized text, built one arrival date column, removed personal columns.
2. Added calculated columns: total nights, total guests, guest type, lead time category, payment risk, revenue per booking and more.
3. Built PivotTables to answer each question.
4. Built an interactive dashboard with KPIs, slicers (hotel, year, customer type) and charts.

## Files
- `dashboard.png`: screenshot of the dashboard
- Excel workbook: download it from the [Releases](../../releases/latest) page. It has Dashboard, Insights, Pivots, Calc, Clean_Data and Notes sheets.

## Notes
- Total Revenue is ADR x nights for bookings that were not cancelled. Lost Revenue is the same for cancelled bookings.
- Cleaning steps are written in the Notes sheet.

## Tools
Microsoft Excel: formulas, PivotTables, slicers and charts.

## Data
Hotel Booking Demand dataset (Antonio, Almeida and Nunes, 2019). Personal columns were removed.

## Author
Alaa Mohamed
