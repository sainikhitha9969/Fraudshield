# FraudShield: project report material

Ready-to-adapt sections for the capstone report and viva. Detailed numbers are in [TESTING.md](TESTING.md);
the design is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Abstract

Money-mule fraud lets criminals hide stolen funds behind innocent intermediaries. Investigators then trace the money
only as far as the intermediary, who cannot identify the real offender. FraudShield is a full-stack prototype that
scores every transfer before execution. It combines a Random Forest transaction model (PaySim schema), a Random
Forest money-mule model on account-level graph features (IBM AML schema), an Isolation Forest for behavioural
anomalies, and explainable rules for fan-in, rapid onward transfers and multi-stage chains. Each transfer is allowed,
challenged with OTP, held for review or blocked, and blocked or unresolved transfers can never execute. An
account-to-account money-flow graph traces funds upstream and downstream, and classifies likely unwitting mules,
victims and collectors. In the simulated problem scenario, the intermediary's onward transfer of about Rs 10 lakh was
blocked, the intermediary was warned and flagged as a probable victim, and every source account was identified. On
project-generated data, the hybrid model achieved the best F1 for mule detection (0.42 vs 0.36 for the model alone
and 0.02 for rules alone). Because all data is synthetic, these results demonstrate feasibility, not real-world
accuracy.

## 1. Problem statement

A cybercriminal compromises bank accounts of victims in several Indian states. Before moving the stolen money, they
recruit an unrelated person with the promise of a commission for "temporarily" receiving money and returning it
within an hour. The money arrives and the person forwards it as instructed. When victims report the fraud, the trail
stops at the intermediary, who is arrested but cannot identify the attacker. The core problems are:

1. Detection happens after the money has already moved on.
2. Investigators see one hop, not the whole flow.
3. The intermediary, often a victim of social engineering, is treated as the primary suspect.

## 2. Objectives

1. Assess every transfer before execution and decide ALLOW / MFA / HOLD / BLOCK.
2. Detect mule behaviour: fan-in, rapid onward transfer, multi-stage chains, connected suspicious accounts.
3. Guarantee prevention: blocked and unresolved held transactions never execute. No duplicates, consistent balances.
4. Trace money across accounts and explain each decision and alert.
5. Warn likely unwitting mules and support investigators with victims, endpoints and audit trails.
6. Evaluate the ML honestly with appropriate metrics and stated limitations.

## 2a. Stakeholders and portals

| Stakeholder | Portal | Benefit |
|---|---|---|
| Bank customers (potential victims) | Customer banking | Risky transfers need OTP or are held, and money is stopped before it vanishes |
| The recruited intermediary | Customer banking | Warned before forwarding. The self-report is recorded as evidence of good faith |
| Bank fraud analysts | Analyst console | Explained, prioritised alerts; hold and review; escalation |
| Police / cyber-crime investigators | Investigation portal | Full money trail, victims, leads past the mule, printable case report |
| Bank administration / compliance | Administration | Role management, settings, complete audit trail |

## 3. Literature basis

| Work | Used for |
|---|---|
| Lopez-Rojas, Elmir & Axelsson, *PaySim: A financial mobile money simulator for fraud detection*, EMSS 2016 | Transaction-fraud dataset and schema |
| Altman et al., *Realistic Synthetic Financial Transactions for Anti-Money Laundering Models*, NeurIPS 2023 Datasets & Benchmarks | IBM AML dataset; laundering typologies; minority-class F1 as the metric |
| Oztas et al., *Enhancing Anti-Money Laundering: Development of a Synthetic Transaction Monitoring Dataset*, IEEE ICEBE 2023 | SAML-D cross-dataset test |
| Li et al., *FlowScope: Spotting Money Laundering Based on Graphs*, AAAI 2020 | Multi-stage, time-respecting flow tracing |
| Egressy et al., *Provably Powerful Graph Neural Networks for Directed Multigraphs*, AAAI 2024 | State of the art on IBM AML; future work |
| Weber et al., *Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics*, KDD Workshop 2019 | Graph learning for AML |
| Breiman, *Random Forests*, Machine Learning 2001 | Classifier |
| Liu, Ting & Zhou, *Isolation Forest*, ICDM 2008 | Anomaly detection |

