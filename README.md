# ABC Tech: Machine Learning for IT Incident Management

Four ML ideas for improving incident management at ABC Tech, tested on a real ITSM incident dataset (about 46.6k tickets). The main finding: tickets are concentrated on a small set of assets, and simple per-CI statistics were as good as machine learning for most questions. The goal was to find out what the data can support, and to compare every model against a simple baseline before claiming it works.

## Data

- Source: read-only MySQL table of IT incidents (CI, category, priority, impact, urgency, timestamps, reassignments, related changes).
- 46,606 tickets in the table, but **45,456 of them were opened between Oct 2013 and Mar 2014**. Only about 1,150 tickets are older, so the real history is about 6 months, not 3 years.
- Credentials are kept out of the notebooks (Colab Secrets). Cleaned data is saved as `.pkl` and `.csv`.

## Findings

### Problem 2: Forecast incident volume (done)

- Strong weekly pattern: Mon to Thu busy (335 to 395 tickets/day), Friday lower (289), weekends almost empty.
- Volume peaked in early February (about 2,100 tickets/week) and fell to about 1,420/week by late March.
- Model: Holt-Winters with a 7-day pattern. Test on the last 28 days: about 25 tickets/day error (about 10%), the same as a "same weekday last week" baseline.
- **Next quarter (Apr to Jun 2014): 17.8k to 19.8k tickets**, about 71k to 79k for the year (4 x quarter, a rough estimate).
- `application` is about 70% of tickets and drives the decline; storage and hardware are flat.
- Limit: 6 months of data, so no yearly seasonality can be learned.

### Problem 1: Predict high-priority (P1/P2) tickets (done)

- Only 1.5% of tickets are P1/P2 (almost all P2). Split by time: train Oct to Feb, test March (79 positives).
- No leakage: Impact, Urgency and all post-resolution fields are excluded.
- Random Forest with CI details, time features and recent-ticket counts: PR-AUC 0.323 (random 0.012).
- Adding each CI's earlier high-priority history: PR-AUC 0.351 vs 0.273 for a simple "this CI was high priority before" rule.
- Flagging 49 / 139 / 300 tickets catches 23 / 43 / 55 of the 79 real high-priority tickets (rule: 19 / 48 / 52).
- Conclusion: the model adds a modest edge over a CI-history rule; most of the signal is CI history.

### Problem 3: Auto-tag priority and department (done)

- Priority matches the Impact/Urgency formula in **100% of 44,111 tickets**, so there are no wrongly tagged priorities. Tagging priority means predicting the Impact and Urgency a person would choose.
- March test: always guessing Priority 4 gives 51.7% accuracy; each CI's usual priority gives 81.9%; a Random Forest gives 81.8% (macro-F1 0.683 vs 0.700 for the rule). The rule finds more Priority 2 tickets (39 vs 23 of 79).
- No department column exists, so heavy reassignment (3+ reassignments, 13.7% of training tickets) is used as a stand-in for "wrong department". Result: PR-AUC 0.195 for the model vs 0.196 for a CI-history rule (random 0.088). Both find about 3 times more heavily reassigned tickets than random picking, and the simple rule is as good as the model.

### Problem 4: Predict change requests and risky assets (done)

- 532 tickets (1.17%) are linked to a change request, spread over only 136 of 2,929 CIs.
- 4a: predicting change-linked tickets on a Feb to Mar test (155 positives): a CI-history rule (PR-AUC 0.110) beat a Random Forest (0.046). A first test on March alone looked favourable to the model, but it had only 29 positives and did not hold up.
- 4b: watching the top 20 / 50 / 100 CIs by past tickets covers 43.7% / 63.2% / 77.5% of the next two months' tickets, close to the best possible 47.3% / 67.8% / 82.0% (random: 0.7% / 1.7% / 3.4%). A simple count per CI finds the risky assets.
- Some CIs have many tickets and many changes (candidates for a permanent fix); others have many tickets and almost no changes.

## What I learned

- Check the real date range first: "3 years of data" was really 6 months.
- Always compare against a simple baseline. In Problems 1, 3 and 4 a CI-history rule got most of the benefit or beat the model.
- Re-test with a bigger test set before believing a result: in Problem 4 a model lead on 29 positives disappeared on 155.
- With rare events (1.5%), accuracy is misleading; use precision, recall and PR-AUC.
- Split by time, not randomly, and keep out anything known only after the ticket is handled.

## Notebooks

| Notebook | Purpose |
|---|---|
| `abc_tec_notebook.ipynb` | Load from MySQL, clean, save data |
| `forecasting_predict.ipynb` | Problem 2: volume forecast |
| `high-priority-tickets-problem-1.ipynb` | Problem 1: high-priority prediction |
| `ticket_tagging_problem_3_full.ipynb` | Problem 3: priority tagging and reassignment risk |
| `change_and_risky_assets_problem_4.ipynb` | Problem 4: change requests and risky assets |

## How to run

1. Run the data notebook once (needs database access, credentials in Colab Secrets).
2. Run the others in Google Colab with the saved data in Google Drive.

## Limits

Small test sets (79 positives in Problem 1, 29 to 155 in Problem 4), no ticket text, and 6 months of history. Links to change requests and recent reassignments may be recorded some time after a ticket opens, so the latest month may be incomplete. Differences of a few tickets between models are within noise.
