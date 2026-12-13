# CSAT Analytics (PRDA-02)

Analysis of **32,941 customer service calls** (October 2020) to find what drives customer satisfaction (CSAT) and how to improve the service.

## Key findings
- Call volume is steady at about **1,098 calls per day**, with no weekday pattern.
- **Billing questions are 71%** of all calls; Payments and Service Outage are about 14% each.
- Channels: Call-Center 32.3%, Chatbot 25.1%, Email 22.7%, Web 20.0%. All Payments calls go through the Call-Center.
- California, Texas and Florida make up **30%** of calls. Los Angeles and Baltimore handle 75% of calls.
- **Sentiment is the strongest driver of CSAT**: average CSAT rises from 2.46 (Very Negative) to 9.49 (Very Positive). 52% of calls are negative.
- Channel, reason, response time, call center, state and call length barely change CSAT (about 5.5 for all).
- Only **37%** of calls have a CSAT score.

## Assumption
A CSAT score of `0` (62.7% of calls) is treated as "no survey answer" and excluded from average CSAT. This should be confirmed with the data owner.

## Files
| File | Description |
|---|---|
| `Dashboard_00_Overview.png` | Overview dashboard |
| `Dashboard_01` to `Dashboard_05` | Call trend line, channel doughnut, state map, reason columns, response-time bar |
| `Dashboard_06`, `Dashboard_07` | CSAT by sentiment and by operations |
| `CSAT_Written_Insights.docx` / `.txt` | 9 insights and 6 recommendations |
| `CSAT_Presentation.pptx` | 13-slide presentation |

The raw dataset is not included because it contains customer names.

## Method
1. Cleaned dates (two formats) and checked for missing values
2. Built the call-trend, channel, state, reason and response-time visuals
3. Compared CSAT across groups (Kruskal-Wallis) and with sentiment and call length (rank correlation)
4. Wrote insights and recommendations

## Limitations
One month of data, most calls have no CSAT score, and results show association, not cause.
