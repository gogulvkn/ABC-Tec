# ABC Tech: Machine Learning for IT Incident Management

Four ML ideas for improving incident management at a mid-size IT company, tested on a real ITSM incident dataset (about 46.6k tickets). The main finding: tickets and change requests are concentrated on a small set of assets, and simple per-asset statistics were as good as machine learning for most questions.

## Business case

ABC Tech receives 22 to 25k IT incidents per quarter and runs mature ITIL processes (incident, problem, change and configuration management). An audit found that further process work would not pay off, yet a customer survey rated incident management as poor. Management asked whether machine learning could help in four areas:

1. Predict high-priority (P1 and P2) tickets before they escalate.
2. Forecast incident volume (quarterly and annual) for resource planning.
3. Auto-tag tickets with the right priority and department to reduce reassignments.
4. Predict change requests (RFC) and failures or misconfigurations of assets.

## Data

- Source: read-only MySQL table of IT incidents (CI, category, impact, urgency, priority, timestamps, reassignments, related changes). Credentials are kept in Colab Secrets and are not in this repository.
- 46,606 tickets in the table, but **45,456 were opened between Oct 2013 and Mar 2014**. Only about 1,150 tickets are older, so the real history is about **6 months**, not the 3 years the table suggests.
- 2,929 distinct configuration items (CIs).
- The data files are company data and are not included here.

## Approach

- **Time-based split:** train on the earlier months, test on the later ones, as in real use.
- **No leakage:** Impact and Urgency are excluded where they define the target (Priority), and so are all fields known only after a ticket is handled.
- **Baselines first:** every model is compared with a simple rule ("what usually happens for this CI").
- **Rare events:** accuracy is misleading when only 1 to 2% of tickets matter, so results use precision, recall and PR-AUC, and "flag N tickets, how many real cases are caught".

## Results

| Problem | Result |
|---|---|
| 1. High-priority prediction | PR-AUC 0.351 vs 0.012 for random guessing and 0.273 for a CI-history rule. Flagging about 140 tickets catches about half of the real high-priority tickets. |
| 2. Volume forecast | Next quarter **17.8k to 19.8k tickets** (71k to 79k per year). Test error about 10%. |
| 3. Auto-tagging | Priority follows a formula of Impact and Urgency in 100% of tickets. A CI lookup predicts priority with 82% accuracy; a Random Forest does no better. |
| 4. Change requests and risky assets | A CI-history rule beat the model. Watching the top 50 CIs by past tickets covers 63% of the next two months' tickets. |

### Problem 1: High-priority (P1/P2) tickets

- Only 1.5% of tickets are P1 or P2 (700 tickets; almost all P2). Train Oct to Feb, test March (79 positives).
- Random Forest with CI details, time features and recent ticket counts for the same CI and category: PR-AUC 0.323, precision 0.45, recall 0.30 at the default threshold.
- Adding each CI's earlier high-priority history: PR-AUC 0.351. A simple rule ("this CI was high priority before") scores 0.273.
- Flagging 49 / 139 / 300 tickets catches 23 / 43 / 55 of the 79 real high-priority tickets (rule: 19 / 48 / 52).
- The threshold can be tuned: 30% recall needs about 51 flagged tickets (47% precision), 50% needs 131 (31%), 70% needs 487 (11%).
- Conclusion: a modest edge over the CI rule; most of the signal is CI history.

### Problem 2: Volume forecast

- About 253 tickets per day, with a strong weekly pattern: Mon to Thu busy (335 to 395), Friday lower (289), weekends almost empty (4 to 9).
- Volume peaked in early February (about 2,100 per week) and fell to about 1,420 per week by late March.
- Model: Holt-Winters with a 7-day pattern. On the last 28 days the error is about 25 tickets per day, the same as a "same weekday last week" baseline.
- Forecast for Apr to Jun 2014: 17,771 if the decline continues, 19,832 if the last four weeks stay flat. Annual estimate is four times the quarter, 71k to 79k.
- By category (next quarter): application 12.0k to 13.5k (about 70% of tickets, drives the decline), subapplication 3.4k to 3.6k, computer 1.2k to 1.5k, storage and hardware flat.
- Limit: 6 months of history, so yearly seasonality cannot be learned.

### Problem 3: Auto-tagging priority and department

- Priority matches the Impact and Urgency formula in **100% of 44,111 tickets**, so there are no wrongly tagged priorities. Tagging priority means predicting what a person would choose for Impact and Urgency.
- 3a, priority (March test): always guessing Priority 4 gives 51.7% accuracy; each CI's usual priority gives 81.9%; a Random Forest gives 81.8% (macro-F1 0.683 vs 0.700 for the rule). The rule finds more Priority 2 tickets (39 vs 23 of 79).
- 3b, department: the table has no team column, so 3 or more reassignments (13.7% of training tickets) stands in for "wrong routing". PR-AUC is 0.195 for the model and 0.196 for a CI rule (random 0.088). Both find about 3 times more heavily reassigned tickets than random picking.

### Problem 4: Change requests and risky assets

- 532 tickets (1.17%) are linked to a change request, spread over only 136 of 2,929 CIs.
- 4a, predicting change-linked tickets (Feb to Mar test, 155 positives): a CI-history rule (PR-AUC 0.110) beat a Random Forest (0.046). A first test on March alone looked favourable to the model, but it had only 29 positives and did not hold up.
- 4b, risky assets: the top 20 / 50 / 100 CIs by tickets in Oct to Jan cover 43.7% / 63.2% / 77.5% of the tickets in Feb to Mar. The best possible lists, chosen with hindsight, cover 47.3% / 67.8% / 82.0%, and random CIs would cover 0.7% / 1.7% / 3.4%.

## Recommendations

1. Keep a watch list of the top 50 CIs by ticket volume. It covers about two thirds of future tickets, and a simple count is enough.
2. Show each CI's usual priority as a suggestion when a ticket is created, instead of an automatic decision.
3. Flag tickets from CIs with a high reassignment rate for triage.
4. Review CIs with many tickets but few change requests, since their tickets may be handled without a permanent fix.
5. Collect an assignment-group (team) field and ticket text, which would allow a real department tagger.

## What I learned

- Check the real date range first: "3 years of data" was really 6 months.
- Always compare with a simple baseline. In Problems 1, 3 and 4 a CI-history rule got most of the benefit or beat the model.
- Re-test on a larger test set before believing a result: in Problem 4 a model lead on 29 positives disappeared on 155.
- With rare events, use precision, recall and PR-AUC, not accuracy.
- Split by time, and keep out anything known only after the ticket is handled.

## How to run

The notebook runs in Google Colab.

1. Add the database credentials as Colab Secrets (`DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`).
2. Run the data section once. It loads the table, cleans it and saves the result to Google Drive.
3. Run the sections for Problems 1 to 4. Each one starts from the cleaned data.

Libraries: pandas, numpy, scikit-learn, statsmodels, SQLAlchemy, PyMySQL, matplotlib.

## Limits

Small test sets (79 positives in Problem 1, 29 to 155 in Problem 4), no ticket text, no team column, and only 6 months of history. Change links and recent reassignments may be recorded some time after a ticket opens, so the latest month may be incomplete. Differences of a few tickets between models are within noise.
