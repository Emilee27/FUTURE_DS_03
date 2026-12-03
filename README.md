# Marketing Funnel & Conversion Performance Analysis

## About This Project
For Task 3 of my Data Science & Analytics internship with Future Interns, I analyzed a bank's phone marketing campaign to see where potential customers drop off and what helps convert them. The goal was to find the weak points in the funnel and suggest ways to improve lead-to-customer conversion.

## Dataset
I used the Bank Marketing dataset (bank-full.csv), which has 45,211 customers contacted by a Portuguese bank. Each customer was asked to subscribe to a term deposit. The columns include age, job, contact type, month of contact, call duration, number of calls, and the result of the previous campaign.

## Tools
- Microsoft Excel 2013 (PivotTables, formulas, charts)

## What I Did
1. Imported the data and turned it into an Excel Table.
2. Added a ConversionFlag column (1 = subscribed, 0 = did not).
3. Built a funnel with three stages: Contacted, Engaged (a call of 1 minute or more), and Subscribed.
4. Built PivotTables to compare conversion rates by contact channel, month, job, number of calls, previous campaign outcome, and call length.
5. Combined the key charts into one dashboard.

## Dashboard
![Dashboard](Dashboard.png)

## Marketing Funnel

| Stage | Customers | % of previous stage |
|---|---|---|
| Contacted | 45,211 | - |
| Engaged (call 1+ min) | 40,552 | 89.7% |
| Subscribed | 5,280 | 13.0% |

Overall, 11.7% of the people contacted subscribed (5,289 of 45,211). Nine subscribers had calls shorter than a minute, so I left them out of the funnel to keep the stages consistent.

## Key Insights
- The biggest drop-off happens after the conversation. About 90% of people stayed on the call for at least a minute, but only 13% of them subscribed.
- Channel: Cellular calls convert at 14.9% and telephone calls at 13.4%, while contacts with an unknown contact type convert at only 4.1%. That group has 13,020 contacts.
- Timing: May had the most calls (13,766) but one of the lowest conversion rates (6.7%). March, September, October, and December converted at about 44-52%, but they had far fewer calls.
- Number of calls: Conversion falls as the number of calls rises, from 14.6% on the first call to 5.8% after six or more calls.
- Customer type: Students (28.7%) and retired customers (22.8%) converted best. Customers who said yes in a previous campaign converted at 64.7%.
- Call length: Calls over 10 minutes converted at 48.3%, while calls under 3 minutes almost never converted. Interested people may simply talk for longer, so this shows a link, not proof of cause.

## Recommendations
1. Limit follow-ups to about 3 calls per lead. Results drop after that, so the extra calls waste time and money.
2. Prioritize the best leads first: previous campaign successes, then students and retired customers.
3. Improve the "unknown" contact data and call on cellular numbers where possible.
4. Reduce heavy calling in May and test more calling in March, September, October, and December on a small scale first.
5. Train callers to keep conversations engaged, since longer conversations are linked to more sign-ups.

## Files in This Repository
- Bank_Marketing_Task3.xlsx - the Excel workbook with the data, PivotTables, and dashboard
- dashboard.png - a screenshot of the dashboard
- README.md - this file

## Note
The conversion rates here describe patterns in this campaign's data. They show what happened, not necessarily what would happen in a future campaign.
