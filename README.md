# Local Market Monitoring System

The [executed notebook](market_monitoring.ipynb) replays historical [Olist orders and reviews](https://www.kaggle.com/olistbr/brazilian-ecommerce) for three sellers in São Paulo. The replay covers 2,698 sales line items, 2,411 single-seller delivery records, and 2,458 review ratings. The review index contains 144 Portuguese excerpts. Inventory counts, suspicious refunds, and after-hours access are simulated.

## CPU run results

| Evaluation | Baseline | Notebook comparison | Sample |
| --- | --- | --- | --- |
| Completed late orders detected during the replay | On-arrival alerts caught 6 of 7 | Deadline alerts caught **7 of 7** | 7 completed late Olist orders |
| Median detection delay after the deadline | On-arrival alerts took 90.77 hours | Deadline alerts fired at the deadline (0 hours) | Late Olist orders detected by each method |
| Weekly sales forecast mean absolute error | Previous week's sales **1.250 items** | Three-week average 1.931 items | 24 held-out seller–product weeks from Olist |
| Review retrieval mean recall@3 | Keyword 0.208 | Hybrid **0.244** | 4 phrase-labeled queries over the Olist review index |
| Review retrieval hit@3 | Keyword 4 of 4 | Hybrid 4 of 4 | 4 phrase-labeled queries |
| Security and refund detection | Simple thresholds had F1 0.727, 2 false alerts, and 1 missed incident | Checking refund records and access authorization had **F1 1.000** and caught all 5 incidents with no false alerts | 10 simulated scenarios |
| Median and p95 batch latency | Rules only **16.66 ms** median and **17.01 ms** p95 | Local model recommendations took 7.31 s median and 7.59 s p95 | The same 3 replay days, excluding startup and indexing |

Four additional overdue alerts had no delivery timestamp in Olist. The forecast baseline had the lowest error on this sample. The local run used six CPU threads, zero GPU layers, and zero paid API calls. Both agents returned six validated recommendations across six calls. Two recommendations included dated excerpts from the cited reviews.

Start with **Replay the evaluation window** in the notebook for the alerts and cited excerpts, then open **Compare outcomes** for the comparison tables and forecast chart.
