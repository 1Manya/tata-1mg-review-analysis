# Tata 1mg Public Review Analysis

A small student project: what problems do public reviews of Tata 1mg mention most, and what could be tested to fix them?

## Question
Which problem should be investigated first?

## Data
- 83 public reviews and complaints dated 2026, mostly from Trustpilot, a few from Google Play and ConsumerComplaints.in
- Each review has one main problem type and a short paraphrased note
- File: `data/tata_1mg_reviews.xlsx`
- Collection and tagging were done with the help of an AI tool

## Power BI dashboard
<img width="2004" height="1095" alt="imgg" src="https://github.com/user-attachments/assets/00a7037f-681e-4d90-b51d-4b36539c1236" />


## Findings

| Problem | Reviews | Share |
|---|---|---|
| Late delivery | 19 | 23% |
| Lab test problem | 17 | 20% |
| Wrong or missing item | 12 | 14% |
| Other | 10 | 12% |
| Refund | 7 | 8% |
| Support | 6 | 7% |
| Cancellation | 5 | 6% |
| Extra charges | 5 | 6% |
| Positive | 2 | 2% |

## Recommendations (ideas to test, not proven fixes)

| Problem | What to test | How to measure |
|---|---|---|
| Late delivery | Show a delivery date based on stock and location; warn about delays before payment | % orders delivered by promised date |
| Lab test problem | Live status for sample collector and report; alert the team when a slot or report is missed | % on-time collections and reports |
| Wrong or missing item | Scan each item against the order before packing | Wrong or missing item rate |

**Start with late delivery**, using a small pilot in one city. Compare it with a similar group without the change.

## Limitations
- The sample leans strongly negative, because unhappy customers are more likely to write and Trustpilot is the main source.
- It does **not** show how often these problems happen across all orders. Tata 1mg's Google Play rating was about 4.6 when checked.
- Reviews are not verified against order records.
- One review can mention many problems, but only one was tagged.

## Next step
Check these findings against company data: promised vs actual delivery time, cancellations, refunds and lab report time.