Verify every citation on Google Scholar before submission.

## 4. Methodology

1. **Data preparation** (`datasets.py`): PaySim restricted to TRANSFER and CASH_OUT. Label-leaking columns
   (`newbalanceOrig`, `newbalanceDest`, `isFlaggedFraud`) removed. IBM AML and SAML-D converted to a common edge list.
   When the Kaggle files are absent, schema-identical synthetic generators with injected typologies and hard negatives
   are used.
2. **Features** (`features.py`, shared by training and serving): pre-transaction features for the transaction model.
   For accounts, 24-hour graph features: fan-in, fan-out, volumes, pass-through ratio, minimum hold time, upstream
   chain depth via dynamic programming over time-ordered edges, and the share of new counterparties.
3. **Labelling:** an account snapshot is positive when the account is an intermediary of laundered money at that
   moment. Ambiguous snapshots (pure sources, sinks, a mule's first inflow) are dropped.
4. **Training and evaluation** (`train.py`): time-based 60/15/25 split. The threshold is chosen on validation by F1.
   Reported metrics: precision, recall, F1, PR-AUC, ROC-AUC, recall at 1% false-positive rate, and the confusion
   matrix. A logistic regression baseline is included, along with an ablation of rules vs Isolation Forest vs RF vs
   the combination.
5. **Decisioning** (Spring Boot): weighted risk score, thresholds, explicit overrides (frozen receiver, strong rule
   evidence, step-up policy, ML-down fail-safe), OTP challenge, analyst holds with expiry, and locked execution.
6. **Investigation:** graph building, time-respecting tracing, role heuristics, explained alerts, and the warning to
   the intermediary.

## 5. Results

See [TESTING.md](TESTING.md) for the full tables. Summary:

- **Functional:** 7/7 ML tests, 27/27 backend tests and 34/34 end-to-end checks passed on the integrated stack.
- **Problem scenario:** the onward transfer from the intermediary was BLOCKED. Money remains traceable, the
  intermediary was flagged `LIKELY_UNWITTING_MULE` and warned, and all 5 victims were identified.
- **Layering chain:** interrupted at hop 2. **Normal activity:** 3/3 completed without friction.
- **Models (synthetic data):** transaction RF F1 0.59 (PR-AUC 0.60) vs logistic regression F1 0.45. For mule
  detection, the combined score had the best F1 (0.42) and precision (0.33). Rules alone had recall 0.62 but
  precision 0.008, which shows why learned models are needed to keep analyst workload manageable.

## 6. Limitations

- All data is simulated. PaySim and IBM AML are synthetic too. By default the models here are trained on the
  project's own generators, so the metrics reflect how separable the generated patterns are, not real bank traffic.
- Weights and thresholds were tuned on simulated scenarios and would need calibration on real, labelled data.
- Real mule networks adapt: slower forwarding, structuring below thresholds, many banks. A single-bank view misses
  cross-bank hops.
- Role classification is heuristic and could mislabel legitimate collectors (landlords, small merchants). It is
  decision support only.
- There is no authentication or authorisation layer, OTPs are shown on screen in demo mode, and there is no
  multi-bank data sharing.

## 7. Future work

- Train and report on the real IBM AML (HI/LI) and SAML-D files, including the cross-dataset test.
- Graph neural networks (for example, Multi-GNN by Egressy et al.) on the transaction multigraph.
- SHAP explanations instead of median-based indicator explanations.
- Consortium or NPCI-level graph sharing to follow money across banks.
- Real SMS/OTP gateway, analyst authentication with roles, and case management.

## 8. Viva talking points

- **Why not just a classifier?** The decisive evidence of a mule is relational and temporal: many senders, fast
  forwarding, chains. A single transaction row does not contain it.
- **Why hold, not just block?** Holds stop money moving while a human checks, and they expire safely. That protects
  innocent customers from irreversible false positives.
- **How is double-spending prevented?** Idempotency keys with a unique constraint, plus row locks in a fixed order,
  plus a non-negative balance constraint. Proven with concurrent tests.
- **Why are the metrics lower than typical PaySim papers (around 0.99)?** Those usually use post-transaction balance
  columns that leak the label. FraudShield removes them deliberately.
